# MME 基准测试模块需求设计文档

> **状态**：已实现
> **作者**：jschen069
> **日期**：2026-09-29
> **范围**：`mme.py` + `mme_gen_base64.py` + 数据集注册 + 单元测试 + 精简 CLI 指标 + 分组详细结果

---

## 1. 背景描述

### 1.1 项目背景

MME 是面向多模态大语言模型的图像理解评测集，覆盖 10 个感知任务和 4 个认知任务。Hugging Face 版本的 test split 共包含 2374 道 Yes/No 问题，对应 1187 张图像；每张图像固定包含两道问题。

MME 通过两种互补指标降低二选一题目的偶然性：ACC 统计单题准确率，ACC+ 只有在同一张图像的两道问题全部答对时才计为正确。每个子任务的最终分数为 `ACC + ACC+`。10 个感知任务组成 Perception，4 个认知任务组成 Cognition，两组总分之和可得到 MME Score。

本模块将 MME 接入 ais_bench，使框架能够直接读取本地 Parquet 分片，把图片以内嵌 base64 data URL 发送给 OpenAI 兼容的视觉模型服务。评测完成后，CLI 和标准 summary 只展示官方顺序的 14 个任务 score；详细的 ACC、ACC+、score 和两组总分写入 `mme_metrics.json`，并生成可供官方 `calculation.py` 复核的 14 个 txt 文件。

### 1.2 目标

| 目标 | 说明 |
|------|------|
| 数据集接入 | 将 MME 以标准 `BaseDataset` 子类注册到 ais_bench，并加载本地全部 Parquet 分片 |
| 多模态推理 | 参考 InfoVQA 的图片在前、文本在后顺序，通过 `MMPromptTemplate` 发送图文请求 |
| 原题直传 | Prompt 直接使用 Parquet 中的 `question`，不拼接 few-shot、CoT 或额外回答指令 |
| base64 图片 | 不将图片解码落盘，直接把 Parquet 内的图片字节编码成带 MIME 类型的 data URL |
| 官方评分 | 复现官方 `calculation.py` 的 Yes/No 解析、ACC、ACC+ 和任务总分逻辑 |
| 精简展示 | CLI、`mme.json` 和 summary 仅展示官方顺序的 14 个 `<task>/score` |
| 详细落盘 | 按 Perception 和 Cognition 分组保存 ACC、ACC+、score、total_score，并生成 14 个官方四列 txt 文件 |
| 可验证性 | 提供数据加载、Prompt 顺序、异常输入、答案解析、配对评分和文件落盘测试 |

### 1.3 范围

- **核心模块**：`ais_bench/benchmark/datasets/mme.py`（数据加载、base64 编码、配对和评分）
- **配置文件**：`ais_bench/benchmark/configs/datasets/mme/mme_gen_base64.py`（reader、inferencer、evaluator 编排）
- **注册入口**：`ais_bench/benchmark/datasets/__init__.py`（延迟导入 `mme` 模块）
- **说明文档**：`ais_bench/benchmark/configs/datasets/mme/README.md` 与 `README_en.md`
- **单元测试**：`tests/UT/datasets/test_mme.py`
- **参考实现**：`Awesome-Multimodal-Large-Language-Models/tools/eval_tool/calculation.py`
- **参考结果格式**：`Awesome-Multimodal-Large-Language-Models/tools/eval_tool/LaVIN/*.txt`

当前配置使用仓库内相对路径 `ais_bench/datasets/MME/data`。模型服务地址、端口和生成参数由 `vllm_api_general_chat.py` 配置，不属于 MME 数据集模块内部逻辑。

### 1.4 整体架构

```text
┌──────────────────────────────────────────────────────────────────────┐
│                       ais_bench benchmark 框架                       │
│                                                                      │
│  ┌────────────────────────┐       ┌──────────────────────────────┐  │
│  │ mme_gen_base64.py      │       │ mme.py                       │  │
│  │ 配置层                  │       │ 核心模块                      │  │
│  │                        │       │                              │  │
│  │ • reader_cfg           │──────▶│ MMEDataset.load()            │  │
│  │ • MMPromptTemplate     │       │  ├─ _resolve_parquet_files  │  │
│  │ • ZeroRetriever        │       │  ├─ _encode_image           │  │
│  │ • GenInferencer        │       │  ├─ get_content_str         │  │
│  │ • MMEEvaluator         │──────▶│ MMEEvaluator.score()         │  │
│  └────────────────────────┘       │  ├─ parse_pred_answer       │  │
│                                   │  ├─ _pair_records           │  │
│                                   │  ├─ _write_result_files     │  │
│                                   │  ├─ _write_metric_report    │  │
│                                   │  └─ 14 个 task score        │  │
│                                   └──────────────┬───────────────┘  │
│                                                  │                   │
│                                  ┌───────────────┼───────────────┐  │
│                                  ▼               ▼               ▼  │
│                              pandas          datasets        pathlib │
│                           Parquet 读取       Dataset 输出      txt落盘│
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ 关联模块                                                       │ │
│  │ datasets/__init__.py   vllm_api_general_chat.py  calculation.py│ │
│  │ 注册数据集模块          配置模型服务和端口         官方算法参考  │ │
│  └────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘
```

