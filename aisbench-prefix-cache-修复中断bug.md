# Prefix Cache Unicode 边界修复代码设计

## 1. 文档范围

本文基于提交 `877e547c6b364409461fd8540ced159af0275519`，说明这次新增的 Unicode token 边界修复逻辑。对应问题是：语料按 token 数截断后，生成的 token 序列经过 `decode → encode` 无法恢复，导致 `prepare` 或 `run` 的数据准备阶段失败。

本文关注实现逻辑、调用顺序、产物变化、命中率约束和性能边界。之前的前缀长度求解器优化属于既有逻辑，本次没有修改其目标函数或调度算法。

| 文件 | 本次作用 |
| --- | --- |
| `ais_bench_prefix_cache/generation.py` | 新增 round-trip 检查和边界修补函数，将修补接入公共前缀与请求构造；扩展数据结构 |
| `ais_bench_prefix_cache/pipeline.py` | 将各组实际使用的前缀长度传入母版构造，传递安全 token，收集并落盘修补记录 |
| `tests/test_unicode_boundaries.py` | 验证 Unicode 截断、前缀共享、seed 保持、预算限制和端到端理论命中量 |
| README、配置说明和中英文教程 | 说明自动修补、审计字段及失败处理 |

以上路径以 `plugins/prefix_cache/` 为起点。本次没有新增 scenario 配置项，也没有修改 AISBench 注册器、模型 API 或推理器框架。

## 2. 原有 Prompt 构造与失败根因

### 2.1 请求的三个组成部分

```text
Prompt tokens = Group 母版的前 L 个 token + 当前请求的唯一 seed + 自然后缀
```

- `L` 由 `solve_prefix_lengths()` 提前求出，决定请求的共享前缀长度。
- 一个 Group 的所有请求从同一个 canonical prefix，也就是公共前缀母版中截取内容。
- seed 由既有的唯一 seed 生成器产生，用于隔开公共前缀与后缀。
- `_repeat_tokens()` 将 GSM8K 问题编码、按需循环拼接，并截取到后缀所需 token 数。

最后把完整 token 序列解码为 `question` 文本，再重新编码，要求 token ID 逐项完全相同。仅仅“重新编码后的长度相同”不能证明前缀共享关系仍然正确。

### 2.2 为什么按 token 截断可能失败

部分 tokenizer 使用字节级 token 或 byte fallback。一个 Unicode 字符可能由多个 token 表示，按固定 token 数截取时，截断位置可能落在字符内部。

以测试使用的 ByteTokenizer 为例，每个 UTF-8 字节就是一个 token：

```text
原始文本：A😀B
原始字节：41 F0 9F 98 80 42
截取 4 个 token：41 F0 9F 98
```

截取结果包含不完整的 emoji。解码器可能产生替换字符 `U+FFFD`，重新编码得到的字节/token 与截断前的序列不同。

真实模型 tokenizer 的 token ID 不等于这里的字节数值；这个例子用于展示同一种边界问题。除此之外，分段编码后再拼接也可能发生 BPE 合并差异，因此实现最终以完整上下文的 token ID 一致性为准。

### 2.3 为什么公共前缀也需要处理

即使完整母版能正常 round-trip，母版的中间切片也未必正常。例如完整的 `A😀B` 可以编码还原，但某条请求只取到 `A` 和 emoji 的前几个字节时，仍然会失败。

因此需要同时处理：

1. 母版完整序列的边界。
2. 各请求实际使用的公共前缀截断点。
3. 自然后缀截断和拼接后的边界。

旧流程遇到完整 Prompt 不一致时会换 seed 重试。但如果坏的是固定后缀末尾，无论换多少次 seed，都无法修复同一个不完整字符。

## 3. 设计约束

| 约束 | 实现方式 |
| --- | --- |
| 保持求解出的前缀长度 | 用等数量的安全 token 替换边缘 token，不增删计划长度 |
| 保持组内共享关系 | 每个 Group 统一修补一份母版，请求继续从该母版截取 |
| 不破坏已验证的较短前缀 | 按截断点升序处理，冻结前一个已验证切片 |
| 保持正常请求内容 | 原始完整 Prompt 校验通过时直接返回，不进入后缀修补 |
| 保持固定前缀和 seed | 后缀修补只替换后缀片段；前缀与 seed 作为冻结部分 |
| 保留原有 seed 兜底 | 固定部分本身不稳定时，继续交给已有 seed 重试逻辑 |
| 控制失败成本 | 每次片段修补最多尝试 64 个候选，不遍历无限搜索空间 |
| 能追踪内容变化 | full 和 manifest 按需记录修补位置、数量及次数 |

