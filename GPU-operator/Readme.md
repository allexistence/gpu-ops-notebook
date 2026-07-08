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

- Without the operator, a pod requesting a GPU has no way to find one — Kubernetes will schedule it like any other pod and the container will run on CPU or fail. 

- With the operator installed, the workflow becomes clean: you label or just request nvidia.com/gpu: 1, the scheduler places the pod on a GPU node, the runtime injects the device, 
- and CUDA workloads run. The doc shows exactly this — a pod requesting nvidia.com/gpu: 1 runs the CUDA nbody benchmark with no other special configuration on v25.10.x.
- The other big reason is lifecycle management. Driver versions, toolkit versions, and the device plugin all need to stay compatible with each other and with your kernel. 
- The operator handles upgrades, restarts, and node-level reconciliation across the whole cluster — instead of you SSH-ing into ten GPU nodes when CUDA needs an update.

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
## 1. NVIDIA Container Toolkit

- Without the Container Toolkit, containerd has no idea how to expose a GPU to a container. The toolkit installs `nvidia-container-runtime`, a shim that sits between containerd and the OCI runtime. Normally, when containerd starts a container, it just hands it CPU, memory, and network — it has no idea GPUs exist. 

- A regular container can't see /dev/nvidia0 or talk to the NVIDIA driver at all.Adds the device nodes — bind-mounts /dev/nvidia0, /dev/nvidiactl, /dev/nvidia-uvm, etc. into the container so it can actually talk to the GPU hardware.

- Adds the driver libraries — mounts the host's NVIDIA driver .so files (libcuda.so, libnvidia-ml.so, etc.) into the container. The container image itself doesn't need the driver baked in — it borrows the host's.

- Sets up the right permissions/cgroup rules so the container process is actually allowed to open those device files.

Then it passes the now-modified spec to runc, which creates the container as usual.
So think of it like this: runc is a plain waiter who serves whatever's on the ticket. nvidia-container-runtime is the person who intercepts the ticket beforehand and scribbles "add GPU access" onto it if the order calls for it — then hands it to the waiter. containerd and runc never even know GPU-specific logic happened; it's invisible to them.

**With the GPU Operator**, you don't install this manually. The `nvidia-container-toolkit-daemonset` deploys the toolkit on every GPU node and automatically patches containerd/RKE2's config:

```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.'nvidia']
  BinaryName = "/usr/local/nvidia/toolkit/nvidia-container-runtime"
```

> The path `/usr/local/nvidia/toolkit/` lives inside the operator-managed container, bind-mounted onto the host. **Do not manually install the container toolkit on nodes managed by the GPU Operator** — it will conflict.

---

## 2. nbody-gpu-benchmark

The `nbody` sample is a standard GPU smoke test — simulates N-body gravitational physics entirely on the GPU. In the GPU Operator context, the `nvidia-cuda-validator` pod runs a similar CUDA workload (`vectorAdd`) to confirm end-to-end GPU access after the operator installs drivers and toolkit. If the validator fails, no GPU workload will work.

The `nbody` benchmark is used manually on bare-metal or DGX nodes for the same purpose — confirm the GPU is accessible and CUDA is functional before onboarding into Kubernetes.

---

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

---

# GPU Operator on Kubernetes — Troubleshooting & Reference

---

## 1. k8s-device-plugin Issue #647 — MPS: "Failed to allocate device vector (all CUDA-capable devices are busy or unavailable)"

**Root cause:** MPS (Multi-Process Service) as implemented in `k8s-device-plugin` **only supports Volta+ GPUs** (V100, A100, H100, H200, etc.). The `set_default_device_pinned_mem_limit` command used to enforce per-client memory limits is a Volta-only MPS feature. On pre-Volta GPUs (Pascal: P40, P100, GTX 1070, TITAN X), this command is unavailable — the MPS server fails to properly initialize clients, resulting in the `busy or unavailable` error.

**On H200 (Volta+ architecture):** This error should not occur from the MPS path. If it does, the likely cause is issue #1546 below, or a containerd misconfiguration.

---

## 2. gpu-operator Issue #1546 — "Failed to allocate device vector (error code initialization error)" with 570.x Drivers

**Root cause:** NVIDIA's 570.x driver series defaults to **Open Kernel Modules** instead of proprietary kernel modules. On H200 NVL hardware, the open kernel modules have a known compatibility issue — CUDA initialization fails inside containers, causing `nvidia-cuda-validator` pods to crash:

```
nvidia-cuda-validator cuda-validation Failed to allocate device vector A (error code initialization error)!
```

The 550.x drivers defaulted to proprietary modules, which is why they worked.

**Fix:**

