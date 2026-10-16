# Prefix Cache 优化代码说明

## 1. 文档目的

本文说明 Prefix Cache 插件近期针对大规模场景所做的性能、命中率轨迹、流程复用和日志可读性优化。重点回答以下问题：

- 旧算法为什么在请求数和输入长度增大后变慢；
- `inspect` 与 `prepare` 现在如何复用同一套规划逻辑；
- warmup、较小 cold 场景和大规模 cold 场景分别采用什么求解策略；
- 如何避免“前面命中率过高、后面故意缩短前缀”的波动；
- 如何保证优化后的结果仍满足目标命中率和 Prefix Cache 语义；
- 后续维护时应重点关注哪些函数、结果字段和测试。

相关核心文件：

- [`ais_bench_prefix_cache/generation.py`](ais_bench_prefix_cache/generation.py)：前缀长度求解、理论命中率模拟、请求内容生成。
- [`ais_bench_prefix_cache/pipeline.py`](ais_bench_prefix_cache/pipeline.py)：`inspect`、`prepare`、`run` 共用的场景规划和产物流程。

## 2. 优化背景

### 2.1 旧 cold 求解器的性能瓶颈

旧实现使用 beam search 为每条请求枚举可用的前缀 block 数。设：

- `N`：请求数；
- `B`：beam 宽度；
- `C`：单条请求平均可选前缀 block 数。

旧流程大致如下：

```text
遍历 N 条请求
  遍历最多 B 个 beam 状态
    枚举 0..cap 的前缀候选
      扫描后续请求，估算剩余最大命中量
```

最内层的“扫描后续请求”再次引入了一个接近 `N` 的循环，因此总体复杂度近似为 `O(N² × B × C)`。旧缓存使用 `(start, 完整 lane 水位元组)` 作为键，不同候选产生的完整水位组合几乎都不同，缓存命中率很低，无法有效消除重复计算。

在 1818 条请求、6 个 Prefix Group、`block_size=128`、输入长度达到数万至十几万 token 的场景中，候选 block 总量超过百万。该规模下，旧求解器会长时间占用单核 CPU，而 tokenizer、数据生成和理论模拟本身并不是主要耗时点。

### 2.2 优化目标

本次修改同时处理四类问题：

1. 大规模 cold 场景不能继续完整枚举 beam 状态和前缀候选。
2. 较小 cold 场景仍需保留较精细的搜索能力，但要消除重复的未来容量扫描。
3. 前缀命中率应随请求发送平缓增长并趋近目标，不能先明显超过目标再依靠后续短前缀拉低。
4. `inspect` 和 `prepare` 必须使用同一套规划结果，避免两条命令的理论结果不一致。

## 3. 优化后的整体数据流

```mermaid
flowchart TD
    A[读取 scenario.json] --> B[校验并补齐配置]
    B --> C[_plan_request_shape]
    C --> C1[生成输入/输出长度]
    C1 --> C2[分配 Prefix Group 和 DP]
    C2 --> C3[确定请求发送顺序]
    C3 --> C4[solve_prefix_lengths]
    C4 --> D{执行命令}
    D -->|inspect| E[直接输出规划、可达范围和理论结果]
    D -->|prepare| F[加载 corpus 和 tokenizer]
    F --> G[生成 canonical prefix、唯一 seed 和自然后缀]
    G --> H[构造 requests.jsonl 和 manifest.json]
    H --> I[用 simulate_theory 复核理论命中率]
    I --> J[供 run 调用 AISBench 执行请求]
```

关键变化是 [`pipeline.py`](ais_bench_prefix_cache/pipeline.py) 中新增并复用 `_plan_request_shape`：

- `inspect_scenario` 只进行长度、分组、顺序和前缀求解，不加载语料，也不生成 prompt；
- `prepare_scenario` 先调用相同规划函数，再继续生成实际数据集和落盘产物；
- 两者得到的前缀长度、理论命中率、可达范围和调度策略来自同一个实现。

因此，求解器性能优化会同时缩短 `inspect` 和 `prepare` 的规划时间；`inspect` 还会额外省去 tokenizer、语料和 prompt 构造成本。

## 4. 前缀长度求解总流程

入口函数是 [`generation.py`](ais_bench_prefix_cache/generation.py) 中的 `solve_prefix_lengths`。

### 4.1 计算每条请求的容量上限

每条请求可使用的共享前缀 block 上限为：

```text
cap_i = max(0, floor((input_length_i - minimum_non_shared_tokens) / block_size))
```