### 1.5 完整数据流

```text
ais_bench/datasets/MME/data/*.parquet
    │
    ▼
MMEDataset.load(path)
    ├── _resolve_parquet_files() → 校验路径并按文件名排序全部分片
    ├── pandas.read_parquet() → 逐分片读取
    ├── pandas.concat() → 合并为统一表格
    ├── 校验必需字段、category、answer
    └── 逐条处理
        ├── _encode_image() → bytes → base64 + data URL + image_name
        ├── messages = [image_url, question]
        ├── get_content_str(messages) → 保留多模态顺序和完整 data URL
        └── reference → 保存评分和结果落盘所需元数据
            │
            ▼
DatasetReader
    ├── input_columns = [question, image]
    └── output_column = reference
            │
            ▼
MMPromptTemplate
    └── 从 content 还原 [image_url, text] 多模态消息
            │
            ▼
VLLMCustomAPIChat
    └── 每道题独立请求：图片 + question → 模型回答
            │
            ▼
模型 pred_postprocessor
    └── 默认 extract_non_reasoning_content，向评测器提供最终回答文本
            │
            ▼
MMEEvaluator.score()
    ├── parse_pred_answer() → yes / no / other
    ├── 按 category + question_id 配成两题一组
    ├── 计算各任务 ACC、ACC+、score
    ├── CLI 与 summary 返回 14 个 <task>/score
    ├── 写入 mme_results/mme_metrics.json
    └── 写入 mme_results/<category>.txt
```

---

## 2. 方案设计

### 2.1 加载文件

MME 的 Hugging Face 版本以两个 Parquet 分片分发，部署目录如下：

```text
benchmark\
└── ais_bench\
    └── datasets\
        └── MME\
            └── data\
                ├── test-00000-of-00002.parquet
                └── test-00001-of-00002.parquet
```

`MMEDataset` 使用 `@LOAD_DATASET.register_module()` 注册到框架，通过静态方法 `load(path)` 加载数据。配置直接把 `path` 指向 `data` 目录，因此加载器只需处理“单个 Parquet 文件”或“直接包含 Parquet 文件的目录”两种输入。

#### 2.1.1 多分片路径解析

`_resolve_parquet_files(path)` 的处理流程如下：

```text
path
  │
  ├── get_data_path(path, local_mode=True)
  │
  ├── 是文件
  │    ├── 后缀为 .parquet → 返回单元素列表
  │    └── 其他后缀 → ValueError
  │
  ├── 是目录
  │    ├── sorted(glob("*.parquet"))
  │    ├── 找到文件 → 返回全部分片
  │    └── 没有文件 → ValueError
  │
  └── 路径不存在 → FileNotFoundError
```

设计要点：

- **加载全部分片**：两个 test 分片共同组成完整的 2374 条数据，不能只取排序后的第一个文件。
- **排序保证确定性**：`sorted()` 确保分片读取顺序在不同文件系统上保持一致。
- **目录层级明确**：当前配置传入 `ais_bench/datasets/MME/data`，加载器在该目录的当前层查找 `*.parquet`。
- **尽早暴露配置错误**：路径不存在、文件类型错误或目录内没有 Parquet 时立即抛异常。

#### 2.1.2 分片合并和字段校验

```python
parquet_files = _resolve_parquet_files(path)
frames = [pd.read_parquet(file) for file in parquet_files]
data = pd.concat(frames, ignore_index=True)
```

所有分片读取后使用 `ignore_index=True` 合并，避免不同分片的原始索引重复。随后校验以下必需字段：

| 字段 | 内容 | 用途 |
|------|------|------|
| `question_id` | 图像/问题组标识 | 将同一图像的两道题配成一组 |
| `image` | `{"bytes": ..., "path": ...}` | 编码图片并恢复图片文件名 |
| `question` | 原始 Yes/No 问题 | 直接作为模型 Prompt |
| `answer` | `Yes` 或 `No` | 评分标准答案 |
| `category` | 14 个 MME 子任务之一 | 分类统计和结果文件命名 |

缺少任意必需字段时统一抛出 `ValueError`，并在错误消息中列出缺失列名。逐条处理时继续校验：

- `category` 必须属于 `MME_TASKS`；
- `answer.lower()` 必须是 `yes` 或 `no`；
- `image` 必须是字典，且 `image["bytes"]` 必须能归一化为 `bytes`。

#### 2.1.3 任务常量

14 个任务按官方维度固定定义：

```python
PERCEPTION_TASKS = (
    "existence", "count", "position", "color", "posters",
    "celebrity", "scene", "landmark", "artwork", "OCR",
)

COGNITION_TASKS = (
    "commonsense_reasoning", "numerical_calculation",
    "text_translation", "code_reasoning",
)
```