```bash
helm upgrade --install gpu-operator nvidia/gpu-operator \
  --set driver.kernelModuleType=proprietary \
  ...
```

> Directly relevant to H200 nodes running driver 580.x. Always check the validator pod logs first:
> ```bash
> kubectl logs -n gpu-operator <nvidia-cuda-validator-pod> --all-containers
> ```

---

## 3. `failed to create fsnotify watcher: too many open files`

**What inotify is:** Linux's filesystem event notification system. Kubernetes components — kubelet, device plugin, and operator daemonsets — use inotify watches to monitor config files, socket files, and device paths. On GPU nodes running many operator components simultaneously, the default kernel limits are easily exhausted.

**Why it happens with the GPU Operator:** The operator runs multiple daemonsets (driver, toolkit, device plugin, DCGM exporter, GFD, NFD), each watching several paths. On nodes with tight kernel defaults, they collectively hit the `max_user_instances` or `max_user_watches` ceiling.

**Fix — persistent (recommended):**

```bash
cat <<EOF | sudo tee /etc/sysctl.d/99-inotify.conf
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 512
EOF

sudo sysctl --system
```

> The values `2099999999` seen in some posts work but are excessive. `524288` watches and `512` instances are well-tested defaults for Kubernetes GPU nodes.

**Check current limits before applying:**

```bash
sysctl fs.inotify.max_user_watches
sysctl fs.inotify.max_user_instances
```

---

## 4. "Failed to allocate device vector A (error code system not yet initialized)"

CUDA wasn't ready or visible when the container tried to initialize. Work through this checklist:

### Step 1 — Is the driver loaded on the host?

```bash
nvidia-smi
```

If this fails on the node, the driver daemonset hasn't completed or there's a kernel module conflict.

### Step 2 — Is containerd using the nvidia runtime?

```bash
cat /var/lib/rancher/rke2/agent/etc/containerd/config.toml | grep -i nvidia
```

Expected (confirms toolkit wired in correctly):

```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.'nvidia']
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.'nvidia'.options]
  BinaryName = "/usr/local/nvidia/toolkit/nvidia-container-runtime"
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.'nvidia-cdi']
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.'nvidia-cdi'.options]
  BinaryName = "/usr/local/nvidia/toolkit/nvidia-container-runtime.cdi"
```

### Step 3 — Do the RuntimeClasses exist?

```bash
kubectl get runtimeclass
```

Expected output:

```
NAME                  HANDLER               AGE
nvidia                nvidia                12d
nvidia-cdi            nvidia-cdi            8d
nvidia-experimental   nvidia-experimental   12d
nvidia-legacy         nvidia-legacy         8d
```

### Step 4 — CDI vs Legacy runtime

Both `nvidia` (legacy) and `nvidia-cdi` RuntimeClasses are present. CDI (Container Device Interface) is the newer approach — device injection is handled via a standardized spec rather than runtime hooks. If pods target the `nvidia` RuntimeClass but CDI is the active default in the operator config, there can be a mismatch.

Check which RuntimeClass the validator pod uses:

```bash
kubectl get pod <nvidia-cuda-validator-pod> -n gpu-operator -o jsonpath='{.spec.runtimeClassName}'
```

> **Most likely root cause for H200 + 580.x drivers:** open kernel module incompatibility. Apply `driver.kernelModuleType=proprietary` (see Issue #1546 above).

---

## Summary

| Symptom | Cause | Fix |
|---|---|---|
| `busy or unavailable` with MPS | Pre-Volta GPU — MPS memory limiting unsupported | Don't use MPS on pre-Volta; use time-slicing instead |
| `initialization error` in cuda-validator | 570.x+ driver defaults to open kernel modules; H200 incompatibility | `--set driver.kernelModuleType=proprietary` |
| `too many open files` (fsnotify) | inotify limits exhausted by operator daemonsets | Raise `fs.inotify.max_user_watches` and `max_user_instances` via sysctl |
| `system not yet initialized` | Driver not loaded, containerd not using nvidia runtime, or open module issue | Verify `nvidia-smi`, containerd config, RuntimeClass; set `kernelModuleType=proprietary` |

---

## References

- [NVIDIA Container Toolkit Install Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
- [k8s-device-plugin Issue #647 — MPS on pre-Volta GPUs](https://github.com/NVIDIA/k8s-device-plugin/issues/647)
- [gpu-operator Issue #1546 — 570.x driver CUDA init failure on H200](https://github.com/NVIDIA/gpu-operator/issues/1546)
- [ServerFault — fsnotify inotify limits](https://serverfault.com/questions/1137211/failed-to-create-fsnotify-watcher-too-many-open-files)