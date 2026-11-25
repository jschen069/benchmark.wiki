# PR #664 代码逻辑分析 —— 适配 mrcr 数据集投机推理

> 提交：`a0d0dca`（11_12_addmrcr_spec）
> 模块：`plugins/prefix_cache`（AISBench 前缀缓存评测插件）

---

## 一、问题背景

### 1.1 项目背景

AISBench 的 prefix_cache 插件（`plugins/prefix_cache`）用于评测带共享前缀缓存能力的推理服务（vLLM 等）。评测流程为：加载语料 → 构造一批“共享前缀 + 唯一 seed + 自然后缀”的请求 → 预热前缀缓存 → 批量发送请求 → 抓取 Prometheus 指标（prefix cache 命中率等）→ 产出 `analysis.json` 分析报告。

### 1.2 原有实现的限制

- **语料格式单一**：只支持 GSM8K 风格的 JSONL，每行是 JSON 对象，且字段必须是纯文本字符串（如 `question`）。
- **后缀不可控**：prompt 的自然后缀固定从语料池重复/截断拼接（`suffix_mode=records`），无法保证 prompt 以一条完整任务/问题结尾。
- **无法观测投机推理**：只能统计 prefix cache 命中率等通用指标，拿不到投机推理（speculative decoding）的 draft/accepted/emitted token 计数与真实接受率、效率。

### 1.3 MRCR 数据集带来的新需求

MRCR 数据集语料为 **Parquet** 格式，`prompt` 列是 JSON 编码的 OpenAI 消息数组（`[{role, content}]`），内容形态是“长文档 + 末尾的具体任务/问题”。旧逻辑无法读取该数据集；即使强行读取，构造出的 prompt 也会以截断的半句话收尾，与真实调用场景不符。

### 1.4 本次 PR 目标

1. **语料读取**：支持 Parquet 语料，以及字符串、消息列表、单条消息三种字段形态。
2. **后缀模式**：新增 `corpus.suffix_mode=source_tail`，自然后缀取共享前缀来源那条语料的原始结尾，使 prompt 以任务/问题收尾。
3. **投机推理观测**：采集 vLLM 投机推理指标，计算本次运行的 draft/accepted/emitted 差值、真实接受率与效率，写入 `analysis.json`；指标缺失时不阻断主流程。

---

## 二、代码设计

### 2.1 变更文件总览

| 文件 | 改动规模 | 职责 |
| --- | --- | --- |
| `generation.py` | +166 / -23 | `normalize_question` 泛化、Parquet 语料流式加载、`build_prompt` 支持 source_tail |
| `metrics.py` | +269 / -3 | 投机推理快照解析、两次快照差值统计、JSON 序列化 |
| `pipeline.py` | +51 / -5 | `prepare_scenario` 编排，生成/透传 `source_case_tokens` |
| `runtime.py` | +39 / -3 | `precheck`、`run_scenario`、`analyze_snapshots` 接入投机指标 |
| `scenario.py` | +10 / -1 | `corpus.suffix_mode` 配置项与枚举校验 |
| `tests/*` | +340 / -2 | 新增语料加载、投机指标、运行期集成三类 UT |
| `docs` / `README` / `config_examples` | 文档与示例同步更新 | 描述 Parquet、消息字段、suffix_mode、spec_decode 指标 |

### 2.2 语料加载适配（generation.py）

`normalize_question` 从“仅 str”泛化为支持 `str` / `dict` / `list` 三种形态，统一输出折叠空白后的纯文本：

- `str`：保持原有行为（合并空白、去首尾空格）。
- `dict`：单条消息，取 `role: content`（无 role 时只取 content）。
- `list` / `tuple`：逐项提取，字符串原样保留，消息对象保留 `role: content`，项之间用空行分隔，最后统一空白折叠。
- 其它类型抛 `TypeError`，由 `load_gsm8k` 包装为可读的 `ScenarioValidationError`。

新增辅助函数：

- `_message_text`：从单条 OpenAI 风格消息提取文本，`content` 非字符串时抛 `TypeError`。
- `_parquet_field_values`：基于 pyarrow 按 batch 流式读取指定列（`batch_size=16`），避免大文件一次性载入；pyarrow 缺失时给出安装提示；字段不存在时在错误信息中列出可用字段。
- `_decode_parquet_cell`：MRCR 的 `prompt` 列在 parquet 中存的是 JSON 字符串，若单元格以 `[` 或 `{` 开头则用 `json.loads` 解码为 `list` / `dict`，再交给 `normalize_question` 处理消息结构。

`load_gsm8k` 按后缀分流：