这里的 `minimum_non_shared_tokens` 用于给唯一 seed 和自然后缀保留空间。新实现只保存整数容量 `cap_i`，不会预先为每条请求构造 `0..cap_i` 的巨大候选列表。

### 4.2 先确定可达范围，再求解目标

求解器首先计算：

- 全部前缀为 0 时的最小命中率；
- 全部前缀取容量上限时的最大命中率；
- 用户目标命中率对应的目标 hit token 数；
- 受 `block_size` 约束后，离目标最近的可达 hit token 数。

`_nearest_reachable_hit_units` 负责把目标转换为 block 对齐的命中单位。若用户目标超出可达范围，求解结果会记录调整原因，而不是假装能够达到目标。

### 4.3 根据场景选择求解路径

`_target_prefix_schedule` 按运行模式和场景规模选择算法：

| 场景 | 采用的主要函数 | 策略名称 | 设计目的 |
| --- | --- | --- | --- |
| warmup | `_balanced_warmup_prefixes` | `target_convergent` | 平滑分配累计命中量，最终收敛到目标 |
| 较小 cold | `_target_convergent_cold_prefixes` | `target_convergent` | 使用有限 beam search 精细搜索 |
| 大规模 cold | `_scalable_cold_prefixes` | `scalable_lane_convergent` | 按 lane 分配命中量，避免候选枚举 |
| 平滑求解不适用 | `_exact_fallback_prefixes` | `exact_lane_fallback` | 优先保证最终理论命中量正确 |

较小 cold 与大规模 cold 的判断依据是预计状态转移数：

```text
estimated_transitions = beam_width × Σ(cap_i + 1)
```

当前阈值为 2,000,000。超过阈值时直接进入可扩展求解路径，避免先尝试一个注定昂贵的 beam search。

## 5. warmup 模式的平缓命中率策略

`_balanced_warmup_prefixes` 不再优先把大量共享前缀集中给前几条请求，而是按照“累计输入 token 占总输入 token 的比例”计算当前阶段理想的累计命中量。

每处理一条请求时，算法同时考虑：

- 当前累计输入对应的理想累计命中量；
- 当前请求可提供的最大前缀容量；
- 剩余请求仍可提供的命中容量；
- 为保证最终准确命中目标，本次必须分配的最小值和允许分配的最大值。

最终会在合法区间内选择最接近理想累计曲线的值。这样具有两个效果：

1. 前几条请求不会过早消耗大量命中预算；
2. 后续不需要故意缩短前缀来把整体命中率拉回目标。

最终命中 token 总量仍严格等于 block 对齐后的目标值。

## 6. 较小 cold 场景：按 lane 优化的 beam search

cold 模式下，一条请求能命中的前缀长度取决于同一缓存 lane 之前已经建立的最高水位。lane 由 `(Prefix Group, DP rank)` 唯一确定。

### 6.1 lane 映射

`_cold_beam_lane_layout` 将请求映射到紧凑的 lane 下标，并维护每个 lane 的缓存水位。不同 Group 或不同 DP 的缓存水位互不影响。

### 6.2 可复用的未来容量计算

`_ColdFutureCapacity` 将旧的完整水位元组缓存拆成 lane 级缓存：

```text
(start, lane, watermark) -> 该 lane 从 start 开始的未来最大命中量
```

当 beam search 只修改当前 lane 的水位时，其他 lane 的未来贡献是常量，不必为每个前缀候选重新扫描全部剩余请求。这使缓存键的取值空间显著缩小，缓存命中率也更高。

### 6.3 beam 状态推进与裁剪

- `_advance_cold_beam`：扩展当前请求可能产生的新状态；
- `_prune_cold_beam`：按确定性顺序保留前 `beam_width` 个状态；
- `_target_convergent_cold_prefixes`：组织完整搜索过程。

beam 目标按以下顺序评价：

1. 累计命中率超过目标曲线的最大幅度；
2. 所有阶段累计超调之和；
3. 累计命中率下降幅度；
4. 最终命中量与目标的距离。

这意味着搜索器不仅追求最终数字正确，还会主动避免“早期冲高、后期回落”。

## 7. 大规模 cold 场景：可扩展 lane 求解

当预计 beam 状态转移数超过阈值时，`_scalable_cold_prefixes` 使用按 lane 分解的求解方式。

### 7.1 构建 lane 布局

`_cold_lane_layout` 收集每个 lane 的：

- 请求下标；
- 每条请求的前缀容量；
- 输入 token 权重；
- 该 lane 可贡献的最大命中单位。

该策略要求 lane 内请求的输入长度和容量按发送顺序非递减，这与“短请求到长请求逐步建立 Cache”的场景设计一致。若条件不满足，则不强行使用该算法，而是进入后备求解路径。

