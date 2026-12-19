---
type: 学习笔记
tags: [linux]
summary: 区分 Linux 命名空间隔离的资源，并按类型查找对应实验。
---

**Namespace（命名空间）让一组进程看到某一类系统资源的独立视图。** 重点在于「某一类」：两个进程可以共享网络，却看到不同的挂载点。它们用的还是同一个 Linux 内核，并没有启动另一台虚拟机。

| 命名空间 | 隔离什么 | 直观例子 |
| --- | --- | --- |
| PID | 进程编号及可见范围 | 容器内的 PID 1，在宿主机上是另一个 PID |
| Mount | 挂载点视图 | 可以单独挂载一份符合容器进程视图的 `/proc`；并非复制磁盘文件 |
| Network | 网卡、路由、端口等 | 不同网络命名空间里的服务可以各自监听 TCP 80 |
| UTS | 主机名等 | 容器可以有不同于宿主机的 hostname |
| User | 用户和组 ID 的映射 | 容器里的 UID 0 可以映射到宿主机的普通用户，并不等于宿主机 root |

另外还有 IPC（进程间通信资源）、Cgroup（cgroup 路径视图）和 Time（部分系统时钟）。**Cgroup 命名空间不负责限额**：改变进程看到的 cgroup 路径，和用 [[cgroup v2（控制组）|cgroup 控制器]]限制内存、CPU，是两件事。

## 分项实验

- [[PID Namespace]]：同一进程的内外编号，以及为什么要重挂 /proc。
- [[UTS Namespace]]：修改空间内的主机名，再回到宿主机对照。
- [[IPC Namespace]]：用两个终端观察共享内存段是否可见。
- [[Mount Namespace]]：同一路径在内外为什么能读到不同文件。
- [[User Namespace]]：内层 UID 0 与宿主机普通用户的映射。
- [[Network Namespace]]：用接口、路由和 localhost 理解网络隔离。

## 参考资料

- [namespaces(7)：命名空间的类型及作用](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [unshare(1)：命令选项与 PID 命名空间示例](https://man7.org/linux/man-pages/man1/unshare.1.html)