- `.parquet` / `.pq` → 流式列读取；
- 其它后缀 → JSONL 逐行读取；
- 错误信息由“GSM8K line X”泛化为“`{文件名} {row|line} {序号}`”；
- 空语料统一报 `corpus is empty`。

### 2.3 后缀模式 suffix_mode=source_tail（scenario.py / pipeline.py / generation.py）

**scenario.py**：`_ALLOWED` 增加 `corpus.suffix_mode`；`_MODES["suffix"] = {"records", "source_tail"}`；`_validate` 校验取值并写回默认值 `records`。

**pipeline.py**：新增 `_source_case_tokens_by_group`——对每个 group，取 canonical 前缀来源的那条语料（要求 `gsm_indices` 恰好 1 条，否则报 `ScenarioValidationError`，提示需用单条语料构造前缀），在 `group_pools` 中定位该记录并完整 tokenize，得到 `{group: token_ids}`。该序列经 `_build_prompt_with_seed_retry`、`_generate_request_plans` 逐层透传到 `prepare_scenario`。

**generation.py 的 `build_prompt`** 新增 `source_case_tokens` 参数：

- 校验 `shared_prefix_tokens + suffix_len` 不超过源语料总长度，否则报 `ArtifactValidationError`；
- 自然后缀取源序列**末尾** `suffix_len` 个 token，suffix 来源索引/哈希取 canonical 的单条来源；
- 未传入时保持原 `records` 逻辑（从 `suffix_records` 池重复取）。

最终语义：`prompt = 共享前缀（文档开头） + 唯一 seed（随机干扰段） + 源语料结尾（任务/问题）`。既保留前缀命中，又以真实任务收尾，更贴近 MRCR 的评测目标。

### 2.4 投机推理指标采集与统计（metrics.py / runtime.py）

**新增数据结构：**

- `SpecDecodeSnapshot`：某一时刻各 DP rank 的原始投机计数（draft/accepted/emitted）与命中的实际指标名映射。
- `ActualSpecDecodeMetrics`：两次快照求差后的真实统计，含 `by_rank` 明细、`global_draft/accepted/emitted_tokens`、`global_draft_acceptance_rate`、`global_efficiency`、`status`、`reason`、`covered_ranks`、`missing_ranks`。

**指标别名 `_SPEC_ALIASES`**：draft/accepted/emitted 同时兼容带 `_total` 与不带 `_total` 的 vLLM 指标名（如 `vllm:spec_decode_num_draft_tokens_total` / `vllm:spec_decode_num_draft_tokens`）；`draft_acceptance_rate`、`efficiency` 为 Gauge 直接读取。

**`_parse_spec_decode`**：从解析后的 Prometheus 样本中挑选别名命中项，按 DP rank 归集；Counter 多组标签**求和**、Gauge 保留最后采样；rank 越界抛 `RuntimeCapabilityError` 时降级记录错误，不影响主流程。`parse_metrics` 将解析结果挂到 `MetricSnapshot`（`spec_decode` + `spec_decode_error`）。

**`diff_spec_decode` 状态机：**

| 状态 | 含义 |
| --- | --- |
| `unavailable` | 两次快照均无投机指标，不阻断主流程 |
| `partial` | 部分 rank 缺失指标（记入 `missing_ranks`） |
| `missing_metric` | 单 rank 内部分计数缺失 |
| `counter_regressed` | 某 rank Counter 差值 < 0（如服务重启/指标重置） |
| `no_activity` | draft 差值合计为 0 |
| `ok` | 正常 |

速率一律用 Counter 差值计算：`acceptance = accepted_delta / draft_delta`，`efficiency = emitted_delta / draft_delta`，不直接采用 Gauge，避免快照区间口径不一致。

**序列化**：`spec_decode_to_dict` 与 `snapshot_to_dict` 将结果写入 `analysis.json` 的 `actual.spec_decode` 以及 `runtime.metrics_baseline` / `metrics_after.spec_decode`。

**runtime.py 接入点：**

- `precheck`：报告 `spec_decode_available` 与命中的指标名；
- `run_scenario`：`actual_dict["spec_decode"] = spec_decode_to_dict(diff_spec_decode(baseline, after))`；
- `analyze_snapshots`：离线对 baseline/after 两份 `.prom` 重算并写回 `analysis.json`。

### 2.5 关键流程串联

```
prepare：load_gsm8k(JSONL/Parquet) → 分组 → canonical 前缀
         → (suffix_mode=source_tail 时) 生成 source_case_tokens → RequestPlan
run    ：precheck → baseline 快照 → 预热/跑分 → after 快照
         → diff_metrics(prefix cache) + diff_spec_decode(投机推理)
analysis：写 analysis.json（actual.spec_decode、runtime.metrics_*）
```

---

## 三、UT 用例设计

