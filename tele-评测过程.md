配置文件
```
"""Replay a complete llm_io log with AISBench performance reporting.

Run with ``ais_bench <this-file> --mode perf``. All replay values are configured
directly below; AISBench's generic CLI behavior remains unchanged.
"""


datasets = [
    dict(
        abbr="llm-io-replay",
        # These markers let the standard perf workflow group this custom
        # dataset without constructing an OpenICL dataset or inferencer.
        type="LLMIOReplayDataset",
        infer_cfg=dict(
            retriever={},
            inferencer=dict(type="LLMIOReplayInferencer"),
        ),
        # The args marker tells AISBench this custom task owns data loading.
        args=dict(
            input_log_file=(
                "/workspace/teleagent/s9fkf_input_14-25round_150users_2500_redacted_fix.txt"
            ),
            # Set to zero to send every loaded record once.
            requests=15,
            repair_redacted=False,
            on_error="raise",
            # Zero means no loading cap.
            max_records=0,
        ),
    )
]


summarizer = dict(
    attr="performance",
    type=(
        "ais_bench.benchmark.tasks.llm_io_replay."
        "LLMIOReplayPerfSummarizer"
    ),
    # Prevent PerfViz from injecting the tokenizer-dependent default
    # calculator; replay already records and summarizes token metrics.
    calculator={},
)


models = [
    dict(
        attr="service",
        type="LLMIOReplayService",
        abbr="llm-io-replay",
        path="/home/weights/Qwen3.6-27B/",
        model="qwen3.6",
        url="http://127.0.0.1:8005/v1/chat/completions",
        concurrent=100,
        timeout=900,
        mode="stream",
        stream=True,
        temperature=0.7,
        # Set an integer to override every source payload, e.g. 4096.
        # None preserves each replay record's max_tokens value.
        max_tokens=None,
        # Set True/False to send vLLM's ignore_eos extension explicitly.
        # None preserves the source value or omits the field when absent.
        ignore_eos=None,
        x_app_id="1111",
        x_app_key="22222",
        send_legacy_app_headers=True,
        add_timestamp_prefix=True,
    )
]


infer = dict(
    partitioner=dict(type="ais_bench.benchmark.partitioners.NaivePartitioner"),
    runner=dict(
        type="ais_bench.benchmark.runners.local.LocalRunner",
        max_num_workers=1,
        task=dict(
            type=(
                "ais_bench.benchmark.tasks.llm_io_replay."
                "LLMIOReplayTask"
            )
        ),
    ),
)

work_dir = "outputs/llm_io_replay/"

```

执行ais_bench ais_bench/configs/performance_benchmark/llm_io_replay_glm51.py --mode perf

s9fkf_input_14-25round_150users_2500_redacted_fix.txt文本

<img width="1408" height="349" alt="image" src="https://github.com/user-attachments/assets/8ce38dd7-1da7-4f94-9ee0-02a527b12a79" />

<img width="1756" height="1248" alt="image" src="https://github.com/user-attachments/assets/dd6b7953-d837-4226-ab77-91b66cd10c57" />

<img width="1777" height="1346" alt="image" src="https://github.com/user-attachments/assets/085c6e11-816d-46d1-a7ab-a28854e9210e" />


79dw4_input_14-22round_150users_2300_redacted_fix.txt

<img width="1383" height="332" alt="image" src="https://github.com/user-attachments/assets/8138a1b7-ca39-4dc0-8120-db2579c34ac4" />

<img width="1718" height="1264" alt="image" src="https://github.com/user-attachments/assets/a27a1ebb-9021-4ac2-8aad-c28f13a5a310" />




