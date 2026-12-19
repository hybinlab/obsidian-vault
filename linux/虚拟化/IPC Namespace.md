---
type: 学习笔记
tags: [linux]
summary: 用两个终端验证共享内存段的可见范围，区分 IPC 资源隔离和禁止进程通信。
---

IPC（_Inter-Process Communication_，） 是进程间通信。比如两个进程可以连接同一块共享内存，一个写入，另一个读取。IPC 命名空间让每个空间拥有自己的一套 **System V IPC 对象**（共享内存段、消息队列、信号量）和 **POSIX 消息队列**。普通管道和 TCP 连接不归它隔离。

教材里的 `CLONE_NEWUTS | CLONE_NEWIPC` 是按位或：两种隔离同时开启，相当于用 `unshare --uts --ipc sh` 启动 shell。只验证 IPC 不需要加 UTS。

## 实验：同一台机器，两份共享内存清单

1. 在终端 A 执行 `sudo unshare --ipc sh`，再执行 `ipcmk -M 4096`，创建一段 4 KiB 的共享内存。
2. 在 A 执行 `ipcs -m`，能列出刚创建的段。保持这个 shell 不退出。
3. 在宿主机终端 B 执行 `ipcs -m`。它列的是 B 所在空间的对象，不会因为 A 的创建操作而多出一项。两个空间即使碰巧出现相同编号，也不代表同一个段。
4. 在 A 执行 `exit`。本实验的新 IPC 空间随最后一个进程退出而释放，其中的共享内存段也随之清理。

返回 [[Linux Namespace（命名空间）]]。

## 参考资料

- 《自己动手写 Docker》，第 2 章。
- [ipc_namespaces(7)](https://man7.org/linux/man-pages/man7/ipc_namespaces.7.html)
