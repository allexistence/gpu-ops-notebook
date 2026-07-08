# GPU Operator

### -- What the GPU Operator does
In a normal Kubernetes cluster, the kubelet only knows how to schedule CPU and memory.
GPUs are invisible to it — even if the physical card is plugged in, 
Kubernetes has no way to say "this pod needs 1 GPU" and place it on the right node. 
The NVIDIA GPU Operator fills that gap. As the RKE2 docs put it, 
it allows administrators of Kubernetes clusters to manage GPUs just like CPUs,
and includes everything needed for pods to be able to operate GPUs. rke2


### --- Why you need it (what it actually installs for you)
Running GPU workloads in Kubernetes requires several moving parts working together. Without the operator, you'd have to install and maintain each one by hand on every GPU node. The operator deploys and manages them as a single bundle:

- NVIDIA drivers — the kernel modules that let the OS talk to the GPU (the operator can manage these on supported OSes, otherwise you pre-install them).
- NVIDIA Container Toolkit — lets containerd actually expose the GPU to a container. The operator drops in the nvidia-container-runtime binary and wires it into RKE2's containerd config automatically.
- Device Plugin — this is what makes Kubernetes aware of the GPU. After it runs, nvidia.com/gpu shows up as an allocatable resource on the node, so you can write resources.limits: nvidia.com/gpu: 1 in a pod spec.
- Node Feature Discovery + GPU Feature Discovery — labels nodes with details like driver version, CUDA version, and GPU model so workloads can target specific hardware with node selectors.
- DCGM exporter — Prometheus metrics for GPU utilization, temperature, memory, etc.
- MIG manager (for A100/H100) — partitions a single physical GPU into multiple logical ones.


## Why this matters in practice
Without the operator, a pod requesting a GPU has no way to find one — Kubernetes will schedule it like any other pod and the container will run on CPU or fail. 

With the operator installed, the workflow becomes clean: you label or just request nvidia.com/gpu: 1, the scheduler places the pod on a GPU node, the runtime injects the device, 
and CUDA workloads run. The doc shows exactly this — a pod requesting nvidia.com/gpu: 1 runs the CUDA nbody benchmark with no other special configuration on v25.10.x.
The other big reason is lifecycle management. Driver versions, toolkit versions, and the device plugin all need to stay compatible with each other and with your kernel. 
The operator handles upgrades, restarts, and node-level reconciliation across the whole cluster — instead of you SSH-ing into ten GPU nodes when CUDA needs an update.

### When you'd skip it.

If you have one node, one GPU, and one workload, you can manually install the driver + container toolkit + device plugin and call it done. 

The operator earns its keep when you have multiple GPU nodes, mixed GPU types, need metrics, need MIG, or want upgrades to be a helm upgrade instead of a maintenance window.

For any production AI/ML, rendering, or HPC cluster on k8s, it's effectively the standard.


```bash
kubectl get po -n gpu-operator
NAME                                                          READY   STATUS     RESTARTS         AGE
gpu-feature-discovery-crh2z                                   1/1     Running    4 (102m ago)     8d
gpu-operator-7569f8b499-jv6x7                                 1/1     Running    6 (5d20h ago)     5d20h
gpu-operator-node-feature-discovery-gc-XXXXX                  1/1     Running    2 (102m ago)     5d20h
gpu-operator-node-feature-discovery-master-6                  1/1     Running    3 (102m ago)     5d20h
gpu-operator-node-feature-discovery-worker-                   1/1     Running    12 (102m ago)    8d
nvidia-container-toolkit-daemonset-                           1/1     Running    4 (102m ago)     8d
nvidia-cuda-validator-                                        0/1     Init:0/1   1 (3s ago)       34s
nvidia-dcgm-exporter-                                         1/1     Running    11 (102m ago)    8d
nvidia-device-plugin-daemonset-                               1/1     Running    5 (100m ago)     8d
nvidia-mig-manager                                            1/1     Running    4 (102m ago)     8d
nvidia-operator-validator                                     0/1     Init:2/4   24 (3m21s ago)   8d
```

```bash
kubectl logs -f nvidia-cuda-validator-mgpc4 -n gpu-operator -c cuda-validation
Failed to allocate device vector A (error code system not yet initialized)!
[Vector addition of 50000 elements]
failed to create fsnotify watcher: too many open
```

This is the root cause of most of your problems. The node has hit the kernel's inotify limits. 
GPU operator pods (especially validators and device plugins) rely heavily on fsnotify watchers, 
and once exhausted, they fail to initialize.


