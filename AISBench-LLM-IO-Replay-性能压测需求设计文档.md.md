# AISBench LLM IO Replay 性能压测需求文档

> 状态：需求评审  
> 日期：2026-09-22  
> 适用范围：AISBench `llm_io_replay` 性能压测任务及配套配置  
> 目标环境：Linux，Python 3.12，已部署 OpenAI Chat Completions 兼容服务

## 1 项目背景

### 1.1 背景说明

现有 `glm51_replay_v3.py` 可读取线上 `llm_io` 日志，将每条日志中的完整多轮会话转换为 Chat Completions 请求，并以指定并发向 vLLM 兼容接口回放。该脚本已覆盖流式响应、TTFT、吞吐量、Token 用量、缓存命中和错误分类等指标，但执行入口、结果目录和终端展示独立于 AISBench，难以统一纳入性能任务编排、配置管理和结果归档。

本项目将上述能力接入 AISBench 标准 `perf` 工作流。压测数据使用已完成离线修复和校验的 `_fix.txt` 文件，运行时默认严格解析并直接回放；AISBench 负责配置加载、任务调度、工作目录和 PerfViz 阶段，自定义 Replay Task 负责日志读取、请求转换、并发发送和指标采集，自定义 Summarizer 负责终端展示与性能结果归档。

### 1.2 建设目标

| 编号 | 目标 | 验收要点 |
|---|---|---|
| G1 | 统一执行入口 | 使用 `ais_bench <config.py> --mode perf` 完成压测，无需修改 AISBench 通用 CLI |
| G2 | 保持回放语义 | 一条日志作为一个完整请求，多轮 `messages` 不拆分，工具调用字段不丢失 |
| G3 | 支持生产压测参数 | 可配置数据文件、请求数、并发、超时、模型、Endpoint、`max_tokens` 和 `ignore_eos` |
| G4 | 完整采集性能指标 | 终端和报告同时输出请求、时延、Token、吞吐、缓存及错误指标 |
| G5 | 结果可追溯 | 保存汇总 JSON、请求明细 JSON、Markdown 报告，并保留源行号和 Trace 信息 |

### 1.3 范围与边界

本次范围包括 `llm_io_replay` 解析器、请求客户端、AISBench 自定义任务、性能汇总器、示例配置及自动化测试。支持流式和非流式 Chat Completions，但生产压测默认采用流式模式。输入文件为：

- `/data/s9fkf_input_14-25round_150users_2500_redacted_fix.txt`，全量 2500 请求；
- `/data/79dw4_input_14-22round_150users_2300_redacted_fix.txt`，全量 2300 请求。

不在本次范围内：模型服务部署与扩缩容、原始脱敏文件的在线修复、模型回答质量评分、服务端逐 Token 时间戳采集。由于响应协议不提供每个 Token 的时间戳，ITL 不作为本次指标；TPOT 使用生成阶段时长与输出 Token 数推导。

## 2 整体架构

### 2.1 逻辑架构

```text
┌──────────────────────── AISBench 标准 perf 工作流 ────────────────────────┐
│                                                                          │
│  配置层                   执行层                         汇总与展示层       │
│  ┌──────────────────┐    ┌────────────────────────┐    ┌──────────────┐ │
│  │ datasets         │    │ LLMIOReplayTask        │    │ PerfViz      │ │
│  │ models           │───▶│  Parser                │    │ Replay       │ │
│  │ infer runner     │    │  Request Converter     │───▶│ Summarizer   │ │
│  │ summarizer       │    │  Async Replay Client   │    │              │ │
│  └──────────────────┘    └───────────┬────────────┘    └──────┬───────┘ │
│                                      │                         │         │
└──────────────────────────────────────┼─────────────────────────┼─────────┘
                                       │ HTTP/SSE                │
                              ┌────────▼─────────┐       ┌───────▼────────┐
                              │ vLLM 兼容服务     │       │ predictions   │
                              │ /chat/completions│       │ performances  │
                              └──────────────────┘       └────────────────┘
```

