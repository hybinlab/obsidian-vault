---
type: 学习笔记
tags:
  - linux
  - 系统管理
  - 启动流程
---
# GRUB 菜单美化

GRUB 主题可改变启动菜单的视觉样式。主题目录通常包含 `theme.txt`，以及字体、图片等资源文件。

## 安装并启用主题

将主题文件放到 GRUB 启动时能够读取的位置，例如 `/boot/grub/themes/`，或发行版使用的 `/usr/share/grub/themes/`。然后编辑 `/etc/default/grub`，把 `GRUB_THEME` 指向主题的 `theme.txt`：

```bash
GRUB_THEME="/boot/grub/themes/主题目录/theme.txt"
```

路径必须与实际安装位置一致，而且 GRUB 在启动阶段要能读取主题文件及其资源。使用独立 `/boot` 分区或不同文件系统时，GRUB 中显示的文件路径可能与 Linux 下的路径表达不同。

## 设置菜单分辨率

`GRUB_GFXMODE` 用于设置 GRUB 菜单图形模式。可以按优先顺序列出多个分辨率作为回退选项：

```bash
GRUB_GFXMODE=2560x1440,1920x1080,auto
```

能否使用某个模式取决于固件、显卡及 GRUB 视频驱动的支持。若分辨率未生效，可在 GRUB 命令行中运行 `videoinfo` 查看可用模式。`GRUB_GFXMODE` 影响 GRUB 菜单显示；`GRUB_GFXPAYLOAD_LINUX=keep` 是请求 Linux 内核沿用 GRUB 图形模式，两者不是同一个设置。

## 重新生成配置

修改 `/etc/default/grub` 后，需要重新生成 GRUB 配置：

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

这是 Arch 常见命令；其他发行版的命令或输出路径可能不同。生成后可检查 `grub.cfg` 中是否出现预期的主题和图形模式设置，再重启验证显示效果。不要直接编辑生成后的 `grub.cfg`，因为重新生成时手工改动可能被覆盖。

## 主题参考

- [CyberGRUB-2077](https://github.com/adnksharp/CyberGRUB-2077)
- [Crossgrub](https://github.com/krypciak/crossgrub)
- [Gorgeous-GRUB：社区收集的 GRUB 主题](https://github.com/Jacksaur/Gorgeous-GRUB)

## 相关笔记

- [[linux/Linux系统管理员/启动/GRUB 配置文件解读]]：GRUB 配置文件分工及本机配置示例。

## 参考资料

- [ArchWiki：GRUB](https://wiki.archlinux.org/title/GRUB)
- [CyberGRUB-2077](https://github.com/adnksharp/CyberGRUB-2077)
- [Crossgrub](https://github.com/krypciak/crossgrub)
- [Gorgeous-GRUB](https://github.com/Jacksaur/Gorgeous-GRUB)
