---
type: SOP
tags:
  - linux
  - 系统设置
---

# hostnamectl 修改主机名

使用 `hostnamectl` 查看或修改 systemd 系统的主机名。Arch Linux 与 Ubuntu 的基本命令相同。

## 查看当前主机名

```bash
hostnamectl status
hostnamectl --static
```

## 设置静态主机名

```bash
sudo hostnamectl set-hostname my-server
```

将 `my-server` 换成所需名称。若使用完整域名（如 `server.example.net`），应按本机及网络环境要求设置。

通常修改会立即生效，无需重启。验证：

```bash
hostnamectl status
hostname
cat /etc/hostname
```

## 检查本机名称解析

主机名设置与 `/etc/hosts` 是两回事。若本机服务或命令需要将主机名解析到本机地址，检查：

```bash
getent hosts "$(hostname)"
cat /etc/hosts
```

必要时按发行版和网络环境调整 `/etc/hosts`；不要盲目把主机名映射到某个 IP，尤其是 DHCP 地址可能变化时。

## 参考资料

- [systemd `hostnamectl` 手册](https://www.freedesktop.org/software/systemd/man/latest/hostnamectl.html)
