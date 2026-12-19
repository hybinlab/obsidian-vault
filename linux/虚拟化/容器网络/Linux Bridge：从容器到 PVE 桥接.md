---
type: 学习笔记
tags: [linux, 网络]
summary: 从 PVE 的 vmbr0 读懂容器和虚拟机接在哪台虚拟交换机上，并判断流量是否需要物理上联或网关。
---
在思科模拟器里拖一台二层交换机，再给设备接线；在 PVE 里给虚拟机网卡选 `vmbr0`，相当于选它接入哪台交换机。**网桥是交换机，不是网线，也不是默认网关。**

## 沿着一帧看拓扑

```mermaid
flowchart LR
    CT["LXC 容器网卡"] <-->|veth 对| BR["vmbr0 · Linux 网桥"]
    VM["虚拟机网卡"] <-->|宿主机侧 TAP 接口| BR
    BR <-->|物理上联 eno1| LAN["局域网交换机"]
```

- **容器**：[[veth pair：连接两个网络命名空间|veth pair]] 的一端在容器里，宿主机一端是网桥的端口。
- **虚拟机**：客户机看到自己的虚拟网卡，宿主机侧通常通过 TAP 将以太网帧接入网桥。
- **网桥**：根据收到帧的源 MAC 学习哪个地址在哪个端口，再按目的 MAC 转发。VMware、VirtualBox 的桥接也可以用这个二层模型理解，不代表底层都是 Linux Bridge。

## 两台虚拟机互 ping，需要接物理网卡吗？

**不需要。** 只要两者在同一宿主机、同一网桥和 VLAN，IP 在同一子网且策略允许，帧就能从一个虚拟端口直接转发到另一个，不用出物理网卡，也不用经过默认网关。

把 `eno1` 加到网桥，是把这台虚拟交换机接到外部局域网。**桥接不做地址转换，也不保证能上网**：跨子网仍需路由；是否使用 [[容器网络 NAT：出站伪装与端口映射|NAT]] 是另一个问题。

读 PVE 拓扑时先找两样：**客户机接在哪座桥？这座桥有没有上联？** 在宿主机上可用 `ip link show master vmbr0` 只读查看直接接入的端口。不要为验证拓扑而把正在承载 SSH 的物理网卡临时加入网桥。

创建 VM 时如何选择网桥和虚拟网卡，见 [[PVE 新建虚拟机：机型与 QEMU 代理#Network：先选接到哪儿，再选网卡型号|PVE 新建虚拟机的网络设置]]。

两个容器分属不同节点时，见 [[跨主机容器网络：IPAM、封包与路由]]。

## 参考资料

- [Linux 内核文档：Ethernet Bridging](https://docs.kernel.org/networking/bridge.html)
- [Proxmox VE 管理指南：Default Configuration using a Bridge](https://pve.proxmox.com/pve-docs-7/pve-admin-guide.pdf#page=52)