这里保持的是“各请求计划的前缀长度和共享关系”，并不要求修补后的公共前缀文本、母版 SHA-256 与旧版本相同。

## 4. 整体调用与数据流

```mermaid
flowchart TD
    A[prepare_scenario] --> B[_plan_request_shape]
    B --> C[得到每条请求的共享前缀长度]
    C --> D[按 Group 汇总实际截断点]
    D --> E[加载 tokenizer 并取得 safe_ids]
    E --> F[build_canonical_prefixes]
    F --> G[_repair_canonical_boundaries]
    G --> H[修补后检查不同 Group 首 block 唯一性]
    H --> I[生成请求的唯一 seed]
    I --> J[_generate_request_plans]
    J --> K[_build_prompt_with_seed_retry]
    K --> L[build_prompt]
    L --> M{完整 Prompt round-trip 是否一致}
    M -->|是| N[返回原始 Prompt]
    M -->|否| O{前缀加 seed 是否稳定且后缀非空}
    O -->|是| P[_repair_token_segment 修补后缀]
    O -->|否| Q[PromptRoundTripError 触发已有 seed 重试]
    Q --> K
    P --> R[RequestPlan 附带修补记录]
    N --> R
    R --> S[simulate_theory]
    S --> T[full / requests / analysis / manifest 落盘]
```

`run_scenario()` 在需要准备数据时调用 `prepare_scenario()`，因此会使用同一套修补逻辑；复用已生成的产物时不会自动修补旧文件。`inspect_scenario()` 只做理论规划，不加载 tokenizer、不生成文本，也就不会验证或修补 Unicode 内容。

## 5. generation.py 新增函数

### 5.1 `_round_trip_tokens()`：统一校验标准

核心检查为：

```python
text = tokenizer.decode(tokens, skip_special_tokens=False)
stable = tokenizer.encode(text, add_special_tokens=False) == list(tokens)
```

返回解码文本和是否稳定两个结果。不能直接检查“文本是否包含 `U+FFFD`”来判错，因为原始语料可能合法地包含这个字符；如果它能够原样编码还原，就应该保留。

### 5.2 `_boundary_repair_candidates()`：惰性构造候选

参数包括待修补片段 `body` 和候选安全 token `safe_ids`。生成规则为：

1. 对安全 token 去重，最多使用前 4 个。
2. 总替换量 `removed` 从 1 开始增加，最大不超过片段长度和 32。
3. 同一替换量下先尝试仅替换尾部，再尝试仅替换头部，然后尝试头尾组合。
4. 每个候选将头部和尾部被移除的 token，用同数量、同一种安全 token 补回。

```text
候选 = 安全 token × head + body 中间保留部分 + 安全 token × tail
head + tail = removed
候选长度 = 原片段长度
```

必须支持头部修补：较短前缀的尾部被替换后，后一个片段的起点可能留下原 Unicode 字符的续接字节。

候选通过生成器按需产生；上层最多消费 64 个。**32 是候选生成的最大边缘窗口，64 是实际尝试上限；在某些安全 token 数量下，预算耗尽前不一定能枚举到替换 32 个 token 的候选。**

### 5.3 `_repair_token_segment()`：冻结上下文后修补

主要参数：

| 参数 | 含义 |
| --- | --- |
| `frozen_prefix` | 不允许修改的前置 token；可能是已验证的母版切片，也可能是公共前缀加 seed |
| `segment` | 本次允许修补的片段 |
| `safe_ids` | 由既有安全 token 发现逻辑提供的候选 |
| `region` | 审计标识，例如 `canonical:group-0` 或 `suffix` |

每个候选都校验 `frozen_prefix + candidate` 的完整 round-trip，而不是只校验候选片段。安全 token 在单独编码时稳定，不代表放进任意上下文后一定稳定，因此不能跳过这一步。

首个通过校验的候选返回：修补后的 token、完整解码文本、审计记录。64 个候选均失败时抛出 `ArtifactValidationError`，包含区域、边界、次数和窗口信息；不会静默输出错误文本。

### 5.4 `_repair_canonical_boundaries()`：统一修补 Group 母版

将输入边界与母版完整长度合并、去重、排序，再逐个处理。边界必须位于母版范围内，零长度边界直接跳过。

```text
previous = 0
依次处理 boundary：
  检查 master[:boundary]
  如果不稳定：
    冻结 master[:previous]
    只修补 master[previous:boundary]
    等长写回母版
  previous = boundary
```