架构分为四个职责边界：

1. **配置层**：完整声明数据集、服务模型、Runner、Task 和 performance Summarizer；`infer_cfg.retriever={}` 仅用于满足 AISBench 配置规范化契约，不参与自定义数据加载。
2. **解析与转换层**：按行解析 `_fix.txt`，校验外层记录和 `payload.messages`，将源请求转换为目标服务可接受的 JSON。
3. **执行与采集层**：通过 `aiohttp` 连接池和 `asyncio.Semaphore` 控制并发，解析 SSE 事件、usage 和错误响应，形成逐请求明细。
4. **汇总与展示层**：聚合分布指标，在 CLI 输出 AISBench 风格表格，并将报告写入 `predictions` 与 `performances` 目录。

### 2.2 关键配置契约

| 配置域 | 关键字段 | 规则 |
|---|---|---|
| 数据集 `args` | `input_log_file`、`requests`、`repair_redacted`、`on_error`、`max_records` | `_fix.txt` 默认 `repair_redacted=False`、`on_error="raise"`；`requests=0` 表示每条记录发送一次 |
| 模型服务 | `url`、`model`、`concurrent`、`timeout`、`mode` | `url` 必须为 HTTP/HTTPS；`model` 非空；并发与超时必须大于 0 |
| 生成控制 | `temperature`、`max_tokens`、`ignore_eos` | `max_tokens`/`ignore_eos` 非空时覆盖源 payload，否则保留源值 |
| 认证与兼容 | `x_app_id`、`x_app_key`、`send_legacy_app_headers` | 兼容原脚本：发送 `X-APP-ID` 与 `Authorization`；密钥不得明文写入报告 |
| perf 编排 | `LLMIOReplayTask`、`LLMIOReplayPerfSummarizer` | 使用标准 `Infer -> PerfViz` 链路，禁用依赖 tokenizer 的默认 calculator |

## 3 方案设计

### 3.1 功能需求

| 编号 | 需求说明 | 优先级 |
|---|---|---:|
| FR1 | 系统应以 UTF-8-SIG 按行读取日志，忽略空行，校验每条记录为 JSON 对象且 `payload.messages` 为非空列表 | P0 |
| FR2 | `_fix.txt` 默认严格解析；出现非法记录时立即报告文件名和行号。仅遗留文件允许显式启用修复或跳过策略 | P0 |
| FR3 | 系统应保留 `messages`、`tools`、`tool_choice`、`max_tokens`、`ignore_eos` 及消息中的 `tool_calls`、`tool_call_id`、`name` | P0 |
| FR4 | 系统应过滤 `reasoning_content`、`tool_stream`、`reasoning_effort`，并按配置决定是否添加统一时间戳前缀 | P0 |
| FR5 | 系统应按 `concurrent` 限制在途请求；请求数超过数据条数时按源顺序循环复用，结果按请求序号排序 | P0 |
| FR6 | 流式模式应正确按 SSE 事件边界读取数据，以首个有效事件计算 TTFT，并从 usage 优先读取 Token 数据 | P0 |
| FR7 | API 未返回完整 usage 时，应使用响应字符数或请求体字节数估算缺失 Token，并标记 `token_source` | P1 |
| FR8 | 每个请求无论成功或失败都必须形成明细；错误至少区分 HTTP 状态、Timeout、Connection Error 和其他异常 | P0 |
| FR9 | CLI 应显示时延分布、吞吐、Token、缓存和错误汇总；结果应同时落盘为 JSON、details JSON 与 Markdown | P0 |

### 3.2 处理流程图

