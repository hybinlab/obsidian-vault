---
type: SOP
tags:
  - linux
  - 网络配置
  - systemd
---
# systemd-networkd 网络配置

`systemd-networkd` 是 systemd 提供的网络管理服务，适合服务器和无桌面环境。使用前先确认服务状态及目标网卡：

```bash
systemctl is-active systemd-networkd
networkctl status
ip -br link
```

避免同时让 NetworkManager 与 `systemd-networkd` 管理同一网卡。

## Ubuntu：通过 Netplan 配置

Ubuntu Server 常用 Netplan YAML 作为配置入口，由 `renderer: networkd` 将配置交给 `systemd-networkd`。先检查现有文件和配置，尤其是云服务器上的 cloud-init 配置：

```bash
ls -l /etc/netplan/
sudo cat /etc/netplan/*.yaml
```

不要未经检查就覆盖或删除现有配置。下面示例假设接口名为 `eth0`；实际名称以 `ip -br link` 为准。

### DHCP

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: true
```

### 静态 IPv4

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 192.168.1.1
          - 1.1.1.1
```

将网卡名、地址/前缀、默认网关和 DNS 换成当前网络的正确值。静态地址须避免与 DHCP 地址池或其他设备冲突。旧版 Ubuntu/Netplan 对默认路由语法可能不同，应以系统自带 `man netplan` 和对应版本文档为准。

检查并应用：

```bash
sudo netplan generate   # 检查并生成后端配置
sudo netplan try        # 临时应用并等待确认；远程修改优先使用
sudo netplan apply      # 确认配置后正式应用
```

`netplan try` 会在限定时间内等待确认，未确认时尝试回滚；远程环境仍应准备控制台/带外恢复。不要在唯一 SSH 通道上直接贸然执行网络切换。

## 原生 systemd-networkd 配置文件

不通过 Netplan 管理时，networkd 原生配置使用 `.network` 文件，常见放在 `/etc/systemd/network/`。文件由 `[Match]` 选择接口、由 `[Network]` 配置网络。例如 DHCP：

```ini
# /etc/systemd/network/20-wired.network
[Match]
Name=eth0

[Network]
DHCP=yes
```

静态 IPv4 示例：

```ini
# /etc/systemd/network/20-wired.network
[Match]
Name=eth0

[Network]
Address=192.168.1.50/24
Gateway=192.168.1.1
DNS=192.168.1.1
DNS=1.1.1.1
```

不要同时用 Netplan 和手写 `.network` 文件重复配置同一接口。文件修改后让 networkd 重新读取并重新配置接口：

```bash
sudo networkctl reload
sudo networkctl reconfigure eth0
```

具体支持的 `.network` 项以 `man systemd.network` 为准。

## 验证

```bash
networkctl status eth0
ip address show dev eth0
ip route
resolvectl status eth0
```

检查接口状态、地址、默认路由和 DNS 是否符合预期。可结合 [[linux/网络排障/网络故障排查]] 继续分层验证网关连通性、外网访问和域名解析。

## 参考资料

- [Ubuntu Server：网络配置](https://ubuntu.com/server/docs/network-configuration/)
- [Ubuntu Netplan 文档](https://netplan.readthedocs.io/en/stable/)
- [systemd.network 手册](https://www.freedesktop.org/software/systemd/man/latest/systemd.network.html)
