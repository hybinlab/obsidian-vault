---
tags:
  - linux
  - 进程管理
type: 学习笔记
---
# `/proc`：进程与系统信息

`/proc` 是 Linux 的 **procfs（进程文件系统）**，不是普通磁盘目录。内核将进程和系统的部分状态以文件形式呈现，供用户和程序查询；内容会随系统运行而变化。

`/proc/*` 中的 `*` 通常表示通配符，指 `/proc` 下的各个条目。最常见的是以 PID 命名的进程目录。

## `/proc/<PID>/`：进程信息

目录名通常是进程的 PID，例如 `/proc/1234/`。常见条目：

| 路径 | 内容 |
| --- | --- |
| `status` | 进程状态、PID/PPID、用户 ID、内存等摘要 |
| `cmdline` | 启动命令及参数 |
| `stat` | 进程状态和多项数值统计，格式较紧凑 |
| `fd/` | 该进程打开的文件描述符 |
| `cwd` | 指向进程当前工作目录的链接 |
| `exe` | 指向进程正在执行程序文件的链接 |

特殊目录 `/proc/self/` 指向**正在读取它的进程**对应的目录。

示例：

```bash
cat /proc/1234/status
readlink /proc/1234/exe
ls -l /proc/1234/fd
```

## `/proc` 下的系统信息

| 路径 | 内容 |
| --- | --- |
| `/proc/cpuinfo` | CPU 信息 |
| `/proc/meminfo` | 内存信息 |
| `/proc/uptime` | 系统运行时间 |
| `/proc/mounts` | 当前挂载信息 |
| `/proc/sys/` | 部分内核运行参数；其中一些参数可写 |

不要随意修改 `/proc/sys/` 中的参数；写入可能立即改变内核行为。

**记忆**：`/proc/<PID>/` 看进程，`/proc` 下其他条目常用于查看系统或内核信息。**条目内容和访问权限可能受内核版本、配置及用户权限影响。


为什么容器里的 `ps` 看到的进程更少？见 [[linux/虚拟化/PID Namespace|PID 命名空间与 /proc 实验]]。

## 参考资料

- [proc(5) 手册](https://man7.org/linux/man-pages/man5/proc.5.html)
- [Linux Kernel Documentation：The /proc Filesystem](https://docs.kernel.org/filesystems/proc.html)
