---
tags:
  - linux
  - 计划任务
  - cron
type: 学习笔记
---
# `cron` 与 `anacron` 周期性计划任务

`cron` 用于按时间表**重复执行**任务，例如每天备份、每周清理日志。与之相对，`at` 用于预约未来某个时间执行一次。

## 用户任务

使用 `crontab` 管理当前用户的任务：

```bash
crontab -e   # 编辑
crontab -l   # 查看
crontab -r   # 删除当前用户的全部任务（谨慎）
```

不要直接用 Vim 等编辑器修改用户 crontab 的 spool 文件。常见位置是 `/var/spool/cron/` 或 `/var/spool/cron/crontabs/`，因发行版而异；通过 `crontab -e` 编辑，由系统安装和校验。

## 时间格式

用户 crontab 每行通常是五个时间字段，后接命令：

```text
分 时 日 月 星期 命令
```

```cron
0 2 * * * /path/to/backup.sh       # 每天 02:00
30 8 * * 1 /path/to/report.sh      # 每周一 08:30
*/15 * * * * /path/to/check.sh     # 每 15 分钟
```

`*` 表示该字段的所有值；`*/n` 表示每隔 n 个单位。星期字段的取值约定可能因实现略有不同，使用前可查 `man 5 crontab`。

## 常见配置位置

- 用户 crontab：通过 `crontab -e` 管理；底层 spool 目录位置依发行版而异。
- `/etc/crontab`、`/etc/cron.d/`：系统级任务配置。系统级格式通常比用户 crontab 多一个“运行用户”字段。
- `/etc/cron.hourly/`、`/etc/cron.daily/` 等：按小时、天、周、月运行的脚本目录，是否启用及调度方式依系统配置而异。
- `/etc/cron.allow`、`/etc/cron.deny`：限制哪些用户能使用 `crontab`；规则与 `at.allow`、`at.deny` 类似，但彼此独立。

## 服务与日志

cron 任务由 `cron` 或 `crond` 服务运行，服务名依发行版而异。可检查服务状态：

```bash
systemctl status cron   # Debian/Ubuntu 常见
systemctl status crond  # RHEL 系常见
```

执行记录通常由系统日志服务收集，可查看 `journalctl`，或发行版的 `/var/log/cron`、`/var/log/syslog` 等日志文件。路径及记录内容依发行版和日志配置而异。任务自身的标准输出、错误输出可重定向：

```cron
0 2 * * * /path/to/backup.sh >> /var/log/backup.log 2>&1
```

计划任务的环境通常比交互式终端精简，建议使用命令绝对路径，并确保脚本有执行权限、运行用户有相应权限。

## `anacron` 与 `/etc/anacrontab`

`anacron` 按**天**为单位周期运行任务，并记录上次运行日期；机器关机错过计划时间时，之后启动可补跑逾期任务。因此适合不保证 24 小时运行的桌面机或笔记本。它不能像 `cron` 那样精确到分钟或指定某个时刻。

系统任务通常写在 `/etc/anacrontab`，每条任务格式为：

```text
周期（天） 延迟（分钟） 任务标识 命令
```

```text
1  5  daily-job   /path/to/daily-task.sh
7  10 weekly-job  /path/to/weekly-task.sh
```

第一条表示 1 天周期，启动 anacron 后至少延迟 5 分钟再运行（若任务到期）；第二条是 7 天周期、延迟 10 分钟。任务标识用于记录时间戳，应保持唯一。实际何时运行还取决于系统如何调用/调度 `anacron`，发行版配置可能不同。

简记：`cron` 按时间点调度，适合持续运行的机器和精确定时；`anacron` 按日周期补跑，适合可能关机错过时间的机器。


## 参考资料

- [crontab(5) 手册](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [ArchWiki：Cron](https://wiki.archlinux.org/title/Cron)
