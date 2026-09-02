```mermaid
flowchart TD
    A["Shell: ais-bench-prefix-cache run"] --> B["setup.py: console_scripts"]
    B --> C["cli.py: console_main()"]
    C --> D["cli.py: main()"]
    D --> E["runtime.py: run_scenario()"]

    E --> F{"Manifest 是否存在"}
    F -- 否 --> G["pipeline.py: prepare_scenario()"]
    G --> H["generation.py: 构造 Prompt/理论命中率"]
    H --> I["artifacts.py: 落盘并校验"]
    F -- 是 --> I

    I --> J["VLLMClient.precheck()"]
    J --> K["VLLMClient.reset()"]
    K --> L{"warmup 模式?"}
    L -- 是 --> M["warm_every_group_rank()"]
    L -- 否 --> N["跳过插件 warmup"]
    M --> O["snapshot(): baseline"]
    N --> O

    O --> P["render_aisbench_config()"]
    P --> Q["启动 AISBench 子进程"]
    Q --> R["PrefixCacheDataset.load()"]
    R --> S["PrefixCacheGenInferencer"]
    S --> T["VLLMPrefixCacheAPI"]
    T --> U["vLLM /v1/completions"]

    Q --> V["父进程周期轮询 KV Cache"]
    U --> W["AISBench 子进程退出"]
    W --> X["snapshot(): after"]
    X --> Y["diff_metrics()"]
    Y --> Z["更新 analysis.json"]
```


```
PrefixCacheDataset.load
    ↓
PrefixCacheGenInferencer.get_data_list
    ↓
PrefixCacheGenInferencer.do_request
    ↓
GenInferencer.do_request
    ↓
VLLMPrefixCacheAPI.generate
    ↓
VLLMPrefixCacheAPI.get_request_body
    ↓
添加内部 dp_rank
    ↓
VLLMPrefixCacheAPI._payload_and_headers
    ↓
内部 dp_rank 转换为 X-data-parallel-rank
    ↓
stream_infer / text_infer
    ↓
POST vLLM /v1/completions
    ↓
解析响应并记录时间点
    ↓
保存 AISBench predictions/performance
```

```text
生成配置
  ↓
创建 Inferencer
  ↓
初始化 Model API 客户端
  ↓
加载 Dataset
  ↓
构造 Prompt 和路由元数据
  ↓
AISBench 自带 warmup
  ↓
正式 Infer
  ↓
Model 发送 HTTP 请求
  ↓
保存性能与推理结果
```

### 1. 配置生成阶段

Prefix Cache Runtime 先生成 AISBench 静态配置：

```python
datasets = [build_dataset_config(scenario)]
models = [build_model_config(scenario)]
infer = {...}
```

对应 [prefix_cache_perf.py](C:/需求/prefix_cache/aisbench/benchmark/plugins/prefix_cache/config_examples/prefix_cache_perf.py:10)。

此时：

- `build_dataset_config()` 只是生成 Dataset 配置字典；
- `build_model_config()` 只是生成 Model 配置字典；
- 还没有读取 `requests.jsonl`；
- 还没有创建 Model 对象；
- 还没有向 vLLM 发送请求。

生成后的关系大致是：

```text
Dataset type   = PrefixCacheDataset
Model type     = VLLMPrefixCacheAPI
Inferencer     = PrefixCacheGenInferencer
Task           = OpenICLApiInferTask
Runner         = LocalRunner
```

### 2. AISBench Task 启动

AISBench 子进程启动后，`OpenICLApiInferTask.run()` 首先创建 Inferencer：

```python
self.inferencer = ICL_INFERENCERS.build(self.inferencer_cfg)
```

对应 [openicl_api_infer.py](C:/需求/prefix_cache/aisbench/benchmark/ais_bench/benchmark/tasks/openicl_api_infer.py:474)。

创建 `PrefixCacheGenInferencer` 时，会先进入 AISBench 的 `BaseInferencer.__init__()`。

### 3. Model 初始化在 Dataset load 之前

`BaseInferencer.__init__()` 中立即执行：

```python
self.model = build_model_from_cfg(self.model_cfg)
```

对应 [icl_base_inferencer.py](C:/需求/prefix_cache/aisbench/benchmark/ais_bench/benchmark/openicl/icl_inferencer/icl_base_inferencer.py:64)。

因此实际顺序是：

```text
PrefixCacheGenInferencer 初始化
    ↓
VLLMPrefixCacheAPI 初始化
    ↓
PrefixCacheDataset.load
```

这里的“Model 初始化”并不是重新加载 Qwen 模型权重。模型权重已经由远端 vLLM 服务加载。`VLLMPrefixCacheAPI` 只是创建一个 HTTP API 客户端，保存：

- `inference_url`
- `model`
- `stream`
- `max_out_len`
- `generation_kwargs`
- `batch_size`
- API Key
- HTTP Header

实现位于 [vllm_prefix_cache_api.py](C:/需求/prefix_cache/aisbench/benchmark/plugins/prefix_cache/ais_bench_prefix_cache/models/vllm_prefix_cache_api.py:20)。

Model 必须先初始化，是因为后面构造 Prompt 时会调用：

```python
self.model.parse_template(prompt, mode="gen")
```

### 4. Dataset load

Model 客户端创建完成后，Task 调用：

```python
dataset = build_dataset_from_cfg(dataset_cfg)
```

进而进入：

```python
PrefixCacheDataset.load(...)
```

对应 [prefix_cache_dataset.py](C:/需求/prefix_cache/aisbench/benchmark/plugins/prefix_cache/ais_bench_prefix_cache/datasets/prefix_cache_dataset.py:17)。

