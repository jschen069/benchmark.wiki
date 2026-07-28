1、无预热情况
加入输入乱序prompt，每个promt的长度为10,15,8,7,20,5，为简单起算，默认block size为1。要求prefix cache的命中率为50%，默认第一条cache为0。那么如何设计每条共享前缀长度，保证最后cache命中率为50%，一般会有哪些经典算法分布？
<html>
<body>
<!--StartFragment--><html><head></head><body><h3>问题建模</h3>
<h4>已知条件</h4>
<ul>
<li>6 条 prompt，长度依次为 <code>[10, 15, 8, 7, 20, 5]</code>（乱序）</li>
<li>block_size = 1</li>
<li>目标命中率 = 50%</li>
<li>第一条 prompt 命中数强制为 0</li>
</ul>
<h4>核心计算</h4>
<pre><code>总 token 数 = 10 + 15 + 8 + 7 + 20 + 5 = 65
目标命中数 = 65 × 50% = 32.5 → 取整为 32 或 33（下面按 33 设计，命中率 ≈ 50.8%）
</code></pre>
<h4>关键约束（乱序 vs 升序的核心区别）</h4>
<p>在升序场景中，prompt 之间是<strong>嵌套前缀关系</strong>，所以 <code>L_i ≤ L_{i+1}</code>（单调递增）。但在<strong>乱序场景</strong>中，各 prompt 之间没有嵌套关系，因此：</p>
<ul>
<li><strong>无单调性约束</strong>：<code>L_i</code> 可以任意波动</li>
<li><strong>上限约束</strong>：第 i 条 prompt 的共享前缀长度 <code>L_i</code> ≤ 之前某条已缓存 prompt 的长度（即 <code>L_i ≤ max(len_j)</code>，其中 <code>j &lt; i</code>）</li>
<li><strong>第一条强制为 0</strong>：<code>L₁ = 0</code></li>
</ul>
<p>具体来说，每条 prompt 的上限为：</p>

Prompt | 长度 | 之前已缓存的 prompt 长度 | L_i 上限
-- | -- | -- | --
P1 | 10 | 无 | 0（强制）
P2 | 15 | {10} | ≤ 10
P3 | 8 | {10, 15} | ≤ 15
P4 | 7 | {10, 15, 8} | ≤ 15
P5 | 20 | {10, 15, 8, 7} | ≤ 15
P6 | 5 | {10, 15, 8, 7, 20} | ≤ 20


<p>乱序场景下，由于没有单调性约束，设计空间更大，但也更需要根据实际负载特征选择合适的分布。生产环境中，<strong>Zipf 分布</strong>最接近真实场景（少数热门前缀被大量复用），<strong>随机波动分布</strong>最适合做鲁棒性测试。</p>
</body></html><!--EndFragment-->
</body>
</html>