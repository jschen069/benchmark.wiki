### 2.3 安装 Prefix Cache 插件

```bash
python -m pip install -e ./plugins/prefix_cache
```
### 2.4 验证安装

```bash
ais-bench-prefix-cache --help
```

### 3.1 复制并修改配置

固定长度，prefix cache命中率为90%，数据来源指定样本，warmup。


```bash
cp ./plugins/prefix_cache/config_examples/scenario.example.json ./scenario.json
```

### 4.1修改配置
vi scenario.json
```
{
  "schema_version": "1.0",
  "run": {
    "run_id": "gsm8k-token2048-prefix-cache-70_7",
    "random_seed": 42,
    "output_dir": "./outputs/gsm8k-token2048-prefix-cache-70_7"
  },
  "tokenizer": {
    "path": "/home/weights/Qwen3-8B",
    "block_size": 8,
    "trust_remote_code": false
  },
  "corpus": {
    "path": "ais_bench/datasets/gsm8k/test.jsonl",
    "field": "question",
    "selection": {
      "mode": "indices",
      "values": [0, 1]
    }
  },
  "requests": {
    "count": 10,
    "input_length": {"mode": "fixed", "value": 131072},
    "output_length": {"mode": "fixed", "value": 32}
  },
  "prefix_cache": {
    "mode": "warmup",
    "target_hit_rate": 0.9,
    "seed_blocks": 1,
    "groups": {"count": 2, "assignment": {"mode": "uniform"}},
    "order": {"strategy": "interleave"}
  },
  "service": {
    "inference_url": "http://127.0.0.1:8005/v1/completions",
    "metrics_url": "http://127.0.0.1:8005/metrics",
    "reset_url": "http://127.0.0.1:8005/reset_prefix_cache",
    "model": "qwen3",
    "dp_size": 1,
    "assume_empty_cache": false
  },
  "validation": {"target_warning_pp": 1.0, "actual_warning_pp": 5.0},
  "aisbench": {"config": "./prefix_cache_perf.py", "work_dir": "./outputs/aisbench", "extra_args": ["--num-warmups", "0"]}
}
```

### 5.1 执行inspect查看预跑结果


<img width="1167" height="876" alt="image" src="https://github.com/user-attachments/assets/e1941df5-822b-4f2d-9654-d38ad9c0f2c0" />

### 5.1 执行scenario查看产生结果
ais-bench-prefix-cache prepare --scenario ./scenario.json
<img width="1512" height="125" alt="image" src="https://github.com/user-attachments/assets/687be8fb-d52e-4332-8521-365141d627b4" />


每条请求长度
<img width="452" height="370" alt="image" src="https://github.com/user-attachments/assets/c5a29a77-10f6-490c-9a2c-eef1fac2927f" />

命中率，理论命中率
<img width="931" height="778" alt="image" src="https://github.com/user-attachments/assets/ad6a0445-776b-4e60-a2f6-f3fbad930bce" />












