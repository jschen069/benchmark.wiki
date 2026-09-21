720p*5构造输入

```
{
  "schema_version": "1.0",
  "run": {
    "run_id": "gsm8k-prefix-cache-01",
    "random_seed": 42,
    "output_dir": "./outputs/gsm8k-prefix-cache-01",
    "overwrite": false
  },
  "tokenizer": {
    "path": "/home/weights/Qwen3.6-27B/",
    "block_size": 128,
    "revision": null,
    "trust_remote_code": true
  },
  "corpus": {
    "path": "ais_bench/datasets/gsm8k/test.jsonl",
    "field": "question",
    "selection": {"mode": "random"}
  },
  "requests": {
    "count": 10,
    "input_length": {"mode": "fixed", "value": 512},
    "output_length": {"mode": "fixed", "value": 32}
  },
  "output": {
    "output_key": null
  },
  "prefix_cache": {
    "mode": "warmup",
    "target_hit_rate": 0.6,
    "seed_blocks": 1,
    "minimum_non_shared_length": 128,
    "groups": {"count": 1, "assignment": {"mode": "uniform"}, "overrides": {}},
    "order": {"strategy": "interleave"}
  },
  "service": {
    "inference_url": "http://127.0.0.1:8005/v1/chat/completions",
    "metrics_url": "http://127.0.0.1:8005/metrics",
    "reset_url": "http://127.0.0.1:8005/reset_prefix_cache",
    "model": "qwen3.6",
    "dp_size": 1,
    "assume_empty_cache": false,
    "engine_label_map": {},
    "timeout_seconds": 30,
    "api_key": "",
    "poll_interval_seconds": 5.0
  },
  "validation": {"target_warning_pp": 1.0, "actual_warning_pp": 5.0},
  "aisbench": {
    "config": "./plugins/prefix_cache/config_examples/prefix_cache_perf.py",
    "work_dir": "./outputs/default",
    "extra_args": ["--num-warmups","0"],
    "dataset": {
      "abbr": null,
      "input_columns": ["question", "max_out_len"],
      "output_column": "answer",
      "prompt_template": "{question}",
      "pred_role": "BOT"
    },
    "model": {
      "abbr": null,
      "attr": "service",
      "stream": true,
      "max_out_len": 3,
      "retry": 2,
      "batch_size": 1,
      "generation_kwargs": {
        "temperature": 0,
        "ignore_eos": true
      }
    }
  },
  "multimodal": {
    "mmmu_parquet_dir": "ais_bench/datasets/MMMU",
    "scenarios": ["multi_720p_5"]
  }
}
```

### ais-bench-prefix-cache prepare --mode mm --scenario ./scenario.json 执行命令

<img width="1842" height="1213" alt="image" src="https://github.com/user-attachments/assets/46743afa-fc1c-4984-a7cf-de3863137053" />



### ais-bench-prefix-cache run --scenario ./scenario.json 执行run

<img width="2046" height="1201" alt="image" src="https://github.com/user-attachments/assets/0efd4cb9-c49b-4a22-8df4-1bcd5c2b9fdf" />

## signal1080p构造输入

```
{
  "schema_version": "1.0",
  "run": {
    "run_id": "gsm8k-prefix-cache-01",
    "random_seed": 42,
    "output_dir": "./outputs/gsm8k-prefix-cache-01",
    "overwrite": false
  },
  "tokenizer": {
    "path": "/home/weights/Qwen3.6-27B/",
    "block_size": 128,
    "revision": null,
    "trust_remote_code": true
  },
  "corpus": {
    "path": "ais_bench/datasets/gsm8k/test.jsonl",
    "field": "question",
    "selection": {"mode": "random"}
  },
  "requests": {
    "count": 1319,
    "input_length": {"mode": "fixed", "value": 30},
    "output_length": {"mode": "fixed", "value": 32}
  },
  "output": {
    "output_key": null
  },
  "prefix_cache": {
    "mode": "warmup",
    "target_hit_rate": 0.6,
    "seed_blocks": 1,
    "minimum_non_shared_length": 128,
    "groups": {"count": 1, "assignment": {"mode": "uniform"}, "overrides": {}},
    "order": {"strategy": "interleave"}
  },
  "service": {
    "inference_url": "http://127.0.0.1:8005/v1/chat/completions",
    "metrics_url": "http://127.0.0.1:8005/metrics",
    "reset_url": "http://127.0.0.1:8005/reset_prefix_cache",
    "model": "qwen3.6",
    "dp_size": 1,
    "assume_empty_cache": false,
    "engine_label_map": {},
    "timeout_seconds": 30,
    "api_key": "",
    "poll_interval_seconds": 5.0
  },
  "validation": {"target_warning_pp": 1.0, "actual_warning_pp": 5.0},
  "aisbench": {
    "config": "./plugins/prefix_cache/config_examples/prefix_cache_perf.py",
    "work_dir": "./outputs/default",
    "extra_args": ["--num-warmups","0"],
    "dataset": {
      "abbr": null,
      "input_columns": ["question", "max_out_len"],
      "output_column": "answer",
      "prompt_template": "{question}",
      "pred_role": "BOT"
    },
    "model": {
      "abbr": null,
      "attr": "service",
      "stream": true,
      "max_out_len": 3,
      "retry": 2,
      "batch_size": 1,
      "generation_kwargs": {
        "temperature": 0,
        "ignore_eos": true
      }
    }
  },
  "multimodal": {
    "mmmu_parquet_dir": "ais_bench/datasets/MMMU",
    "scenarios": ["single_1080p"]
  }
}
```

### 执行 ais-bench-prefix-cache prepare --mode mm --scenario ./scenario.json 命令
<img width="2040" height="1299" alt="image" src="https://github.com/user-attachments/assets/eb0a074c-e2c4-433e-a384-e0f64efbae4e" />

### 执行ais-bench-prefix-cache run --scenario ./scenario.json命令
<img width="1913" height="1067" alt="image" src="https://github.com/user-attachments/assets/1e11edea-2073-482b-9abf-ba33ab54afc1" />




