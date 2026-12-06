---
type: 学习笔记
tags:
  - linux
  - 系统管理
  - 日志
---
# Linux 常见日志文件与路径

## 总览

传统文本日志通常集中在 `/var/log/`，但文件名和是否存在取决于发行版、已安装的软件以及日志服务配置。使用 systemd 的系统还可能由 `systemd-journald` 收集日志，数据保存在二进制 journal 中，并不一定对应某个同名文本文件。可用 `journalctl` 查询；背景见 [[linux/Linux系统管理员/系统服务/systemd 概述]]。

> 下表是常见位置速查，不保证每台机器都有这些文件。RHEL 系与 Debian/Ubuntu 系的文件名尤其不同。

| 文件/目录 | 常见用途 | 发行版/备注 |
| --- | --- | --- |
| `/var/log/syslog` | 通用系统消息、服务消息 | Debian/Ubuntu 常见；通常由 rsyslog 等写入 |
| `/var/log/messages` | 通用系统消息 | RHEL 系常见；具体内容受 rsyslog 配置影响 |
| `/var/log/auth.log` | 登录认证、sudo、SSH 等认证相关消息 | Debian/Ubuntu 常见 |
| `/var/log/secure` | 登录认证、sudo、SSH 等安全相关消息 | RHEL 系常见 |
| `/var/log/kern.log` | 内核消息 | Debian/Ubuntu 中可能存在；其他系统可用 `journalctl -k` 或 `dmesg` 查看 |
| `/var/log/boot.log` | 启动过程相关消息 | 是否生成、覆盖范围依发行版和配置而异；systemd 系统也可查本次启动 journal |
| `/var/log/dmesg` | 启动时内核环形缓冲区消息的文本副本 | 若存在，是快照；当前内核缓冲区可用 `dmesg` 查看 |
| `/var/log/audit/audit.log` | Linux Audit 子系统的审计事件 | 需安装并启用 auditd；不等同于普通认证日志 |
| `/var/log/cron`、`/var/log/cron.log` | cron 任务相关消息 | 文件名依发行版与 syslog 配置而异；systemd timer 另用 journal 查询 |
| `/var/log/maillog`、`/var/log/mail.log` | 邮件服务相关日志 | 两种名称常分别见于 RHEL 系、Debian 系，但实际由软件和配置决定 |
| `/var/log/` 下的 `nginx/`、`apache2/`、`httpd/` 等目录 | Web 服务访问与错误日志 | 常见文件如 `access.log`、`error.log`；目录名随软件包布局变化 |
| `/var/log/pacman.log` | Arch Linux 软件包安装、升级等操作记录 | Arch Linux 特有的常见日志 |
| `/var/log/apt/`、`/var/log/dpkg.log` | Debian/Ubuntu 软件包管理操作记录 | 例如 `history.log`、`term.log`、`dpkg.log` |
| `/var/log/journal/` | 持久化 systemd journal | 二进制日志；仅在 journald 配置/目录条件使其持久化时使用 |
| `/run/log/journal/` | 易失 systemd journal | 位于运行时目录，重启后通常丢失 |

`/var/log` 符合常见文件系统层级约定，但具体日志文件并非跨发行版统一标准。轮转后的日志可能出现 `.1`、`.2.gz`、带日期后缀等形式，通常由 `logrotate` 等机制管理。

## rsyslog 与 systemd-journald

`rsyslog.service` 是 **rsyslog** 这个系统日志守护进程的 systemd 服务单元。它实现传统 syslog 日志处理，可接收、筛选、写入文本日志文件，也能把日志转发到远端。它和 `systemd-journald` 不是同一个服务：journald 负责收集并以 journal 格式保存/提供系统日志；rsyslog 可与 journald 并行工作，把日志整理到 `/var/log/syslog`、`/var/log/auth.log` 等文本文件，或转发出去。具体输入方式和日志是否重复，取决于两者配置。

