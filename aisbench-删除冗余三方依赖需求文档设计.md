# 需求设计文档：删除冗余三方依赖

| 项 | 内容 |
|---|---|
| 关联 Issue | [#406](https://github.com/AISBench/benchmark/issues/406) AISBench benchmark 三方依赖必要性分析与消减报告 |
| 关联 PR | [#461](https://github.com/AISBench/benchmark/pull/461) 0812 delete pkg |
| 影响文件 | `requirements/runtime.txt`、`ais_bench/benchmark/datasets/ifbench/ifbench.py` |
| 文档日期 | 2026-08-18 |

## 一、背景

### 1.1 问题来源

`requirements/runtime.txt` 声明了项目全部运行时依赖。经 Issue #406《AISBench benchmark 三方依赖必要性分析与消减报告》逐项分析，发现其中存在一批「声明了、但全仓库没有任何代码引用」的死依赖——它们从项目初始化阶段（继承自上游 OpenCompass 工程）带入，既不被主代码 import，也不被测试代码 import，更不是任何保留包的运行时传递依赖。

Issue #406 对运行时依赖给出的结论如下：

| 分类 | 说明 |
|---|---|
| 实际被使用的依赖 | 主代码或测试存在真实引用，建议保留 |
| 被测试 mock 暗示可能被下游间接使用 | `accelerate`、`gradio-client`、`httpx`、`immutabledict`，建议保留 |
| 业务上建议保留 | `seaborn`（CIBench 数据集需实际执行模型生成的 seaborn 绘图代码） |
| 可安全移除 | `h5py`、`json5`、`prettytable`、`rank_bm25`、`retrying`、`timeout_decorator`、`typer` |

### 1.2 要解决的问题

上述 7 个死依赖的存在带来如下问题：

1. 增加安装包体积、拉长安装时间；
2. 引入与项目无关的版本解析与潜在依赖冲突；
3. 误导使用者对工具真实依赖面的判断。

因此，PR #461「0812 delete pkg」负责落实消减，将这 7 个死依赖从 `requirements/runtime.txt` 中删除。

## 二、设计

### 2.1 消减判定原则

删除一个依赖，须**同时满足**以下三条：

1. **主代码无引用**：`ais_bench/**` 中不存在 `import X` / `from X import ...`；
2. **测试代码无引用**：`tests/**` 中不存在对 X 的真实引用（仅在 `conftest.py` 的 mock 注册列表中出现不视为「使用」）；
3. **非传递依赖**：X 不是任何被保留包的运行时依赖。

### 2.2 删除清单（7 个）

| 依赖 | 原用途 | 删除原因 |
|---|---|---|
| `h5py` | HDF5 数据读取 | 主代码/测试均无引用，且无保留包依赖 |
| `json5` | JSON5 配置解析 | 配置解析已改用 `yaml`/标准 JSON |
| `prettytable` | 表格展示 | 已被 `tabulate` 替代 |
| `rank_bm25==0.2.2` | BM25 检索 | 检索类评测未保留 |
| `retrying` | 重试机制 | 重试逻辑已自实现，或由 `func_timeout` 承担 |
| `timeout_decorator` | 超时装饰器 | 同上 |
| `typer` | CLI 框架 | CLI 已改用 `argparse` |

### 2.3 保留清单及原因

删除后保留的关键依赖（重点说明为何这 4 个「无直接 import」的包不删）：

| 依赖 | 直接 import | 实际使用者 | 保留原因 |
|---|---|---|---|
| `accelerate>=0.19.0` | 无 | `transformers`（`device_map='auto'`）、`datasets`/`trl`/`peft` | 本地 HuggingFace 模型加载依赖 `device_map`，缺失 `accelerate` 会直接报错 |
| `httpx` | 无 | `openai` SDK（OpenAI 兼容 API 调用） | OpenAI 客户端底层即 `httpx`；BFCL 依赖清单另列 `httpx-sse==0.4.0` |
| `immutabledict` | 无 | `mmengine-lite` 的 `ConfigDict` | `from mmengine.config import ConfigDict` 遍布 50+ 文件，`mmengine-lite` 不保证自带 `immutabledict` |
| `gradio-client` | 无 | `bfcl_eval` / HuggingFace Spaces 类推理 | BFCL 评测经 Gradio 客户端调用部分模型 |
| `seaborn` | 无 | CIBench 数据集 | 业务保留：需执行模型生成的 seaborn 绘图代码 |

### 2.4 代码变更

1. **`requirements/runtime.txt`**
   - 删除 7 行：`h5py`、`json5`、`prettytable`、`rank_bm25==0.2.2`、`retrying`、`timeout_decorator`、`typer`；
   - 其余依赖（含上述保留项）保持不变。

2. **`ais_bench/benchmark/datasets/ifbench/ifbench.py`（PR 附带改动）**
   - IFBench 严格模式判定函数 `test_instruction_following_strict` 的调试日志中补充 `result.follow_instruction_list` 字段输出。

## 三、验证

### 3.1 验证方式

本次为「依赖删减」变更，不涉及业务逻辑，验证以**不破坏现有功能**为目标，采用两级验证：

1. **单元测试（UT）**
   - 运行 `tests/UT/` 全量单测，确认删除 7 个依赖后无 `ModuleNotFoundError`、无回归；
   - 重点观察 `tests/UT/tasks/oneig`、`tests/UT/tasks/swebp_pro`（其 `conftest.py` 对依赖做了 mock，可佐证被删项未被主代码真实使用）。

2. **冒烟测试（Smoke Test）**
   - 执行 `smoke_tests/` 下基础冒烟用例，验证核心链路（数据集加载、模型加载、评测跑通）在精简依赖环境下正常运行。

### 3.2 验证标准

| 验证项 | 通过标准 |
|---|---|
| 单元测试 | 全量 UT 通过，无新增失败用例 |
| 冒烟测试 | 冒烟用例全部通过，无依赖缺失报错 |
| 安装验证 | `pip install -e .` 成功，安装过程中不尝试拉取已删除的 7 个包 |

### 3.3 风险与回滚

- **风险**：极低。7 个被删包均无代码引用且非传递依赖，删除不影响任何运行链路。
- **回滚**：如需恢复，在 `requirements/runtime.txt` 重新加回对应行即可。
