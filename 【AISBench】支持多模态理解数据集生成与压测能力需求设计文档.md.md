# AISBench 多模态理解数据集生成与压测能力需求与设计

## 1 文档信息

| 项目 | 内容 |
|---|---|
| 文档状态 | 待评审 |
| 文档日期 | 2026-09-21 |
| 参考文档 | `【AISBench】支持Prefix Cache指标采集与分析能力.md`、`【AISBench】支持Prefix Cache场景化测试能力.md` |
| 适用模块 | `benchmark/plugins/prefix_cache` |
| 统一入口 | `ais-bench-prefix-cache` |
| 数据来源 | MMMU Parquet、GSM8K `test.jsonl`、被测 VLM Tokenizer |
| 被测服务 | vLLM OpenAI-compatible Chat Completions API |
| 核心场景 | 1319 条单图 1080P；1319 条五图 720P；每条文本 30 token；最大输出 256 token |
| 验收指标 | TTFT、TPOT、ITL，并关联 E2EL、吞吐、成功率和 Token 数 |

本文定义多模态理解数据集的构造规则、压测链路、Plugin 与 AISBench 联动边界、产物契约、指标口径、测试方案和验收标准。配置字段的具体语法以 `plugins/prefix_cache/config_examples/scenario.example.md` 为准；本文以本次 1319 条固定图片多模态压测需求为主线。

## 2 项目背景

AISBench 已具备面向在线推理服务的性能压测能力，也已通过 Prefix Cache Plugin 建立 Scenario 驱动、产物可审计、静态配置注入和性能结果汇总的链路。现有纯文本 Prefix Cache 数据构造主要围绕共享前缀、block 对齐、cold/warmup 和理论命中率展开，不能直接表达以下多模态理解负载：

1. 输入同时包含图片和文本，必须使用 Chat Completions 的多模态消息格式；
2. 图片来自 MMMU Parquet 内嵌二进制字段，不提供预先解压的图片目录；
3. 需要严格选择 Parquet 中原生 1920×1080 和 1280×720 图片，不允许缩放替代；
4. 所有请求复用同一图片内容，以稳定视觉输入和多模态缓存行为；
5. 每条请求的文本来自 GSM8K，但必须互不相同并精确占 30 个 Token；
6. 单图和五图两个场景均需生成 1319 条请求，最大输出长度固定为 256 Token；
7. 最终请求中的图片必须是 Base64 data URL，不能依赖服务端访问本地图片路径；
8. 压测后需要直接查看 TTFT、TPOT、ITL 等流式服务性能指标。

因此需要在不修改 AISBench 核心框架的前提下，扩展 Prefix Cache Plugin，形成“MMMU/GSM8K 数据构造—紧凑产物落盘—Base64 请求展开—AISBench 正式压测—性能指标验收”的闭环。

## 3 建设目标

### 3.1 业务目标

- 一条命令按 Scenario 配置生成可复现的多模态压测数据；
- 支持单独生成 `single_1080p`、单独生成 `multi_720p_5`，或一次生成两个场景；
- 保证每个场景 1319 条请求、文本互异且精确为 30 Token、每请求最大输出为 256 Token；
- 保证图片来自 MMMU Parquet 原始 bytes，尺寸严格匹配且不发生重采样；
- 保证最终发往 vLLM 的消息中使用完整 Base64 data URL；
- 复用 AISBench 原有 Runner、Task、Inferencer 和性能汇总链路；
- 在压测结果中提供 TTFT、TPOT、ITL，并保留 E2EL、吞吐、并发、成功/失败请求数等关联指标。

### 3.2 工程目标

- 多模态与纯文本共用 `ais-bench-prefix-cache` 和 Scenario JSON；
- 通过 `prepare --mode mm` 与 `prepare --mode text` 区分两种数据构造语义；
- 多模态模式不读取 `tokenizer.block_size`，不使用 `prefix_cache` 段，不受最小非共享区限制；
- `run`、`validate`、`report` 从 Manifest 的 `benchmark_mode` 自动分流；
- 数据源、图片选择、Token 长度、行数、顺序和校验和均可审计；
- Base64 大对象在产物中只保存一次，避免 1319 行重复放大数据文件；
- 生成可被 MMEngine 直接解析的静态 AISBench 配置，避免 Lazy Import 运行时调用错误。

## 4 范围与需求裁剪

### 4.1 本期范围

- 从 MMMU Parquet 的 `image_1` 至 `image_7` 字段选择原生分辨率图片；
- `single_1080p` 场景：1319 条请求，每条 1 张相同的 1920×1080 图片；
- `multi_720p_5` 场景：1319 条请求，每条 5 张相同的 1280×720 图片；
- GSM8K 测试集前 1319 条互异问题，构造为逐条互异的精确 30-token 文本；
- 每条请求 `max_out_len=256`，默认使用 `temperature=0` 和 `ignore_eos=true`；
- 图片优先、文本随后排列的 Chat Completions 消息；
- Manifest、请求 JSONL、生成配置、运行日志和 AISBench 性能结果落盘；
- `prepare`、`run`、`validate`、`report` 端到端流程；
- TTFT、TPOT、ITL、E2EL、请求吞吐和 Token 吞吐验收；
- 单场景和双场景配置；
- vLLM OpenAI-compatible `/v1/chat/completions` 服务。

### 4.2 明确不在本期范围

- 对 MMMU 图片做缩放、裁剪、补边、转码或画质增强；
- 自动生成图片目录或依赖 `--image-dir`；
- 为每条请求选择不同图片；
- 为五图场景选择五张不同图片；
- 多模态模式下的 Prefix Cache block 规划、共享前缀构造、cold/warmup 和理论命中率求解；
- 使用 `/v1/completions` 发送多模态请求；
- 修改 AISBench 核心 Dataset、Runner、Task 或性能 Summarizer；
- 定义具体硬件平台的 TTFT/TPOT/ITL 数值门限。数值门限由验收环境另行提供，本期保证指标正确产生并可比较。

