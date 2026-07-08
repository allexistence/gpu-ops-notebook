# PCI Passthrough Notes

This document explains how to inspect PCI device binding and IOMMU group relationships in Linux sysfs.

## Inspecting a PCI Device

Use `lspci` to inspect a specific PCI device by its address:

```bash
lspci -nnk -s 12:00.0
```

## Check IOMMU Group Devices and Drivers

List all devices in a specific IOMMU group and show their bound drivers:

```bash
for d in $(ls /sys/kernel/iommu_groups/20/devices/); do
  echo -n "$d -> "
  readlink /sys/bus/pci/devices/$d/driver 2>/dev/null | xargs basename || echo "no driver"
done
```

Example output:

```text
0000:10:01.0 -> pcieport
0000:10:02.0 -> pcieport
0000:10:03.0 -> pcieport
0000:10:04.0 -> pcieport
0000:10:05.0 -> pcieport
0000:10:06.0 -> pcieport
0000:10:07.0 -> pcieport
0000:10:1f.0 -> pcieport
0000:11:00.0 -> vfio-pci
0000:11:01.0 -> vfio-pci
0000:12:00.0 -> mpt3sas
```

Use `lspci -s` on a PCI bridge or root port to inspect ACS support:

```bash
lspci -s 10:01.0 -vvv | grep -i acs
```

## Why `driver` Appears to List Multiple Devices

The path `/sys/bus/pci/devices/0000:20:00.0/driver` is a symlink to the driver's directory, not a folder belonging to the device itself.

When you list it, you see all devices bound to that driver.

For example:

```bash
ls /sys/bus/pci/devices/0000:20:00.0/driver
```

may show:

```text
0000:21:00.0  0000:11:00.0  0000:11:01.0  0000:20:00.0  0000:20:01.0  bind  module  new_id  remove_id  uevent  unbind
```

That is expected when the device is bound to `vfio-pci`.

## Understanding the Relationship

The relationship is two-way:

- `/sys/bus/pci/devices/0000:20:00.0/` — the device's own directory
  - `driver` → symlink out to its driver
  - `iommu_group` → symlink to its IOMMU group
  - `vendor`, `device`, `resource`, etc. — device attributes

- `/sys/bus/pci/drivers/vfio-pci/` — the driver's directory
  - `0000:21:00.0` → symlink back to the device
  - `0000:11:00.0` → symlink back to the device
  - `0000:11:01.0` → symlink back to the device
  - `0000:20:00.0` → symlink back to the device
  - `0000:20:01.0` → symlink back to the device
  - `bind`, `unbind`, `new_id` — driver control files

So seeing multiple devices listed under the driver simply confirms that all of them are bound to the same driver.

## Key Point

The device's `driver` symlink points to the driver, and the driver directory points back to all devices bound to it. This is normal behavior and indicates correct VFIO binding.