### 7.2 按容量比例分配目标命中量

`_allocate_cold_hit_units` 和 `_capped_proportional_units` 执行带容量上限的比例分配：

1. 先在不同 lane 之间分配总目标；
2. 再在同一 lane 的请求之间分配；
3. 保证 lane 内目标命中单位单调不减；
4. 处理整数余数，确保最终总和精确等于目标。

分配过程以线性扫描为主，并包含有限的排序与余数放置，不再枚举 `0..cap_i` 的全部候选，也不维护数百个 beam 状态。

### 7.3 从命中目标反推前缀水位

`_cold_prefixes_from_hits` 将请求的目标命中量转换为实际前缀长度。cold 模式中，请求 `i` 的命中依赖前一条同 lane 请求已经建立的水位，因此算法会将后继请求需要的命中水位前移到当前请求建立。

简化示例：某 lane 的目标命中 block 为 `[0, 2, 4]`，可构造的前缀水位为 `[2, 4, 4]`：

```text
请求 1 建立 2 blocks，实际命中 0 blocks
请求 2 命中 2 blocks，并建立 4 blocks
请求 3 命中 4 blocks
```

这样既遵守 cold cache 的建立顺序，又能使命中量平缓增加。

### 7.4 复杂度变化

旧算法的主要代价近似为：

```text
O(N² × beam_width × average_cap)
```

大规模新路径不再执行 beam 候选枚举，主要工作变成：

- 一次请求/lane 布局扫描；
- 带容量上限的比例分配；
- 一次前缀水位回填；
- 一次统一理论模拟。

因此整体接近线性扫描，外加分配过程中的有限排序。实际提升倍数与请求数、输入长度和 block 数有关；请求越多、`cap_i` 越大，收益越明显。对于原先 1818 条长请求的场景，新路径会直接跳过数亿次候选求值以及候选中的剩余请求扫描。

## 8. 正确性校验与后备机制

性能优化没有绕过原有理论语义。所有路径生成前缀长度后，都会进入统一校验：

1. `_validated_prefix_theory` 调用生产逻辑使用的 `simulate_theory`；
2. 检查每条前缀是否超过该请求容量；
3. 检查模拟得到的 hit token 总量是否等于选定目标；
4. 不一致时抛出 `ArtifactValidationError`，禁止继续生成不可信产物。

`_trajectory_diagnostics` 还会检查累计命中率轨迹：

- 是否出现累计命中率下降；
- 是否明显超过目标曲线；
- 当前策略是否只能做到 best effort。

`_assemble_solve_result` 统一生成以下诊断信息：

- `requested_target_hit_rate`：用户配置的目标；
- `effective_target_hit_rate`：结合可达范围后的有效目标；
- `reachable_min` / `reachable_max`：当前场景理论可达范围；
- `adjusted` / `reason`：目标是否被调整及原因；
- `strategy`：实际使用的求解策略；
- `trajectory_status` / `trajectory_issues`：命中率轨迹状态及问题。

如果平滑策略因请求顺序或容量结构无法使用，求解器会回退到 `_exact_fallback_prefixes`。回退的优先级是保证最终理论命中量正确，同时明确标记策略和轨迹状态，避免静默改变结果。

## 9. `inspect` 与 `prepare` 的流程优化

[`pipeline.py`](ais_bench_prefix_cache/pipeline.py) 中的关键职责如下：

- `_apply_group_length_overrides`：应用每个 Prefix Group 的长度覆盖配置；
- `_plan_request_shape`：统一完成长度生成、分组、排序、DP 路由和前缀求解；
- `inspect_scenario`：复用规划结果并展示理论信息，不创建实际 prompt；
- `prepare_scenario`：复用规划结果，再生成 canonical prefix、seed、自然后缀和落盘文件。

优化后，两条命令的关系可理解为：

```text
inspect = 场景规划 + 理论检查
prepare = 场景规划 + 数据构造 + 产物落盘 + 理论复核
```

因此：

- 修复规划算法即可同时改善 `inspect` 和 `prepare`；
- `inspect` 的结果可以提前发现目标不可达、轨迹异常或分组配置问题；
- `prepare` 不会使用另一套算法重新猜测前缀长度。

## 10. 代码复杂度拆分

为降低维护难度和静态检查告警，大函数被拆分为职责单一的辅助函数。典型变化如下：