## 5 术语与关键约束

| 术语 | 定义 |
|---|---|
| Scenario | 用户编辑的统一 JSON 配置，描述数据源、请求规模、服务和 AISBench 参数 |
| MMMU Parquet | 保存 MMMU 样本及 `image_1` 至 `image_7` 图片 bytes 的数据目录 |
| 原生尺寸 | 直接解码 Parquet bytes 得到的宽高，不经过缩放或转码 |
| `single_1080p` | 每请求包含 1 张相同的原生 1920×1080 图片 |
| `multi_720p_5` | 每请求包含 5 次相同的原生 1280×720 图片 |
| Base64 data URL | `data:image/<format>;base64,<payload>` 格式的最终图片地址 |
| `base64_ref` | JSONL 中指向 Manifest 图片对象的轻量引用，不是最终发送内容 |
| 精确 30 Token | 文本经指定 VLM Tokenizer 编码后长度等于 30，且 decode/encode 往返后仍等于 30 |
| 最大输出 256 Token | 每行数据的 `max_out_len=256`，正式请求以该逐请求值为准 |
| TTFT | 从请求开始到首个有效流式响应时间点的时延 |
| TPOT | 首 Token 之后平均每个输出 Token 的耗时 |
| ITL | 首 Token 后相邻输出时间点之间的时延分布 |

关键约束如下：

```text
请求数 = 1319
文本 Token 数 = 30
每行 max_out_len = 256
single_1080p 图片数 = 1，尺寸 = 1920×1080
multi_720p_5 图片数 = 5，尺寸 = 1280×720
同场景所有请求图片内容相同
五图请求内五个图片内容相同
消息内容顺序 = 图片在前，文本在后
多模态接口 = /v1/chat/completions
```

## 6 需求总览

| ID | 需求 | 通过口径 |
|---|---|---|
| MM-DATA-01 | 支持 1319 条单图 1080P 数据 | 每行 1 个图片引用，图片原生尺寸严格为 1920×1080 |
| MM-DATA-02 | 支持 1319 条五图 720P 数据 | 每行 5 个相同图片引用，图片原生尺寸严格为 1280×720 |
| MM-DATA-03 | 图片来自 MMMU Parquet | Manifest 可追溯 Parquet 文件、行号、样本 ID 和图片列 |
| MM-DATA-04 | 文本来自 GSM8K | 源文件为指定 `test.jsonl`，使用 1319 条互异问题 |
| MM-DATA-05 | 文本精确 30 Token 且互异 | 使用被测 VLM Tokenizer 逐行复核，1319 行文本集合大小为 1319 |
| MM-DATA-06 | 输出长度为 256 Token | JSONL 每行 `max_out_len=256`，请求生成参数支持完整输出 |
| MM-DATA-07 | 图片以 Base64 发送 | 最终 `messages` 中每个 `image_url.url` 是合法 Base64 data URL |
| MM-CLI-01 | 统一 CLI 区分模式 | `prepare --mode mm` 和 `prepare --mode text` 可独立执行 |
| MM-CLI-02 | 场景默认与可选列表 | 未配置时默认 `single_1080p`，可选任一场景或两个场景 |
| MM-INT-01 | Plugin 与 AISBench 联动 | 生成静态配置并启动 AISBench perf，不修改核心框架 |
| MM-INT-02 | 使用 Chat Completions | `--mode mm` 的 `inference_url` 必须指向 `/v1/chat/completions` |
| MM-INT-03 | 最终 Prompt 可观察 | Chat API 适配层通过 `logger.info` 记录最终 `messages` |
| MM-PERF-01 | 输出流式延迟指标 | 性能 CSV 包含 TTFT、TPOT、ITL |
| MM-PERF-02 | 输出关联性能指标 | 可查看 E2EL、请求吞吐、Token 吞吐、并发及成功/失败数 |
| MM-VAL-01 | 产物可校验 | 行数、顺序、SHA-256、图片、Token 和 Prompt 结构均可离线复核 |

## 7 整体架构

系统采用“Plugin 数据准备与控制面 + AISBench 正式压测数据面 + vLLM 被测服务”的分层结构。

```mermaid
flowchart LR
    subgraph INPUT["输入数据与配置"]
        S["scenario.json"]
        G["GSM8K test.jsonl"]
        M["MMMU Parquet"]
        T["VLM Tokenizer"]
    end

    subgraph PLUGIN["Prefix Cache Plugin 控制面"]
        CLI["统一 CLI"]
        CMD["prepare / run / validate / report"]
        V["Scenario 模式校验"]
        IMG["原生图片选择器"]
        TXT["精确 30 Token 文本构造器"]
        ART["JSONL 与 Manifest"]
        CFG["静态 AISBench 配置生成"]
    end

    subgraph AIS["AISBench 正式压测数据面"]
        DS["MultimodalPrefixCacheDataset"]
        PT["Base64RefMMPromptTemplate"]
        INF["GenInferencer"]
        API["VLLMPrefixCacheChatAPI"]
        SUM["DefaultPerfSummarizer"]
    end

    subgraph SERVICE["vLLM 被测服务"]
        CHAT["/v1/chat/completions"]
        MODEL["VLM 推理引擎"]
    end

    subgraph OUTPUT["落盘与验收"]
        MAN["Manifest 与 requests.jsonl"]
        LOG["Plugin 与最终 Prompt 日志"]
        PERF["性能 CSV 与 JSON"]
        REPORT["TTFT / TPOT / ITL 报告"]
    end

    S --> CLI
    CLI --> CMD
    CMD --> V
    G --> TXT
    T --> TXT
    M --> IMG
    V --> IMG
    V --> TXT
    IMG --> ART
    TXT --> ART
    ART --> MAN
    ART --> CFG
    CFG --> DS
    DS --> PT
    PT --> INF
    INF --> API
    API --> CHAT
    CHAT --> MODEL
    API --> LOG
    MODEL --> API
    API --> SUM
    SUM --> PERF
    PERF --> REPORT
```

