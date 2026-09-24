# AISBench LLM IO Replay 数据集适配与性能评测

本文说明如何使用 AISBench 回放电信多轮对话数据，并对 OpenAI Chat Completions 兼容接口（包括 vLLM）进行并发性能评测。当前实现直接读取已经修复并校验过的 `_fix.txt` 文件；日志中的一条完整记录对应一次请求，多轮 `messages` 会作为一个整体发送，不会被拆成多个单轮请求。

## 1. 已适配的数据集

| 数据集 | Linux 路径示例 | 全量请求数 |
| --- | --- | ---: |
| s9fkf | `/data/s9fkf_input_14-25round_150users_2500_redacted_fix.txt` | 2500 |
| 79dw4 | `/data/79dw4_input_14-22round_150users_2300_redacted_fix.txt` | 2300 |

建议只使用 `_fix.txt` 文件，并保持 `repair_redacted=False`。这样可以在正式压测前暴露输入数据问题，避免运行时修复改变请求内容。

## 2. 前置条件

运行前确认：

1. 在 Linux 环境中安装 AISBench，或在源码仓中完成可编辑安装。
2. 待测服务已经启动，并提供 OpenAI 兼容的 `/v1/chat/completions` 接口。
3. 运行 AISBench 的机器能够访问接口地址。
4. `_fix.txt` 文件已经复制到 Linux 机器，并且运行用户具有读取权限。
5. 配置中的 `model` 与服务实际加载的模型名一致，不能留空。

本功能的默认配置文件为：

```text
ais_bench/configs/performance_benchmark/llm_io_replay_glm51.py
```

## 3. 配置方法

所有参数均在 `llm_io_replay_glm51.py` 中配置，不需要再导出 `AISBENCH_REPLAY_*` 环境变量。核心配置由 `datasets`、`models`、`summarizer` 和 `infer` 四部分组成。

### 3.1 数据集配置

以 s9fkf 全量压测为例：

```python
datasets = [
    dict(
        abbr="llm-io-replay",
        type="LLMIOReplayDataset",
        infer_cfg=dict(
            retriever={},
            inferencer=dict(type="LLMIOReplayInferencer"),
        ),
        args=dict(
            input_log_file=(
                "/data/s9fkf_input_14-25round_150users_2500_"
                "redacted_fix.txt"
            ),
            requests=2500,
            repair_redacted=False,
            on_error="raise",
            max_records=0,
        ),
    )
]
```

数据集参数说明：

| 参数 | 含义 | 推荐值 |
| --- | --- | --- |
| `input_log_file` | `_fix.txt` 文件路径；支持 Linux 绝对路径或相对仓库根目录的路径 | 使用实际部署路径 |
| `requests` | 本次发送的请求总数 | s9fkf 为 `2500`，79dw4 为 `2300` |
| `repair_redacted` | 是否在运行时尝试修复旧的脱敏损坏数据 | `_fix.txt` 使用 `False` |
| `on_error` | 遇到无法解析的记录时的处理方式 | 正式压测使用 `"raise"` |
| `max_records` | 最多从日志加载多少条记录，`0` 表示不限制 | `0` |

`requests=0` 表示将所有已加载记录各发送一次。若 `requests` 大于已加载记录数，任务会按照源文件顺序循环取数，行为与 `glm51_replay_v3.py` 一致。

切换到 79dw4 数据集时只需修改：

```python
input_log_file = (
    "/data/79dw4_input_14-22round_150users_2300_redacted_fix.txt"
)
requests = 2300
```

请保留 `infer_cfg.retriever={}`。AISBench 在加载完整配置时会访问该字段，删除后可能出现 `KeyError: 'retriever'`。

### 3.2 服务及压测参数

```python
models = [
    dict(
        attr="service",
        type="LLMIOReplayService",
        abbr="llm-io-replay",
        path="",
        model="qwen3.6",
        url="http://127.0.0.1:8005/v1/chat/completions",
        concurrent=100,
        timeout=900,
        mode="stream",
        stream=True,
        temperature=0.7,
        max_tokens=None,
        ignore_eos=None,
        x_app_id="1111",
        x_app_key="22222",
        send_legacy_app_headers=True,
        add_timestamp_prefix=True,
    )
]
```