| 原高复杂度区域 | 拆分后的职责 |
| --- | --- |
| cold beam 的 lane、未来容量、状态推进、裁剪混在一个函数中 | `_cold_beam_lane_layout`、`_ColdFutureCapacity`、`_advance_cold_beam`、`_prune_cold_beam` |
| 大规模 cold 的布局、分配、回填混在一个函数中 | `_cold_lane_layout`、`_allocate_cold_hit_units`、`_cold_prefixes_from_hits` |
| `solve_prefix_lengths` 同时负责边界、选路、校验和结果拼装 | `_nearest_reachable_hit_units`、`_target_prefix_schedule`、`_validated_prefix_theory`、`_assemble_solve_result` |
| `prepare_scenario` 同时负责规划和数据生成 | `_plan_request_shape` 与后续实际 prompt 构造分离 |

该拆分不改变插件对外命令和整体框架，只把内部计算步骤显式化，便于单元测试和问题定位。

## 11. 日志优化

近期新增的关键流程日志统一使用 `logger.info`。相邻的多条 `logger.info` 已合并为单条日志调用，避免同一个阶段连续刷出多行碎片信息。

日志内容仍会保留排查所需的关键变量，例如：

- 请求数、Group 数、DP 数；
- 目标命中率和有效目标；
- 可达最小值、最大值；
- 预计 beam 状态转移数；
- 最终采用的求解策略；
- 理论 hit token、input token 和命中率；
- 轨迹状态和调整原因。

这项修改只影响日志组织方式，不改变日志级别、算法分支或产物内容。

## 12. 验证情况

本轮优化已通过以下验证：

- `generation.py` 和 `pipeline.py` 的类型检查；
- Prefix Cache 核心与 pipeline 相关测试；
- 插件完整测试集：184 个测试通过，1 个与 Windows 平台缺少 Unix `fcntl` 有关的用例被排除；
- 静态复杂度问题已通过函数拆分处理；
- 新增日志经语法树扫描，不存在相邻连续的 `logger.info` 调用。

后续修改求解算法时，至少应覆盖以下回归场景：

1. warmup 单 Group 和多 Group；
2. cold 单 DP 和多 DP；
3. lane 内短请求到长请求排序；
4. 小场景 beam 路径和大场景 scalable 路径；
5. 目标低于可达下限、位于可达范围、超过可达上限；
6. block 对齐导致无法精确命中用户目标；
7. `inspect` 与 `prepare` 的规划结果一致；
8. 最终理论模拟命中量严格等于求解器选定目标。

## 13. 关键函数索引

| 文件 | 函数或类 | 作用 |
| --- | --- | --- |
| `generation.py` | `solve_prefix_lengths` | 前缀长度求解总入口 |
| `generation.py` | `_target_prefix_schedule` | 根据模式和规模选择求解策略 |
| `generation.py` | `_balanced_warmup_prefixes` | warmup 模式平滑分配命中量 |
| `generation.py` | `_target_convergent_cold_prefixes` | 较小 cold 场景的有限 beam search |
| `generation.py` | `_ColdFutureCapacity` | 缓存 lane 级未来最大命中容量 |
| `generation.py` | `_scalable_cold_prefixes` | 大规模 cold 场景的可扩展求解入口 |
| `generation.py` | `_cold_lane_layout` | 构建 Group/DP 独立 lane 布局 |
| `generation.py` | `_allocate_cold_hit_units` | 在 lane 和请求间分配目标命中单位 |
| `generation.py` | `_cold_prefixes_from_hits` | 将命中目标转换为 cold 前缀水位 |
| `generation.py` | `_validated_prefix_theory` | 使用统一模拟器复核前缀结果 |
| `generation.py` | `_trajectory_diagnostics` | 检查累计命中率轨迹 |
| `pipeline.py` | `_plan_request_shape` | `inspect`/`prepare` 共用的无语料规划流程 |
| `pipeline.py` | `inspect_scenario` | 展示场景规划和理论检查结果 |
| `pipeline.py` | `prepare_scenario` | 生成实际数据集、Manifest 和相关产物 |

## 14. 维护注意事项

- 不要绕过 `simulate_theory` 直接相信求解器内部计数；最终结果必须由统一模拟器复核。
- 调整 `block_size`、seed 占用或最小非共享长度时，要重新评估可达命中率范围。
- 修改 cold 请求顺序时，要确认同一 lane 内是否仍满足短到长、容量非递减；否则 scalable 路径可能转入后备策略。
- 调整 beam 阈值时，应同时考虑请求数、平均 `cap` 和内存消耗，不能只看请求数。
- 新增 Group 或 DP 路由策略时，必须保持 `(group, dp_rank)` 缓存水位相互独立。
- 新增日志时，同一阶段的相邻信息优先合并为一条结构清晰的 `logger.info`。