### 7.1 组件职责

| 组件 | 职责 |
|---|---|
| Prefix Cache CLI | 解析命令、识别 mode、建立时间戳目录、分发 prepare/run/validate/report |
| Scenario 校验 | 校验多模态必填项、固定长度、场景列表和服务配置；跳过纯文本 Prefix Cache 约束 |
| MMMU 图片选择器 | 扫描 Parquet bytes，解码验证，按原生尺寸确定性选图 |
| 文本构造器 | 从 GSM8K 构造 1319 条互异且精确 30-token 文本 |
| Artifact 层 | 写入紧凑 JSONL 和 Manifest，记录来源、哈希和配置快照 |
| 静态配置生成器 | 将 Dataset、PromptTemplate、Model、Runner 和路径直接声明为 MMEngine 配置 |
| MultimodalPrefixCacheDataset | 将 `image_refs` 和文本转换为 AISBench 多模态内容列 |
| Base64RefMMPromptTemplate | 在 Prompt 生成阶段把轻量引用展开为 Base64 data URL |
| VLLMPrefixCacheChatAPI | 构建 Chat Completions 请求、记录最终 Prompt、执行流式请求 |
| AISBench Summarizer | 根据请求时间点、Token 和状态计算延迟及吞吐指标 |

## 8 方案设计

### 8.1 CLI 与模式设计

多模态和纯文本共用一个入口：

```bash
ais-bench-prefix-cache prepare --mode mm --scenario ./scenario.json
ais-bench-prefix-cache prepare --mode text --scenario ./scenario.json
```

约束如下：

- `prepare` 必须显式指定 `--mode text|mm`；
- `--mode mm` 触发多模态专用校验和数据生成；
- `--mode text` 保持纯文本 Prefix Cache 场景行为；
- `run`、`validate`、`report` 不接收 mode，以 Manifest 中的 `benchmark_mode` 为准；
- 多模态 `run` 不允许通过 `--config` 替换生成配置；
- 旧的独立多模态命令不再作为正式入口。

### 8.2 Scenario 配置设计

多模态模式复用文本 Scenario 的 `run`、`tokenizer`、`corpus`、`requests`、`service` 和 `aisbench`，只新增 `multimodal` 段。推荐配置如下：

```json
{
  "schema_version": "1.0",
  "run": {
    "run_id": "multimodal-understanding",
    "output_dir": "./outputs/multimodal-understanding",
    "overwrite": false
  },
  "tokenizer": {
    "path": "/home/weights/Qwen3.6-27B",
    "trust_remote_code": true
  },
  "corpus": {
    "path": "C:\\cjs\\datasets\\grade-school-math\\grade_school_math\\data\\test.jsonl",
    "field": "question"
  },
  "requests": {
    "count": 1319,
    "input_length": {"mode": "fixed", "value": 30},
    "output_length": {"mode": "fixed", "value": 256}
  },
  "service": {
    "inference_url": "http://127.0.0.1:8005/v1/chat/completions",
    "model": "qwen3.6",
    "api_key": ""
  },
  "aisbench": {
    "work_dir": "./outputs/default",
    "extra_args": ["--num-warmups", "0"],
    "model": {
      "attr": "service",
      "stream": true,
      "max_out_len": 256,
      "retry": 2,
      "batch_size": 4,
      "generation_kwargs": {"temperature": 0, "ignore_eos": true}
    }
  },
  "multimodal": {
    "mmmu_parquet_dir": "../MMMU",
    "scenarios": ["single_1080p", "multi_720p_5"]
  }
}
```

说明：

- `corpus.path` 应填写压测环境实际可访问的 GSM8K `test.jsonl` 路径；上例保留需求指定的 Windows 源路径，部署到 Linux 容器时需映射为容器内路径；
- `multimodal.mmmu_parquet_dir` 指向 MMMU Parquet 根目录，不是图片目录；
- `multimodal.scenarios` 省略时默认 `['single_1080p']`；
- 多模态模式要求输入、输出长度均为 `fixed`；
- 多模态模式不需要 `tokenizer.block_size` 和 `prefix_cache` 段；即使配置中保留，也不得影响 30-token 数据构造；
- `inference_url` 必须是 `/v1/chat/completions`，不得使用 `/v1/completions`；
- `aisbench.model.stream` 必须为 `true` 才能形成完整 TTFT、TPOT 和 ITL；
- `extra_args` 中关闭 AISBench 内置 warmup，避免额外请求影响固定数据集的正式统计口径。

### 8.3 MMMU 图片选择算法

图片选择采用确定性“首个精确匹配”算法，不使用随机抽样。

1. 递归查找 `mmmu_parquet_dir` 下所有 `.parquet` 文件；
2. 按数据划分优先级和规范化路径排序，优先顺序为 Agriculture test、Literature test、Sociology test、其他 test、validation、dev、其他；
3. 对每个 Parquet 文件读取 `id` 和所有 `image_*` 字段；
4. 以 16 行为 batch，按文件顺序、行顺序和列顺序扫描；
5. 仅处理包含非空 bytes 的图片单元格；
6. 使用 Pillow 解码、获取宽高和格式，并执行图片完整性验证；
7. 第一个原生尺寸严格等于 1920×1080 的有效图片被选为 `single_1080p`；
8. 第一个原生尺寸严格等于 1280×720 的有效图片被选为 `multi_720p_5`；
9. 已选中的场景不再被后续图片替换；所有目标均找到后立即结束扫描；
10. 若任一目标尺寸未找到，prepare 失败并列出缺失场景。

该算法保证同一份 MMMU 数据、同一目录结构和同一代码版本下结果稳定。它选择的是“排序扫描后首个精确匹配项”，不是按图片内容质量、学科语义或文件大小打分。

