---
type: 学习笔记
tags: [homelab]
summary: 判断虚拟机何时适合选 VirtIO 磁盘或网卡，以及为什么安装系统时可能需要额外驱动。
---

VirtIO 是一套半虚拟化设备接口：客户机通过专用驱动与虚拟设备交换请求，不必让宿主机模拟一整套传统硬件。它可用于磁盘和网卡，与负责查询 IP、协调备份的 QEMU Guest Agent 不是同一种东西。

在 PVE 中选择控制器和网卡的例子见 [[PVE 新建虚拟机：机型与 QEMU 代理]]。

## 参考资料

- [Proxmox VE：模拟设备与半虚拟化设备](https://pve.proxmox.com/pve-docs/chapter-qm.html)