`MME_TASKS = PERCEPTION_TASKS + COGNITION_TASKS` 同时作为数据校验白名单和总分聚合依据。任务名称保持官方大小写，其中 `OCR` 为大写，确保生成的 `OCR.txt` 与官方模板一致。

#### 2.1.4 返回 Dataset 字段

每条记录转换为以下结构：

| 字段 | 内容 | 用途 |
|------|------|------|
| `content` | `get_content_str([image_url, text])` 的结果 | `MMPromptTemplate` 恢复多模态内容及顺序 |
| `question_id` | 字符串化的问题组标识 | 调试与配对 |
| `image` | 不含 data URL 前缀的纯 base64 字符串 | 数据字段保留和 reader 输入 |
| `question` | Parquet 原始问题 | Prompt 文本 |
| `answer` | 原始标准答案 | 结果展示 |
| `category` | 子任务名称 | 分类统计 |
| `image_name` | 图片路径的 basename | 官方 txt 第一列 |
| `reference` | 包含评分所需元数据的字典 | Evaluator 的完整 ground truth |

`reference` 的结构为：

```python
reference = {
    "question_id": question_id,
    "image_name": image_name,
    "question": question,
    "answer": answer,
    "category": category,
}
```

将这些字段封装进 `reference`，使 `reader_cfg.output_column="reference"` 可以一次把评分、配对和结果落盘所需信息传给 Evaluator。

### 2.2 base64 图片处理

MME Parquet 的 `image` 列保存图片文件名和二进制内容。当前方案不生成临时图片文件，而是在内存中编码为 base64 data URL，减少中间文件管理，并适配 OpenAI 兼容多模态 API。

#### 2.2.1 图片输入归一化

`_encode_image(image_data, row_index)` 要求输入为字典：

```python
{
    "bytes": <bytes | bytearray | memoryview>,
    "path": "0001.jpg",
}
```

二进制类型处理规则：

| 输入类型 | 处理方式 |
|---------|---------|
| `bytes` | 直接编码 |
| `bytearray` | 转换为 `bytes` |
| `memoryview` | 调用 `.tobytes()` |
| 其他类型或空值 | 抛出 `ValueError` |

图片名优先读取 `path`。如果 `path` 缺失，则使用 `{row_index}.jpg` 作为默认名；最终通过 `os.path.basename()` 去除目录部分，保证官方结果文件只写图片文件名。

#### 2.2.2 MIME 类型映射

`_mime_type_from_name()` 根据图片文件名后缀生成 MIME 类型：

| 文件后缀 | MIME 类型 |
|---------|-----------|
| `.png` | `image/png` |
| `.jpg`、`.jpeg` | `image/jpeg` |
| `.webp` | `image/webp` |
| 其他后缀 | `application/octet-stream` |

编码结果同时保留两种形式：

```python
encoded_image = base64.b64encode(image_bytes).decode("ascii")
image_url = f"data:{mime_type};base64,{encoded_image}"
```

- `encoded_image` 写入 Dataset 的 `image` 字段；
- `image_url` 写入 `content` 中的 image message，供 `MMPromptTemplate` 生成最终请求。

#### 2.2.3 为什么在 content 中保存完整 data URL

`MMPromptTemplate.generate_item()` 会调用 `PromptList.format_mm()`，并从 Dataset 的 `content` 字段解析 `AIS_IMAGE_START` 和 `AIS_TEXT_START` 标记。MME 在构造 `content` 时已经写入完整的 `data:<mime>;base64,...`，因此模板最终恢复出的顺序和内容为：

```python
[
    {
        "type": "image_url",
        "image_url": {"url": "data:image/jpeg;base64,..."},
    },
    {
        "type": "text",
        "text": "<Parquet 中的 question 原文>",
    },
]
```

这也避免在配置文件中写死 `image/jpeg`，使 PNG、JPEG 和 WebP 可以使用各自正确的 MIME 类型。

### 2.3 构造 Prompt

#### 2.3.1 Prompt 规则

MME 官方未提供统一的模型推理程序，只提供数据、结果模板和计分脚本。当前适配遵循数据本身约定：

1. 每道题单独推理；
2. Prompt 直接使用 Parquet 中的 `question` 原文；
3. 不添加 few-shot 示例；
4. 不添加思维链指令；
5. 不追加 InfoVQA 使用的 `Answer the question using a single word or phrase.`；
6. 图片在前、文本在后。

数据集中的问题已经包含 `Please answer yes or no.`，继续追加回答指令可能改变基准题面，因此必须保留原文。

#### 2.3.2 多模态消息组装

数据集加载阶段先构造：

```python
messages = [
    {"type": "image_url", "image_url": image_url},
    {"type": "text", "text": question},
]
content = get_content_str(messages)
```