Manifest 必须记录以下审计信息：

| 字段 | 含义 |
|---|---|
| `parquet_path` | 来源 Parquet 绝对路径 |
| `row_index` | 文件内行号 |
| `sample_id` | MMMU 样本 ID |
| `image_column` | `image_1` 至 `image_7` 中的来源列 |
| `original_path` | Parquet 单元格中保存的原始路径信息 |
| `width`、`height` | 解码后的原生宽高 |
| `format`、`mime_type` | 图片格式和 MIME 类型 |
| `byte_length`、`sha256` | 原始 bytes 长度和内容指纹 |

### 8.4 GSM8K 精确 30 Token 文本算法

文本源为：

```text
C:\cjs\datasets\grade-school-math\grade_school_math\data\test.jsonl
```

构造规则如下：

1. 读取 `question` 字段并执行空白规范化；
2. 取前 1319 条记录，记录数不足时失败；
3. 以规范化问题的 SHA-256 检查源问题互异性，存在重复时失败；
4. 使用被测 VLM 对应 Tokenizer 编码，且关闭自动添加特殊 Token；
5. 若问题不足 30 Token，则按换行拼接同一问题直到达到或超过 30 Token；
6. 在 Token 序列中滑动 30-token 窗口；
7. 对窗口执行 decode，再重新 encode；只有往返后仍精确等于 30 Token 的文本才可使用；
8. 候选文本不得与已生成文本重复；
9. 找不到合法候选时，prepare 失败并指出 GSM8K 行号；
10. 两个多模态场景复用同一批 1319 条文本，确保场景间只改变图片负载。

### 8.5 Prompt 结构与 Base64 去重设计

JSONL 使用紧凑引用，单图场景示意如下：

```json
{
  "request_id": "request-00000000",
  "question": "精确 30-token 的 GSM8K 文本",
  "answer": "none",
  "image_refs": ["single_1080p"],
  "prompt": [
    {
      "role": "user",
      "content": [
        {"type": "image_url", "image_url": {"base64_ref": "single_1080p"}},
        {"type": "text", "text": "精确 30-token 的 GSM8K 文本"}
      ]
    }
  ],
  "text_tokens": 30,
  "max_out_len": 256
}
```

五图场景在文本前连续放置 5 个相同的 `base64_ref`。完整 Base64 data URL 只在 Manifest 的场景图片对象中保存一次。AISBench PromptTemplate 生成最终 Prompt 时，按引用查找 Manifest 中的 media 映射并展开为：

```json
{"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
```

该设计同时满足：

- 最终请求确实携带 Base64，不依赖本地路径；
- 请求 JSONL 不重复写入 1319 次大图片字符串；
- 五图请求可以引用同一个 Base64 对象五次；
- 通过 Manifest 的 SHA-256 证明所有请求使用同一图片；
- 生成配置只嵌入一次图片 data URL。

### 8.6 数据构造流程图

```mermaid
flowchart TD
    A[执行 prepare --mode mm] --> B[加载并校验 Scenario]
    B --> C{长度是否 fixed\nMMMU 目录是否配置}
    C -- 否 --> X[报错并退出 2]
    C -- 是 --> D[加载 GSM8K 前 1319 条]
    D --> E{问题是否足量且互异}
    E -- 否 --> X
    E -- 是 --> F[Tokenizer 构造 1319 条精确 30-token 文本]
    F --> G[排序扫描 MMMU Parquet]
    G --> H[解码 image_1 至 image_7]
    H --> I{原生尺寸精确匹配}
    I -- 1920×1080 --> J[选择 single_1080p 图片]
    I -- 1280×720 --> K[选择 multi_720p_5 图片]
    I -- 其他或损坏 --> G
    J --> L{所选场景是否全部满足}
    K --> L
    L -- 否 --> X
    L -- 是 --> M[构造 image-first Prompt 行]
    M --> N[写 requests JSONL]
    N --> O[Manifest 保存唯一 Base64 data URL 与审计元数据]
    O --> P[离线校验行数 Token 图片尺寸 SHA-256 和结构]
    P --> Q[prepare 成功]
```

## 9 产物与校验设计

### 9.1 Prepare 产物

一次 prepare 使用统一时间戳：

```text
<run.output_dir>_<YYYYMMDD_HHMMSS>/
├── log/
│   └── <run_id>_<YYYYMMDD_HHMMSS>.prepare.log
└── result/
    ├── <run_id>_<YYYYMMDD_HHMMSS>.manifest.json
    ├── <run_id>_<YYYYMMDD_HHMMSS>.single_1080p.requests.jsonl
    └── <run_id>_<YYYYMMDD_HHMMSS>.multi_720p_5.requests.jsonl
```

仅生成一个场景时只出现对应 JSONL。

### 9.2 Manifest 契约

Manifest 至少包含：

- `schema_version`、`multimodal_schema_version`、`plugin_version`；
- `benchmark_mode='mm'`、`status='prepared'`、时间戳 run ID；
- GSM8K 路径、SHA-256、使用行数和字段；
- Tokenizer 路径、类名、词表大小和 remote-code 配置；
- `request_count=1319`、`text_tokens=30`、`output_tokens=256`；
- `content_order=['image','text']`、`image_encoding='base64'`；
- MMMU Parquet 根目录；
- 每个场景的 JSONL 路径、SHA-256、行数和每请求图片数；
- 场景唯一图片的 Base64 data URL、尺寸、格式、SHA-256 和来源定位；
- 去除明文 API key 后的有效 Scenario 快照。

### 9.3 离线校验

```bash
ais-bench-prefix-cache validate --manifest <manifest.json>
```

校验必须覆盖：

