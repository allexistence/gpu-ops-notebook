# vLLM Inference Setup

Install required Python packages:

```bash
pip install huggingface_hub hf_transfer vllm
```

Enable HF transfer support:

```bash
export HF_HUB_ENABLE_HF_TRANSFER=1
```

Download the model:

```bash
hF download Qwen/Qwen2.5-7B-Instruct
```

Start vLLM serving:

```bash
vllm serve /models/qwen2.5-7b \
  --dtype float16 \
  --max-model-len 4096 \
  --port 8000
```

Query the local inference API:

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "/models/qwen2.5-7b",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```