load 过程如下：

```text
校验 Manifest 和工件 SHA-256
    ↓
读取 requests.jsonl
    ↓
读取 full.jsonl
    ↓
检查两者行数一致
    ↓
检查 full.sequence_index 与行号一致
    ↓
逐行合并正式请求与审计字段
    ↓
生成 HuggingFace Dataset
```

合并后的每行包含：

```json
{
  "question": "...",
  "answer": "...",
  "max_out_len": 1024,
  "dp_rank": 0,
  "group_id": "group-0",
  "lane_sequence": 0,
  "cache_mode": "cold"
}
```

其中：

- `question`、`answer` 来自 `requests.jsonl`；
- `max_out_len`、`dp_rank`、`group_id`、`lane_sequence` 来自 `full.jsonl`；
- `cache_mode` 来自 Manifest。

### 5. Inferencer 构造请求数据

Dataset load 完成后，AISBench 创建 `ZeroRetriever`，然后调用：

```python
PrefixCacheGenInferencer.get_data_list(retriever)
```

对应 [prefix_cache_gen_inferencer.py](C:/需求/prefix_cache/aisbench/benchmark/plugins/prefix_cache/ais_bench_prefix_cache/openicl/icl_inferencer/prefix_cache_gen_inferencer.py:61)。

这里分两步。

第一步，父类 `GenInferencer` 根据配置构造：

```json
{
  "prompt": "...",
  "data_abbr": "...",
  "index": 0,
  "max_out_len": 1024,
  "gold": "..."
}
```

第二步，Prefix Cache 插件根据相同的 Dataset 行号追加：

```json
{
  "dp_rank": 0,
  "group_id": "group-0",
  "lane_sequence": 0,
  "cache_mode": "cold"
}
```

这一阶段不会向 vLLM 发送请求，只是形成待执行的 `data_list`。

### 6. 正式 infer

正式请求进入：

```python
PrefixCacheGenInferencer.do_request(...)
```

#### cold 模式

cold 模式先根据：

```text
lane = (group_id, dp_rank)
```

进行排队。

同一个 lane 中：

```text
sequence 0 完成
    ↓
sequence 1 放行
    ↓
sequence 2 放行
```

不同 lane 之间仍可并发。

这样可以保证同一 Group、同一 DP 按短前缀到长前缀的顺序建立缓存。

#### warmup 模式

插件 warmup 已经为每个 `Group × DP` 建好公共前缀，所以正式请求不执行 lane 串行控制，直接并发交给 vLLM 负载均衡。

### 7. Inferencer 调用 Model

通过 lane 控制后，父类 `GenInferencer.do_request()` 提取：

```python
prompt
max_out_len
dp_rank
group_id
lane_sequence
cache_mode
```

然后调用：

```python
self.model.generate(
    prompt,
    max_out_len,
    output,
    dp_rank=dp_rank,
    ...
)
```

Model 再执行：

```text
get_request_body
    ↓
_payload_and_headers
    ↓
stream_infer / text_infer
```

多 DP cold 模式下，会把内部的 `dp_rank` 转成：

```http
X-data-parallel-rank: 0
```

内部字段不会放进 JSON 请求体。

如果配置：

```json
"stream": true
```

则进入 `stream_infer()`：

- 发送 `/v1/completions` 请求；
- 逐行解析 SSE；
- 记录请求开始时间；
- 记录首个 chunk 时间；
- 记录每个后续 chunk 时间；
- 计算 TTFT、TPOT、ITL、E2EL；
- 保存输出 token 数和输入 token 数。

### 8. 多进程下为什么 Model 日志可能出现多次

默认非 debug 模式会启动 AISBench worker 子进程。每个 worker 都会重新创建：

```text
PrefixCacheGenInferencer
    ↓
VLLMPrefixCacheAPI
```

所以日志中可能看到：

```text
[aisbench-model] initialized
[aisbench-dataset] load start
[aisbench-dataset] load complete
[aisbench-model] initialized
[aisbench-inferencer] request dispatch
```

这不是执行顺序错乱，而是：

- 第一个 Model：主 Task 用于构造 Prompt、读取 Dataset；
- 后续 Model：worker 进程用于实际发送正式请求。

如果 `--debug` 单进程运行，主 Task 的 Inferencer/Model 会直接执行正式请求，不会再为正式请求创建 worker Model。

### 9. 一个需要注意的 AISBench 自带 warmup

Prefix Cache 插件 warmup 和 AISBench 自带 warmup 是两套机制：

```text
Prefix Cache warmup
    位于 baseline 之前
    按每个 Group × DP 建立缓存

AISBench --num-warmups
    位于 AISBench 子进程内部
    默认值为 1
    选择正式数据的前几条发送
```

当前 Scenario 示例中：

```json
"extra_args": []
```

因此 AISBench 默认还会执行一次 `--num-warmups 1`。该请求发生在 Prefix Cache Runtime 采集 baseline 之后，可能进入 vLLM Prefix Cache 指标差值。

如果只希望使用 Prefix Cache 插件自己的 warmup，建议配置：

```json
"aisbench": {
  "extra_args": [
    "--num-warmups",
    "0"
  ]
}
```

最终最准确的运行顺序是：

```text
Prefix Cache precheck
→ reset
→ Prefix Cache Group × DP warmup
→ metrics baseline
→ 启动 AISBench
→ 初始化主 Inferencer/Model
→ Dataset load
→ Prompt/路由数据构造
→ AISBench 自带 warmup
→ 初始化 worker Inferencer/Model
→ 正式 infer
→ metrics after
→ 计算实际 Prefix Cache 命中率
```