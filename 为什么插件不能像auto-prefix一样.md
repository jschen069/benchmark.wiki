<html>
<body>
<!--StartFragment--><html><head></head><body><p>你的理解里有一个关键点需要纠正：Prefix Cache 插件的 <code dir="ltr">config.py</code> 不是类似 <code dir="ltr">aisbench_auto_tools_prefix/config.py</code> 的用户配置文件，而是“AISBench 配置构造器”。</p><p>因此不应该把它的所有内容直接复制进 <code dir="ltr">scenario.example.json</code>。实际上，Prefix Cache 插件已经完成了与 auto tools 类似的流程，只是采用了更安全、独立的实现方式。</p><h2>当前实际调用流程</h2><pre dir="ltr"><code>scenario.json
    │
    ├─ prepare：生成 requests/full/manifest/analysis
    │
    ├─ precheck/reset/warmup/baseline
    │
    ├─ config.py 根据 Scenario + Manifest 构造
    │      ├─ AISBench dataset 配置
    │      └─ AISBench model 配置
    │
    ├─ prefix_cache_perf.py 组装完整 AISBench 配置
    │
    ├─ 渲染成临时静态 config.py
    │
    └─ python -m ais_bench.benchmark.cli.main &lt;临时config.py&gt; --mode perf</code></pre><p>所以它确实调用了 AISBench 框架，并没有绕开 AISBench。</p><h2>1. 两个 <code dir="ltr">config.py</code> 的性质不同</h2><h3>auto tools 的 <code dir="ltr">config.py</code></h3><p><span data-prompt-link-label="config.py" data-prompt-link-href="C:\需求\prefix_cache\aisbench_auto_tools_prefix\config.py">[config.py](C:\\需求\\prefix_cache\\aisbench_auto_tools_prefix\\config.py)</span> 是用户配置文件，里面都是具体值：</p><pre dir="ltr"><code>MODEL_NAME = "ds"
MODEL_PATH = "/home/weights/model_weights"
HOST_IP = "..."
HOST_PORT = "8004"
OUTPUT_DIR = "./outputs/default"</code></pre><p>然后脚本把这些值通过字符串替换写入 <code dir="ltr">temp_api.py</code>。</p><h3>Prefix Cache 插件的 <code dir="ltr">config.py</code></h3><p><span data-prompt-link-label="config.py" data-prompt-link-href="C:\需求\prefix_cache\aisbench\benchmark\plugins\prefix_cache\ais_bench_prefix_cache\config.py">[config.py](C:\\需求\\prefix_cache\\aisbench\\benchmark\\plugins\\prefix_cache\\ais_bench_prefix_cache\\config.py)</span> 是代码，不是静态配置。主要提供：</p><pre dir="ltr"><code>build_dataset_config()
build_model_config()</code></pre><p>它负责把 Scenario 和 Manifest 转换成 AISBench 能理解的 Python 字典。</p><p>例如：</p><pre dir="ltr"><code>service = scenario.section("service")
tokenizer = scenario.section("tokenizer")

return dict(
    type=VLLMPrefixCacheAPI,
    path=tokenizer["path"],
    model=service["model"],
    inference_url=service["inference_url"],
    api_key=service.get("api_key", ""),
    ...
)</code></pre><p>因此 Scenario 才是插件真正面向用户的配置入口。</p><h2>2. auto tools 配置与 Scenario 的对应关系</h2><div><div><div>
auto tools 配置 | Prefix Cache Scenario 对应字段
-- | --
MODEL_NAME | service.model
MODEL_PATH | tokenizer.path
HOST_IP + HOST_PORT | service.inference_url
API_KEY | service.api_key
OUTPUT_DIR | aisbench.work_dir
DATASET_PATH | 不需要直接对应，数据统一落在 run.output_dir/result
DEFAULT_PERFORMANCE_TEST | 当前由插件 AISBench 配置控制，不单独暴露
POD_INFO | service.metrics_url、engine_label_map、dp_size
--output_len | requests.output_length
--data_num | requests.count
--input_len | requests.input_length
--repeat_rate | prefix_cache.target_hit_rate，但插件使用求解器构造，不是简单重复比例
--prefix_num | prefix_cache.groups.count
--seed | run.random_seed
--dp | service.dp_size
--prefix_test | prefix_cache.mode="warmup"
--length_mean/std/min/max | requests.input_length 的 distribution 配置

</div></div></div><p>这些没有进入 <code dir="ltr">scenario.example.json</code>。其中多数属于保证 Prefix Cache 测试语义的内部约束，不建议全部开放，例如：</p><ul><li>cold lane 顺序不能被普通 AISBench 并发调度破坏；</li><li>必须使用自定义 Inferencer 才能保持顺序；</li><li>必须使用自定义 API 才能指定 DP rank；</li><li><code dir="ltr">stream=True</code> 用于采集 TTFT、TPOT、ITL。</li></ul><p>如果你的真实要求是“让 retry、temperature、ignore_eos、stream、AISBench runner 等参数也可以由 Scenario 配置”，那么当前代码确实还没有完全实现，需要新增 Scenario 字段和严格校验。但这属于扩大用户配置接口，不是简单把插件 <code dir="ltr">config.py</code> 原样搬进 JSON。</p></body></html><!--EndFragment-->
</body>
</html>