该顺序参考 InfoVQA 的消息组织方式。不同点是 InfoVQA 会把图片解码为本地文件并追加一条回答指令，MME 直接使用 data URL 和原题文本。

#### 2.3.3 推理配置

`mme_gen_base64.py` 定义 reader、Prompt、检索器和生成器：

```python
mme_reader_cfg = dict(
    input_columns=["question", "image"],
    output_column="reference",
)

mme_infer_cfg = dict(
    prompt_template=dict(
        type=MMPromptTemplate,
        template=dict(
            round=[
                dict(
                    role="HUMAN",
                    prompt_mm={
                        "text": {"type": "text", "text": "{question}"},
                        "image": {
                            "type": "image_url",
                            "image_url": {"url": "{image}"},
                        },
                    },
                )
            ]
        ),
    ),
    retriever=dict(type=ZeroRetriever),
    inferencer=dict(type=GenInferencer),
)
```

- `ZeroRetriever`：0-shot 评测，不检索示例；
- `GenInferencer`：调用生成式模型得到自由文本回答；
- `MMPromptTemplate`：将 `content` 还原为图文消息；
- `output_column="reference"`：将完整参考元数据交给 Evaluator。

#### 2.3.4 数据集配置

```python
mme_datasets = [
    dict(
        abbr="mme",
        type=MMEDataset,
        path="ais_bench/datasets/MME/data",
        reader_cfg=mme_reader_cfg,
        infer_cfg=mme_infer_cfg,
        eval_cfg=mme_eval_cfg,
    )
]
```

配置文件名 `mme_gen_base64.py` 是 CLI 中的数据集名称，`abbr="mme"` 是结果文件和框架内部使用的数据集缩写。

#### 2.3.5 模型服务配置

MME 复用通用模型配置 `configs/models/vllm_api/vllm_api_general_chat.py`。使用前在该文件中配置实际服务：

```python
host_ip="localhost"
host_port=8080
model="<服务端模型名称>"
api_key="<需要时填写>"
```

当前通用配置使用 `extract_non_reasoning_content` 作为预测后处理器。对于会输出 `<think>...</think>` 的模型，该处理器应把最终答案交给 MME Evaluator，避免官方前 4 字符解析把 `<thi` 判为 `other`。

### 2.4 打分

#### 2.4.1 评分器概述

`MMEEvaluator` 继承 `BaseEvaluator`。评分流程如下：

```text
模型回答
   │
   ├── _single_line() → 替换 \r / \n / \t
   │
   ├── parse_pred_answer()
   │      ├── yes
   │      ├── no
   │      └── other
   │
   ├── 与 ground truth 比较 → 单题 correct
   │
   ├── category 分组
   │      └── question_id 配对 → 每组必须恰好两题
   │
   ├── 各任务 ACC / ACC+ / score
   │
   ├── CLI 和 summary：14 个 <task>/score
   │
   ├── mme_metrics.json：两组详细指标
   │
   └── 14 个官方四列 txt 文件
```

#### 2.4.2 答案解析

`parse_pred_answer()` 对齐官方 `calculation.py`：

```python
prediction = str(prediction).lower()
if prediction in ("yes", "no"):
    return prediction

prefix = prediction[:4]
if "yes" in prefix:
    return "yes"
if "no" in prefix:
    return "no"
return "other"
```

典型结果：

| 模型输出 | 解析结果 | 说明 |
|---------|---------|------|
| `yes` | `yes` | 精确匹配 |
| `No.` | `no` | 前 4 个字符包含 `no` |
| `yes, because...` | `yes` | 前 4 个字符包含 `yes` |
| `The answer is yes` | `other` | yes 不在前 4 个字符内 |
| `<think>...</think> yes` | `other` | 未先移除推理内容时前缀不匹配 |

`other` 直接按错误处理。该规则有意保持严格，以复现官方得分。

#### 2.4.3 成对逻辑

官方脚本按结果文件每两行切块，依赖同一图像的两道问题相邻。当前实现先按 `category` 分组，再使用 `question_id` 配对：

```python
pairs = OrderedDict()
for record in records:
    pairs.setdefault(record["question_id"], []).append(record)
```

每个 `question_id` 必须恰好有两条记录，否则抛出 `ValueError`。相较于仅按相邻行切块，该方法能显式检测缺题、重复题和配对数量错误，同时用 `OrderedDict` 保留输入中的首次出现顺序。

#### 2.4.4 ACC 和 ACC+

对某个子任务，设：

- `Nq`：问题总数；
- `Nc`：回答正确的问题数；
- `Ni`：图像/问题对总数；
- `Np`：两题都正确的图像数。

则：

```text
ACC  = Nc / Nq × 100
ACC+ = Np / Ni × 100
task score = ACC + ACC+
```

单任务满分为 200。ACC+ 对同一图像的两题进行联合约束，只答对其中一题不会获得该图像的 ACC+ 分数。

#### 2.4.5 分组聚合

