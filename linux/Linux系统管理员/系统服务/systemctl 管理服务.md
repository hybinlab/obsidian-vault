---
type: 学习笔记
tags:
  - linux
  - systemd
  - 系统管理
---
# systemctl 管理服务

以 sshd 为例逐项阅读 unit 配置，见 [[systemd 服务单元配置示例]]。

## `systemctl` 是什么

`systemctl` 是与 systemd 管理器交互的命令行工具，可查询和控制 unit。它本身不是服务管理器，也不直接等同于 daemon；命令通过 systemd 请求管理器对指定 unit 执行操作。默认管理系统级 unit；`systemctl --user` 则面向当前用户的 user manager。

## 常见服务管理操作

```bash
systemctl status ssh.service        # 查看状态、主进程信息和近期日志
sudo systemctl start ssh.service    # 立即启动
sudo systemctl stop ssh.service     # 立即停止
sudo systemctl restart ssh.service  # 重启
sudo systemctl reload ssh.service   # 请求服务重新加载配置（仅支持时有效）
sudo systemctl enable ssh.service   # 设置在相应启动目标下自动启用
sudo systemctl disable ssh.service  # 取消自动启用
sudo systemctl enable --now ssh.service # 设置自动启用并立即启动
sudo systemctl disable --now ssh.service # 取消自动启用并立即停止
sudo systemctl daemon-reload        # 重新读取 unit 文件，不等于重启服务
```

`start/stop/restart/reload` 影响当前运行；`enable/disable` 影响开机时的启用关系，通常不会改变当前运行状态。`reload` 是让服务重读自身配置，不同于 systemd 重新读取 unit 文件（`daemon-reload`）。服务名称因发行版而异，先用 `systemctl list-unit-files --type=service` 查询。

### 查看系统上的服务

```bash
systemctl list-units --type=service           # 当前已加载且活动的 service units
systemctl list-units --type=service --all      # 所有已加载的 service units，包括 inactive
systemctl list-unit-files --type=service       # 已安装/可用的 service unit 文件及 enable 状态
```

注意：`list-units` 展示 systemd 当前已加载到内存中的 unit；默认通常只列活动的，`--all` 会把已加载但不活动的也列出。`list-unit-files` 则查看系统中可用的 unit 文件及其是否启用，不代表这些服务当前正在运行。若只想看失败项，可用 `systemctl --failed --type=service`。

## 读懂 `systemctl status`

典型输出里重点看：

- `Loaded:`：unit 文件是否加载、文件路径及是否启用/屏蔽等信息。
- `Active:`：人类可读的高层 unit 状态，括号中常附更细的子状态和运行时间。
- `Main PID:`：systemd 识别的主进程 PID（并非所有 unit 都有）。
- `Tasks:`、`Memory:`、`CPU:`：该服务 cgroup 的资源概况（是否显示取决于版本和配置）。
- 最后几行：近期日志摘录；更完整日志可用 `journalctl -u UNIT`。

systemd 的状态分层，不要把“service unit 状态”和“进程状态”混为一谈：

| 字段/层次 | 常见值 | 含义 |
| --- | --- | --- |
| `LOAD`（unit 是否成功载入） | `loaded`、`not-found`、`bad-setting`、`error`、`masked` | 配置能否找到、解析或启动；`masked` 表示该 unit 被屏蔽，不能正常启动 |
| `ACTIVE` / `ActiveState`（高层状态） | `active`、`inactive`、`failed`、`activating`、`deactivating`、`reloading` | 对 unit 当前状态的概括；较新版本还可能出现 `maintenance`、`refreshing` 等 |
| `SUB` / `SubState`（细分状态） | 服务常见 `running`、`exited`、`dead`、`waiting`、`start-pre`、`stop` 等 | 由 unit 类型决定，可能随 systemd 版本扩展 |

### 常见 `Active:` 组合

- `active (running)`：服务 unit 处于活动状态，通常有持续运行的主进程。
- `active (exited)`：启动动作成功退出，但 unit 仍被视为 active。常见于一次性任务配置了 `RemainAfterExit=yes`，或某些不需要常驻进程的 unit；**不代表一定有 daemon 正在运行**。
- `active (waiting)`：unit 已活动并在等待触发，常见于 socket、timer 等非 `.service` unit。
- `inactive (dead)`：当前不活动；不一定是故障，可能从未启动、已正常停止，或一次性任务执行完毕。
- `failed (failed)`：启动或运行过程中失败；继续看 `Result` 和 journal 日志定位原因。`systemctl reset-failed UNIT` 只清除失败标记，不会修复根因。
- `activating`、`deactivating`、`reloading`：正在启动、停止或重载过程中，通常是暂态。

以上只是常见示例，`SubState` 的集合不是固定不变的，各 unit 类型和 systemd 版本可能不同。用 `systemctl show UNIT -p ActiveState -p SubState -p Result -p MainPID` 看结构化属性；用 `systemctl --state=help` 查看本机支持的状态值。

## 那么 daemon 的状态有哪些？

**daemon 进程没有一套通用的“daemon 状态枚举”。**`systemctl status` 主要显示 systemd 对 unit 的状态，不是把所有 daemon 都归为同一套运行状态。

若要看进程本身，可结合 `Main PID` 查询：

```bash
ps -p PID -o pid,ppid,stat,comm,args
```

`ps` 的 `STAT` 是进程状态，例如 `R`（运行/可运行）、`S`（可中断睡眠）、`D`（不可中断睡眠）、`T`（停止/被跟踪）、`Z`（僵尸）。这些是内核进程状态，与 systemd 的 `active`、`failed` 不是同一套概念。进程存在也不保证服务功能正常，服务健康还可能需要看日志、端口、应用自身探测等。

## 排查时的基本顺序

```bash
systemctl status UNIT
systemctl show UNIT -p LoadState -p ActiveState -p SubState -p Result -p MainPID
journalctl -u UNIT -b --no-pager
```

先确认 unit 名称和加载状态，再看高层状态、细分状态及失败原因，最后结合日志和实际进程/服务功能判断。关于 unit 类型和 systemd 配置位置，见 [[systemd 概述]]。

## 参考资料

- [systemctl — systemd 官方手册](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [org.freedesktop.systemd1 — ActiveState 与 SubState](https://www.freedesktop.org/software/systemd/man/latest/org.freedesktop.systemd1.html)
- [systemd.service — 服务类型与服务状态](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
