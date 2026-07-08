# Bind and Unbind Guide

## Steps

- `lspci -nn | grep -i nvidia` (Note the PCI ID, e.g. `0000:b3:00.0`)
- Replace `<PCI_ID>` with your GPU's ID:
- `echo <PCI_ID> > /sys/bus/pci/devices/<PCI_ID>/driver/unbind` (the location may be different in Harvester; simply hit the tab button)
- `echo vfio-pci > /sys/bus/pci/devices/<PCI_ID>/driver_override` (check first if `driver_override` directory exists in Harvester OS)
- Then follow the VM instance events to see if the PCI device is picked up.
- If it is not picked up, then:
  - `echo <PCI_ID> > /sys/bus/pci/drivers/vfio-pci/bind`


## Example Error

```text
Server error. command SyncVMI failed: "LibvirtError(Code=1, Domain=10, Message='internal error: QEMU unexpectedly closed the monitor (vm='default_fg-sc-gpu2'): 2026-06-11T03:30:54.057492Z qemu-system-x86_64: -device {"driver":"vfio-pci","host":"0000:41:00.0","id":"ua-hostdevice-gpu-0000aa000","bus":"pci.15","addr":"0x0"}: 
vfio 0000:21:00.0: group 61 is not viable
Please ensure all devices within the iommu_group are bound to their vfio bus driver.')"
```


## Verify Binding on Harvester Nodes

- `dmesg | grep vfio`
  - You should see logs confirming the GPU is now bound to `vfio-pci`.


## When Bind/Unbind Actually Matters

Bind/unbind is about which kernel driver owns a device. It comes into the picture at exactly these moments:

### 1. Enabling Passthrough (the main event)

The device must move from its native driver to `vfio-pci`:

```text
Fresh node boot:
  GPU owned by nvidia/nouveau driver (host can use it)
        ↓
You click "Enable Passthrough" in Harvester
        ↓
pcidevices-controller does:
  echo 0000:aaaaxsc:00.0 > /sys/bus/pci/drivers/nvidia/unbind     ← UNBIND
  echo 0000:aababab:00.0 > /sys/bus/pci/drivers/vfio-pci/bind     ← BIND
        ↓
GPU now owned by vfio-pci → /dev/vfio/39 created → VM-ready
```

This happens once per device. Harvester automates it.

### 2. Disabling Passthrough (the reverse)

Returning the GPU to the host:

- unbind from `vfio-pci`
- bind back to `nvidia`
- host can use GPU again

This is what "Disable Passthrough" in the UI does — and on your Harvester version, each toggle also appends duplicate `permittedHostDevices` entries (bug #10008). This is exactly how your cluster got into this mess.


## Recovery from a Broken Binding

Only needed when `lspci -k` shows the wrong driver or no driver:

- `Kernel driver in use: nvidia` → needs unbind/bind to `vfio-pci`
- `Kernel driver in use: (nothing)` → needs bind to `vfio-pci`
- `Kernel driver in use: vfio-pci` → leave it alone ✅ (your case)


## When Bind/Unbind Does NOT Come Into the Picture

- VM start/stop → opens/closes `/dev/vfio/N` (file descriptor, not binding)
- Device allocation → kubelet checkpoint mapping (your actual bug)
- Group ownership → exclusive fd held by QEMU (your other bug)
