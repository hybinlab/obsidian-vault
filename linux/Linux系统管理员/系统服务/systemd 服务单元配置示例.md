---
type: 学习笔记
tags:
  - linux
  - systemd
  - 服务管理
---
# systemd 服务单元配置示例：sshd

本笔记按示例解释常见指令。注意：示例看起来来自 Debian/Ubuntu 一类系统（`/etc/default/ssh`、`/usr/sbin/sshd` 等）；不同发行版、OpenSSH 包版本可能使用不同单元名称、路径和设置。先用 `systemctl cat ssh.service` 或 `systemctl cat sshd.service` 查看本机最终加载的内容，不要照搬其他机器的文件。

> 如果文件确实位于 `/etc/systemd/system/sshd.service`，它属于管理员配置路径，可能是本地创建/覆盖的 unit，也可能是链接。不要仅凭 `cat` 输出就判断它是软件包原始文件；用 `systemctl cat UNIT` 查看来源和 drop-in。

## `[Unit]`：描述 unit、文档、依赖关系与启动条件

```ini
[Unit]
Description=OpenBSD Secure Shell server
Documentation=man:sshd(8) man:sshd_config(5)
After=network.target nss-user-lookup.target auditd.service
ConditionPathExists=!/etc/ssh/sshd_not_to_be_run
```

- `Description=`：人类可读的简短说明，常显示在 `systemctl status` 中。
- `Documentation=`：关联文档位置；`man:` 表示对应 man 手册。
- `After=`：只规定启动/停止顺序，不会因此自动启动列出的 unit，也不等同于依赖关系。此处表示若相关 unit 也参与本次事务，sshd 排在它们之后启动。
- `ConditionPathExists=!PATH`：前缀 `!` 表示反向检查；只有指定路径**不存在**时才满足条件。若 `/etc/ssh/sshd_not_to_be_run` 存在，systemd 会跳过该 unit 的启动，而不是将它当作普通启动失败。

## `[Service]`：systemd 如何启动、监督和停止服务

```ini
[Service]
EnvironmentFile=-/etc/default/ssh
ExecStartPre=/usr/sbin/sshd -t
ExecStart=/usr/sbin/sshd -D $SSHD_OPTS
ExecReload=/usr/sbin/sshd -t
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
Restart=on-failure
RestartPreventExitStatus=255
Type=notify
RuntimeDirectory=sshd
RuntimeDirectoryMode=0755
```

- `EnvironmentFile=-/etc/default/ssh`：启动服务前从该文件读取环境变量。路径前的 `-` 表示文件不存在时不报错；若文件存在但格式或读取有问题，仍需检查错误。`SSHD_OPTS` 可由此提供给 `ExecStart`。
- `ExecStartPre=`：主命令前执行的检查。`sshd -t` 检查配置语法；失败时通常会阻止服务继续启动。
- `ExecStart=`：启动服务的命令。`sshd -D` 让 sshd 留在前台运行，便于 systemd 跟踪主进程；`$SSHD_OPTS` 是环境变量展开。systemd 不会把整行交给 shell 解析，不能任意使用 shell 管道、重定向等语法。
- 两条 `ExecReload=`：按配置顺序依次执行；先检查配置，再向 `$MAINPID` 发送 `HUP` 信号，请求主进程重读配置。`$MAINPID` 是 systemd 记录的主进程 PID。一般而言，发信号的 reload 命令未必能同步确认 daemon 已完成重载；应结合该服务自身行为和日志验证。
- `KillMode=process`：停止 unit 时，主要对主进程执行停止/终止处理，而不是按默认的 `control-group` 方式对整个 unit cgroup 中所有进程统一处理。对一般新 unit 不应随意照搬，应理解服务是否会派生子进程。
- `Restart=on-failure`：服务异常退出、被信号终止或超时等失败情况下尝试重启；正常退出或管理员显式 `systemctl stop` 不会按此规则自动重启。
- `RestartPreventExitStatus=255`：主服务进程以退出码 255 退出时，即使满足重启策略也不自动重启。它作用于主进程，不是 `ExecStartPre`、`ExecReload` 等辅助命令。
- `Type=notify`：systemd 等待服务通过通知机制报告启动完成（通常发送 `READY=1`），再认为启动完成。因此 daemon 必须支持并正确发送 systemd 通知；此例中的 OpenSSH 构建需配合该类型使用。
- `RuntimeDirectory=sshd`：为服务创建 `/run/sshd` 运行时目录，并在服务停止后清理由 systemd 创建的目录。这里是易失运行时目录，不用于跨重启保存数据。
- `RuntimeDirectoryMode=0755`：设置该目录的权限模式。

## `[Install]`：`enable` 时如何接入启动目标

```ini
[Install]
WantedBy=multi-user.target
Alias=sshd.service
```

- `[Install]` 不是 systemd 每次运行时直接解释的启动指令；`systemctl enable` / `disable` 使用其中的信息建立或移除符号链接。
- `WantedBy=multi-user.target`：启用该服务时，在 `multi-user.target.wants/` 下建立关联，使该 target 启动时会拉起此服务。它不意味着启动顺序；顺序要看 `After=` / `Before=`。
- `Alias=sshd.service`：启用时额外建立 `sshd.service` 这个别名。别名必须和主 unit 属于相同类型。不同发行版可能以 `ssh.service` 为主名并将 `sshd.service` 设为别名，故命令中应使用本机实际 unit 名称。

## 读这个文件的整体思路

```text
[Unit]      何时可启动？与哪些 unit 排序/关联？
[Service]   启动哪个进程？如何判断启动完成、重载、失败和清理？
[Install]   enable 时如何接入 target？
```

若修改了 unit 或 drop-in，先运行 `systemctl daemon-reload`；随后按需要重启服务，并用 `systemctl status UNIT`、`journalctl -u UNIT` 验证。`daemon-reload` 是让 systemd 重读 unit 配置，不会自动重启服务进程。

更多 systemctl 命令见 [[systemctl 管理服务]]；systemd 的 unit 类型和常见路径见 [[systemd 概述]]。

## 参考资料

- [systemd.unit — unit 配置与启动条件](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [systemd.service — service 指令、启动类型与重启策略](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd.kill — KillMode 与停止进程](https://www.freedesktop.org/software/systemd/man/latest/systemd.kill.html)
