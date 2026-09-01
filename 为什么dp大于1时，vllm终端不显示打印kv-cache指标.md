结论:vLLM 在 DP=2 时故意禁用了终端上的 10s 统计日志,和跑分本身无关
     
  完整链路

  1. 你把 scenario.json 的 dp_size 改成 2,对应启动参数 --data-parallel-size 2。vLLM 0.19 的 serve 逻辑(entrypoints/cli/serve.py:87-103):没显式传 --api-server-count 时,默认 api_server_count = data_parallel_size 
     = 2,所以进程列表里出现了 VLLM::APIServer_0 和 VLLM::APIServer_1 两个 API server(单 DP 时只有 1 个)。
  2. 每个 API server 的 AsyncLLM 以 client_count=2 构造 StatLoggerManager,而 /vllm-workspace/vllm/vllm/v1/metrics/loggers.py:1261-1265 里写死了:

  if enable_default_loggers and logger.isEnabledFor(logging.INFO):
      if client_count > 1:
          logger.warning(
              "AsyncLLM created with api_server_count more than 1; "
              "disabling stats logging to avoid incomplete stats."
          )
      else:
          ... # 只有 client_count == 1 才创建 LoggingStatLogger

  3. 那个"每 10s 打一行"的机制本身还在跑(entrypoints/openai/server_utils.py:446-453 的 lifespan 定时任务 → engine_client.do_log_stats() → logger_manager.log()),但 client_count > 1 时 manager 里只注册了 
     PrometheusStatLogger,默认的 LoggingStatLogger(负责输出 Engine 000: Avg prompt throughput: ..., GPU KV cache usage: x.x%, Prefix cache hit rate: x.x%)根本没被创建——所以终端上什么都看不到。

  为什么这么设计

  每个 API server 只能拿到自己那一路 engine 的统计,直接打印会打出"不完整"的统计(只有 DP0 或只有 DP1 的一半数据),上游 vLLM 选择直接禁用而不是打半截数据。单 DP 时 client_count=1,走 else 分支正常创建
  logger,这就是"以前单卡单 DP 会打印"的原因。

  佐证

  - 你启动 vllm serve 的那个终端(pts/10)往上翻,启动阶段应该能看到:
    - Defaulting api_server_count to data_parallel_size (2)(serve.py:102)
    - 两条 AsyncLLM created with api_server_count more than 1; disabling stats logging to avoid incomplete stats.(两个 API server 各打一次)
  - 请求确实打到了两个引擎,不是流量没到:analysis.json 里 actual.by_dp 有 rank 0/1 各自的 queries/hits(各 10240 查询 token),PrometheusStatLogger 不受这个禁用影响,/metrics 里
    vllm:prefix_cache_hits_total{engine="0"/"1"} 照常更新——插件抓的正是这个,所以跑分结果完全正常。

<img width="1390" height="189" alt="image" src="https://github.com/user-attachments/assets/5dc12a5b-a721-4364-a77e-41194b5aa1d0" />

  另外提一句:即使单 DP,LoggingStatLogger.log() 在引擎空闲超过一个统计周期时会把行降级到 debug(loggers.py:217 的 engine_is_idle 门控),所以"空闲时不打日志"是正常行为,别误判成异常。