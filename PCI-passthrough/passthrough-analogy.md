# VFIO Passthrough and IOMMU Guide

This document explains how PCI passthrough works with VFIO, why the IOMMU is necessary, and how to inspect device binding and group membership on Linux.

## Overview

- Use `lspci -nnk | grep -A3 -i nvidia` to find the actual PCI address of your GPU.
- Without ACS (Access Control Services) enabled, devices behind the same root port can do peer-to-peer DMA and bypass the IOMMU.
- The kernel groups devices it cannot isolate into the same IOMMU group; all devices in that group must go to the same VM.

## IOMMU Groups

The kernel exposes IOMMU groups under `/sys/kernel/iommu_groups/`. These groups represent the hardware-enforced isolation boundaries used to contain DMA traffic.

### Inspect all groups

```bash
find /sys/kernel/iommu_groups -type l
```

### Extract the group ID from a path

```bash
awk -F/ '{print $5}' /sys/kernel/iommu_groups/12/devices/0000:03:00.0
```

## Checking VFIO Devices

Inspect VFIO device nodes and group ownership:

```bash
lsof /dev/vfio/*
ls -la /dev/vfio/
```

Check whether your device is bound to `vfio-pci`:

```bash
find /sys/bus/pci/drivers/vfio-pci/ -name "0000:*"
```

Example output:

```text
/sys/bus/pci/drivers/vfio-pci/0000:16:00.0
/sys/bus/pci/drivers/vfio-pci/0000:15:00.0
/sys/bus/pci/drivers/vfio-pci/0000:14:00.0
/sys/bus/pci/drivers/vfio-pci/0000:13:00.0
/sys/bus/pci/drivers/vfio-pci/0000:12:00.0
```

Example `/dev/vfio/` contents:

```text
16  18  39  vfio
```

Meaning:

- `/dev/vfio/vfio` — VFIO container device (always present)
- `/dev/vfio/<N>` — IOMMU group exposed, bound and waiting
- `0000:xx:xx.x` — GPU (and likely audio function) bound to `vfio-pci`

When a device is bound to `vfio-pci`, the GPU is no longer owned by the host kernel and the group file descriptor is waiting for QEMU to open it.

## What Happens When a VM Starts Passthrough

1. QEMU opens `/dev/vfio/vfio` and creates a VFIO container.
2. QEMU opens `/dev/vfio/<N>` and adds the IOMMU group to the container.
3. The IOMMU is programmed with the VM's address space.
4. `lsof /dev/vfio/*` should show the `qemu-system-x86_64` PID holding both file descriptors.

## Hardware + Kernel — IOMMU group creation
The IOMMU hardware (Intel VT-d / AMD-Vi) enforces isolation boundaries based on PCI topology — PCIe root ports, switches, ACS capability. 
The kernel reads this topology at boot and creates the group structure under /sys/kernel/iommu_groups/. 
This is purely topological — it has nothing to do with virtualization yet.

## Driver binding — vfio-pci takes ownership
When you unbind a device from its native driver (nvidia, xhci_hcd, etc.) and bind it to vfio-pci, 
the kernel hands that PCI function to the VFIO subsystem. 
The device is now inert from the host's perspective — no host driver is using it.

## VFIO — exposes the group as a file
Once all devices in an IOMMU group are bound to vfio-pci (the whole group, not just one function), 
the VFIO subsystem materializes /dev/vfio/<group_id>. This is the userspace handle to that isolation domain.

## Passthrough Workflow

```text
PCI topology → IOMMU groups (kernel)
                    ↓
         vfio-pci driver binding
                    ↓
         /dev/vfio/<N> appears (VFIO)
                    ↓
         QEMU opens fd → programs IOMMU → VM owns device
```

## DMA and IOMMU

DMA enables devices to read and write system RAM directly without involving the CPU for each transfer. That makes it fast, but also dangerous.

When QEMU assigns the device to a VM, the kernel programs the IOMMU with only that VM's guest physical memory ranges. The device can then access only the VM's memory; the host and other VMs remain invisible at the hardware level.

### Why IOMMU is necessary

A device with DMA access can, in principle, read or write any physical RAM address, including other VMs' memory, kernel memory, or credentials.

```text
Malicious / buggy device
        ↓
DMA to physical address 0x1000000   ← could be another VM's memory
        ↓
Security boundary completely broken
```

The IOMMU acts as an MMU for devices:

- translates device-visible addresses (IOVAs) to physical addresses
- allows only explicitly mapped ranges
- faults on any access outside the allowed ranges

```text
Device → IOMMU → RAM
         ↑
    only mapped ranges allowed
    everything else → fault
```

## Kernel Inspection Commands

Inspect all IOMMU group symlinks:

```bash
find /sys/kernel/iommu_groups -type l
```

