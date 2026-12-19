---
type: 学习笔记
tags: [homelab]
summary: 在单节点 PVE 上创建 Linux 或 Windows 虚拟机时，按向导选择启动方式、磁盘、CPU、内存和网络，并辨别哪些默认值值得改。
---

# PVE 新建虚拟机：从 General 到 Network

## 先看配置清单

以下是单节点 homelab **全新安装**的起点，不是最低要求。导入旧系统盘优先匹配原来的固件和磁盘控制器；需要跨节点在线迁移时，不照抄 CPU 类型。

| 设置 | 现代 Linux 轻量服务器 | Windows 11 普通桌面 |
|---|---|---|
| 机型 / 固件 | q35、OVMF、添加 EFI 磁盘 | q35、OVMF、添加 EFI 磁盘并预注册密钥、TPM 2.0 |
| 系统盘 | SCSI + VirtIO SCSI single，开 IO Thread | 同左；另挂 [[wiki/VirtIO|VirtIO]] 驱动 ISO |
| CPU / 内存示例 | host，1 插槽 × 2 核，2 GiB | host，1 插槽 × 4 核，8 GiB |
| 网卡 | VirtIO，接目标网桥 | 同左，准备 NetKVM 驱动 |
| QEMU 代理 | PVE 勾选，客户机安装并运行服务 | 同左，装网卡驱动不等于装了代理 |

## General：这台 VM 在哪里、何时启动？

- **Node / VM ID / Name**：节点是运行 VM 的物理主机；VM ID 要在集群内唯一，没有编号规划就用自动分配；名称按用途起，例如 `debian-monitor`。没有分组授权需求，资源池可留空。
- **Start at boot**：宿主机开机后自动启动 VM，适合 DNS、监控等常驻服务。最后一页的“创建后启动”只决定**这一次**是否立即开机。

## OS：安装介质与系统类型是两回事

ISO 是实际启动的安装介质；OS 类型和版本是让 PVE 为客户机选择合适的默认配置，**选了 Windows 不会自动安装 Windows**。装 Windows 时可同时挂载系统 ISO 和 VirtIO 驱动 ISO；两者用途不同，都不要拿来当系统盘。

## System：选主板、固件与代理

### 机型：打算直通 PCIe 设备时优先选 q35

“机型”决定虚拟机看到什么样的主板。如果以后打算把宿主机的显卡、网卡等交给虚拟机使用（[[wiki/PCI 设备直通|PCI 设备直通]]），新建时优先选 **q35**。与传统的 i440fx 机型不同，q35 提供虚拟 PCIe 总线，可以让客户机把直通设备识别为 PCIe 设备。

选 q35 是为了支持这种连接方式，不是因为它一定更快。仅选择机型也不会自动完成直通。

### BIOS、EFI 磁盘与 TPM

- **SeaBIOS / OVMF**：前者使用传统 BIOS 引导，后者使用 UEFI。全新现代系统优先用 OVMF；迁入一块用传统 BIOS 安装的旧盘，优先用 SeaBIOS。机型选的是主板，固件选的是启动方式，二者不是同一开关。
- **EFI 磁盘**保存启动顺序、Secure Boot 密钥等 UEFI 变量，通常放在与系统盘相同的存储。它**不是**系统盘上保存引导程序的 EFI 系统分区。预注册密钥用于验证受信任的引导程序；Linux 按发行版及引导程序签名情况决定。
- **TPM / 显卡**：按标准配置安装 Windows 11 时添加 TPM 2.0；普通 Linux 服务没有明确需求就不加。虚拟显卡一般保留默认，方便通过 PVE 控制台装机。

### QEMU 代理：PVE 里勾选，虚拟机里运行

对自己管理的常规 VM，可以默认勾选“Qemu 代理”，并把安装代理列为装机步骤。勾选只是打开通信通道，不会替客户机安装软件；如果不打算运行代理，就不用勾选。

- **查看 IP**：虚拟机内的 QEMU Guest Agent（Linux 软件包通常叫 `qemu-guest-agent`）运行后，PVE 才能向它查询网卡地址并显示在“概述”页。这里没显示 IP，不代表虚拟机没联网；可先在客户机内查看实际地址，再检查代理服务。
- **备份**：PVE 可以通过代理让客户机刷写数据、短暂冻结文件系统，再解冻，以提高备份的文件系统一致性。

