# PCI Passthrough Debugging Guide

This document captures the key Linux commands used to debug PCI passthrough, NUMA, and memory layout issues.

## System and Firmware Diagnostics

Inspect kernel messages for memory, NUMA, ACPI node, and firmware issues:

```bash
dmesg | grep -iE "srat|numa|acpi.*node|firmware bug"
```

Check available memory:

```bash
free -h
```

Inspect NUMA node sizes:

```bash
numactl --hardware | grep -E "node 2[123] size"
```

Show the kernel command line:

```bash
cat /proc/cmdline
```

Review recent system event log entries from IPMI:

```bash
ipmitool sel list | tail -80
```

Inspect memory-related kernel messages:

```bash
dmesg | grep -iE "memory|e820|reserved" | head -50
```

## PCI Passthrough Debug Steps

### Step 1: Identify the GPU device

List PCI devices and locate the relevant GPU or passthrough device:

```bash
lspci | grep -i nvidia
```

### Step 2: Check the device's IOMMU group

Find the IOMMU group for the GPU device:

```bash
readlink /sys/bus/pci/devices/0000:03:00.0/iommu_group
```

This command returns the IOMMU group path, which tells you which devices share the same isolation boundary.

### Step 3: List all devices in the IOMMU group

Inspect every device in the group and show its PCI identification:

```bash
for d in /sys/kernel/iommu_groups/15/devices/*; do
  lspci -nns "$(basename "$d")"
done
```

This helps verify that all devices in the group are accounted for and displayed with their numeric IDs.

## Notes

- Use the IOMMU group output to determine whether additional devices share the same group.
- If a passthrough VM fails because the group is not viable, inspect driver binding and VFIO ownership for every device in the group.