```text
Perception = 10 个感知任务 score 之和，满分 2000
Cognition  = 4 个认知任务 score 之和，满分 800
MME Score  = Perception + Cognition，满分 2800
```

当前实现不再把整体微平均 ACC、整体微平均 ACC+、Perception、Cognition 和 MME Score 作为 AISBench 顶层 metric 返回。原因是默认 summarizer 会把返回字典的每一个数值都展开为 CLI 和 summary 行，导致 14 个正式任务分数被大量中间指标淹没。

Evaluator 仍在 `task_metrics` 中计算每个任务的 ACC、ACC+ 和 score。`_write_metric_report()` 按官方任务顺序将任务分别放入 Perception 和 Cognition，并使用未舍入的 score 计算各自 `total_score`。如果只评测部分 category，报告只写入实际出现的任务；缺失任务不会伪造 0 分条目。

#### 2.4.6 返回值设计

完整数据集评测时，Evaluator 对 AISBench 返回 14 个公开 metric，并附带框架可选使用的 `details`：

```python
{
    "existence/score": 200.0,
    "count/score": 178.33333333333334,
    # ... 按 MME_TASKS 官方顺序排列其余 12 个任务
    "code_reasoning/score": 192.5,
    "details": [
        {
            "pred": "...",
            "answer": "Yes",
            "parsed_prediction": "yes",
            "question_id": "...",
            "category": "existence",
            "correct": True,
        }
    ],
}
```

CLI、标准 `mme.json` 和 summary 文件最终只保留 14 个 `<task>/score`。`details` 保存逐题解析结果；ais_bench 默认在日志中排除它，并在未启用 `dump_details` 时从标准结果 JSON 中移除。

ACC、ACC+ 和分组总分写入独立的 `mme_results/mme_metrics.json`：

```json
{
    "Perception": {
        "total_score": 1647.3155262104842,
        "tasks": {
            "existence": {
                "ACC": 100.0,
                "ACC+": 100.0,
                "score": 200.0
            }
        }
    },
    "Cognition": {
        "total_score": 751.7857142857142,
        "tasks": {
            "code_reasoning": {
                "ACC": 97.5,
                "ACC+": 95.0,
                "score": 192.5
            }
        }
    }
}
```

报告保留完整浮点精度。CLI 的两位小数只用于展示，不能用于重新累加总分，否则可能产生 0.01 的舍入差异。

#### 2.4.7 空输入和异常输入

| 场景 | 行为 |
|------|------|
| predictions 与 references 长度不同 | 抛出 `ValueError` |
| predictions 和 references 均为空 | 返回 `{"details": []}`，不生成虚假的 14 项 0 分 |
| reference 不是字典 | 抛出 `ValueError` |
| category 不在 14 个任务中 | 抛出 `ValueError` |
| 标准答案不是 Yes/No | 抛出 `ValueError` |
| 同一 question_id 不是两题 | 抛出 `ValueError` |

### 2.5 结果文件落盘

#### 2.5.1 官方文件格式

官方 `calculation.py` 要求每个子任务一个 txt 文件，每行四列并使用 Tab 分隔：

```text
图片名\t问题\t标准答案\t模型回答
```

例如：

```text
000000006040.jpg\tIs there a train in this image? Please answer yes or no.\tYes\tyes, there is a train.
000000006040.jpg\tIs there a bed in this image? Please answer yes or no.\tNo\tno, there is no bed.
```

#### 2.5.2 单行清洗

`_single_line()` 将模型回答中的 `\r`、`\n` 和 `\t` 替换为空格。相同清洗也应用于写出的其他字段，保证每道题始终只占结果文件的一行、每行始终只有四个逻辑列。

#### 2.5.3 输出目录

`OpenICLEvalTask` 在构造 Evaluator 后注入 `_out_dir`。MME 在该目录下创建 `results_subdir`：

```text
<work_dir>/
└── results/
    └── <model_abbr>/
        ├── mme.json
        └── mme_results/
            ├── mme_metrics.json
            ├── existence.txt
            ├── count.txt
            ├── position.txt
            ├── color.txt
            ├── posters.txt
            ├── celebrity.txt
            ├── scene.txt
            ├── landmark.txt
            ├── artwork.txt
            ├── OCR.txt
            ├── commonsense_reasoning.txt
            ├── numerical_calculation.txt
            ├── text_translation.txt
            └── code_reasoning.txt
```

只有本次输入中实际出现的 category 会生成对应 txt；完整 MME 数据集会生成全部 14 个 txt。`mme_metrics.json` 与这些 txt 位于同一目录，按 Perception 和 Cognition 保存详细指标。

`write_results=False` 可在测试或只需要内存评分时关闭文件写入。若脱离 ais_bench 任务直接调用 Evaluator 且没有设置 `_out_dir`，评分仍会完成，但会记录 warning，并跳过 txt 和 `mme_metrics.json`。

#### 2.5.4 与官方脚本的兼容性

