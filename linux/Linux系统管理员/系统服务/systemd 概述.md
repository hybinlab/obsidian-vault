---
type: 学习笔记
tags:
  - linux
  - systemd
  - 系统管理
---
# systemd 概述

## 一句话理解

**systemd 是 Linux 上的一套系统与服务管理体系。**它通常作为系统启动后的第一个用户空间进程（PID 1）运行，负责组织系统启动，并管理服务、挂载点、定时任务、日志等资源。它不只是一个“启动服务的命令”，而是一组守护进程、工具和配置格式。

> systemd 负责管理；unit 描述管理对象；`systemctl` 是与 systemd 管理器交互的常用命令；实际工作仍由被启动/监督的进程完成。

关于 daemon 与 service 的区别，见 [[守护进程与服务]]。
具体 `.service` 配置项示例见 [[systemd 服务单元配置示例]]。
Linux 启动阶段的简要说明见 [[linux/Linux系统管理员/启动/Linux 启动流程概述]]。

## 需要先认识的概念

### 管理器与 PID 1

- **system manager**：系统级管理器，管理整台机器的系统服务；通常由 PID 1 承担。
- **user manager**：用户级管理器，为登录用户管理其自己的服务和其他 unit。常用 `systemctl --user` 与它交互。
- PID 1 是 systemd 在常见 systemd 发行版中的角色，但 systemd 项目不仅仅等于 PID 1；不同环境（如容器）也可能有不同的初始化程序或管理方式。

### Unit

**unit** 是 systemd 管理的对象及其配置描述。unit 名称的后缀表示类型：

| 类型 | 用途 | 示例/说明 |
| --- | --- | --- |
| `.service` | 管理服务进程或一次性任务 | `sshd.service` |
| `.socket` | 监听 socket，常用于按需激活服务 | 客户端连接到来时启动对应服务 |
| `.target` | 将多个 unit 组织成一个启动目标/同步点 | `multi-user.target`、`graphical.target` |
| `.timer` | 定时触发另一个 unit | 类似由 systemd 管理的定时任务 |
| `.path` | 监视文件或目录变化并触发 unit | 文件变化时启动任务 |
| `.mount` / `.automount` | 管理挂载/按需挂载 | 挂载点名称与路径有关 |
| `.device` / `.swap` | 表示设备或交换空间 | 常由设备状态、配置生成 |
| `.slice` / `.scope` | 组织和管理进程组及资源 | 见 [[cgroup v2（控制组）]] |

不必一开始背完所有类型；学习服务管理时先掌握 `.service`、`.target`，再认识 `.socket` 和 `.timer` 即可。

### 依赖与启动顺序

unit 之间可以有关联。`Wants=`、`Requires=` 表达依赖关系；`Before=`、`After=` 表达启动/停止顺序。**依赖关系不等于顺序关系**：需要时应分别理解，不能看到 `After=` 就推断另一个 unit 一定会被拉起。

### 启动、运行状态与开机启用

- `start` / `stop` / `restart`：改变当前运行状态。
- `enable` / `disable`：配置是否在相应启动目标下自动拉起；通常不立即启动/停止服务。
- `enable --now`、`disable --now`：同时操作开机启用状态和当前运行状态。
- unit 的 **active/inactive/failed** 是运行状态；**enabled/disabled/static** 是启用方式/安装状态，两组概念不要混淆。

### 日志

`systemd-journald` 收集系统和服务日志；通常用 `journalctl` 查询。日志可能存于易失或持久 journal，也可能转发到传统 syslog，因此不要假设所有机器都只在同一个日志文件里。 常见日志文件与路径见 [[linux/Linux系统管理员/日志/Linux 常见日志文件与路径]]。

## 常用观察命令

```bash
systemctl status ssh.service        # 查看状态与近期日志
systemctl cat ssh.service           # 查看 unit 主文件及 drop-in
systemctl list-units --type=service # 查看当前已加载的 service units
systemctl list-unit-files           # 查看已安装的 unit 文件及启用状态
systemctl get-default               # 查看默认启动 target
systemctl show ssh.service          # 查看 systemd 解析后的属性
journalctl -u ssh.service           # 查看该 unit 的日志
```

服务名因发行版而异；如果示例中的 `ssh.service` 不存在，先用 `systemctl list-unit-files --type=service` 查本机名称。

## 常见配置文件与目录

下面区分 **unit 文件**（描述具体管理对象）和 **systemd 管理器配置**（改变管理器本身行为）。目录优先级和具体路径可能随发行版编译选项、systemd 版本或用户/系统模式而不同；先用 `systemctl cat UNIT`、`systemd-analyze unit-paths` 等工具确认本机情况。

### Unit 文件

系统级常见路径：