- Manifest 是多模态模式且包含至少一个合法场景；
- JSONL SHA-256 与 Manifest 一致；
- 行数为 1319，`request_id` 与物理行序一致；
- 单图/五图引用数量正确；
- 同一请求内和跨请求的图片引用一致；
- Base64 可严格解码，bytes 长度和 SHA-256 一致；
- 解码后的尺寸、格式和 MIME 与 Manifest 一致；
- 来源 Parquet 文件仍存在；
- Prompt 仅有一个 user message，图片在前、文本在后；
- 每行 `text_tokens=30`、`max_out_len=256`；
- 1319 条 question 均非空且互异；
- 提供 Tokenizer 时，逐行重新编码仍精确为 30 Token。

## 10 Plugin 与 AISBench 联动设计

### 10.1 联动边界

| 边界对象 | 生产方 | 消费方 | 作用 |
|---|---|---|---|
| `scenario.json` | 用户 | Plugin | 唯一用户配置入口 |
| 多模态 Manifest | Plugin prepare | CLI、配置生成器、校验器 | 模式识别、图片 media 映射、数据集定位和审计 |
| requests JSONL | Plugin prepare | `MultimodalPrefixCacheDataset` | 提供文本、图片引用和逐请求输出长度 |
| 静态 Python 配置 | Plugin run | MMEngine、AISBench CLI | 声明 Dataset、PromptTemplate、Model、Runner 和 work_dir |
| 最终 Chat Prompt | AISBench PromptTemplate | vLLM Chat API | 图片引用已展开为 Base64 data URL |
| 性能 CSV/JSON | AISBench Summarizer | Plugin report、用户 | 提供 TTFT、TPOT、ITL 和吞吐等验收结果 |

### 10.2 插件注册与扩展类

Prefix Cache Plugin 通过安装后的 `ais_bench.benchmark_plugins` entry point 被 AISBench 发现。多模态链路使用以下扩展：

| AISBench Registry | 插件类 | 作用 |
|---|---|---|
| `LOAD_DATASET` | `MultimodalPrefixCacheDataset` | 读取紧凑 JSONL，构造 AISBench 多模态 content |
| `ICL_PROMPT_TEMPLATES` | `Base64RefMMPromptTemplate` | 将 `base64_ref` 展开为完整 data URL |
| `MODELS` | `VLLMPrefixCacheChatAPI` | 使用精确 Chat endpoint、构造请求、记录最终 messages |

正式推理仍使用 AISBench 原有 `GenInferencer`、`ZeroRetriever`、`NaivePartitioner`、`LocalRunner` 和 `OpenICLApiInferTask`。Plugin 不替代 AISBench 的调度和性能统计职责。

### 10.3 静态配置设计

运行时为每个场景生成独立配置：

```text
<aisbench.work_dir>/generated_config/
├── multimodal_prefix_cache_perf_single_1080p.py
└── multimodal_prefix_cache_perf_multi_720p_5.py
```

仅运行一个场景时可使用统一文件名 `multimodal_prefix_cache_perf.py`。配置文件直接声明 `datasets`、`models`、`infer`、`summarizer` 和 `work_dir`，不得在配置加载阶段调用导入的工厂函数。原因是 MMEngine Lazy Import 会把导入函数包装为惰性对象，直接调用可能抛出 `RuntimeError`。

### 10.4 正式请求设计

AISBench 最终发送的请求应满足以下语义：

```json
{
  "model": "qwen3.6",
  "messages": [
    {
      "role": "user",
      "content": [
        {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}},
        {"type": "text", "text": "精确 30-token 文本"}
      ]
    }
  ],
  "max_tokens": 256,
  "stream": true,
  "temperature": 0,
  "ignore_eos": true
}
```

五图场景包含 5 个连续的 image part。`VLLMPrefixCacheChatAPI.get_request_body` 在请求体完全构造后，通过 `logger.info` 输出最终 `messages`，用于确认 Base64 已展开以及图片/文本顺序正确。

日志可能较大，生产压测应预留日志空间并执行权限控制。日志不得包含 API key 或 Authorization Header。

### 10.5 接口与启动约束

- 多模态 `inference_url` 必须为 `/v1/chat/completions`；
- 纯文本 `inference_url` 使用 `/v1/completions`；
- 两种接口不能混用，否则 vLLM 可能返回 400；
- `service.model` 必须与 vLLM 的 `--served-model-name` 一致；
- Base64 方案不依赖 `--allowed-local-media-path`，该参数只影响本地文件路径访问；
- 被测模型必须具备视觉理解能力，纯文本模型即使接口可达也无法完成本场景。

### 10.6 运行结果目录

正式执行：

```bash
ais-bench-prefix-cache run --scenario ./scenario.json
```

AISBench 自行在统一 work_dir 下创建时间戳目录，不再插入场景名：

```text
<aisbench.work_dir>/<YYYYMMDD_HHMMSS>/
├── logs/
├── predictions/
└── performances/
    └── <model-abbr>/
        ├── <dataset-abbr>.csv
        └── <dataset-abbr>.json
```

同时运行两个场景时，以不同 `dataset-abbr` 和生成配置文件名区分结果。

## 11 端到端时序图