例如组内实际使用长度为 `[128, 256, 512]`：修补 256 时不能改动前 128 个 token；修补 512 时不能改动前 256 个 token。后续请求始终读取同一份修补后的母版，因此较短请求和较长请求的公共部分保持一致。

## 6. 原有函数的接入变化

### 6.1 `build_canonical_prefixes()`

新增可选的关键字参数 `prefix_lengths` 和 `safe_ids`：前者提供每组实际使用的截断点，后者复用准备阶段已选出的安全 token。

每组构造顺序调整为：

1. 按既有方式选择、旋转语料，生成至少覆盖组内最大前缀长度和首 block 的母版。
2. 对实际截断点、首 block 边界和完整母版进行统一检查与修补。
3. 使用修补后的首 block 判断是否与之前的 Group 冲突。
4. 冲突时继续尝试其他语料旋转；全部冲突时沿用既有确定性 Group 标记兜底。
5. 标记兜底产生的母版也必须修补，再检查首 block 唯一性；仍冲突则失败。
6. 使用最终 token 序列计算母版 SHA-256，并保存修补记录。

必须在修补后检查首 block：原本不同的内容有可能因为边缘替换变得相同，不能沿用修补前的检查结果。

### 6.2 `build_prompt()`

正常路径仍然先构造完整 Prompt，并执行已有的完整 token ID 校验。只有不一致时才进入异常分流：

| 情况 | 处理 |
| --- | --- |
| 完整序列稳定 | 原样返回，不调用后缀修补 |
| 后缀非空，公共前缀加 seed 稳定 | 冻结公共前缀加 seed，修补后缀，保持当前 seed |
| 后缀为空，或公共前缀加 seed 不稳定 | 抛出 `PromptRoundTripError`，由外层换 seed 重试 |
| 后缀修补预算耗尽 | 抛出 `ArtifactValidationError`，结束当前准备流程 |

函数原有的四项返回值不变。新增可选 `boundary_repairs` 列表作为审计记录收集器，避免改变调用方解包方式。

### 6.3 `pipeline.py` 的编排

- `prepare_scenario()`：按 Group 收集所有实际前缀长度并去重；先发现安全 token，再构造和修补母版。
- `_build_prompt_with_seed_retry()`：将安全 token 和审计收集器传给 `build_prompt()`，保留原有最多 64 次 seed 尝试。
- `_generate_request_plans()`：继承当前请求前缀覆盖到的母版修补记录，再接收后缀修补记录，计算后缀填充数量。
- `_build_prepared_manifest()`：将每组母版修补记录写入 manifest 的 `groups` 对应项。

两种“64 次”属于不同层级：一个限制片段修补候选，一个限制原有 seed 尝试。后缀修补失败的异常不会被当作 seed 拼接失败而继续重试。

warmup 请求使用同一份修补后的 Group 母版，按既有方式为每个 Group、每个 DP 生成预热请求；预热没有自然后缀，若母版与 seed 拼接不稳定，则使用原有 seed 重试。

## 7. 数据结构与落盘字段

### 7.1 新增的数据结构字段

| 数据结构 | 字段 | 含义 |
| --- | --- | --- |
| `CanonicalPrefix` | `boundary_repairs` | 整个 Group 母版的修补记录，默认空元组 |
| `RequestPlan` | `boundary_repairs` | 当前请求涉及的公共前缀和后缀修补记录，默认空元组 |
| `RequestPlan` | `suffix_padding_tokens` | 后缀中替换为安全 token 的数量，默认 0 |

`RequestPlan.to_dict()` 在记录为空或数量为 0 时省略对应新字段，避免正常请求出现多余审计字段。manifest 也只为发生修补的 Group 增加记录。

### 7.2 单条修补记录

下面是 ByteTokenizer 示例的后缀修补记录：固定部分占 2 个 token，后缀为 `A` 加 emoji 的前 3 个字节。修补后为 `A` 加 3 个安全空格 token。

```json
{
  "region": "suffix",
  "start_token": 2,
  "end_token": 6,
  "removed_head_tokens": 0,
  "removed_tail_tokens": 3,
  "padding_tokens": 3,
  "padding_token_id": 32,
  "attempts": 6
}
```

此例按只有一个候选安全 token 计算第 6 次成功；使用多个安全 token 时，尝试次数会变化。`padding_token_id=32` 仅对这里的 ByteTokenizer 表示空格，不能套用到真实模型。