- `/usr/lib/systemd/system/`：软件包提供的系统 unit，Arch 等发行版常见。
- `/lib/systemd/system/`：部分发行版常见的软件包 unit 路径，可能与 `/usr/lib` 合并或链接。
- `/etc/systemd/system/`：管理员持久化配置、启用 unit 时建立的链接，以及本地创建或覆盖的 unit；通常优先于厂商文件。
- `/run/systemd/system/`：本次启动期间的运行时 unit，重启后通常消失。
- `/run/systemd/generator*`：由 generator 根据其他配置动态生成的 unit，不应直接编辑生成结果。

用户级 unit 常见路径：

- `~/.config/systemd/user/`：当前用户自己的 unit 和覆盖配置。
- `/etc/systemd/user/`、`/usr/lib/systemd/user/`：系统提供或管理员配置的用户级 unit（各发行版布局可能略有区别）。

本地自建 unit 通常放在 `/etc/systemd/system/`（系统级）或 `~/.config/systemd/user/`（用户级），不要直接改软件包放在 `/usr/lib` 或 `/lib` 下的厂商文件；优先创建 drop-in 覆盖。

### Drop-in 覆盖

针对某个 unit 的本地增量配置通常放在：

```text
/etc/systemd/system/UNIT.d/*.conf
```

用户级对应位置通常是：

```text
~/.config/systemd/user/UNIT.d/*.conf
```

drop-in 让管理员只覆写需要调整的选项，而不复制整份厂商 unit。用 `systemctl edit UNIT` 创建/编辑，用 `systemctl cat UNIT` 检查合并结果。改过 unit 后通常执行 `systemctl daemon-reload`，让管理器重新读取配置；这和重启服务不是同一件事。

### 管理器与日志配置

- `/etc/systemd/system.conf`、`/etc/systemd/user.conf`：系统级、用户级管理器的全局配置；常见做法是使用相应的 `.conf.d/` drop-in。
- `/etc/systemd/journald.conf` 及 `/etc/systemd/journald.conf.d/*.conf`：journal 日志收集与存储行为的配置。
- `/etc/fstab`：不是 systemd 专属格式，但 systemd 可通过 generator 将其中的挂载项转换成 `.mount` 等 unit。
- 内核命令行、`/etc/hostname` 等也会影响启动或系统状态，但不属于 unit 文件；具体职责按主题分别学习。

### 守护进程可能使用的其他目录

这些目录不是 systemd unit 文件目录，而是系统或具体 daemon 保存配置、数据和运行时信息的常见位置；实际用途取决于软件和发行版：

- `/etc/sysconfig/`：部分发行版（尤其 RHEL 系）使用的系统/服务配置目录，里面可能有 daemon 的环境变量或启动参数文件。它不是通用 Linux 标准；Debian 系常见相似用途是 `/etc/default/`，Arch 或其他发行版的软件也可能采用自己的配置方式。应查对应软件文档和 unit 的 `EnvironmentFile=`，不要假设所有服务都会读取这里。
- `/var/lib/`：保存需要跨重启保留的可变状态数据，例如服务数据库、队列或应用状态；通常由对应软件管理，不是随意编辑的配置目录。
- `/run/`：保存本次启动期间的易失运行时数据，例如 PID 文件、socket 和临时状态；重启后内容会清除。`/run/systemd/system/` 是 systemd 的运行时 unit 搜索路径之一，但整个 `/run/` 并非只属于 systemd。
- `/etc/services`：这是服务名称、端口号与传输协议之间的本地名称数据库（例如某个名字对应 `端口/协议`），供网络程序通过系统名称解析接口查询。它**不是** systemd 的 service 清单，也不定义或启动 daemon；systemd 服务状态和 unit 文件要用 `systemctl` 查询。

可用 `man 5 services` 查看 `/etc/services` 的格式。牢记：路径名字里有 `services`，不代表它和 systemd 的 `.service` unit 是一回事。

## 初学时的心智模型

```text
管理员/软件包提供 unit 配置
             ↓
systemd 读取依赖关系、目标和触发条件
             ↓
启动或停止进程、挂载、定时任务等资源
             ↓
systemd 追踪状态；journald 收集日志
```

先学会分辨 **unit 类型、文件来源、当前状态、开机启用状态和日志**，再深入 unit 的依赖、服务沙箱和启动故障排查。

## 相关笔记

- [[Linux系统管理员/系统服务/systemctl 管理服务]]

## 参考资料

- [systemd — 官方项目介绍](https://systemd.io/)
- [systemd.unit — unit 类型、通用配置与加载路径](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [systemd.service — service unit 配置](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd.target — target unit 配置](https://www.freedesktop.org/software/systemd/man/latest/systemd.target.html)
- [journald.conf — journal 配置](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html)