```mermaid
sequenceDiagram
    actor U as 用户
    participant CLI as Prefix Cache CLI
    participant SRC as MMMU GSM8K Tokenizer
    participant DISK as Manifest JSONL Config
    participant AIS as AISBench
    participant DS as Dataset PromptTemplate
    participant API as VLLMPrefixCacheChatAPI
    participant V as vLLM Chat Completions
    participant SUM as Perf Summarizer

    U->>CLI: prepare --mode mm --scenario scenario.json
    CLI->>CLI: 校验 mm 模式 固定长度和场景列表
    CLI->>SRC: 读取 GSM8K 前 1319 条
    SRC-->>CLI: 1319 个互异问题
    CLI->>SRC: Tokenizer 构造并复核 30 Token
    CLI->>SRC: 排序扫描 Parquet 图片 bytes
    SRC-->>CLI: 1920×1080 和或 1280×720 原生图片
    CLI->>DISK: 写紧凑 JSONL 和唯一 Base64 Manifest
    CLI->>DISK: 重新校验 SHA-256 尺寸 Token 行数和顺序
    CLI-->>U: prepare 结果和 Manifest 路径

    U->>CLI: run --scenario scenario.json
    CLI->>DISK: 定位 prepared Manifest 并读取 benchmark_mode
    CLI->>DISK: 生成静态 AISBench 配置
    CLI->>AIS: python -m ais_bench... --mode perf
    AIS->>DS: 加载 JSONL 并生成多模态 Prompt
    DS->>DS: base64_ref 展开为 data URL
    DS->>API: messages + max_out_len=256
    API->>API: logger.info 记录最终 messages
    API->>V: POST /v1/chat/completions stream=true
    V-->>API: SSE 首个及后续 chunks
    API->>API: 记录请求开始与各 chunk 时间点
    API-->>AIS: 输出文本 Token 和时间点
    AIS->>SUM: 汇总成功请求性能
    SUM->>DISK: 写性能 CSV 和 JSON
    AIS-->>CLI: 退出码
    CLI->>DISK: 读取 TTFT TPOT ITL 等结果
    CLI-->>U: 场景报告和文件路径
```

## 12 性能指标与报告设计

### 12.1 时间点采集

当 `stream=true` 时：

1. HTTP 请求发出前记录 `t0`；
2. 收到第一个有效 SSE data chunk 时记录 `t1`；
3. 后续每个有效 chunk 记录 `t2...tn`；
4. 空行、SSE 注释和 `[DONE]` 不作为 Token 时间点；
5. 请求失败时记录失败原因，不将其作为成功样本参与延迟统计。

### 12.2 指标口径

```text
E2EL = tn - t0
TTFT = t1 - t0
TPOT = (E2EL - TTFT) / (output_tokens - 1)   当 output_tokens > 1
ITL  = diff(t1, t2, ..., tn)
```

| 指标 | 作用 | 主要验收字段 |
|---|---|---|
| TTFT | 首 Token 响应能力，包含排队、视觉编码和首轮解码 | Average、Min、Max、Median、P75、P90、P99、N |
| TPOT | 首 Token 后平均生成速度 | Average、P90、P99、N |
| ITL | 连续输出的抖动和稳定性 | Average、P90、P99、N |
| E2EL | 单请求端到端时延 | Average、P90、P99、N |
| Request Throughput | 单位时间完成请求数 | `req/s` |
| Output Token Throughput | 单位时间生成 Token 数 | `token/s` |
| Success/Failed Requests | 请求可靠性 | 数量与成功率 |
| Input/Output Tokens | 实际 Token 规模核对 | 总量、均值和样本数 |

### 12.3 报告命令

```bash
ais-bench-prefix-cache report --manifest <manifest.json>
```

`report` 按 Manifest 中的有效配置定位 `aisbench.work_dir` 和场景 Dataset 名，从最新性能 CSV 提取 E2EL、TTFT、TPOT、ITL、InputTokens、OutputTokens，并读取同名 JSON 的通用指标。TTFT、TPOT 或 ITL 任一缺失时必须报错，并提示检查 `stream=true` 和输出 chunk 数量。

### 12.4 公平对比要求

单图与五图结果对比时应保持以下条件一致：

- 同一模型权重、服务版本、并行配置和显存利用率；
- 同一 Tokenizer、GSM8K 文本集、1319 请求顺序和 256 输出长度；
- 同一 batch size、到达模式、重试和生成参数；
- 同一机器负载和网络路径；
- 每场景独立记录开始、结束时间和服务日志；
- 禁止将预热请求计入正式 1319 条统计。

## 13 异常处理 安全与可观察性

### 13.1 硬错误

以下情况返回业务错误并终止：

- `prepare` 未指定 mode，或 mode 非 `text/mm`；
- `--mode mm` 未配置 MMMU Parquet 目录；
- 输入或输出长度不是 fixed；
- GSM8K 不存在、少于 1319 行或选中问题重复；
- 无法构造互异且可往返的 30-token 文本；
- MMMU 目录不存在、没有 Parquet、无法读取或缺少目标尺寸；
- 图片无法解码、Base64 非法、尺寸/格式/SHA-256 不一致；
- JSONL 行数、顺序、字段或哈希不一致；
- Manifest mode 非法或与命令不匹配；
- 多模态请求使用错误 endpoint，服务返回非 200；
- AISBench 子进程返回非零；
- 性能结果中缺少 TTFT、TPOT 或 ITL。

### 13.2 安全要求

- Manifest 仅记录 `api_key_configured` 布尔值，不落盘明文 API key；
- 日志不得输出 Authorization Header；
- Base64 图片来自用户指定 MMMU 目录，只作为请求内容使用，不写入外部位置；
- Scenario 路径和 Parquet 来源路径需要满足压测环境的文件访问权限；
- 最终 Prompt 日志包含完整图片内容，必须按内部数据等级控制访问、留存周期和磁盘配额。

### 13.3 可观察性要求

- prepare 日志记录 mode、Scenario、时间戳目录、所选图片来源和校验结果；
- run 日志记录场景、生成配置、AISBench 退出码和性能文件路径；
- Chat Model 通过 `logger.info` 记录最终 `messages`；
- 错误必须包含具体场景、文件、行号或引用名，不得只返回通用 400；
- JSON stdout 提供 Manifest、配置和性能结果路径，便于自动化流水线消费。

## 14 测试设计

### 14.1 单元测试

