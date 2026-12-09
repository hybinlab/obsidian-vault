---
tags:
  - linux
  - 计划任务
  - at
type: 学习笔记
---
# `at` 与 `batch`

`at` 和 `batch` 用于提交**一次性任务**：`at` 指定执行时间，`batch` 等系统负载较低时执行。二者通常由后台服务 `atd` 执行。

## `at` 基本用法

```bash
at 23:00
/path/to/backup.sh
# 按 Ctrl+D 提交
```

也可通过管道提交：

```bash
echo '/path/to/backup.sh' | at 09:00 tomorrow
at now + 10 minutes
at 2026-12-06 02:00
```

时间格式可能因系统而异，可查 `man at`。

## `batch`

`batch` 不指定准确时间，通常等待系统负载低于设定阈值后执行：

```bash
echo '/path/to/large-job.sh' | batch
```

适合不赶时间、较耗资源的任务，例如批量压缩或数据处理；低负载执行不是立即执行的保证，阈值与行为依系统配置而定。

## 查看、删除任务

```bash
atq       # 查看当前用户排队任务
atrm 3    # 删除编号为 3 的任务
```

## 访问控制与运行配置

- `/etc/at.allow`：若存在，只有其中列出的用户可以提交 `at` 和 `batch` 任务。
- `/etc/at.deny`：仅当 `at.allow` 不存在时生效；其中列出的用户不能提交任务，其他用户通常允许。
- 两个文件都不存在时，通常只有超级用户可提交任务；具体默认行为可能因发行版而异。文件按行列出用户名。
- `atd` 后台服务负责执行到期任务，可用 `systemctl status atd` 查看（服务管理方式因发行版而异）。
- 任务队列目录常见为 `/var/spool/at`，也可能因发行版而异。不要手动编辑队列文件，用 `atq`、`atrm` 管理任务。

检查示例：

```bash
ls -l /etc/at.allow /etc/at.deny
systemctl status atd
atq
```

计划任务的运行环境通常比交互式终端精简，命令建议使用绝对路径，并按需记录输出日志。


## 参考资料

- [at(1) 手册](https://man7.org/linux/man-pages/man1/at.1.html)
- [at.allow(5) 手册](https://man7.org/linux/man-pages/man5/at.allow.5.html)
