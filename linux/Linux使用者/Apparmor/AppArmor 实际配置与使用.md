---
type: SOP
tags:
  - linux
  - 安全
  - AppArmor
---
# AppArmor 实际配置与使用

本文以 Ubuntu 的工具和路径为例，整理 profile 的检查、模式切换、生成、调试与维护。**不同发行版的包名、日志配置和默认 profile 会有差异**；Arch 上操作前应先确认本机 AppArmor 已启用且工具可用。

相关原理见 [[linux/Linux使用者/Apparmor/AppArmor 概述.md|AppArmor 概述]]。

## 1. 检查 AppArmor 状态

Ubuntu 默认安装并加载 AppArmor。先确认模块和 profile 状态：

```bash
sudo aa-status
systemctl status apparmor.service
```

检查 profile 文件：

```bash
ls /etc/apparmor.d/
```

Ubuntu Server 文档给出的 profile 工具包安装命令：

```bash
sudo apt install apparmor-profiles apparmor-utils
```

`apparmor-profiles` 提供额外 profile；`apparmor-utils` 提供 `aa-status`、`aa-complain`、`aa-enforce`、`aa-genprof`、`aa-logprof` 等工具。若只需管理本机已有 profile，按系统情况安装所需工具包即可。

## 2. 切换 profile 模式

将指定程序的 profile 设为 complain（只记录、不阻止违规尝试）：

```bash
sudo aa-complain /path/to/program
```

切换为 enforce（按规则拦截违规操作）：

```bash
sudo aa-enforce /path/to/program
```

参数通常是被 profile 约束的程序路径；执行后用 `sudo aa-status` 核对当前模式。Complain 模式适合测试，不等于安全防护已生效。

## 3. 手动编辑并重新加载 profile

Ubuntu profile 常放在 `/etc/apparmor.d/`，文件名通常将程序绝对路径中的 `/` 替换为 `.`。例如 `/bin/ping` 对应 `/etc/apparmor.d/bin.ping`。

编辑前先备份原文件；按应用实际功能添加最小必要权限。Profile 语法不仅有路径访问规则，也包含 capability、网络等规则，勿仅凭日志盲目放宽权限。

编辑后重新加载单个 profile：

```bash
sudo apparmor_parser -r /etc/apparmor.d/profile.name
```

或重新加载全部 profile：

```bash
sudo systemctl reload apparmor.service
```

随后用 `sudo aa-status` 确认 profile 已加载、模式符合预期，并实际测试应用功能。

### 读懂一个简单的应用 profile

例如 Chrome 或 1Password 的 profile 可能长这样：

```apparmor
abi <abi/5.0>,
include <tunables/global>

profile chrome /opt/google/chrome/chrome flags=(unconfined) {
  userns,
  @{exec_path} mr,
  include if exists <local/chrome>
}
```

- `abi <abi/5.0>`：声明这份策略使用的 AppArmor 策略接口版本。
- `include <tunables/global>`：载入全局变量定义；`@{exec_path}` 是附着到的可执行文件路径。
- `profile chrome /opt/google/chrome/chrome`：定义名为 `chrome` 的 profile，并关联到 Chrome 程序。
- `flags=(unconfined)`：关键点。它表示此 profile 不像普通受限 profile 那样用规则清单全面约束程序；profile 名称仍可用于识别程序及相关策略处理。**看到 profile 文件不等于应用已被严格沙箱化。**
- `userns,`：允许程序使用 user namespace（用户命名空间），这是某些沙箱/容器功能会用到的隔离机制；它不是“变成整台机器的 root”。
- `@{exec_path} mr`：允许对该可执行文件进行读取及内存映射相关访问。
- `include if exists <local/chrome>`：若本地覆盖规则存在则载入，不存在也可继续。

1Password 的示例结构相同，只是 profile 名称、程序路径和本地覆盖文件名换成 `1password`。记忆重点：**`unconfined` = 不是常见的全面限制型 profile；`userns` = 允许使用用户命名空间；要判断实际隔离效果，不能只看 profile 名称或某一条规则。**

## 4. 生成和完善 profile

可用 `aa-genprof` 辅助生成 profile。先设计测试计划，覆盖应用实际需要的功能（启动、停止、重载、常用操作等），然后在测试期间收集访问行为：

```bash
sudo aa-genprof program
```

生成工具只能依据观察到的行为提供规则建议；未测试到的功能可能仍缺权限，测试中观察到的访问也不一定都应授权。检查建议，只保留业务所需的最小权限，并在测试环境验证。

## 5. 查看拒绝日志并调整

查找 AppArmor 拒绝事件：

```bash
journalctl -k | grep 'apparmor="DENIED"'
```

在 Ubuntu 上也可检查 `/var/log/syslog`；若运行 `auditd`，可查看 `/var/log/audit/audit.log`。可用工具从 audit 日志中交互式审阅并更新规则：

```bash
sudo aa-logprof
```

读日志时关注 `profile`（命中的策略）、`operation`（尝试的操作）、`name`（目标路径）以及 `requested_mask` / `denied_mask`。拒绝日志表示某个操作被拦截，不代表应该一律放行；先判断该操作是否是应用正常工作所必需。

## 6. 本地定制与停用单个 profile

优先使用 profile 提供的本地覆盖文件（若存在），通常位于 `/etc/apparmor.d/local/`，以降低软件包升级覆盖自定义修改的风险。也可使用 profile 中引用的 tunables，但它只影响实际引用它的规则。

需要停用单个 profile 时，Ubuntu 文档给出的方式是将其链接放入 `disable` 目录，并从内核卸载该 profile：

```bash
sudo ln -s /etc/apparmor.d/profile.name /etc/apparmor.d/disable/
sudo apparmor_parser -R /etc/apparmor.d/profile.name
```

重新启用时，移除对应的停用链接并重新加载 profile。路径和具体管理方式可能因发行版而异。

**不要为了排障随意关闭整套 AppArmor**。如果怀疑是策略导致故障，先查看状态和拒绝日志，再针对单个 profile 做可回滚的调整；更改后验证应用和安全模式。

## 参考资料

- [Ubuntu Server：AppArmor](https://ubuntu.com/server/docs/how-to/security/apparmor/)
- [Ubuntu Security：AppArmor](https://documentation.ubuntu.com/security/security-features/privilege-restriction/apparmor/)
