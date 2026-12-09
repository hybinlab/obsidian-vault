---
type: SOP
tags:
  - linux
  - 网络配置
---

# nmcli 网络配置

使用 `nmcli` 查看和配置由 NetworkManager 管理的网络连接。Arch Linux 与 Ubuntu 的命令基本一致；前提是系统已安装并启用 NetworkManager，且目标网卡由它管理。

> [!warning] 远程操作风险
> 通过 SSH 修改当前使用的网卡或连接配置，重新激活连接时可能导致会话中断。先确认有本地控制台或其他恢复途径。配置静态地址前，确认地址、前缀、网关和 DNS 来自网络管理员或路由器配置，避免地址冲突。

## 1. 判断网络管理工具

先检查服务状态和相关命令：

```bash
systemctl is-active NetworkManager systemd-networkd
command -v nmcli networkctl netplan
```

- `NetworkManager` 为 `active`，且 `nmcli device status` 能列出正在使用的网卡，通常说明可用 `nmcli` 管理。
- `systemd-networkd` 为 `active` 时，可用 `networkctl status` 查看它管理的链路。
- Ubuntu 上若有 `netplan`，它是网络配置的生成/管理入口之一；检查 `/etc/netplan/` 中配置的 `renderer`（常见为 `NetworkManager` 或 `networkd`），判断底层由谁接管。
- `command -v` 只说明命令已安装，不代表该工具正在管理网卡；`systemctl is-active` 也不能单独证明具体某块网卡归它管理。

可结合下面的结果确认网卡是否受 NetworkManager 管理：

```bash
nmcli device status
```

若显示 `unmanaged`、没有对应设备，或 NetworkManager 未运行，不要直接照搬后续的 `nmcli` 修改步骤。避免让多个网络管理器同时管理同一网卡。

## 2. 查看设备和连接

```bash
nmcli device status
nmcli connection show
nmcli connection show --active
```

- **设备**是网卡，如 `wlan0`、`enp3s0`。
- **连接配置（profile）**保存该网络的设置，如 `B2-309`、`Wired connection 1`。后续 `connection modify` 操作的是配置名称，不是设备名称。
- `DEVICE` 为 `--` 表示该配置当前没有绑定到活动设备，不等于配置不存在。
- `连接（外部）` / `externally` 表示该连接由 NetworkManager 外部创建或管理；不要假设它是普通可编辑的连接配置。

查看配置方式和已保存的 IPv4 参数：

```bash
nmcli connection show "B2-309" | grep -E 'ipv4.method|ipv4.addresses|ipv4.gateway|ipv4.dns'
```

`ipv4.method: auto` 表示自动配置（通常为 DHCP）；`manual` 表示手动配置。字段显示 `--` 说明该连接配置没有显式设置对应值，不代表活动连接没有地址。查看设备当前生效信息：

```bash
nmcli device show wlan0 | grep -E 'IP4.ADDRESS|IP4.GATEWAY|IP4.DNS'
```

## 3. DHCP 自动获取

先从 `nmcli connection show` 找到要修改的**配置名称**，下面以 `B2-309` 为例：

```bash
sudo nmcli connection modify "B2-309" \
  ipv4.method auto \
  ipv4.addresses "" \
  ipv4.gateway "" \
  ipv4.dns ""
sudo nmcli connection up "B2-309"
```

清空地址、网关和 DNS 的显式值，避免从静态模式切回 DHCP 后仍保留旧设置。`ipv4.method auto` 让 NetworkManager 自动配置 IPv4；IPv6 设置不由这些命令改变。

## 4. 配置静态 IPv4

以下为示例值，**不要原样照搬**。根据实际网络替换地址、前缀长度、网关及 DNS：

```bash
sudo nmcli connection modify "B2-309" \
  ipv4.method manual \
  ipv4.addresses "192.168.1.50/24" \
  ipv4.gateway "192.168.1.1" \
  ipv4.dns "192.168.1.1 1.1.1.1"
sudo nmcli connection up "B2-309"
```

- `192.168.1.50/24`：静态地址和 CIDR 前缀；`/24` 等价于常见子网掩码 `255.255.255.0`。
- `ipv4.gateway`：该网络的默认网关。
- `ipv4.dns`：一个或多个 DNS 服务器，以空格分隔。
- `manual`：使用手动 IPv4 配置。

Wi‑Fi 配置名称示例仅用于说明语法。配置有线网卡时，选择对应的有线连接配置；也可以先创建新配置，避免改动现有配置：

```bash
sudo nmcli connection add type ethernet ifname enp3s0 con-name "静态有线" \
  ipv4.method manual ipv4.addresses "192.168.1.50/24" \
  ipv4.gateway "192.168.1.1" ipv4.dns "192.168.1.1 1.1.1.1" \
  connection.autoconnect yes
sudo nmcli connection up "静态有线"
```

将 `enp3s0` 和示例网络参数换成实际值。创建配置不会自动保证静态地址可用；必须避免与 DHCP 地址池或其他设备冲突。

### 直接编辑 NetworkManager 配置文件

也可以直接编辑连接配置文件（keyfile），常见目录为 `/etc/NetworkManager/system-connections/`。文件通常是 `.nmconnection` 后缀的 INI 格式。先用 `nmcli connection show` 确认连接配置，再找到对应文件；不要仅凭文件名猜测它对应哪条连接。

静态 IPv4 部分大致如下，按实际网络修改：

```ini
[ipv4]
method=manual
address1=192.168.1.50/24
gateway=192.168.1.1
dns=192.168.1.1;1.1.1.1;
```

切回 DHCP 时，改为 `method=auto`，并移除 `address1`、`gateway` 和手动 `dns` 等静态项。编辑后需确保文件属主为 root 且权限不允许其他用户读取或写入（常用 `root:root`、`0600`），否则 NetworkManager 可能忽略该文件。

**修改文件后要分两步操作：**`connection reload` 只让 NetworkManager 重新读取连接配置，不会自动把新配置应用到当前活动连接；还要显式重新激活对应的连接配置：

```bash
sudo nmcli connection reload
sudo nmcli connection up "B2-309"
```

将 `B2-309` 换成实际的连接配置名称。重新激活会短暂断开并重连网络；远程操作时尤其要预留恢复方式。

直接编辑适合需要文件化管理或精确检查配置的场景；日常修改通常用 `nmcli connection modify` 更不易破坏文件格式。无论哪种方式，重新激活当前网络都可能中断 SSH。NetworkManager 的 keyfile 文档说明了目录、格式、权限要求和手动编辑后重载的要求。

## 5. 验证与回退

```bash
nmcli connection show --active
nmcli device show wlan0 | grep -E 'IP4.ADDRESS|IP4.GATEWAY|IP4.DNS'
ip route
```

检查活动配置、当前地址、默认路由和 DNS 是否符合预期。可进一步分别测试网关连通性、外网 IP 连通性及域名解析，以区分链路、路由和 DNS 问题；详见 [[linux/网络排障/网络故障排查]]。

若静态设置错误且仍可操作，恢复 DHCP：

```bash
sudo nmcli connection modify "B2-309" ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns ""
sudo nmcli connection up "B2-309"
```

如果 `connection up` 后无法连接，可在本机控制台选择可用连接，或回退到 DHCP 配置。不要在唯一的远程管理通道上贸然切换网络。

## 参考资料

- [NetworkManager 官方 nmcli 示例](https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nmcli-examples.html)
- [NetworkManager 官方 nmcli 配置属性说明](https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nm-settings-nmcli.html)
- [NetworkManager 官方 keyfile 配置格式](https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nm-settings-keyfile.html)