| ID | 测试对象 | 场景 | 预期结果 |
|---|---|---|---|
| MM-UT-01 | 文本构造 | 3 条长短不同 GSM8K 问题 | 生成文本互异且各为精确 30 Token |
| MM-UT-02 | 文本构造 | 目标 Token 小于 1 | 明确失败 |
| MM-UT-03 | 文本构造 | decode/encode 无合法窗口 | 指出源问题行号并失败 |
| MM-UT-04 | 图片选择 | 同时存在 1920×1080 与 1280×720 | 两场景各选择首个精确匹配图片 |
| MM-UT-05 | 图片选择 | 只有缩放近似尺寸 | 不接受近似值并报告缺失 |
| MM-UT-06 | 图片选择 | 损坏 bytes 位于合法图片之前 | 跳过损坏项并继续扫描 |
| MM-UT-07 | 图片选择 | 多个同尺寸候选 | 按排序、行和列顺序稳定选择首项 |
| MM-UT-08 | Dataset 行构造 | 单图场景 | 每行 1 个引用、image-first、`max_out_len=256` |
| MM-UT-09 | Dataset 行构造 | 五图场景 | 每行 5 个相同引用、文本位于最后 |
| MM-UT-10 | Base64 展开 | 已知引用 | 展开为合法 `data:image/...;base64,...` |
| MM-UT-11 | Base64 展开 | 未知引用或非法 URL | 明确失败 |
| MM-UT-12 | Manifest 校验 | 篡改 JSONL 或图片 bytes | SHA-256 或字节校验失败 |
| MM-UT-13 | 指标报告 | CSV 含 TTFT/TPOT/ITL | 正确提取统计列和通用 JSON |
| MM-UT-14 | 指标报告 | 缺任一核心指标 | 明确失败并提示 stream/chunk 条件 |

### 14.2 CLI 与组件测试

| ID | 测试项 | 预期结果 |
|---|---|---|
| MM-CT-01 | `prepare --mode mm` 分发 | 调用多模态 prepare 并输出 Manifest |
| MM-CT-02 | `prepare --mode text` 分发 | 不进入多模态逻辑 |
| MM-CT-03 | 未指定 `--mode` | argparse 拒绝执行 |
| MM-CT-04 | 默认场景 | 仅生成 `single_1080p` |
| MM-CT-05 | 双场景列表 | 生成两个 JSONL，复用同一批文本 |
| MM-CT-06 | mm 模式忽略 block/prefix_cache | 30-token 配置不触发最小 128 Token 等纯文本限制 |
| MM-CT-07 | 静态配置编译 | Python `compile` 和 MMEngine `Config.fromfile` 均成功 |
| MM-CT-08 | 静态配置 Base64 去重 | 每个配置只嵌入一次完整 data URL |
| MM-CT-09 | Dataset 适配 | `image_refs` 正确转成 AISBench content |
| MM-CT-10 | PromptTemplate 适配 | 最终 Prompt 中不存在 `base64_ref`，只存在完整 URL |
| MM-CT-11 | Chat API endpoint | 保留精确 `/v1/chat/completions` 地址 |
| MM-CT-12 | 最终 Prompt 日志 | `logger.info` 收到完整 `messages` JSON |
| MM-CT-13 | run mode 识别 | 从 Manifest 分发多模态运行，不要求再次指定 mode |
| MM-CT-14 | 结果目录 | 结果进入 `<work_dir>/<timestamp>/`，不新增场景目录 |

### 14.3 Mock 集成测试

搭建 Mock Chat Completions 服务，支持流式 SSE，验证：

```text
prepare → validate → render static config → AISBench load dataset
→ expand Base64 → POST chat/completions → stream chunks
→ performance CSV/JSON → report
```

重点断言：

- 正式请求数与场景 JSONL 行数一致；
- `messages[0].content` 中图片数量和顺序正确；
- 所有图片 URL 的 SHA-256 与 Manifest 中选图一致；
- 所有文本互异且重新编码为 30 Token；
- `max_tokens=256`，`stream=true`；
- Mock 服务返回至少两个有效 chunk 时，TTFT、TPOT、ITL 均可生成；
- HTTP 400、超时、非法 SSE 和重试耗尽时正确传播错误；
- 双场景依次运行且配置、Dataset 名和性能文件可区分。

### 14.4 实机端到端测试

| ID | 场景 | 请求规模 | 验证重点 |
|---|---|---:|---|
| MM-E2E-01 | `single_1080p` | 1319 | 1×1080P、30-token 文本、256 输出、TTFT/TPOT/ITL |
| MM-E2E-02 | `multi_720p_5` | 1319 | 5×相同 720P、30-token 文本、256 输出、TTFT/TPOT/ITL |
| MM-E2E-03 | 双场景一次配置 | 1319×2 | 两场景独立结果、相同文本集、不同图片负载 |
| MM-E2E-04 | 非流式负例 | 小规模 | 报告明确指出 TTFT/TPOT/ITL 不完整 |
| MM-E2E-05 | 错误 endpoint 负例 | 小规模 | `/v1/completions` 返回错误时给出接口提示 |

实机测试应保存 Scenario、Manifest、Plugin 日志、vLLM 日志、生成配置、性能 CSV/JSON 和命令行版本信息。

### 14.5 回归测试

- 纯文本 `prepare --mode text` 的 Prefix Cache 场景不受多模态改动影响；
- 原有 `run/validate/report` 对文本 Manifest 仍按文本逻辑分发；
- AISBench 核心 UT 框架不做结构性修改；
- Plugin UT 覆盖率不低于项目门禁；
- MMEngine eager/lazy 配置解析均可加载生成配置；
- 单场景旧配置省略 `multimodal.scenarios` 时保持默认 `single_1080p`。

## 15 验收标准

