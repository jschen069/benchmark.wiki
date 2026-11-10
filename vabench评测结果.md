注意:Aisbench+Vabench需要gpu环境才能进行评测，其中很多步骤直接参考AISBench_VABench_快速上手.md文档来操作，其中附有截图

1、	创建conda环境
```
conda create -n vabench115 python=3.11
```
2、	设置环境变量
```
export AISBENCH_ROOT=/workspace/code/benchmark
export VABENCH_ROOT=/workspace/code/VABench-main
export VABENCH_CACHE_DIR=/workspace/vabench-cache
export CONDA_ENV=vabench311_new1
export PY=/root/miniconda3/envs/${CONDA_ENV}/bin/python3
export CUDA_VISIBLE_DEVICES=0,1
```
3、	下载vabench源码

git clone https://github.com/tanABCC/VABench.git ${VABENCH_ROOT}

4、	补齐vabench第三方库代码，参考AISBench_VABench_快速上手.md

（1）	Synchformer 目录在后续的下载的缓存中
（2）	下载DNSMOS文件

5、	下载必备权重、依赖、工具
参考AISBench_VABench_快速上手 copy.md文档将vabench和aisbench依赖和权重都下载下来，准备步骤比较多。

6、	结果展示
 ```
ais_bench /workspace/eval_vabench.py \
  -m eval
[2026-11-05 06:42:36,800] [ais_bench] [INFO] Current exp folder: outputs/default/20261105_064231
[2026-11-05 06:42:36,810] [ais_bench] [INFO] Starting evaluation tasks...
[2026-11-05 06:42:36,811] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-11-05 06:42:36,912] [ais_bench] [INFO] Launch TasksMonitor, PID: 542419, Refresh interval: 0.5, Run in background: False
[2026-11-05 06:42:36,912] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+-------------------------------------------+-------------+----------+-----------------------------------------+------------------------------------------+
| Task Name                 |   Process | Progress                                  | Time Cost   | Status   | Log Path                                | Extend Parameters                        |
+===========================+===========+===========================================+=============+==========+=========================================+==========================================+
| custom_all_7/vabench_t2av |    542422 | [##############################] 9/9 none | 0:09:34     | finish   | logs/eval/custom_all_7/vabench_t2av.out | {'dimension': 'done', 'sample_count': 6} |
+---------------------------+-----------+-------------------------------------------+-------------+----------+-----------------------------------------+------------------------------------------+
[2026-11-05 06:52:13,091] [ais_bench] [INFO] Evaluation tasks completed.
[2026-11-05 06:52:13,091] [ais_bench] [INFO] Summarizing evaluation results...
model         dataset/dimension                  raw direction    raw mean      score/100    expected    scored  LSA omitted      missing  failed    coverage %    status
------------  ---------------------------------  ---------------  ----------  -----------  ----------  --------  -------------  ---------  --------  ------------  ----------------------------
custom_all_7  vabench_t2av/first_dnsmos          higher           1.68562           17.14           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/first_nisqa           higher           1.63941           15.99           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/first_audiobox        higher           4.22469           66.39           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/second_viclip         higher           0.25672           62.84           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/second_clap           higher           0.24216           62.11           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/second_desync         lower            0.18333           90.83           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/second_lsa            higher           2.35772           23.58           6         2  4                      4  0         33.3          incomplete
custom_all_7  vabench_t2av/second_imagebind      higher           0.30141           65.07           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/third_alignment       higher           5.00000          100.00           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/third_audio_reality   higher           4.66667           91.67           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/third_visual_reality  higher           5.00000          100.00           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/third_expressiveness  higher           4.16667           79.17           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/third_artistry        higher           3.50000           62.50           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/fourth_qa_audio       higher           0.96667           96.67           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/fourth_qa_vision      higher           0.84286           84.29           6         6  0                      0  0         100.0         complete
custom_all_7  vabench_t2av/total                 higher           —                 67.88          15        15  —                      0  —         —             自定义子集预览总分（非官方）
[2026-11-05 06:52:13,106] [ais_bench] [INFO] write summary to /workspace/code/benchmark/outputs/default/20261105_064231/summary/summary_20261105_064231.txt
[2026-11-05 06:52:13,106] [ais_bench] [INFO] write csv to /workspace/code/benchmark/outputs/default/20261105_064231/summary/summary_20261105_064231.csv


The markdown format results is as below:

| model | dataset/dimension | raw direction | raw mean | score/100 | expected | scored | LSA omitted | missing | failed | coverage % | status |
|----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | -----|
| custom_all_7 | vabench_t2av/first_dnsmos | higher | 1.68562 | 17.14 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/first_nisqa | higher | 1.63941 | 15.99 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/first_audiobox | higher | 4.22469 | 66.39 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/second_viclip | higher | 0.25672 | 62.84 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/second_clap | higher | 0.24216 | 62.11 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/second_desync | lower | 0.18333 | 90.83 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/second_lsa | higher | 2.35772 | 23.58 | 6 | 2 | 4 | 4 | 0 | 33.3 | incomplete |
| custom_all_7 | vabench_t2av/second_imagebind | higher | 0.30141 | 65.07 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/third_alignment | higher | 5.00000 | 100.00 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/third_audio_reality | higher | 4.66667 | 91.67 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/third_visual_reality | higher | 5.00000 | 100.00 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/third_expressiveness | higher | 4.16667 | 79.17 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/third_artistry | higher | 3.50000 | 62.50 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/fourth_qa_audio | higher | 0.96667 | 96.67 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/fourth_qa_vision | higher | 0.84286 | 84.29 | 6 | 6 | 0 | 0 | 0 | 100.0 | complete |
| custom_all_7 | vabench_t2av/total | higher | — | 67.88 | 15 | 15 | — | 0 | — | — | 自定义子集预览总分（非官方） |

[2026-11-05 06:52:13,106] [ais_bench] [INFO] write markdown summary to /workspace/code/benchmark/outputs/default/20261105_064231/summary/summary_20261105_064231.md
```

