---
type: 学习笔记
tags: [linux]
aliases: [cgroups, 控制组]
summary: 理解 Linux 为什么按组统计和限制资源，并查看进程在 systemd 控制组树中的位置。
---

**cgroup（control group，控制组）让内核按一组进程统计和控制资源，而不必逐个 PID 管理。** 一个组叫 cgroup，多个组叫 cgroups；这一版机制通常写作 **cgroup v2**。

## 用 sshd 理解组、树和控制器

假设 [[systemd 概述|systemd]] 把 SSH 服务放在 `/system.slice/sshd.service`。这条路径把三个概念串了起来：

| 概念 | 看 sshd 的例子 |
| --- | --- |
| **cgroup（控制组）**：哪些进程归在一起？ | `sshd.service` 对应的节点是一个组。sshd 主进程在这里，新建的子进程默认也在这里，除非后来被移走。 |
| **hierarchy（层级树）**：这个组位于哪里？ | 从根组 `/`，经过父组 `system.slice`，再到服务组 `sshd.service`。每个节点都是 cgroup；整棵树才叫 hierarchy。 |
| **subsystem（子系统），也叫 controller（控制器）**：按什么资源管理？ | 在这个组上用 `memory` 控制器管内存，用 `cpu` 控制器管 CPU 时间。控制器不是树上的另一个节点。 |

例如，读到 `/sys/fs/cgroup/system.slice/sshd.service/memory.max`，可以拆成两段：`system.slice/sshd.service/` 是树上**哪个组**，`memory.max` 是该组 **memory 控制器的哪个参数**。若值为 `536870912`（512 MiB），限制的是整个组及其子树的总量，不是每个进程各有 512 MiB。反过来，有组也不等于设置了限额：可以只统计，不单独设限。

**v1 和 v2 的区别**：v1 允许多棵树。如果 CPU 和内存各用一棵树，同一个 sshd 进程可以在 CPU 树属于 A 组，在内存树属于 B 组。v2 使用统一层级：先确定 sshd 在树上的位置，再在那里管理多种资源，不必为每种资源重新分组。

## 控制器和参数：在哪跑、跑多久、用多少

同一组可以同时使用多个控制器。比如 `cpuset` 和 `memory` 是并列的控制器，不是两个组；带点的名字通常是对应的接口文件，有些用于设限，有些只读。

| 控制器 | 管什么 | 常见接口 |
| --- | --- | --- |
| `cpuset` | 任务在哪些逻辑 CPU 上运行 | `cpuset.cpus` 指定 CPU 编号；`cpuset.cpus.effective` 查看实际可用编号 |
| `cpu` | 整组分到多少 CPU 时间 | `cpu.max` 设每个周期的时间配额；`cpu.weight` 调整竞争时的相对权重，不是硬上限 |
| `memory` | 内存用量 | `memory.current` 看当前用量；`memory.high` 设回收和节流阈值；`memory.max` 设硬上限 |
| `io` | 块设备读写速率 | `io.max` 按设备限制每秒读写字节数或操作次数 |
| `pids` | 任务数量（线程也计数） | `pids.current` 看当前数量；`pids.max` 设上限 |

例如，sshd 组实际可用的 CPU 是 `2-3`，而 `cpu.max` 是 `50000 100000`：前者表示可以在 CPU 2、3 上运行，不代表独占；后者表示整组每 100 毫秒合计最多用 50 毫秒 CPU 时间，不是每个 CPU 各有 50 毫秒。

### 可用、启用、设限分别看哪里？

以 `system.slice` 为父组、`sshd.service` 为直接子组，只读观察：

```bash
cd /sys/fs/cgroup/system.slice
cat cgroup.controllers         # 可用：父组能为子组启用哪些控制器？
cat cgroup.subtree_control     # 启用：父组实际为直接子组启用了哪些？
cat sshd.service/memory.max    # 设限：子组自己的内存硬上限是多少？
```

最后一行假设服务路径如上且已启用 memory。读到 `max` 表示**该组没有单独设硬上限**，不是内存无限，祖先组的限制仍然有效。若文件不存在，先核对服务的实际路径，再看父组是否启用了该控制器。

## 与 namespace 的分工

- [[Linux Namespace（命名空间）|Namespace]] 解决「进程看到哪一套资源」，例如在容器里能看到哪些 PID。
- cgroup 解决「这组进程用了多少资源，如何分配或限制」，例如内存总量或 CPU 时间。
- 名称相似的 **cgroup namespace** 只改变进程看到的控制组路径，不会提高或降低它的资源上限。

## 只读观察：我在哪个组？

```bash
cat /proc/self/cgroup
systemd-cgls
```

第一条查的是 cat 进程自己，它通常继承当前 shell 的控制组。若看到 `0::/user.slice/…`，双冒号后面就是它在当前视图中的 v2 路径。第二条把组和进程按树展开：找一个运行中的服务，可以看到哪些进程被归在一起。

在运行 SSH 服务的机器上，可用 `systemctl show -p ControlGroup --value sshd.service` 查看它实际所在的路径；若单元名是 `ssh.service`，替换名称即可。

## 参考资料

- [Linux 内核文档：Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [cgroups(7)：控制器与 v1、v2 的层级模型](https://man7.org/linux/man-pages/man7/cgroups.7.html)