```mermaid
flowchart TD
    A[加载完整 perf 配置] --> B[校验模型与数据参数]
    B --> C[逐行读取 fix 日志]
    C --> D{记录是否合法}
    D -- 否且 raise --> X[报告文件与行号并终止]
    D -- 否且 skip --> C
    D -- 是 --> E[生成完整请求体与请求头]
    E --> F[按 requests 取样或循环复用]
    F --> G[Semaphore 控制并发]
    G --> H[向 vLLM Chat Completions 发送请求]
    H --> I{响应模式}
    I -- stream --> J[解析 SSE 与 usage]
    I -- normal --> K[解析 JSON 与 usage]
    J --> L[记录请求级指标与错误]
    K --> L
    L --> M{请求全部完成}
    M -- 否 --> G
    M -- 是 --> N[汇总分布与吞吐指标]
    N --> O[写入 predictions 报告]
    O --> P[PerfViz 调用 Replay Summarizer]
    P --> Q[终端展示并写入 performances]
```

### 3.3 执行时序图

```mermaid
sequenceDiagram
    actor U as 压测人员
    participant A as AISBench
    participant T as ReplayTask
    participant P as Parser
    participant C as ReplayClient
    participant V as vLLM服务
    participant S as PerfSummarizer
    participant F as 文件系统

    U->>A: ais_bench config.py --mode perf
    A->>T: LocalRunner 创建并启动任务
    T->>P: 读取并校验 fix 日志
    P-->>T: 完整请求记录列表
    loop requests 次，受并发信号量约束
        T->>C: send(record, request_index)
        C->>V: POST /v1/chat/completions
        V-->>C: SSE chunks 和 usage
        C-->>T: 成功状态、TTFT、E2EL、Token、Trace 或错误
    end
    T->>F: 写 predictions JSON 和 Markdown
    T-->>A: Infer 阶段完成
    A->>S: PerfViz summarize
    S->>F: 读取 predictions JSON
    S-->>U: 输出 fancy_grid 性能表格
    S->>F: 写 performances 汇总与明细
```

### 3.4 指标与计算口径

| 指标类别 | 指标 | 口径 |
|---|---|---|
| 可用性 | 成功率、失败数、错误分类 | 成功条件为 HTTP 200、无解析错误且至少收到一个有效事件 |
| 时延 | E2EL、TTFT、TPOT | E2EL 为请求总耗时；TTFT 为首个有效响应事件时间；TPOT = `(E2EL-TTFT)/(输出Token-1)` |
| 单请求速度 | TPS、Typing Speed、Prefill Throughput | TPS = 输出 Token/E2EL；Typing Speed = 输出 Token/生成阶段时长；Prefill = 输入 Token/TTFT |
| 系统吞吐 | req/s、req/min、输入/输出/总 Token/s | 使用成功请求数或 Token 总量除以整轮压测耗时 |
| 分布 | mean、min、max、P50、P75、P90、P95、P99、stddev、N | 仅对具有有效值的成功请求计算 |
| Token 与缓存 | 输入、输出、总量、推理 Token、缓存命中请求和命中 Token | usage 优先；缺失项按估算规则补齐并记录来源 |
| 负载特征 | 请求体大小、平均并发、最大并发 | 平均并发 = 成功请求 E2EL 总和/整轮耗时；最大并发取配置值 |

### 3.5 输出与运行约束

标准执行命令：

```bash
ais_bench ais_bench/configs/performance_benchmark/llm_io_replay_glm51.py --mode perf
```

执行前必须在配置中设置真实的 `model`、`url` 和目标日志路径。完整配置文件已包含 `datasets`，不得再附加 `--datasets`。输出目录如下：

```text
outputs/llm_io_replay/
├── predictions/<model-abbr>/llm-io-replay.json
├── predictions/<model-abbr>/llm-io-replay.md
└── performances/<model-abbr>/
    ├── llm-io-replay.json
    ├── llm-io-replay_details.json
    └── llm-io-replay.md
```

## 4 测试设计

### 4.1 测试策略

测试分为五层：单元测试验证解析、转换和指标公式；配置契约测试验证 AISBench perf 所需字段；组件集成测试使用伪 SSE 响应验证网络处理；小流量冒烟测试验证真实服务和落盘链路；全量性能测试分别回放两份 `_fix.txt`，验证系统在目标并发下的稳定性与报告完整性。

### 4.2 关键测试用例