Inspect PCI device driver binding:

```bash
ls -la /sys/bus/pci/devices/
ls -la /sys/bus/pci/devices/0000:12:00.0/driver
```

If `/sys/bus/pci/devices/0000:12:00.0/driver` points to `vfio-pci`, the device is ready for passthrough.

## VFIO and the Filesystem

The PCI device tree is exposed through sysfs:

- `/sys/bus/pci/devices/` — all PCI devices
- `/sys/bus/pci/devices/0000:12:00.0/driver` — symlink to the current driver
- `/sys/bus/pci/devices/0000:12:00.0/driver → vfio-pci` — means the device is ready for passthrough

## Exclusive Access

When QEMU opens `/dev/vfio/39`, the kernel grants exclusive access to that group. No other process, including a second VM, can open it until the first VM terminates.

This is why splitting devices in a single IOMMU group across two VMs fails: both VMs need the same group, but only one can own it at a time.

Inspect group membership:

```text
/sys/kernel/iommu_groups/
/sys/kernel/iommu_groups/39/devices/
```

## Driver Binding Sequence

1. Device starts with a native host driver (for example `nvidia` or `nouveau`).
2. Passthrough is enabled in the UI.
3. `pcidevices-controller` unbinds the native driver and binds `vfio-pci`.
4. `vfio-pci` creates `/dev/vfio/39`.
5. QEMU opens `/dev/vfio/39` and the device is mapped directly into the VM.
6. When the VM stops, the file descriptor is released and the group becomes available again.

Check who currently holds a group:

```bash
lsof /dev/vfio/*
```

## Harvester / KubeVirt Allocation Chain

### PCIDevice CR (Harvester)

`pcidevices-controller` discovers hardware and creates CRs with address, IOMMU group, and driver information.

Example:

```bash
kubectl get pcidevice host1-000012000 -o yaml
```

```yaml
status:
  address: 0000:12:00.0
  iommuGroup: "39"
  kernelDriverInUse: vfio-pci
```

### permittedHostDevices (KubeVirt CR)

This tells the device plugin which vendor IDs are allowed. One entry per device type can cover many physical cards.

```yaml
pciHostDevices:
- pciVendorSelector: "1234:5678"
  resourceName: "gpu.example.com/GPU_A"
```

### Device plugin allocation

The device plugin reads `permittedHostDevices`, maps logical resources to physical PCI addresses, and writes the checkpoint to:

```text
/var/lib/kubelet/device-plugins/kubelet_internal_checkpoint
```

Example checkpoint structure:

```json
{"Data":{"PodDeviceEntries":[{"PodUID": "30884a5d...","ResourceName": "gpu.example.com/GPU_A","DeviceIDs": {"0": ["0000:14:00.0","0000:15:00.0","0000:16:00.0"]}}]}}
```

### Virt-handler → libvirt → QEMU

The checkpoint is read and physical addresses are injected into the domain XML.

Example QEMU device configuration:

```json
-device {"driver":"vfio-pci",
         "host":"0000:14:00.0",
         "id":"ua-hostdevice-...-000040000"}
```

## VM Direct Hardware Access

When the VM starts, QEMU opens the VFIO group node (for example `/dev/vfio/16`) and maps GPU BAR regions directly into the guest address space.

## Kubernetes Node Device Summary

Inspect node device capacity and allocation:

```bash
kubectl describe node host1 | grep -A5 AD102GL
```

Example output:

```text
Capacity:
  gpu.example.com/GPU_A: 5
Allocatable:
  gpu.example.com/GPU_A: 5
Allocated:
  gpu.example.com/GPU_A: 3
```

## Validation: 

### Is the Device Bound to vfio-pci?

```bash
for dev in 40 41 1d aa ab; do
  echo -n "0000:${dev}:00.0: "
  cat /sys/bus/pci/devices/0000:${dev}:00.0/driver/module/drivers \
    2>/dev/null || echo "no driver"
done
```

## Additional Troubleshooting Steps

#### Who holds each VFIO group?

```bash
lsof /dev/vfio/*
```

### What did QEMU actually receive?

```bash
kubectl exec -n default <virt-launcher-pod> \
  -c compute -- env | grep PCI_RESOURCE
```

Example output:

```text
PCI_RESOURCE_GPU_EXAMPLE_COM_GPU_A=0000:14:00.0,0000:15:00.0,0000:16:00.0
```

### Check virt-launcher logs for errors

```bash
kubectl logs -n default <virt-launcher-pod> | grep -i "vfio\|group\|busy\|viable"
```

Common errors:

- `group 16 is not viable`
  - not all devices in group 16 bound to `vfio-pci`
  - or group 16 is held by another VM
- `Could not open '/dev/vfio/39': Device or resource busy`
  - group 39 held by another running VM
- `non unique alias detected`