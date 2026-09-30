## 数据集链接
https://huggingface.co/datasets/darkyarding/MME
## 官方脚本链接
https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models/tree/Evaluation

## vllm拉起命令

```
export ASCEND_RT_VISIBLE_DEVICES=12,13,14,15
export VLLM_SERVER_DEV_MODE=1
vllm serve /home/weights/Qwen3.5-35B-A3B \
    --enable-chunked-prefill \
    --enable-prefix-caching \
    --tensor-parallel-size 4 \
    --served-model-name qwen3.5 \
    --data-parallel-size 1 \
    --trust-remote-code \
    --dtype bfloat16 \
    --max-model-len 65536 \
    --gpu-memory-utilization 0.85 \
    --max-num-seqs 16 \
    --max-num-batched-tokens 65536 \
    --port 8005 \
    --allowed-local-media-path /workspace
```

## aisbench运行配置
```
from ais_bench.benchmark.models import VLLMCustomAPIChat
from ais_bench.benchmark.utils.postprocess.model_postprocessors import extract_non_reasoning_content

models = [
    dict(
        attr="service",
        type=VLLMCustomAPIChat,
        abbr="vllm-api-general-chat",
        path="/home/weights/Qwen3.5-35B-A3B",
        model="qwen3.5",
        stream=False,
        request_rate=0,
        use_timestamp=False,
        retry=2,
        api_key="",
        host_ip="localhost",
        host_port=8005,
        url="",
        max_out_len=16384,
        batch_size=16,
        trust_remote_code=False,
        generation_kwargs=dict(
            temperature=0,
            ignore_eos=False,
            enable_thinking=False,
        ),
        pred_postprocessor=dict(type=extract_non_reasoning_content),
    )
]

```
## 测试运行
### aisbench第一次运行结果
ais_bench --models vllm_api_general_chat --datasets mme_gen_base64 --num-prompts 10


```
root@ubuntu129:/workspace/benchmark# ais_bench --models vllm_api_general_chat --datasets mme_gen_base64 --num-prompts 10
[W930 02:15:38.243062130 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
[2026-09-30 02:15:59,622] [ais_bench] [INFO] Loading vllm_api_general_chat: /workspace/benchmark/ais_bench/benchmark/configs/./models/vllm_api/vllm_api_general_chat.py
[2026-09-30 02:15:59,633] [ais_bench] [INFO] Loading mme_gen_base64: /workspace/benchmark/ais_bench/benchmark/configs/./datasets/mme/mme_gen_base64.py
[2026-09-30 02:15:59,637] [ais_bench] [INFO] Loading example: /workspace/benchmark/ais_bench/benchmark/configs/./summarizers/example.py
[2026-09-30 02:15:59,698] [ais_bench] [INFO] Current exp folder: outputs/default/20260930_021518
[2026-09-30 02:15:59,699] [ais_bench] [INFO] Keeping the first 10 prompts for dataset [mme]
[2026-09-30 02:15:59,885] [ais_bench] [INFO] Starting inference tasks...
[2026-09-30 02:15:59,894] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-30 02:16:01,042] [ais_bench] [INFO] Launch TasksMonitor, PID: 3367, Refresh interval: 0.5, Run in background: False
[2026-09-30 02:16:01,063] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+---------------------------------------------------+-------------+----------+------------------------------------------+---------------------------------------------------+
| Task Name                 |   Process | Progress                                          | Time Cost   | Status   | Log Path                                 | Extend Parameters                                 |
+===========================+===========+===================================================+=============+==========+==========================================+===================================================+
| vllm-api-general-chat/mme |      3371 | [##############################] 10/10 [0.1 it/s] | 0:03:59     | finish   | logs/infer/vllm-api-general-chat/mme.out | {'POST': 10, 'RECV': 10, 'FINISH': 10, 'FAIL': 0} |
+---------------------------+-----------+---------------------------------------------------+-------------+----------+------------------------------------------+---------------------------------------------------+
[2026-09-30 02:21:28,563] [ais_bench] [INFO] Inference tasks completed.
[2026-09-30 02:21:28,628] [ais_bench] [INFO] Starting evaluation tasks...
[2026-09-30 02:21:28,657] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-30 02:21:29,911] [ais_bench] [INFO] Launch TasksMonitor, PID: 3431, Refresh interval: 0.5, Run in background: False
[2026-09-30 02:21:29,936] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
| Task Name                 |   Process | Progress   | Time Cost   | Status   | Log Path                                | Extend Parameters   |
+===========================+===========+============+=============+==========+=========================================+=====================+
| vllm-api-general-chat/mme |      3439 | NA         | 0:00:12     | finish   | logs/eval/vllm-api-general-chat/mme.out | None                |
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
[2026-09-30 02:22:40,686] [ais_bench] [INFO] Evaluation tasks completed.
[2026-09-30 02:22:40,696] [ais_bench] [INFO] Summarizing evaluation results...
dataset    version    metric         mode      vllm-api-general-chat
---------  ---------  -------------  ------  -----------------------
mme        e21f0f     artwork/score  gen                      120.00
mme        e21f0f     Perception     gen                      120.00
mme        e21f0f     Cognition      gen                        0.00
[2026-09-30 02:22:40,701] [ais_bench] [INFO] write summary to /workspace/benchmark/outputs/default/20260930_021518/summary/summary_20260930_021518.txt
[2026-09-30 02:22:40,701] [ais_bench] [INFO] write csv to /workspace/benchmark/outputs/default/20260930_021518/summary/summary_20260930_021518.csv


The markdown format results is as below:

| dataset | version | metric | mode | vllm-api-general-chat |
|----- | ----- | ----- | ----- | -----|
| mme | e21f0f | artwork/score | gen | 120.00 |
| mme | e21f0f | Perception | gen | 120.00 |
| mme | e21f0f | Cognition | gen | 0.00 |
```