Evaluator 先按 `question_id` 建立有序 pair，再逐 pair 写文件，因此同一图像的两道问题一定相邻。生成的 `mme_results` 目录可以直接作为官方脚本输入：

```powershell
python C:\需求\MME\Awesome-Multimodal-Large-Language-Models\tools\eval_tool\calculation.py `
  --results_dir <work_dir>\results\<model_abbr>\mme_results
```

这条复核路径用于验证 ais_bench 内置评分与官方脚本输出是否一致。

### 2.6 日志策略

当前模块记录三个正常流程事件：

| 日志 | 级别 | 内容 |
|------|------|------|
| 数据加载完成 | INFO | 样本数和 Parquet 分片数 |
| txt 文件写入完成 | INFO | `mme_results` 目录路径 |
| 详细指标写入完成 | INFO | `mme_metrics.json` 文件路径 |

当 Evaluator 没有 `_out_dir` 时使用 WARNING 提示跳过 txt 或详细指标写入。数据格式错误直接抛出带行号或 category/question_id 的异常，便于定位具体坏样本。

---

## 3. 使用说明

### 3.1 前置条件

1. MME 数据集已经部署到 `ais_bench/datasets/MME/data`；
2. 目录中包含两个 test Parquet 分片；
3. ais_bench 运行环境已安装读取 Parquet 所需的 pandas/pyarrow 依赖；
4. VLM 推理服务已经启动，并提供 OpenAI 兼容的多模态 Chat API；
5. `vllm_api_general_chat.py` 中的 `host_ip`、`host_port`、`model` 和鉴权参数与服务一致。

### 3.2 配置模型服务

编辑：

```text
ais_bench/benchmark/configs/models/vllm_api/vllm_api_general_chat.py
```

示例：

```python
models = [
    dict(
        type=VLLMCustomAPIChat,
        abbr="vllm-api-general-chat",
        model="your-model-name",
        host_ip="127.0.0.1",
        host_port=8080,
        api_key="",
        max_out_len=512,
        batch_size=1,
        generation_kwargs=dict(
            temperature=0.01,
            ignore_eos=False,
        ),
        pred_postprocessor=dict(type=extract_non_reasoning_content),
    )
]
```

### 3.3 命令行执行

模型参数在配置文件中设置完成后，直接运行：

```powershell
ais_bench --models vllm_api_general_chat --datasets mme_gen_base64
```

`--models vllm_api_general_chat` 对应模型配置文件，`--datasets mme_gen_base64` 对应 MME 数据集配置文件。默认模式会执行推理和评测两个阶段。

也可以分阶段执行：

```powershell
# 仅推理
ais_bench --models vllm_api_general_chat --datasets mme_gen_base64 --mode infer

