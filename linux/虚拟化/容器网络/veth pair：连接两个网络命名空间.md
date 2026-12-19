---
type: 学习笔记
tags: [linux]
summary: 用一对 veth 直连两个网络命名空间，沿着路由和接口验证数据包从哪里发出、在哪里收到。
---

[[Network Namespace|网络命名空间]]把网络栈分开；**veth pair** 像一根两端自带网卡的虚拟网线：一端发出的以太网帧，另一端就会收到。两端都是可命名的 Linux 接口，可以分别放入不同的命名空间。

```mermaid
flowchart LR
    A["lab-veth-a · va · 192.0.2.1/30"] <-->|一对 veth| B["lab-veth-b · vb · 192.0.2.2/30"]
```

## 对照思科模拟器：两台 PC 直连

| 在模拟器画布上做什么 | 在 Linux 里对应哪一步 |
| --- | --- |
| 拖入两台 PC | 用 `ip netns add` 建两个网络空间。这里的「PC」只代表独立的网络栈，不是两台虚拟机。 |
| 选一根网线 | 用 `ip link add va type veth peer name vb` 创建一对已互连的接口：`va`、`vb` 就是线的两头。 |
| 把线两头分别插到两台 PC | 用 `ip link set … netns …` 把已有的两个端点各放进一个空间。 |
| 给两端配置 IP 和掩码，启用接口 | 在各自空间里用 `ip addr add` 配地址和前缀，用 `ip link set … up` 启用接口。 |

排障思路也一样：同网段直连时，A 用 ARP 找的是 **B 的 MAC**，不是网关的 MAC。模拟器里能观察到的这一步，在 Linux 里可以用下面的 `ip neigh` 看结果；帧实际经过的是内核里的 veth 接口。

## 实验：不经过宿主机路由，两个空间能 ping 通吗？

在 Linux 实验机上运行，需要 iproute2、ping 和 sudo。先用 `ip netns list`、`ip -br link` 确认实验名称未被占用；若有重名，不要继续照抄。整个实验不改物理网卡或默认路由。

```bash
sudo ip netns add lab-veth-a
sudo ip netns add lab-veth-b
sudo ip link add va type veth peer name vb
sudo ip link set va netns lab-veth-a
sudo ip link set vb netns lab-veth-b

sudo ip -n lab-veth-a addr add 192.0.2.1/30 dev va
sudo ip -n lab-veth-b addr add 192.0.2.2/30 dev vb
sudo ip -n lab-veth-a link set va up
sudo ip -n lab-veth-b link set vb up
```

移动后，在宿主机上直接运行 `ip link` 看不到 va、vb 是正常的。下面在接口所属的空间检查：

```bash
sudo ip -n lab-veth-a route get 192.0.2.2
sudo ip netns exec lab-veth-a ping -c 2 192.0.2.2
sudo ip -n lab-veth-a neigh show dev va
```

第一条应显示 `dev va src 192.0.2.1`：配上同网段地址时，内核已生成直连路由，不需要默认网关。ping 成功后，邻居表应能看到对端 IP 对应的 MAC。去程是 **A 查路由 → 从 va 发帧 → B 的 vb 收帧**，回程反向。若不通，先用 `ip -n lab-veth-a -br addr` 和 B 的对应命令检查两端是否 UP、地址和前缀是否正确。

清理本次创建的空间（实验命令已退出时，veth 对会随之销毁）：

```bash
sudo ip netns del lab-veth-a
sudo ip netns del lab-veth-b
```

## 什么时候需要 bridge？

两个端点可以用一对 veth 直连。若要让多个容器接入同一个二层网络，一种常见拓扑是：每个容器各用一对 veth，一端在容器内，另一端接宿主机的 [[Linux Bridge：从容器到 PVE 桥接|Linux bridge]]。**veth 是线，bridge 是按 MAC 地址转发帧的交换机**。搭建这种内部网络不需要把宿主机管理网卡接入网桥。

## 参考资料

- [veth(4)：成对接口与跨命名空间连接](https://man7.org/linux/man-pages/man4/veth.4.html)
- [Linux 内核文档：Ethernet Bridging](https://docs.kernel.org/networking/bridge.html)
