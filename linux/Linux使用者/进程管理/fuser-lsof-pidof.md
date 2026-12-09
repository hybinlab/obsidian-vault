---
tags:
  - linux
  - 进程管理
type: 学习笔记
---
# `fuser`、`lsof` 与 `pidof`

这三个命令都能帮助查找进程，但切入点不同：

| 命令 | 主要用途 | 记法 |
| --- | --- | --- |
| `fuser` | 查文件、目录、挂载点或网络端口正被哪些进程使用 | 从资源查进程 |
| `lsof` | 列出进程打开的文件；网络连接、管道等也可能显示为打开对象 | 列出打开的东西 |
| `pidof` | 按程序名查找对应的 PID | 从程序名查 PID |

## 常用示例

```bash
fuser /var/log/syslog       # 查谁正在使用这个文件
lsof /var/log/syslog        # 查看该文件被哪些进程打开
pidof sshd                  # 查找名为 sshd 的程序对应的 PID
```

查询 TCP 端口占用：

```bash
sudo fuser -n tcp 8080
sudo lsof -i :8080
```

## 如何选择

- 已知文件、目录或端口，想知道谁在使用：用 `fuser`。
- 想查看进程打开了哪些文件或连接：用 `lsof`。
- 已知程序名，只想快速找 PID：用 `pidof`。

权限不足时，某些进程或文件信息可能看不到，可按需使用 `sudo`。具体选项和输出会因工具版本而异，查阅本机 `man fuser`、`man lsof`、`man pidof`。


## 参考资料

- [fuser(1) 手册](https://man7.org/linux/man-pages/man1/fuser.1.html)
- [lsof(8) 手册](https://man7.org/linux/man-pages/man8/lsof.8.html)
- [pidof(8) 手册](https://man7.org/linux/man-pages/man8/pidof.8.html)
