---
type: 学习笔记
tags:
  - linux
  - 存储
---

# SMART 与 smartctl

SMART（Self-Monitoring, Analysis and Reporting Technology）是硬盘和 SSD 提供的自我监测与诊断机制。Linux 上常用 `smartctl` 读取 SMART 信息；它由 `smartmontools` 软件包提供。

## 安装

```bash
# Arch Linux
sudo pacman -S smartmontools

# Ubuntu
sudo apt install smartmontools
```

## 识别设备并读取信息

先扫描可识别的设备：

```bash
sudo smartctl --scan
```

再对扫描结果中的设备查询信息：

```bash
sudo smartctl -a /dev/sdX
sudo smartctl -a /dev/nvme0
```

设备路径仅为示例，必须按 `--scan` 的结果替换。`-a`（`--all`）用于输出设备支持的 SMART 信息；SATA/SAS 盘与 NVMe 设备所展示的字段会不同。关注健康状态、温度、错误日志、介质错误和设备特定的寿命/磨损指标，并结合厂商对属性的定义判断。

## 常用参数与示例

| 参数 | 作用 |
|---|---|
| `--scan` | 扫描可查询的设备 |
| `-i` | 查看设备身份信息，如型号、序列号和固件版本 |
| `-H` | 输出 SMART 健康状态摘要 |
| `-a` | 输出常用 SMART 信息与日志；实际内容取决于设备支持情况 |
| `-x` | 输出更全面的信息，适合进一步检查 |
| `-l error` | 查看设备错误日志 |
| `-l selftest` | 查看自检历史与结果 |
| `-t short` / `-t long` | 启动短/长设备自检；先确认设备支持并留出测试时间 |

```bash
# 设备身份与健康状态
sudo smartctl -i -H /dev/sdX

# 查看错误日志和自检记录
sudo smartctl -l error -l selftest /dev/sdX

# 启动短自检；输出会提示预计完成时间
sudo smartctl -t short /dev/sdX

# 完成后查询自检结果
sudo smartctl -l selftest /dev/sdX

# 查看更完整的诊断信息
sudo smartctl -x /dev/sdX
```

将 `/dev/sdX` 换成扫描到的实际设备。自检可在设备正常工作时运行，但会增加设备负载；长测可能持续较久。测试启动后可稍后再查自检日志。

### 初步解读

- `SMART overall-health ... PASSED` 表示设备当前没有报告总体健康失败，不保证未来不会故障。
- SATA/SAS 属性的名称、阈值和 RAW 值可能因厂商与型号而异；结合失败状态、错误日志、自检结果和实际 I/O 症状判断，不要只凭某个 RAW 数值下结论。
- NVMe 常见字段包括 `Critical Warning`、`Available Spare`、`Percentage Used`、温度和介质错误；应结合设备/标准定义解读。
- `smartctl` 退出码也携带状态信息；需要自动化检查时，查看 `man smartctl` 的 `EXIT STATUS` 说明。

## 注意事项

- 通常需要 root 权限读取完整信息。
- USB 转接盒、RAID 控制器、虚拟机或设备固件可能限制 SMART 透传，读取失败不一定代表硬盘损坏。
- SMART 状态正常不能保证设备不会突然故障；它是诊断线索，不是备份或故障预测保证。重要数据应保持独立备份。
- 遇到 I/O 错误时，应结合内核日志、文件系统状态和实际读写症状排查；可参考 [[磁盘坏道排查与修复记录]]。

## 参考资料

- [smartctl 手册（Arch Linux）](https://man.archlinux.org/man/extra/smartmontools/smartctl.8.en)
- [Arch Linux：smartmontools 软件包](https://archlinux.org/packages/extra/x86_64/smartmontools/)
- [Ubuntu：smartmontools 软件包](https://packages.ubuntu.com/noble/smartmontools)