参数说明：

| 参数 | 含义 |
| --- | --- |
| `model` | 发送到接口的模型名，必须配置 |
| `url` | 完整 Chat Completions 地址，也可按实现支持填写服务基地址 |
| `concurrent` | 最大并发请求数；正式压测可设为 `100` |
| `timeout` | 单请求超时时间，单位为秒 |
| `mode` / `stream` | `mode="stream"` 且 `stream=True` 表示流式请求 |
| `temperature` | 采样温度；显式配置后覆盖输入记录中的同名值 |
| `max_tokens` | `None` 表示保留输入记录中的值；整数表示统一覆盖所有请求 |
| `ignore_eos` | `None` 表示保留输入记录中的值；`True`/`False` 表示统一覆盖，并原样传给 vLLM |
| `x_app_id` / `x_app_key` | 网关兼容认证参数；报告会对密钥进行脱敏 |
| `send_legacy_app_headers` | 是否发送兼容旧网关的应用头字段 |
| `add_timestamp_prefix` | 是否在消息文本前增加脚本启动时间前缀，以匹配原回放脚本行为 |

如不需要网关认证，应按目标服务要求配置相关字段。原脚本虽然计算了 HMAC，但没有发送该计算结果；当前实现保持兼容，使用 `Authorization: <x_app_id>`，`x_app_key` 仅作为兼容配置保留。

### 3.3 AISBench 编排配置

以下配置已经适配完成，通常不需要修改：

```python
summarizer = dict(
    attr="performance",
    type=(
        "ais_bench.benchmark.tasks.llm_io_replay."
        "LLMIOReplayPerfSummarizer"
    ),
    calculator={},
)

infer = dict(
    partitioner=dict(
        type="ais_bench.benchmark.partitioners.NaivePartitioner"
    ),
    runner=dict(
        type="ais_bench.benchmark.runners.local.LocalRunner",
        max_num_workers=1,
        task=dict(
            type=(
                "ais_bench.benchmark.tasks.llm_io_replay."
                "LLMIOReplayTask"
            )
        ),
    ),
)

work_dir = "outputs/llm_io_replay/"
```

该配置使用自定义性能汇总器，执行标准的 `Infer -> PerfViz` 流程，不依赖 OpenICL 的 tokenizer 性能汇总逻辑。

## 4. 评测运行

### 4.1 冒烟验证

首次接入新服务时，建议先将配置改为少量请求，例如：

```python
requests = 15
concurrent = 5
```

然后在仓库根目录执行：

```bash
cd /workspace/benchmark
ais_bench ais_bench/configs/performance_benchmark/llm_io_replay_glm51.py \
  --mode perf
```

确认请求能够成功、报告能够生成且模型返回内容符合预期后，再恢复全量请求数和目标并发数。

### 4.2 s9fkf 全量压测

```python
input_log_file = "/data/s9fkf_input_14-25round_150users_2500_redacted_fix.txt"
requests = 2500
concurrent = 100
```

```bash
ais_bench ais_bench/configs/performance_benchmark/llm_io_replay_glm51.py \
  --mode perf
```

### 4.3 79dw4 全量压测

```python
input_log_file = "/data/79dw4_input_14-22round_150users_2300_redacted_fix.txt"
requests = 2300
concurrent = 100
```

```bash
ais_bench ais_bench/configs/performance_benchmark/llm_io_replay_glm51.py \
  --mode perf
```

不要在完整配置文件后追加 `--datasets`，也不需要追加 `--replay-log-file` 或 `--replay-requests`。数据源和请求数已经由配置文件中的 `datasets` 声明；完整配置文件与 `--models`/`--datasets` 选择器属于两种不同入口。

