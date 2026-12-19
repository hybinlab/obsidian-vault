---
type: 学习笔记
tags: [homelab]
summary: 区分把物理设备直接分配给虚拟机和向虚拟机提供模拟设备这两种方式。
---

PCI 设备直通是把宿主机上的物理 PCI 或 PCIe 设备分配给虚拟机，让客户机用自己的驱动操作它，而不是操作一个模拟设备。例如，虚拟机可以直接使用分配给它的物理显卡。

PVE 的机型选择见 [[PVE 新建虚拟机：机型与 QEMU 代理]]。

## 参考资料

- [Proxmox VE 管理指南：PCI(e) 直通](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_pci_passthrough)