7、	执行官方脚本，针对同一个video视频，先生成音频和manifest文件
 ```
python3 /workspace/vabench_official_prepare.py \
  --source-root /workspace/code/VABench-main \
  --videos /workspace/video \
  --output /workspace/vabench_official_data
```

8、	执行compare对比aisbench和vabench的结果
```
(vabench115) root@node-15-13:/workspace/code# python3 -m ais_bench.tools.vabench.cli compare-official \
    --aisbench /workspace/code/benchmark/outputs/default/20261105_064231/results/custom_all_7/vabench_t2av_artifacts/ \
    --official /workspace/vabench_result_20261105_071201 \
    --output /workspace/vabench_compare_official.json
Official VABench raw-mean comparison: FAIL
  official: /workspace/vabench_result_20261105_071201
  aisbench: /workspace/code/benchmark/outputs/default/20261105_064231/results/custom_all_7/vabench_t2av_artifacts/official_eval_results
  categories: 3, dimensions: 15, compared values: 86
  differences: 7
  per-sample numeric diagnostic: FAIL
  first_dnsmos: PASS official_mean=1.6856217 aisbench_mean=1.6856217 valid_pairs=6
  first_nisqa: PASS official_mean=1.6394133 aisbench_mean=1.6394133 valid_pairs=6
  first_audiobox: PASS official_mean=4.22469 aisbench_mean=4.22469 valid_pairs=6
  second_viclip: PASS official_mean=0.25671833 aisbench_mean=0.25671833 valid_pairs=6
  second_clap: FAIL official_mean=0.24987 aisbench_mean=0.242165 valid_pairs=6
  second_desync: PASS official_mean=0.18333333 aisbench_mean=0.18333333 valid_pairs=6
  second_lsa: PASS official_mean=2.357725 aisbench_mean=2.357725 valid_pairs=2
  second_imagebind: PASS official_mean=0.301405 aisbench_mean=0.301405 valid_pairs=6
  third_alignment: PASS official_mean=5 aisbench_mean=5 valid_pairs=6
  third_audio_reality: PASS official_mean=4.6666667 aisbench_mean=4.6666667 valid_pairs=6
  third_visual_reality: PASS official_mean=5 aisbench_mean=5 valid_pairs=6
  third_expressiveness: PASS official_mean=4.1666667 aisbench_mean=4.1666667 valid_pairs=6
  third_artistry: PASS official_mean=3.5 aisbench_mean=3.5 valid_pairs=6
  fourth_qa_audio: PASS official_mean=0.96666667 aisbench_mean=0.96666667 valid_pairs=6
  fourth_qa_vision: PASS official_mean=0.84285667 aisbench_mean=0.84285667 valid_pairs=6
Differences:
  [value] easy_Indoor_Environment_and_Urban_Atmosphere/second_clap / busy caf with chatter and coffee: official=0.27958 aisbench=0.28654 delta=0.00696 rel=2.4894%
  [value] easy_bioacoustics/second_clap / angry goose honking loudly: official=0.22342 aisbench=0.20722 delta=0.0162 rel=7.2509%
  [value] easy_bioacoustics/second_clap / angry turkey gobbling loudly: official=-0.02658 aisbench=-0.04597 delta=0.01939 rel=72.9496%
  [value] easy_bioacoustics/second_clap / bats echolocate in dark caves: official=0.3516 aisbench=0.38056 delta=0.02896 rel=8.2366%
  [value] easy_bioacoustics/second_clap / bee buzzing near flower stamens: official=0.35724 aisbench=0.35273 delta=0.00451 rel=1.2625%
  [value] easy_human_language/second_clap / news anchor delivers evening news: official=0.31396 aisbench=0.27191 delta=0.04205 rel=13.3934%
  [mean_mismatch] ?/second_clap: {'kind': 'mean_mismatch', 'dimension': 'second_clap', 'official': 0.24987, 'aisbench': 0.242165, 'passed': False, 'absolute_error': 0.007705000000000017, 'relative_error': 0.030836034738063862, 'rule': 'relative'}
Note: Numeric comparison only: verify input/model provenance and failure states separately.
Note: second_clap uses official random truncation; repeated runs may differ.
Comparison report: /workspace/vabench_compare_official.json

```

 