| 编号 | 场景与步骤 | 预期结果 |
|---|---|---|
| UT01 | 解析合法记录和包含 BOM 的文件 | 完整返回 payload 与源追踪字段，不拆分 messages |
| UT02 | 严格模式读取损坏 JSON 或空 messages | 抛出包含文件名、行号和原因的解析错误 |
| UT03 | 转换包含 tools、tool calls、`max_tokens`、`ignore_eos` 的请求 | 保留兼容字段，过滤三个非目标字段，配置覆盖规则正确 |
| UT04 | 输入两组成功样本和一组 HTTP 429 | 成功/失败、吞吐、百分位、缓存与错误占比计算正确 |
| UT05 | API usage 完整、部分缺失、完全缺失 | Token 来源分别标记为 `api`、`estimated_output/prompt`、`estimated_all` |
| CT01 | 加载 performance 配置并执行 ConfigManager 规范化 | `type`、空 `retriever` 标记、inferencer、summarizer 和 calculator 契约完整 |
| IT01 | 伪 SSE 包含多个事件、usage 和 `[DONE]` | 正确拼接响应、获取 TTFT/Token，不受 TCP 分块影响 |
| IT02 | 15 请求冒烟运行 `--mode perf` | CLI 展示完整指标；predictions 与 performances 六类文件均可读取 |
| PT01 | s9 数据，2500 请求，并发 100，stream，超时 900 秒 | 无解析失败，任务完成，报告记录数与请求数一致 |
| PT02 | 79dw4 数据，2300 请求，并发 100，stream，超时 900 秒 | 无解析失败，任务完成，报告记录数与请求数一致 |
| RT01 | 回归执行 `tests/test_llm_io_replay_core.py` | 解析、请求、汇总、展示和配置契约测试全部通过 |

### 4.3 性能执行矩阵

| 阶段 | 数据与请求数 | 并发 | 目的 |
|---|---:|---:|---|
| 冒烟 | s9 前 15 请求 | 5 或 15 | 验证 Endpoint、鉴权、SSE、usage、落盘和终端展示 |
| 基线 | s9 全量 2500 | 100 | 形成 14–25 轮、150 用户数据的性能基线 |
| 复核 | 79dw4 全量 2300 | 100 | 复核 14–22 轮、150 用户数据下的稳定性与分布差异 |
| 可选容量阶梯 | 同一固定样本 | 10、50、100 | 定位吞吐拐点；必须保持模型、数据和生成参数不变 |

### 4.4 验收标准

1. 两份 `_fix.txt` 在严格模式下均可完成全量加载，解析失败数为 0。
2. 配置不修改 AISBench 原有通用 CLI 逻辑，命令仅需完整配置文件和 `--mode perf`。
3. 每次全量执行的请求总数、成功数、失败数满足守恒关系，明细条数等于实际发送请求数。
4. 终端至少展示 E2EL、TTFT、TPOT、TPS、Typing Speed、Token 分布、吞吐、缓存和错误汇总。
5. performance JSON、details JSON 和 Markdown 报告均成功落盘，敏感密钥不以明文出现。
6. 单元与配置契约回归测试全部通过；冒烟测试无空响应流、SSE JSON 解析和结果目录错误。
7. 性能阈值不在本需求中预设；评审方应基于首轮全量基线另行确定成功率、P95/P99 时延和吞吐门槛。

## 5 交付与风险

交付内容包括 Replay Task、解析器、perf Summarizer、示例配置、单元测试和本需求文档。主要风险包括服务端不返回 usage 导致 Token 指标为估算值、`ignore_eos=True` 造成长尾放大、Endpoint 或模型名配置错误导致启动失败，以及单机客户端资源限制影响并发。压测报告必须同时保留配置快照、Token 来源和错误分类，以便区分模型服务性能、数据特征与客户端测量误差。

参考依据：`geometry3k-benchmark-design.md`、`glm51_replay_v3.py`、`ais_bench/benchmark/tasks/llm_io_replay/`、`ais_bench/configs/performance_benchmark/llm_io_replay_glm51.py`、`tests/test_llm_io_replay_core.py`。