# 对已有预测结果进行评测
ais_bench --models vllm_api_general_chat --datasets mme_gen_base64 --mode eval
```

### 3.4 修改数据路径

当前相对路径直接定义在 `mme_gen_base64.py`：

```python
path="ais_bench/datasets/MME/data"
```

如果数据迁移到其他位置，将该值修改为：

- 直接包含一个或多个 `.parquet` 文件的目录；或
- 单个 `.parquet` 文件的完整路径。

目录模式不会递归搜索子目录，因此如果传入 MME 仓库根目录，需要显式改为其 `data` 子目录。

### 3.5 输出结果

运行完成后主要产生两类结果：

```text
<work_dir>/predictions/<model_abbr>/mme.jsonl
<work_dir>/results/<model_abbr>/mme.json
<work_dir>/results/<model_abbr>/mme_results/mme_metrics.json
<work_dir>/results/<model_abbr>/mme_results/*.txt
```

CLI、`mme.json` 和 summary 公开 14 个任务分数：

| 指标 | 含义 | 范围 |
|------|------|------|
| `<category>/score` | 子任务 ACC + ACC+ | 0–200 |

`mme_metrics.json` 保存详细指标：

| 字段 | 含义 | 范围 |
|------|------|------|
| `<group>.tasks.<category>.ACC` | 子任务单题准确率 | 0–100 |
| `<group>.tasks.<category>.ACC+` | 子任务双题全对率 | 0–100 |
| `<group>.tasks.<category>.score` | 子任务 ACC + ACC+ | 0–200 |
| `Perception.total_score` | 10 个感知任务 score 之和 | 0–2000 |
| `Cognition.total_score` | 4 个认知任务 score 之和 | 0–800 |

### 3.6 官方脚本复核

使用内置 Evaluator 完成评测后，可以把生成的 `mme_results` 目录交给官方脚本：

```powershell
python C:\需求\MME\Awesome-Multimodal-Large-Language-Models\tools\eval_tool\calculation.py `
  --results_dir <work_dir>\results\<model_abbr>\mme_results
```

两边应得到一致的 14 个子任务 score、Perception 和 Cognition 汇总分数。AISBench 的 CLI 只展示 14 个 task score；ACC、ACC+ 和两组总分从 `mme_metrics.json` 读取。Windows 环境若因默认 GBK 读取 UTF-8 txt 失败，可使用 `python -X utf8` 运行官方脚本。

---

## 4. 测试设计

测试文件位于 `tests/UT/datasets/test_mme.py`，当前包含 2 个 TestCase 类、10 个测试方法，覆盖数据加载、Prompt 构造、异常校验、官方解析规则、配对评分、14 项 CLI 指标和详细结果落盘。

### 4.1 测试结构总览

| TestCase | 覆盖模块 | 用例数 | 测试重点 |
|----------|---------|--------|---------|
| `TestMMEDataset` | `MMEDataset.load()`、配置和 Prompt | 4 | 多分片排序、问题原文、base64/MIME、图文顺序、配置路径、缺列、图片 bytes 异常 |
| `TestMMEEvaluator` | `MMEEvaluator` | 6 | task score、分组指标 JSON、14 项 CLI 指标顺序、txt 格式、官方前缀解析、缺失配对、长度不一致、空输入 |

### 4.2 关键测试用例详解

#### 4.2.1 多分片加载与 Prompt 测试

`test_loads_sorted_shards_and_keeps_question_verbatim` 在临时目录创建两个 Parquet 分片，分别放入同一 `question_id` 的两道问题，然后验证：

- 两个分片都被加载；
- 分片按文件名顺序合并；
- `question` 与 Parquet 原文完全一致；
- `image` 是原始 bytes 的 base64 编码；
- `content` 包含正确的 `data:image/png;base64,`；
- `reference.image_name` 正确保留文件名；
- `MMPromptTemplate` 生成的第一项是 image URL；
- 第二项是 text，文本等于原始 question。

示意断言：

```python
self.assertEqual(dataset[0]["question"], original_question)
self.assertEqual(
    dataset[0]["image"],
    base64.b64encode(b"first").decode("ascii"),
)
self.assertTrue(
    prompt_mm[0]["image_url"]["url"].startswith(
        "data:image/png;base64,"
    )
)
self.assertEqual(prompt_mm[1]["text"], dataset[0]["question"])
```

该测试同时验证了“参考 InfoVQA 的图文顺序”和“MME 不追加 InfoVQA 回答指令”两个核心需求。

#### 4.2.2 数据路径测试

`test_config_uses_required_local_data_path` 验证当前仓库内相对路径：

```python
self.assertEqual(
    mme_datasets[0]["path"],
    "ais_bench/datasets/MME/data",
)
```

该测试保证数据集配置与仓库部署约定保持一致，避免后续修改重新引入机器相关的绝对路径。

#### 4.2.3 数据格式异常测试

`test_missing_required_column_raises` 构造只含 `question_id` 的 Parquet，验证缺少必需列时抛出 `ValueError`。

`test_invalid_image_bytes_raises` 构造 `image.bytes=None` 的样本，验证图片内容无效时抛出包含 `image bytes` 的错误。

这两项覆盖表结构错误和单行媒体内容错误，确保问题在推理前被发现。

#### 4.2.4 官方评分与 txt 输出测试

`test_official_acc_acc_plus_and_txt_output` 构造两个 category、每类一组两题：

```text
existence:              2/2 单题正确，1/1 双题全对
commonsense_reasoning:  1/2 单题正确，0/1 双题全对
```

公开返回值预期：

```text
existence score = 100 + 100 = 200
commonsense_reasoning score = 50 + 0 = 50
```

测试还验证：

- `mme_results/existence.txt` 成功创建；
- 文件包含两行；
- 每行按 Tab 分为四列；
- 模型回答中的换行被替换为空格；
- `mme_metrics.json` 中 Perception total_score 为 200；
- `mme_metrics.json` 中 Cognition total_score 为 50；
- 两个任务分别保留 ACC、ACC+ 和 score。

#### 4.2.5 CLI 十四项指标测试

`test_cli_metrics_contain_only_14_task_scores_in_official_order` 为 14 个任务各构造一组全部答对的 Yes/No 问题，验证：

- 排除 `details` 后恰好返回 14 个 metric；
- key 按 `MME_TASKS` 官方顺序排列；
- 每个 key 采用 `<task>/score`；
- 每个任务满分为 200；
- ACC、ACC+、Perception、Cognition 和 MME Score 不再进入 CLI metric。

#### 4.2.6 官方前缀解析测试

`test_prediction_parser_matches_official_prefix_rule` 验证：

```python
"yes"               -> "yes"
"No."               -> "no"
"yes, because"      -> "yes"
"The answer is yes" -> "other"
```

最后一项用于锁定官方“只检查前 4 个字符”的严格行为，避免将解析器无意修改为全文搜索而导致得分与官方不一致。

#### 4.2.7 配对和长度错误测试

`test_incomplete_pair_raises` 验证某个 `question_id` 只有一题时抛出异常。

`test_length_mismatch_raises` 验证 predictions 与 references 数量不一致时抛出异常。

这两项确保 ACC+ 不会在缺失预测或数据配对损坏时静默产生错误结果。

#### 4.2.8 空输入测试

`test_empty_input` 验证空 predictions 和空 references 不发生除零，并返回 `{"details": []}`，不生成具有误导性的 14 项 0 分。

### 4.3 运行测试

在 benchmark 仓库根目录执行：

```powershell
python -m pytest tests/UT/datasets/test_mme.py -v
```

### 4.4 测试覆盖情况

| 覆盖维度 | 状态 | 说明 |
|---------|------|------|
| 多分片正常加载 | 已覆盖 | 两个 Parquet 分片排序和合并 |
| Prompt 原文 | 已覆盖 | question 不追加额外指令 |
| 多模态顺序 | 已覆盖 | 图片在前、文本在后 |
| base64 与 MIME | 已覆盖 | PNG bytes 编码并生成 data URL |
| 相对路径 | 已覆盖 | 配置和测试均使用 `ais_bench/datasets/MME/data` |
| 缺失字段 | 已覆盖 | 缺少必需列抛异常 |
| 非法图片 bytes | 已覆盖 | 空 bytes 抛异常 |
| 官方答案解析 | 已覆盖 | 精确匹配、前缀匹配和 other |
| ACC/ACC+ 聚合 | 已覆盖 | 每个任务的单题与成对统计写入详细 JSON |
| CLI 14 项 score | 已覆盖 | 任务数量、key 格式、官方顺序和满分 |
| 分组指标落盘 | 已覆盖 | Perception、Cognition、ACC、ACC+、score、total_score |
| 官方 txt 落盘 | 已覆盖 | 文件路径、行数、四列和单行清洗 |
| 配对错误 | 已覆盖 | 每个 question_id 必须恰好两题 |
| 长度不一致 | 已覆盖 | predictions/references 不等时抛异常 |
| 空输入 | 已覆盖 | 返回空 details，不伪造任务分数 |

当前单元测试尚未分别覆盖 JPEG、WebP、`memoryview`、`bytearray`、未知图片后缀、非法 category、非法标准答案、非字典 reference、关闭 `write_results` 和缺少 `_out_dir` 的 warning 路径。这些属于后续增强测试范围，不影响当前主流程需求的实现。

---

## 5. 验收标准

| 编号 | 验收项 | 通过条件 |
|------|--------|---------|
| AC-01 | 数据加载 | 能从 `ais_bench/datasets/MME/data` 加载两个 Parquet 分片及全部 2374 条记录 |
| AC-02 | Prompt | 每题独立推理，图片在前、问题在后，问题文本与 Parquet 原文一致 |
| AC-03 | 图片传输 | 图片以匹配 MIME 类型的 base64 data URL 进入模型请求，不生成临时图片文件 |
| AC-04 | 评分解析 | Yes/No/other 解析结果与官方 `calculation.py` 一致 |
| AC-05 | 配对约束 | 同一 `question_id` 必须有且仅有两题，双题全对才计 ACC+ |
| AC-06 | CLI 指标 | CLI、`mme.json` 和 summary 只展示官方顺序的 14 个 `<task>/score` |
| AC-07 | 结果文件 | 完整数据集生成 14 个官方四列 txt 和一个分组 `mme_metrics.json`，回答为单行，同图两题相邻 |
| AC-08 | 官方复核 | 将 `mme_results` 交给官方脚本后，各任务 score 和两大维度总分与 ais_bench 一致 |
| AC-09 | CLI 使用 | 配置模型端口后可通过 `ais_bench --models vllm_api_general_chat --datasets mme_gen_base64` 完成推理和评测 |
| AC-10 | 回归测试 | `tests/UT/datasets/test_mme.py` 中现有测试全部通过 |

## 6. 已知限制与后续扩展

1. **数据路径依赖运行目录**：当前配置使用 `ais_bench/datasets/MME/data` 相对路径，应从 benchmark 仓库根目录运行或通过独立配置覆盖。
2. **目录不递归搜索**：加载器只查找传入目录当前层的 `*.parquet`，不会自动进入 `data/` 子目录。
3. **MIME 依赖文件名后缀**：当前根据 `image.path` 后缀判断格式，没有读取图片 magic bytes；未知后缀使用 `application/octet-stream`。
4. **整表读入内存**：两个分片通过 pandas 全量读取并合并。当前约 2374 条数据规模适用，若未来数据显著扩大可改为流式或分片迭代。
5. **官方解析规则严格**：答案若不是以 yes/no 开头会被记为 other。模型配置应确保传给 Evaluator 的文本以最终答案开头。
6. **结果文件覆盖**：重复评测同一模型和工作目录时，同名 category txt 会以写模式覆盖。
7. **诊断指标未输出**：官方 `compute_metric()` 还计算 precision、recall、TP/FN/TN/FP 和 other_num；当前详细报告聚焦 ACC、ACC+、score 和分组 total_score，尚未暴露这些诊断项。

