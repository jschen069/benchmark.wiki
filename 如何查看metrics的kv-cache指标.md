<html>
<body>
<!--StartFragment--><html><head></head><body><p>好的，我直接给你指出来。缓存命中率的原始数据来自你上传的 <code>rootascen.txt</code> 文件中的以下行：</p>
<hr>
<h3>1. 前缀缓存查询总量（queries）—— 第 716~719 行</h3>
<pre><code># HELP vllm:prefix_cache_queries_total Prefix cache queries, in terms of number of queried tokens.
# TYPE vllm:prefix_cache_queries_total counter
vllm:prefix_cache_queries_total{engine="0",model_name="qwen3"} 10248.0
vllm:prefix_cache_queries_total{engine="1",model_name="qwen3"} 10248.0
</code></pre>
<ul>
<li><strong>dp0（engine="0"）</strong>：查询了 <strong>10248</strong> 个 token</li>
<li><strong>dp1（engine="1"）</strong>：查询了 <strong>10248</strong> 个 token</li>
</ul>
<hr>
<h3>2. 前缀缓存命中总量（hits）—— 第 720~723 行</h3>
<pre><code># HELP vllm:prefix_cache_hits_total Prefix cache hits, in terms of number of cached tokens.
# TYPE vllm:prefix_cache_hits_total counter
vllm:prefix_cache_hits_total{engine="0",model_name="qwen3"} 7296.0
vllm:prefix_cache_hits_total{engine="1",model_name="qwen3"} 7040.0
</code></pre>
<ul>
<li><strong>dp0（engine="0"）</strong>：命中了 <strong>7296</strong> 个 token</li>
<li><strong>dp1（engine="1"）</strong>：命中了 <strong>7040</strong> 个 token</li>
</ul>
<hr>
<h3>3. 额外佐证：按来源分类的 prompt tokens —— 第 752~753 行</h3>
<pre><code>vllm:prompt_tokens_by_source_total{engine="0",model_name="qwen3",source="local_cache_hit"} 7296.0
vllm:prompt_tokens_by_source_total{engine="1",model_name="qwen3",source="local_cache_hit"} 7040.0
</code></pre>
<p>这行用 <code>source="local_cache_hit"</code> 再次确认了本地缓存命中的 token 数与上面的 <code>prefix_cache_hits_total</code> 一致。</p>
<hr>
<h3>命中率计算方式</h3>
<p>命中率 = 命中数 / 查询数</p>

维度 | 查询数 (queries) | 命中数 (hits) | 命中率
-- | -- | -- | --
dp0（engine="0"） | 10248（第718行） | 7296（第722行） | 7296/10248 = 71.20%
dp1（engine="1"） | 10248（第719行） | 7040（第723行） | 7040/10248 = 68.70%
合计 | 20496 | 14336 | 69.94%


<hr>
<p>这些指标名都是 vLLM 官方的 Prometheus 指标，你可以在自己的服务器上通过 <code>curl -s http://localhost:8005/metrics | grep "prefix_cache"</code> 来实时查看这些值。</p>
</body></html><!--EndFragment-->
</body>
</html>