### 3.1 test_core.py —— 语料加载

| 用例 | 覆盖点 | 关键断言 |
| --- | --- | --- |
| `test_load_gsm8k_accepts_strings_messages_and_lists` | JSONL 下 5 种字段形态：str / 字符串列表 / 消息列表 / 带 role 消息 / 无 role 消息 | 归一化结果分别为 `alpha beta`、`gamma delta`、`user: epsilon assistant: zeta`、`user: eta`、`theta` |
| `test_load_gsm8k_rejects_unsupported_field_items` | 字段为非法类型（`[123]`） | 抛 `ScenarioValidationError`，错误含 “corpus field list items” |
| `test_load_gsm8k_reads_parquet_and_decodes_json_messages` | Parquet `question` 列直读 + `prompt` 列 JSON 字符串自动解码（消息数组/对象） | question 归一化正确、消息解析正确、`line_index` 为 `[0,1]` |
| `test_load_gsm8k_reads_native_parquet_message_lists` | Parquet 原生列表（非 JSON 字符串）消息结构 | `user: epsilon`、`user: eta assistant: theta` |
| `test_load_gsm8k_parquet_reports_available_fields` | 指定字段不存在 | 错误信息列出可用字段（`available fields: question`） |

> 注：Parquet 相关用例在 pyarrow 缺失时以 `@unittest.skipUnless` 跳过。

### 3.2 test_metrics.py —— 投机推理指标

| 用例 | 覆盖点 | 关键断言 |
| --- | --- | --- |
| `test_parse_and_diff_speculative_decoding_metrics` | 2 rank 解析 + 差值计算（含 `_total` 后缀） | `status=ok`；global 500/300/430；acceptance 0.6；efficiency 0.86；by_rank 明细与速率 |
| `test_speculative_decoding_legacy_aliases_without_total` | 无 `_total` 后缀的旧别名 | `snapshot.spec_decode` 非空，`draft_tokens=10` |
| `test_speculative_decoding_absent_is_non_fatal` | 指标完全缺失 | `status=unavailable`，global 为 None，reason 含 `no speculative-decoding metrics`，且 prefix cache 统计不受影响（hit_rate 0.75） |
| `test_speculative_decoding_partial_ranks` | 仅 rank0 有指标 | `status=partial`、`covered=(0,)`、`missing_ranks=(1,)`、`global_draft_tokens=200` |
| `test_speculative_decoding_counter_regression_is_reported` | rank0 计数回退 | `status=counter_regressed`、该 rank 速率为 None、`covered=(1,)`、`global_draft_tokens=300` |
| `test_speculative_decoding_serialization` | `snapshot_to_dict` / `spec_decode_to_dict` 序列化 | `spec_decode.available=true`、by_dp 数值、global 数值、`covered_ranks=[0,1]` |

### 3.3 test_runtime.py —— 运行期集成

| 用例 | 覆盖点 | 关键断言 |
| --- | --- | --- |
| `run_scenario` 集成（更新原有用例） | FakeClient + 含 `SpecDecodeSnapshot` 的 baseline/after | `actual.spec_decode.status=ok`、`global_draft_tokens=500`、acceptance 0.6、efficiency 0.86、`metrics_baseline.spec_decode.available=true` 且 by_dp 数值正确 |
| `test_analyze_snapshots_recomputes_speculative_decoding` | 离线重算：baseline/after `.prom` + analysis.json | `status=analyzed`；spec_decode 差值 200/140/180；acceptance 0.7；efficiency 0.9；`metrics_after.spec_decode` 回写 |

### 3.4 覆盖矩阵

| 功能点 | 模块 | 对应用例 |
| --- | --- | --- |
| 字段形态泛化（str/消息/列表） | `generation.normalize_question` | test_core 第 1、2 条 |
| Parquet 流式读取 + JSON 消息解码 | `generation.load_gsm8k` | test_core 第 3、4、5 条 |
| 投机指标别名与解析 | `metrics._parse_spec_decode` | test_metrics 第 1、2 条 |
| 差值统计与状态机 | `metrics.diff_spec_decode` | test_metrics 第 1、3、4、5 条 |
| 序列化到 analysis.json | `metrics.spec_decode_to_dict` | test_metrics 第 6 条 |
| 运行期接入与离线重算 | `runtime.run_scenario` / `analyze_snapshots` | test_runtime 两条 |

### 3.5 CI 验证情况

同一 commit 的 `run_ut_on_pr` 工作流通过，其中 “Run Prefix Cache Test” 对 `plugins/prefix_cache/tests` 全量执行（含覆盖率门槛）。冒烟（smoke）工作流曾有一次偶发失败，与本次代码无关，重跑后已通过。

---

*文档结束*