### 官方评测脚本：

脚本链接calculation.py 为官方计算精度脚本

```
root@ascend910c-05:/workspace/benchmark# python calculation.py --results_dir outputs/default/20260929_030211/results/vllm-api-general-chat/mme_results
=========== Perception ===========
total score: 120.0 

         artwork  score: 120.0


```


### aisbench第二次全量用例跑
```
ais_bench --models vllm_api_general_chat --datasets mme_gen_base64

root@ascend910c-05:/workspace/benchmark#                  
[W929 07:19:36.936290650 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
[2026-09-29 07:19:57,502] [ais_bench] [INFO] Loading vllm_api_general_chat: /workspace/benchmark/ais_bench/benchmark/configs/./models/vllm_api/vllm_api_general_chat.py
[2026-09-29 07:19:57,511] [ais_bench] [INFO] Loading mme_gen_base64: /workspace/benchmark/ais_bench/benchmark/configs/./datasets/mme/mme_gen_base64.py
[2026-09-29 07:19:57,516] [ais_bench] [INFO] Loading example: /workspace/benchmark/ais_bench/benchmark/configs/./summarizers/example.py
[2026-09-29 07:19:57,586] [ais_bench] [INFO] Reusing experiements from 20260929_033553
[2026-09-29 07:19:57,587] [ais_bench] [INFO] Current exp folder: outputs/default/20260929_033553
[2026-09-29 07:19:57,785] [ais_bench] [INFO] Starting evaluation tasks...
[2026-09-29 07:19:57,796] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-29 07:19:58,504] [ais_bench] [INFO] Launch TasksMonitor, PID: 817, Refresh interval: 0.5, Run in background: False
[2026-09-29 07:19:58,517] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
| Task Name                 |   Process | Progress   | Time Cost   | Status   | Log Path                                | Extend Parameters   |
+===========================+===========+============+=============+==========+=========================================+=====================+
| vllm-api-general-chat/mme |       821 | NA         | 0:00:23     | finish   | logs/eval/vllm-api-general-chat/mme.out | None                |
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
[2026-09-29 07:21:27,552] [ais_bench] [INFO] Evaluation tasks completed.
[2026-09-29 07:21:27,591] [ais_bench] [INFO] Summarizing evaluation results...
dataset    version    metric                       mode      vllm-api-general-chat
---------  ---------  ---------------------------  ------  -----------------------
mme        e21f0f     existence/score              gen                      200.00
mme        e21f0f     count/score                  gen                      178.33
mme        e21f0f     position/score               gen                      185.00
mme        e21f0f     color/score                  gen                      185.00
mme        e21f0f     posters/score                gen                      173.13
mme        e21f0f     celebrity/score              gen                      152.35
mme        e21f0f     scene/score                  gen                      146.25
mme        e21f0f     landmark/score               gen                      140.00
mme        e21f0f     artwork/score                gen                      109.75
mme        e21f0f     OCR/score                    gen                      177.50
mme        e21f0f     commonsense_reasoning/score  gen                      174.29
mme        e21f0f     numerical_calculation/score  gen                      200.00
mme        e21f0f     text_translation/score       gen                      185.00
mme        e21f0f     code_reasoning/score         gen                      192.50
[2026-09-29 07:21:27,666] [ais_bench] [INFO] write summary to /workspace/benchmark/outputs/default/20260929_033553/summary/summary_20260929_071911.txt
[2026-09-29 07:21:27,667] [ais_bench] [INFO] write csv to /workspace/benchmark/outputs/default/20260929_033553/summary/summary_20260929_071911.csv


The markdown format results is as below:

| dataset | version | metric | mode | vllm-api-general-chat |
|----- | ----- | ----- | ----- | -----|
| mme | e21f0f | existence/score | gen | 200.00 |
| mme | e21f0f | count/score | gen | 178.33 |
| mme | e21f0f | position/score | gen | 185.00 |
| mme | e21f0f | color/score | gen | 185.00 |
| mme | e21f0f | posters/score | gen | 173.13 |
| mme | e21f0f | celebrity/score | gen | 152.35 |
| mme | e21f0f | scene/score | gen | 146.25 |
| mme | e21f0f | landmark/score | gen | 140.00 |
| mme | e21f0f | artwork/score | gen | 109.75 |
| mme | e21f0f | OCR/score | gen | 177.50 |
| mme | e21f0f | commonsense_reasoning/score | gen | 174.29 |
| mme | e21f0f | numerical_calculation/score | gen | 200.00 |
| mme | e21f0f | text_translation/score | gen | 185.00 |
| mme | e21f0f | code_reasoning/score | gen | 192.50 |

[2026-09-29 07:21:27,667] [ais_bench] [INFO] write markdown summary to /workspace/benchmark/outputs/default/20260929_033553/summary/summary_20260929_071911.md
```