| ID | 验收项 | 通过条件 |
|---|---|---|
| MM-A01 | 单图数据规模 | `single_1080p` JSONL 恰好 1319 行 |
| MM-A02 | 单图图片规格 | 每行 1 个引用，解码后严格为 1920×1080，跨 1319 行 SHA-256 相同 |
| MM-A03 | 五图数据规模 | `multi_720p_5` JSONL 恰好 1319 行 |
| MM-A04 | 五图图片规格 | 每行 5 个引用，五图及跨行 SHA-256 相同，解码后严格为 1280×720 |
| MM-A05 | 图片来源 | 两张选图均能追溯到 MMMU Parquet 文件、行号、样本 ID 和列名 |
| MM-A06 | 无图片变换 | Manifest bytes 的尺寸与 Parquet 原始 bytes 解码尺寸一致，无缩放产物 |
| MM-A07 | 文本来源 | 1319 条文本均由指定 GSM8K `test.jsonl` 问题构造 |
| MM-A08 | 文本长度与唯一性 | 指定 Tokenizer 复核每条均为 30 Token，文本集合大小为 1319 |
| MM-A09 | 输出长度 | 每行 `max_out_len=256`，最终请求 `max_tokens=256`；`ignore_eos=true` 时服务应返回目标输出规模 |
| MM-A10 | Prompt 顺序 | 最终消息中所有图片在文本之前 |
| MM-A11 | Base64 请求 | 最终请求只包含 `image_url.url=data:image/...;base64,...`，不存在本地文件路径和 `base64_ref` |
| MM-A12 | CLI 模式 | `prepare --mode mm` 成功，30 Token 不受 block 或非共享区限制 |
| MM-A13 | 接口正确性 | 多模态请求发往 `/v1/chat/completions`，模型名与 served model 一致 |
| MM-A14 | AISBench 联动 | 生成静态配置并由 AISBench perf 成功执行，无 MMEngine Lazy Import 错误 |
| MM-A15 | 结果目录 | 性能结果位于 `<aisbench.work_dir>/<timestamp>/`，无 `single_1080p` 或 `multi_720p_5` 中间目录 |
| MM-A16 | 核心性能指标 | 两场景性能 CSV 均包含 TTFT、TPOT、ITL，统计样本数可解释 |
| MM-A17 | 关联指标 | 可查看 E2EL、请求吞吐、输出 Token 吞吐、成功/失败请求数 |
| MM-A18 | 可靠性 | 正式验收时 1319 请求全部成功；若有失败，结果必须显示数量和错误原因，不能静默忽略 |
| MM-A19 | 可审计性 | Manifest、JSONL、生成配置和日志足以复现图片、文本及请求结构 |
| MM-A20 | 安全 | API key 不进入 Manifest、请求明文产物或日志 |

如果项目提供具体 TTFT、TPOT、ITL 数值阈值，应在同一硬件、同一并发和同一模型配置下，分别对 `single_1080p` 与 `multi_720p_5` 追加 P90/P99 门限；在阈值未给定前，不以任意预设数字判定性能优劣。

## 16 需求追踪矩阵

| 原始诉求 | 设计章节 | 测试与验收 |
|---|---|---|
| 1319 条单图 1080P | 4.1、8.3、8.5 | MM-UT-04、MM-E2E-01、MM-A01～A06 |
| 1319 条五图 720P | 4.1、8.3、8.5 | MM-UT-09、MM-E2E-02、MM-A03～A06 |
| 图片来自 MMMU Parquet | 8.3、9.2 | MM-UT-04～07、MM-A05～A06 |
| 图片相同且最终 Base64 编码 | 8.5、10.4 | MM-UT-08～12、MM-A10～A11 |
| 文本来自指定 GSM8K | 8.4 | MM-UT-01～03、MM-A07 |
| 文本互异且 30 Token | 8.4、9.3 | MM-UT-01、MM-E2E-01/02、MM-A08 |
| 输出 256 Token | 8.2、8.5、10.4 | MM-CT-09、MM-E2E-01/02、MM-A09 |
| `prepare --mode mm/text` | 8.1 | MM-CT-01～06、MM-A12 |
| Plugin 与 AISBench 联动 | 10、11 | MM-CT-07～14、MM-A14～A15 |
| TTFT/TPOT/ITL 验收 | 12 | MM-UT-13/14、MM-E2E-01/02、MM-A16～A18 |

## 17 已知限制与后续扩展

1. 图片选择基于确定性首匹配，不评价图片内容复杂度；如需固定到指定 MMMU 样本，应扩展显式 `sample_id/image_column` 配置；
2. 当前一个场景只保存一张唯一图片，适合固定视觉输入压测，不覆盖多样图片分布；
3. 五图场景重复同一张图片五次，不代表五张不同图片的视觉推理复杂度；
4. Base64 会增加 HTTP 请求体积和日志体积，压测时需关注网络和磁盘；
5. 30 Token 仅指文本 Token，不包含视觉 Token；AISBench 的 InputTokens 由服务返回或模型统计，通常包含模型实际处理的多模态输入规模，不能与 30 直接等同；
6. TPOT 和 ITL 依赖服务端 SSE chunk 粒度，chunk 不等于单 Token 时应结合服务实现解释；
7. `ignore_eos=true` 需要被测服务支持；若服务忽略该参数，实际 OutputTokens 可能小于 256，必须在验收结果中显式体现；
8. 当前按场景串行启动 AISBench；若未来要求并行跑两个场景，需要增加资源隔离和结果目录冲突控制；
9. 未来可扩展显式图片选择、不同图片集合、更多分辨率、动态图片数量、到达率模型和自动阈值门禁。

## 18 实现与验收结论

本方案在 Prefix Cache Plugin 内增加多模态数据准备和适配能力，以统一 Scenario 和 CLI 为入口，以 Manifest 和紧凑 JSONL 为数据契约，以静态 AISBench 配置为联动桥梁，以 vLLM Chat Completions 为服务接口。方案将 MMMU 原生图片选择、GSM8K 精确 30-token 文本、Base64 最终请求、1319 条固定规模和 256-token 输出要求固化为可校验规则，并由 AISBench 流式链路产出 TTFT、TPOT、ITL 及关联性能指标。

验收时应先执行 `prepare --mode mm` 和 `validate` 证明数据正确，再执行 `run` 和 `report` 证明请求链路与性能指标正确；两部分均通过后，视为本次多模态理解数据集生成与压测能力交付完成。
