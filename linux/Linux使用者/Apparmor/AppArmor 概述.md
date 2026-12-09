---
tags:
  - linux
  - AppArmor
  - 安全
type: 学习笔记
---
# AppArmor 概述

## 是什么

**AppArmor**（Application Armor）是基于 Linux Security Module（LSM）框架实现的**强制访问控制（MAC）**机制，用应用的 profile 限制进程可访问的资源与可执行的操作。它与传统 DAC 权限叠加生效：DAC 允许，不代表 AppArmor 一定允许。

与 SELinux 常用安全标签描述主体和资源不同，AppArmor 主要采用**基于路径的规则**：profile 为程序指定允许访问的路径及操作。AppArmor 也能限制网络、程序执行、Linux capabilities、信号、`ptrace`、DBus 和 Unix socket 等。

两者都是 MAC 机制，目标相似但策略模型不同；参见 [[linux/Linux使用者/SElinux/SELinux 概述.md|SELinux 概述]]。

实际管理 profile 的步骤见 [[linux/Linux使用者/Apparmor/AppArmor 实际配置与使用.md|AppArmor 实际配置与使用]]。

## 访问控制流程

```mermaid
flowchart LR
    A[进程请求操作] --> B[内核到达 LSM 检查点]
    B --> C[查找进程当前 AppArmor profile]
    C --> D[按路径及操作匹配 profile 规则]
    D --> E{规则允许？}
    E -->|允许| F[继续操作]
    E -->|拒绝| G[阻止操作并记录事件]
```

## Profile 与运行模式

Profile 是描述应用访问规则的文本策略，加载后由内核执行。常见位置是 `/etc/apparmor.d/`。

- **Enforce（强制）**：允许符合规则的操作；拦截违规操作并记录。
- **Complain（抱怨/学习）**：通常不拦截违规操作，而是记录违规尝试，便于观察应用所需权限、调整 profile。

## 与 systemd 的关系

AppArmor 的策略由内核执行，systemd 负责启动过程中的策略加载管理。启动时 systemd 可调用 `apparmor_parser` 加载早期策略缓存；通常 `apparmor.service` 会加载其余策略。修改 profile 后可重新加载：

```bash
sudo systemctl reload apparmor.service
```

`apparmor.service` 的 stop 操作不是关闭 AppArmor 的可靠方式；Ubuntu 文档指出它有意设为 no-op。检查 profile 状态可用 `sudo aa-status`（有些发行版提供 `apparmor_status`）。

## 日志与排查

拒绝事件由内核 audit 机制记录，具体位置依系统配置而异：

- `journalctl -k`：内核日志；可搜索 `apparmor="DENIED"`。
- `journalctl _TRANSPORT=audit`：journald 收到的 audit 事件（需相应 audit socket/配置）。
- `/var/log/syslog`：部分系统会将相关事件写入此处。
- `/var/log/audit/audit.log`：运行 `auditd` 时常用的审计日志位置。

安装并运行 `auditd` 时，可查询 AppArmor 的 AVC 事件：

```bash
sudo ausearch -m AVC -i
```

排查时关注事件中的进程、profile、操作类型和目标路径。内核日志可能受限流影响；需要完整审计记录时，应确认 auditd 或 journald audit socket 的配置。

## 非特权用户命名空间限制

**用户命名空间**允许进程在隔离的命名空间内获得一组局部的用户/能力映射，常被沙箱和容器使用。限制其滥用有助于缩小内核攻击面，但也可能影响需要自行创建沙箱或命名空间的应用。

Ubuntu 24.04 起，内核与 AppArmor 配合限制非特权用户命名空间的使用。默认情况下，非特权且未受限的应用可以创建 user namespace，但不能使用其中的 capabilities；需要这些能力的应用可能须由 AppArmor profile 明确授权。因此，容器或沙箱启动失败时，除了检查 DAC 和容器配置，也要检查是否出现 AppArmor 拒绝日志。此行为和配置方式依发行版及版本而异。

## 常用检查命令

```bash
sudo aa-status
journalctl -k | grep -iE 'apparmor|DENIED|userns'
sudo ausearch -m AVC -i
```

## 参考资料

- [Ubuntu Security: AppArmor](https://documentation.ubuntu.com/security/security-features/privilege-restriction/apparmor/)
- [Ubuntu Server: Using AppArmor](https://ubuntu.com/server/docs/how-to/security/apparmor/)
- [Ubuntu Server: Audit system events with auditd](https://ubuntu.com/server/docs/how-to/security/auditd/)
- [Ubuntu 24.04 release notes: Unprivileged user namespace restrictions](https://documentation.ubuntu.com/release-notes/24.04/)