```bash
kubectl logs -f nvidia-cuda-validator-mgpc4 -n gpu-operator -c nvidia-cuda-validator
Error from server (BadRequest): container "nvidia-cuda-validator" in pod "nvidia-cuda-validator-mgpc4" is waiting to start: PodInitializing
```

# GPU Infrastructure Notes

## nvidia-smi Output

```
nvidia-smi
Tue May X xx:xx:xx xxxx
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI xxx.xxx.xx             Driver Version: xxx.xxx.xx     CUDA Version: xx.x     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   xxx  NVIDIA Hxxx                  Off |   xxxxxxxx:xA:xx.x Off |                    x |
| N/A   xxxC    Px             xxxW /  xxxW |       xMiB / xxxxxxMiB |      x%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+                       |
|   xxx  NVIDIA Hxxx                  Off |   xxxxxxxx:xx:xx.x Off |                    x |
| N/A   xxxC    Px             xxxW /  xxxW |       xMiB / xxxxxxMiB |      x%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+                       |
|   xxx  NVIDIA Hxxx                  Off |   xxxxxxxx:xx:xx.x Off |                    x |
| N/A   xxxC    Px             xxxW /  xxxW |       xMiB / xxxxxxMiB |      x%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+                       |
|   xxx  NVIDIA Hxxx                  Off |   xxxxxxxx:xx:xx.x Off |                    x |
| N/A   xxxC    Px             xxxW /  xxxW |       xMiB / xxxxxxMiB |      x%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+                       |
|   xxx  NVIDIA Hxxx                  Off |   xxxxxxxx:xx:xx.x Off |                    x |
| N/A   xxxC    Px             xxxW /  xxxW |       xMiB / xxxxxxMiB |      x%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+                       |
|   xxx  NVIDIA Hxxx                  Off |   xxxxxxxx:xx:xx.x Off |                    x |
| N/A   xxxC    Px             xxxW /  xxxW |       xMiB / xxxxxxMiB |      x%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+                       |
|   xxx  NVIDIA Hxxx                  Off |   xxxxxxxx:xx:xx.x Off |                    x |
| N/A   xxxC    Px             xxxW /  xxxW |       xMiB / xxxxxxMiB |      x%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
```

---

## Fabric Manager — H100 / Hxxx / DGX-class Systems with NVSwitch

- **Fabric Manager is mandatory** — without it, GPUs may show up in `nvidia-smi` but CUDA workloads won't initialize.
- Always keep `nvidia-driver-xxx` and `nvidia-fabricmanager-xxx` at the **exact same version**.
- **Pin both packages** (`apt-mark hold`) after install so unattended upgrades can't desync them.
- Use the versioned package (`nvidia-fabricmanager-xxx`) from your distro repo rather than the unversioned NVIDIA `.deb`, so it tracks driver updates cleanly.

### Summary

> GPU workloads were failing to initialize because the NVIDIA Fabric Manager service required by Hxxx NVSwitch systems was running a mismatched version against the GPU driver. Aligning the Fabric Manager version to the driver and starting the service restored full GPU functionality.

---

## NVIDIA GPU Operator — Kubernetes

In a normal Kubernetes cluster, the kubelet only knows how to schedule CPU and memory. GPUs are invisible to it — even if the physical card is plugged in, Kubernetes has no way to say "this pod needs x GPU" and place it on the right node.

The **NVIDIA GPU Operator** fills that gap. As the RKE2 docs put it, it allows administrators of Kubernetes clusters to manage GPUs just like CPUs, and includes everything needed for pods to operate GPUs.

Running GPU workloads in Kubernetes requires several moving parts working together. Without the operator, you'd have to install and maintain each one by hand on every GPU node. The operator deploys and manages them as a single bundle:

| Component | Role |
|---|---|
| **NVIDIA Drivers** | Kernel modules that let the OS talk to the GPU |
| **NVIDIA Container Toolkit** | Lets containerd expose the GPU to a container. The operator drops in the `nvidia-container-runtime` binary and wires it into RKE2's containerd config automatically. |
| **Device Plugin** | Makes Kubernetes aware of the GPU. After it runs, `nvidia.com/gpu` shows up as an allocatable resource on the node, so you can write `resources.limits: nvidia.com/gpu: x` in a pod spec. |
| **Node Feature Discovery + GPU Feature Discovery** | Labels nodes with driver version, CUDA version, and GPU model so workloads can target specific hardware with node selectors. |
| **DCGM Exporter** | Prometheus metrics for GPU utilization, temperature, memory, etc. |
| **MIG Manager** *(Axxx/Hxxx)* | Partitions a single physical GPU into multiple logical ones. |