| 字段 | 解释 |
| --- | --- |
| `region` | `suffix` 表示后缀；`canonical:<Group 名称>` 表示母版 |
| `start_token` | 本次可修补片段的起始 token 下标，从 0 开始 |
| `end_token` | 片段终止下标，不包含该位置；记录的是可修补片段范围，不是所有实际替换位置 |
| `removed_head_tokens` | 片段头部被替换的原始 token 数 |
| `removed_tail_tokens` | 片段尾部被替换的原始 token 数 |
| `padding_tokens` | 等长补入的安全 token 数，等于头尾替换量之和 |
| `padding_token_id` | 该次候选实际使用的安全 token ID |
| `attempts` | 该次片段修补成功前累计检查的候选数，从 1 开始 |

### 7.3 产物位置与统计口径

```text
<output_dir>/result/
  <run_id>.requests.jsonl   # 推理请求，维持原有最小字段格式
  <run_id>.full.jsonl       # 请求级审计，按需增加修补记录与后缀填充量
  <run_id>.manifest.json    # groups.<组名>.boundary_repairs 记录组母版修补
  <run_id>.analysis.json    # 理论/实际命中率等汇总，未新增专用修补汇总项
```

完整请求现在按以下方式核算长度：

```text
actual_input_tokens
  = shared_prefix_tokens
  + seed_tokens
  + natural_suffix_tokens
  + suffix_padding_tokens（字段不存在时按 0 计算）
```

`natural_suffix_tokens` 仅统计后缀中保留下来的语料 token，不再把安全填充算作自然语料。公共前缀中的替换仍然属于 `shared_prefix_tokens`，不计入后缀填充。

原来的 `gsm_indices`、`gsm_hashes` 表示语料来源，修补后继续保留；它们不表示最终文本每个 token 都逐字来自原语料，内容变更应结合修补记录判断。依赖旧“三项相加”公式的下游审计脚本需要加上可选后缀填充量。

## 8. 为什么保持理论命中率

既有理论模拟主要依赖：请求顺序、输入长度、共享前缀长度、Group、DP 和缓存水位。此次修补不改变这些已求解参数。

对同一个 Group 的两个请求，设前缀长度分别为 `L1`、`L2`，统一母版为 `M`，仍满足：

```text
prefix_1 = M[:L1]
prefix_2 = M[:L2]
prefix_1[:min(L1, L2)] = prefix_2[:min(L1, L2)]
```

同时，每次边缘替换保持 token 数不变，后缀修补保持 seed 不变，修补后的不同 Group 首 block 仍需通过唯一性检查。因而现有规划的水位与理论命中 token 数保持原有语义；不会通过缩短前缀来掩盖 Unicode 失败。

端到端回归测试还会对实际生成的 token 序列模拟按 DP 分离的前缀 block 缓存，逐条核对命中量，避免只验证长度而漏掉共享内容问题。

这不构成真实服务命中率必然等于理论值的保证。服务 tokenizer、block size、DP 路由、缓存淘汰和并发行为等原有运行条件仍需一致；本次修补没有消除这些外部差异。

## 9. 复杂度与性能边界

### 9.1 正常路径的开销

后缀正常时继续使用原有完整 Prompt 校验，不进行候选搜索。公共前缀新增了各实际截断点的检查，所以即使最终没有修补，也可能产生额外编码耗时。

设组 `g` 的已去重边界集合为 `B_g`，`E(L)` 为长度为 `L` 的序列完成一次 decode/encode 检查的成本。新增母版边界检查的主要成本近似为：

```text
Σ_g Σ_b∈B_g [E(b) + O(b)]
```

这里的 `O(b)` 包含切片等 token 列表操作。同一 Group 相同前缀长度只检查一次；不同截断点仍会检查其完整前置内容，并不是只检查新增 token。

### 9.2 异常修补的开销

单次失败片段最多检查 `A=64` 个候选。对于完整上下文长度 `L`，主要成本上界可写为：

```text
O(A × [E(L) + L])，其中 A ≤ 64
```

如果近似认为编码和解码成本与长度线性相关，则是带固定尝试上限的线性长度开销。候选采用惰性迭代，不同时保存整个搜索空间；token 列表和文本仍需要与上下文长度相关的临时内存。

64 是每个修补点的预算，多个 Group、多个截断点、多个请求会累加。不能把它理解成“整个数据集最多编码 64 次”，也不能据此宣称任意规模场景都没有性能损失。