运行期间 CLI 会显示纯进度条和 `已完成数/总数`。`--mode perf` 会先执行请求回放，再进入 `PerfViz` 阶段生成性能汇总。

## 5. 结果文件与指标

每次运行会在工作目录下创建带时间戳的实验目录：

```text
outputs/llm_io_replay/<运行时间>/
├── predictions/<model-abbr>/
│   ├── llm-io-replay.json
│   └── llm-io-replay.md
├── performances/<model-abbr>/
│   ├── llm-io-replay.json
│   ├── llm-io-replay_details.json
│   └── llm-io-replay.md
└── logs/
```

终端会输出 AISBench 风格的两类表格：

- `Performance Parameters`：E2EL、TTFT、TPOT、TPS、Typing Speed、Prefill Throughput、输入/输出/总 Token、Reasoning Token、请求体大小等分布指标。
- `Common Metric`：总耗时、每秒/每分钟请求数、成功与失败数量、成功率、并发数、Token 总量和吞吐量等总体指标。

CLI 不再单独显示 `Error Summary` 表格。失败详情和错误分组仍会完整保留在 JSON 及 Markdown 报告中，排障时以落盘报告为准。

主要指标含义：

| 指标 | 含义 |
| --- | --- |
| E2EL | 单请求端到端耗时 |
| TTFT | 从发送请求到收到首个输出 Token 的耗时 |
| TPOT | 首 Token 之后，平均生成一个输出 Token 的耗时 |
| TPS | 单请求输出 Token 生成速率 |
| Prefill Throughput | 输入 Token 预填充吞吐率 |
| Total Reasoning Tokens | 成功请求中 `usage.completion_tokens_details.reasoning_tokens` 的总和 |

`Total Reasoning Tokens` 依赖服务返回的 `usage` 字段；服务未返回该字段时结果为 `0`。Reasoning Token 通常已经包含在 Completion Token 中，不应再次相加计算总 Token。

由于流式接口没有返回每一个输出 Token 的独立时间戳，本实现不展示 ITL；TPOT 根据生成阶段耗时和输出 Token 数推导。若服务未提供完整 usage，报告会标识 Token 来源为估算值，分析结果时应同时检查 `token_source`。

## 6. 请求兼容行为

当前实现与原 `glm51_replay_v3.py` 保持以下关键行为一致：

- 保留 `messages`、`tools`、`tool_choice`、`max_tokens` 和 `ignore_eos`。
- 保留消息中的 `tool_calls`、`tool_call_id` 和 `name`。
- 发送前移除 `reasoning_content`、`tool_stream` 和 `reasoning_effort`。
- 默认在消息文本前增加脚本启动时间前缀。
- 使用完整 SSE 事件解析流式响应，不依赖 TCP 分块边界。
- 请求数超过数据量时，按照源文件顺序循环取数。

## 7. 常见问题

### 7.1 `KeyError: 'retriever'`

确认数据集配置中存在：

```python
infer_cfg=dict(
    retriever={},
    inferencer=dict(type="LLMIOReplayInferencer"),
)
```

### 7.2 模型名为空或接口返回 400

确认 `models[0].model` 已设置为服务实际加载的模型名，并检查 `url`、`max_tokens`、`ignore_eos` 及认证字段是否符合服务要求。具体请求失败原因可在 `predictions` 或 `performances` 下的明细报告中查看。

### 7.3 提示没有可回放请求

检查 `input_log_file` 是否为正确的 Linux 路径、文件是否可读，以及 `_fix.txt` 是否包含有效记录。正式压测建议保持 `on_error="raise"`，直接定位第一条异常数据。

### 7.4 进度总数不正确

进度总数由 `requests` 决定；当 `requests=0` 时，使用实际加载的记录数。若设置了 `max_records`，实际加载量还会受到该值限制。

### 7.5 Token 指标为估算值

优先让服务在响应中返回 OpenAI 兼容的 `usage`，特别是流式请求应支持 usage 回传。无法获取 usage 时，AISBench 会使用回退策略估算 Token，报告中的 `token_source` 会标记其来源。
