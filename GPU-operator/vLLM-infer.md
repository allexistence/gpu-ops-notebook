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

# vllm-local-complete.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-server
  namespace: vllm
spec:
  replicas: 1
  selector:
    matchLabels:
      app: vllm-server
  template:
    metadata:
      labels:
        app: vllm-server
    spec:
      runtimeClassName: nvidia
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest
          command: ["vllm", "serve"]
          args:
            - "Qwen/Qwen2.5-7B-Instruct"
            - "--dtype"
            - "float16"
            - "--max-model-len"
            - "4096"
            - "--port"
            - "8000"
            - "--host"
            - "0.0.0.0"
          env:
            - name: HF_HUB_OFFLINE
              value: "1"          # no internet, use local only
            - name: HF_HOME
              value: "/root/.cache/huggingface"
          ports:
            - containerPort: 8000
          resources:
            limits:
              nvidia.com/gpu: "1"
            requests:
              nvidia.com/gpu: "1"
          volumeMounts:
            - name: hf-cache
              mountPath: /root/.cache/huggingface
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 60
            periodSeconds: 10
      volumes:
        - name: hf-cache
          hostPath:
            path: /root/.cache/huggingface  # your downloaded model is here
            type: Directory
---
apiVersion: v1
kind: Service
metadata:
  name: vllm-service
  namespace: vllm
spec:
  selector:
    app: vllm-server
  ports:
    - port: 8000
      targetPort: 8000
  type: ClusterIP
```

# Apply

```bash
kubectl apply -f vllm-local-complete.yaml
```

# Watch pod

```bash
kubectl get pods -n vllm -w
```

# Check logs

```bash
kubectl logs -n vllm -l app=vllm-server -f
```

# Watch logs — should see local path not download URL

```bash
kubectl logs -n vllm -l app=vllm-server | grep -i "loading\|model\|path"
```

# Port forward

```bash
kubectl port-forward -n vllm svc/vllm-service 8000:8000
```

# Test

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen2.5-7B-Instruct",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 100
  }'
```