此次没有重新引入 beam 枚举或后续请求扫描，之前前缀求解器的优化仍然保留。评估整体 `prepare` 性能时，应分别测量规划、母版检查、seed 生成和逐请求构造；`inspect` 不执行这里的文本修补。

## 10. 错误处理与日志

| 情况 | 行为 |
| --- | --- |
| 母版边界超出有效范围 | 抛出 `ArtifactValidationError` |
| 安全 token 不足 | 由既有安全 token 发现逻辑抛出错误 |
| 固定前缀加 seed 不稳定 | 抛出 `PromptRoundTripError`，触发既有 seed 重试 |
| 片段修补预算耗尽 | 抛出 `ArtifactValidationError`，不降低长度或放宽一致性检查 |
| 修补及标记兜底后仍跨组首 block 冲突 | 抛出 `ArtifactValidationError` |

新增的成功修补日志为 INFO，示意如下：

```text
[gen] boundary repair region=suffix start=2 end=6 removed_head=0 removed_tail=3 padding=3 attempts=6
```

该日志用于快速定位修补区域；完整母版摘要日志还会记录修补次数。日志沿用插件原有 logger 与 CLI 日志处理器，新增函数没有另建 handler，也没有使用 `print()` 输出内容。

按当前 CLI 执行方式，准备流程日志进入 `<output_dir>/log/<run_id>.prepare.log`；`run` 中触发的准备过程进入 `<output_dir>/log/<run_id>.run.log`。直接在 Python 中调用函数时，日志去向由调用方配置决定。

## 11. 回归测试设计

`tests/test_unicode_boundaries.py` 使用可确定复现 UTF-8 截断的 ByteTokenizer，避免依赖网络、真实模型下载和推理服务。

| 测试方法 | 主要验证点 |
| --- | --- |
| `test_suffix_repair_preserves_fixed_prefix_seed_and_length` | emoji、中文截断可以修复，公共前缀、seed、总长度及来源信息保持正确 |
| `test_normal_and_literal_replacement_character_are_not_modified` | 正常文本和合法 `U+FFFD` 不触发修补 |
| `test_bad_suffix_is_repaired_before_regenerating_seed` | 固定后缀错误优先修补，当前 seed 不被替换 |
| `test_intermediate_canonical_cut_and_following_continuation_are_repaired` | 母版中间切片与后续孤立续接字节都能处理，较短前缀保持冻结 |
| `test_repair_does_not_introduce_a_group_first_block_collision` | 多组首 block 修补后仍然不同 |
| `test_repair_has_a_fixed_attempt_budget` | 持续失败时最多检查 64 个候选 |
| `test_prepare_keeps_the_planned_hits_and_shared_structure` | cold/warmup、多 DP、产物校验、seed 唯一、共享结构、真实 token block 命中与计划一致 |

在仓库根目录可执行：

```bash
PYTHONPATH=plugins/prefix_cache python -m unittest discover \
  -s plugins/prefix_cache/tests -p test_unicode_boundaries.py -v
```

需要使用完整插件的覆盖率报告时，按当前仓库贡献规范执行：

```bash
python3 tests/run_tests.py plugins/prefix_cache/tests \
  --source-dirs plugins/prefix_cache/ais_bench_prefix_cache \
  --output test_reports/prefix_cache
```

本文编写时在 `conda ais_bench` 环境（Python 3.10.20）执行上述定向测试：7 个测试全部通过，unittest 报告用时 0.110 秒。该用时是测试执行时间，不代表真实模型 tokenizer 或大规模数据集的准备耗时。

定向测试通过与完整覆盖率达标是不同的验收项，不应将定向测试结果当作完整 CI 结论。

## 12. 维护与兼容性注意事项

1. 修补使用实际 tokenizer 的编码结果，不应改为按字符数估算 token 长度。
2. 母版修补必须保持 Group 统一和截断点升序冻结，不能改成每条请求独立修改公共前缀。
3. 安全 token 只是候选，必须保留完整上下文的 ID 一致性校验。
4. 现有预算只提供有界修补，不保证所有 tokenizer、所有归一化规则都能成功；内部 token 不稳定或需要更大范围改写时，应明确失败。
5. 修补会改变少量自然文本，因此新增审计字段；schema_version 仍为既有值，下游应按可选字段处理。
6. 重新生成后，母版 SHA-256、请求内容和工件摘要可能改变；旧产物不会被自动重写。
7. 理论求解不变不等于准备耗时完全不变，性能评估需要包含新增的母版边界检查与异常候选校验。