### 官方评测脚本
```
root@ascend910c-05:/workspace/benchmark# python calculation.py --results_dir outputs/default/20260929_033553/results/vllm-api-general-chat/mme_results
=========== Perception ===========
total score: 1647.3155262104842 

         existence  score: 200.0
         count  score: 178.33333333333331
         position  score: 185.0
         color  score: 185.0
         posters  score: 173.12925170068027
         celebrity  score: 152.3529411764706
         scene  score: 146.25
         landmark  score: 140.0
         artwork  score: 109.75
         OCR  score: 177.5


=========== Cognition ===========
total score: 751.7857142857142 

         commonsense_reasoning  score: 174.28571428571428
         numerical_calculation  score: 200.0
         text_translation  score: 185.0
         code_reasoning  score: 192.5
```

### aisbench第三次跑全量

```
root@ubuntu129:/workspace/benchmark# ais_bench --models vllm_api_general_chat --datasets mme_gen_base64                  
[W929 09:52:47.341071690 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
[2026-09-29 09:53:01,852] [ais_bench] [INFO] Loading vllm_api_general_chat: /workspace/benchmark/ais_bench/benchmark/configs/./models/vllm_api/vllm_api_general_chat.py
[2026-09-29 09:53:01,860] [ais_bench] [INFO] Loading mme_gen_base64: /workspace/benchmark/ais_bench/benchmark/configs/./datasets/mme/mme_gen_base64.py
[2026-09-29 09:53:01,865] [ais_bench] [INFO] Loading example: /workspace/benchmark/ais_bench/benchmark/configs/./summarizers/example.py
[2026-09-29 09:53:01,927] [ais_bench] [INFO] Current exp folder: outputs/default/20260929_095231
[2026-09-29 09:53:02,127] [ais_bench] [INFO] Starting inference tasks...
[2026-09-29 09:53:02,137] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-29 09:53:02,680] [ais_bench] [INFO] Launch TasksMonitor, PID: 5425, Refresh interval: 0.5, Run in background: False
[2026-09-29 09:53:02,691] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+-------------------------------------------------------+-------------+----------+------------------------------------------+---------------------------------------------------------+
| Task Name                 |   Process | Progress                                              | Time Cost   | Status   | Log Path                                 | Extend Parameters                                       |
+===========================+===========+=======================================================+=============+==========+==========================================+=========================================================+
| vllm-api-general-chat/mme |      5430 | [##############################] 2374/2374 [0.1 it/s] | 3:30:22     | finish   | logs/infer/vllm-api-general-chat/mme.out | {'POST': 2374, 'RECV': 2374, 'FINISH': 2374, 'FAIL': 0} |
+---------------------------+-----------+-------------------------------------------------------+-------------+----------+------------------------------------------+---------------------------------------------------------+
[2026-09-29 13:24:43,021] [ais_bench] [INFO] Inference tasks completed.
[2026-09-29 13:24:43,067] [ais_bench] [INFO] Starting evaluation tasks...
[2026-09-29 13:24:43,084] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-29 13:24:43,624] [ais_bench] [INFO] Launch TasksMonitor, PID: 6218, Refresh interval: 0.5, Run in background: False
[2026-09-29 13:24:43,633] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
| Task Name                 |   Process | Progress   | Time Cost   | Status   | Log Path                                | Extend Parameters   |
+===========================+===========+============+=============+==========+=========================================+=====================+
| vllm-api-general-chat/mme |      6222 | NA         | 0:00:20     | finish   | logs/eval/vllm-api-general-chat/mme.out | None                |
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
[2026-09-29 13:25:52,010] [ais_bench] [INFO] Evaluation tasks completed.
[2026-09-29 13:25:52,038] [ais_bench] [INFO] Summarizing evaluation results...
dataset    version    metric                       mode      vllm-api-general-chat
---------  ---------  ---------------------------  ------  -----------------------
mme        e21f0f     existence/score              gen                      195.00
mme        e21f0f     count/score                  gen                      180.00
mme        e21f0f     position/score               gen                      173.33
mme        e21f0f     color/score                  gen                      180.00
mme        e21f0f     posters/score                gen                      174.49
mme        e21f0f     celebrity/score              gen                      155.29
mme        e21f0f     scene/score                  gen                      147.75
mme        e21f0f     landmark/score               gen                      139.75
mme        e21f0f     artwork/score                gen                      102.75
mme        e21f0f     OCR/score                    gen                      185.00
mme        e21f0f     commonsense_reasoning/score  gen                      172.86
mme        e21f0f     numerical_calculation/score  gen                      200.00
mme        e21f0f     text_translation/score       gen                      185.00
mme        e21f0f     code_reasoning/score         gen                      192.50
[2026-09-29 13:25:52,080] [ais_bench] [INFO] write summary to /workspace/benchmark/outputs/default/20260929_095231/summary/summary_20260929_095231.txt
[2026-09-29 13:25:52,080] [ais_bench] [INFO] write csv to /workspace/benchmark/outputs/default/20260929_095231/summary/summary_20260929_095231.csv


The markdown format results is as below:

| dataset | version | metric | mode | vllm-api-general-chat |
|----- | ----- | ----- | ----- | -----|
| mme | e21f0f | existence/score | gen | 195.00 |
| mme | e21f0f | count/score | gen | 180.00 |
| mme | e21f0f | position/score | gen | 173.33 |
| mme | e21f0f | color/score | gen | 180.00 |
| mme | e21f0f | posters/score | gen | 174.49 |
| mme | e21f0f | celebrity/score | gen | 155.29 |
| mme | e21f0f | scene/score | gen | 147.75 |
| mme | e21f0f | landmark/score | gen | 139.75 |
| mme | e21f0f | artwork/score | gen | 102.75 |
| mme | e21f0f | OCR/score | gen | 185.00 |
| mme | e21f0f | commonsense_reasoning/score | gen | 172.86 |
| mme | e21f0f | numerical_calculation/score | gen | 200.00 |
| mme | e21f0f | text_translation/score | gen | 185.00 |
| mme | e21f0f | code_reasoning/score | gen | 192.50 |

[2026-09-29 13:25:52,080] [ais_bench] [INFO] write markdown summary to /workspace/benchmark/outputs/default/20260929_095231/summary/summary_20260929_095231.md
```

### 官方脚本评测

```
root@ubuntu129:/workspace/benchmark# python calculation.py --results_dir outputs/default/20260929_095231/results/vllm-api-general-chat/mme_results
=========== Perception ===========
total score: 1633.3672468987595 

         existence  score: 195.0
         count  score: 180.0
         position  score: 173.33333333333334
         color  score: 180.0
         posters  score: 174.48979591836735
         celebrity  score: 155.2941176470588
         scene  score: 147.75
         landmark  score: 139.75
         artwork  score: 102.75
         OCR  score: 185.0


=========== Cognition ===========
total score: 750.3571428571429 

         commonsense_reasoning  score: 172.85714285714286
         numerical_calculation  score: 200.0
         text_translation  score: 185.0
         code_reasoning  score: 192.5
```