Arch 通常由 journald 提供基础日志收集，`rsyslog` 需单独安装、启用；因此默认没有 `rsyslog.service` 并不表示没有系统日志。Ubuntu 常见安装会带有并启用 rsyslog，但不同版本、安装类型（例如最小化或容器环境）可能不同，不应当作所有 Ubuntu 机器的保证。

rsyslog 的主配置通常是 `/etc/rsyslog.conf`，发行版配置也可能拆分到 `/etc/rsyslog.d/*.conf`。文件里常见规则会按 facility（来源类别）和 severity（严重程度）选择消息，并指定写入文件或转发目的地。检查本机：

```bash
systemctl status rsyslog.service
systemctl list-unit-files --type=service | grep rsyslog
```

若服务不存在，可用发行版包管理器检查是否安装；不需要传统文本日志或远程 syslog 时，不一定要额外安装 rsyslog，`journalctl` 仍可查询 journald 收集的日志。

## logrotate：日志轮转

`logrotate` 是日志文件的**轮转与保留管理工具**，不是日志收集服务。它按规则把当前日志切换/改名，按需创建新文件、压缩旧日志，并清理超过保留数量或期限的归档，避免文本日志无限增长。它可以管理 rsyslog 写出的文件，也可以管理应用自己写出的日志；journald 的 journal 文件则由 journald 自己按其配置管理，不靠 logrotate。

常见配置位置：

- `/etc/logrotate.conf`：全局默认规则，通常还会 include `/etc/logrotate.d/`。
- `/etc/logrotate.d/`：按服务拆分的轮转规则。
- 状态文件通常在 `/var/lib/logrotate/status`（具体位置可由发行版配置调整）。

常见规则包括 `daily` / `weekly`、`rotate N`（保留份数）、`compress`、`missingok`、`notifempty`、`create`、`size`，以及轮转后的 `postrotate` 操作。轮转的实际触发方式因系统而异，可以由 cron 或 systemd timer 调度；不要假设一定有 `logrotate.service` 常驻进程。

```bash
systemctl list-timers --all | grep -i logrotate  # 若由 systemd timer 调度
ls /etc/logrotate.d/                            # 查看服务规则
logrotate -d /etc/logrotate.conf                 # 调试/预览，不实际轮转
```

例如原日志 `/var/log/example.log` 轮转后可能出现 `example.log.1` 或 `example.log.2.gz`。这就是前面表格提到的轮转归档后缀之一；命名和压缩方式由规则决定。

## 快速查看

```bash
ls -lah /var/log/                 # 看本机实际有哪些日志
journalctl -b                    # 当前启动以来的 journal
journalctl -b -1                 # 上一次启动的 journal（若有保存）
journalctl -k                    # 内核日志
journalctl -u ssh.service        # 指定 systemd 服务的日志（服务名依系统而异）
dmesg -T                         # 当前内核环形缓冲区，尝试显示可读时间
```

排查时先确认日志系统和文件是否存在，再按发行版、服务配置定位；不要只凭网上的固定路径判断。`journalctl -b -1` 若无上次启动记录，常见原因是 journal 未持久化或日志已被清理。

## 参考资料

- [Filesystem Hierarchy Standard：`/var/log`](https://specifications.freedesktop.org/fhs/latest/)
- [Ubuntu：Viewing and monitoring log files](https://ubuntu.com/tutorials/viewing-and-monitoring-log-files)
- [systemd-journald.service](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html)
- [rsyslog 官方安装与启用说明](https://docs.rsyslog.com/doc/getting_started/installation.html)
- [logrotate(8) 手册](https://man7.org/linux/man-pages/man8/logrotate.8.html)
- [logrotate.conf(5) 手册](https://man7.org/linux/man-pages/man5/logrotate.conf.5.html)
- [ArchWiki：rsyslog](https://wiki.archlinux.org/title/rsyslog)
- [Ubuntu manpage：rsyslog.conf](https://manpages.ubuntu.com/manpages/noble/man5/rsyslog.conf.5.html)
- [journald.conf：Storage 设置](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html)
