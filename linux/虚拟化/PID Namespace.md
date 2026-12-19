---
type: 学习笔记
tags: [linux]
summary: 从宿主机和容器两个角度读懂 PID 映射，并用 Bash 验证谁会成为 PID 1。
---

## 同一个进程，为什么有两个 PID？

父子关系指的是**命名空间**。横着读下表，每行始终是同一个进程，不是一个进程又创建了另一个：

| 观察对象 | 父空间里看 | 子空间 A 里看 | 子空间 B 里看 |
| --- | --- | --- | --- |
| A 的第一个进程 | PID 3 | PID 1 | 看不到 |
| B 的第一个进程 | PID 4 | 看不到 | PID 1 |

3 和 4 是示意编号。父空间能看到子空间的进程；两个同级子空间不能通过自己的 PID 视图看到对方的进程。

## 实验：让 Bash 成为 PID 1


在 Linux 实验机上执行，无需安装 Docker：

```bash
sudo unshare --pid --fork --mount-proc bash --norc
```

进入新 Bash 后执行：

```bash
echo $$
ps -eo pid,ppid,comm
exit
```

- **为什么是 1？** `--pid` 为子进程准备新的 PID 命名空间，`--fork` 让 Bash 作为其中第一个进程启动。因此 Bash 展开 `$$` 得到 1；宿主机仍能用另一个 PID 看到同一个 Bash。
- **为什么还要挂载 proc？** `ps` 从 [[linux/Linux使用者/进程管理/proc进程与系统信息|/proc]] 枚举进程。`--mount-proc` 同时创建挂载命名空间，在里面重新挂载 proc。这样 `ps` 通常只列出 Bash 和这次运行的 ps，而不会沿用宿主机的进程列表。
- **隔离了多少？** 这次只新建了 PID 和 Mount 命名空间，没有隔离网络，也没有新增 CPU 或内存配额。`exit` 退出实验 Bash，回到原来的终端。


## 如果 PID 1 换成 systemd？

PID 1 是位置，不指定程序。Bash 会给你提示符；systemd 则会尝试初始化环境并启动默认目标所需的单元。不要在日用宿主机上直接替换运行：这个实验没有独立根文件系统，也没有为 systemd 委派 cgroup。

挂载视图实验见 [[Mount Namespace]]。返回 [[Linux Namespace（命名空间）]]。

## 参考资料

- 《自己动手写 Docker》，第 2 章。
- [pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)
- [systemd 容器运行环境](https://systemd.io/CONTAINER_INTERFACE/)
