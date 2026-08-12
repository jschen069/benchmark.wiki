
1、docker load
**# Update the vllm-ascend image
export IMAGE=quay.io/ascend/vllm-ascend:v0.19.1rc1-a3
export NAME=vllm-ascend-cjs-qwen3.5

# Run the container using the defined variables
# Note: If you are running bridge network with docker, please expose available ports for multiple nodes communication in advance
docker run \
--name $NAME \
--privileged \
--net=host \
--shm-size=32g \
--ulimit memlock=-1:-1 \
--device /dev/davinci0 \
--device /dev/davinci1 \
--device /dev/davinci2 \
--device /dev/davinci3 \
--device /dev/davinci4 \
--device /dev/davinci5 \
--device /dev/davinci6 \
--device /dev/davinci7 \
--device /dev/davinci8 \
--device /dev/davinci9 \
--device /dev/davinci10 \
--device /dev/davinci11 \
--device /dev/davinci12 \
--device /dev/davinci13 \
--device /dev/davinci14 \
--device /dev/davinci15 \
--device /dev/davinci_manager \
--device /dev/devmm_svm \
--device /dev/hisi_hdc \
-v /usr/local/dcmi:/usr/local/dcmi \
-v /usr/local/Ascend/driver/tools/hccn_tool:/usr/local/Ascend/driver/tools/hccn_tool \
-v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi \
-v /usr/local/Ascend/driver/lib64/:/usr/local/Ascend/driver/lib64/ \
-v /usr/local/Ascend/driver/version.info:/usr/local/Ascend/driver/version.info \
-v /etc/ascend_install.info:/etc/ascend_install.info \
-v /mnt/sfs_turbo/.cache:/home/cache \
-v "$PWD":/workspace \
-v "/home/chenjiansheng/models/:/home/weights/" \
-it $IMAGE bash**

2、拉vllm服务 
**vllm serve /home/weights/Qwen3.5-35B-A3B    --tensor-parallel-size 4     --served-model-name qwen3.5        --data-parallel-size 1     --trust-remote-code     --dtype bfloat16     --max-model-len 3072     --gpu-memory-utilization 0.90     --max-num-seqs 16     --max-num-batched-tokens 8192     --port 8005  --allowed-local-media-path /workspace**

3、aisbench安装依赖
pip install -r requirements/datasets/geometry3k.txt
4、下载数据集到datasets中
https://huggingface.co/datasets/hiyouga/geometry3k
5、vllm配置
**from ais_bench.benchmark.models import VLLMCustomAPIChat
from ais_bench.benchmark.utils.postprocess.model_postprocessors import keep_reasoning_content

models = [
    dict(
        attr="service",
        type=VLLMCustomAPIChat,
        abbr="vllm-api-general-chat",
        path="",
        model="",
        stream=False,
        request_rate=0,
        use_timestamp=False,
        retry=2,
        api_key="",
        host_ip="localhost",
        host_port=8005,
        url="",
        max_out_len=2048,
        batch_size=4,
        trust_remote_code=False,
        generation_kwargs=dict(
            enable_thinking=True,
            temperature=0,
            top_k=-1,
            top_p=1.0,
            igonore_eos=True,
            repetition_penalty=1.0,
            logprobs=0,
        ),
        pred_postprocessor=dict(type=keep_reasoning_content),
    )
]
**

6、执行请求
ais_bench --models vllm_api_general_chat --datasets geometry3k_gen

7、结果
<img width="1978" height="919" alt="image" src="https://github.com/user-attachments/assets/10cad104-829d-4b13-9f87-2fbdca8ac6f6" />
<img width="2077" height="725" alt="image" src="https://github.com/user-attachments/assets/ad16201a-a21c-4e03-9962-60b7bd1a8e38" />
<img width="527" height="118" alt="image" src="https://github.com/user-attachments/assets/a10c0c43-aac7-4637-a5c9-9b6bb301015f" />
<img width="636" height="139" alt="image" src="https://github.com/user-attachments/assets/691ef888-d6c5-41e2-ac00-110a039a3940" />

<img width="517" height="113" alt="image" src="https://github.com/user-attachments/assets/49ebf474-41b3-40f1-bf8b-843be05b1220" />