Windows 安装示例见 [[PVE_安装_Windows_Step_By_Step#安装 QEMU guest-agent|在 Windows 客户机中安装代理]]。

## Disks：控制器、总线、存储各管一层

**VirtIO SCSI single** 是虚拟控制器，**SCSI** 是系统盘的接入方式，**local-lvm** 则是数据落在哪个存储后端。Windows 安装器找不到这块 SCSI 盘时，从驱动 ISO 加载对应系统和架构的 `vioscsi` 驱动，不是重装 QEMU Agent。

| 选项 | 选择依据 |
|---|---|
| IO Thread | 配合 VirtIO SCSI single 可开启，让磁盘 I/O 由独立线程处理；不改变客户机核数。 |
| Cache | 普通场景保留默认。不清楚后端的写入保证或掉电保护时，不为跑分改成 write back 或 unsafe。 |
| Discard | 后端支持空间回收时可开，例如精简置备的 local-lvm。客户机还须发出 TRIM/UNMAP；删除文件不等于宿主机可用空间立刻增加。 |
| SSD 仿真 | 告诉客户机这不是旋转磁盘；不会提高物理盘速度，也不能代替 Discard。 |
| 容量与格式 | 按实际数据量和增长量选容量。格式由后端决定，local-lvm 上只能用 raw 是正常的；精简置备也要监控物理剩余空间。 |

## CPU：客户机看到几核，和它能用多少算力，是两个问题

| 选项 | 怎么选 |
|---|---|
| Sockets / Cores / VCPUs | 小 VM 用一个插槽即可。插槽 × 每插槽核心数决定 vCPU 数量上限；高级项 VCPUs 用于指定启动时启用几个，主要用于后续热添加。不做热添加就保留默认。 |
| Type / Extra CPU Flags | 单节点、不需在线迁移时可选 `host`，向客户机暴露宿主 CPU 特性。要跨不同型号主机迁移时选各节点共同支持的 CPU 型号。Flags 是在所选型号上额外暴露或隐藏特性，不是加速档位；没有明确需求就不改。 |
| CPU Limit / CPU Units | Limit 是硬上限：4 vCPU、Limit = 2，客户机仍看见 4 核，但合计最多使用约 2 个宿主逻辑 CPU 的算力。Units 是争用时的相对权重，不是预留或封顶；只想让重要 VM 忙时优先，应调权重。 |
| NUMA | 让客户机了解不同 CPU 与内存之间的访问距离。大型 VM 跨宿主 NUMA 节点时再规划拓扑；普通小 VM 保留默认。 |

## Memory：固定预算、动态回收与去重

先给宿主机和存储服务留足内存，再给 VM 分配预算。

- **固定内存**：最小值等于配置内存即可。适合想要稳定预算的数据库或排障环境；保留气球设备用于内存统计，并不等于一定会动态缩容。
- **内存气球（Ballooning）**：客户机驱动配合宿主回收或归还内存。希望多台轻载 VM 共用空闲容量时，可把最小值设得低于上限，但不能低到让应用频繁换页。
- **Shares** 是自动分配内存时的相对权重，通常保持默认；它不是让两台 VM 读写同一片内存。
- **KSM（同页合并）** 是宿主机把内容相同的内存页合并，写入时再分开。它不是气球，也不保证能省下多少内存，不要按预计去重收益超配。

## Network：先选接到哪儿，再选网卡型号

- **Bridge**：选择实际连到目标网络的 [[Linux Bridge：从容器到 PVE 桥接|Linux 网桥]]。`vmbr0` 只是常见名称，不代表必然能上外网。接错网桥时，换网卡型号没用。
- **Model**：现代 Linux 和已准备好驱动的 Windows 选 VirtIO；老系统缺驱动时可选模拟网卡 E1000。Windows 安装后没有网卡，先检查 `NetKVM` 驱动。
- **MAC / VLAN Tag / Firewall**：MAC 通常自动生成。网络未划分 VLAN 就留空；使用 VLAN 时按网络规划填写，并核对网桥和上联配置。Firewall 复选框不能替代实际的放行和阻断规则。

**点“完成”前核对三件事**：固件能否引导系统盘？安装器能否识别磁盘和网卡？所选网桥是否通向目标网络？先确认能启动、能装、能联网，再考虑权重、NUMA 或缓存调优。

## 参考资料

- [Proxmox VE 管理指南：QEMU/KVM 虚拟机](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [Proxmox 官方论坛：概述页显示 IP 的条件](https://forum.proxmox.com/threads/no-view-of-ip-addresses-in-ve-8.136357/)
- [Proxmox VE：qm 配置项与参数](https://pve.proxmox.com/pve-docs/qm.1.html)
- [Proxmox VE：Windows 11 客户机安装建议](https://pve.proxmox.com/wiki/Windows_11_guest_best_practices)
- [Fedora virtio-win：教程指定的 Windows 驱动 ISO（0.1.302-1，固定版本）](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.302-1/virtio-win.iso)
