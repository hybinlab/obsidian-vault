---
type: 学习笔记
tags:
  - linux
  - 系统管理
  - 启动流程
---
# GRUB 配置文件解读

## 配置文件分工

在 Arch Linux 上，GRUB 配置通常分为三层：

- `/etc/default/grub`：用户可维护的变量配置，例如菜单等待时间和传给内核的参数。
- `/etc/grub.d/`：生成脚本，负责写出菜单、内核启动项等配置片段。
- `/boot/grub/grub.cfg`：由 `grub-mkconfig` 生成，GRUB 启动时读取。一般不要直接编辑，重新生成时手工修改可能丢失。

因此 review 时先读 `/etc/default/grub` 和相关生成脚本，再将生成后的 `grub.cfg` 当作最终结果检查。Arch 通常用下面的命令生成：

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

确认输出和启动项合理后再重启；不要把生成命令当成无风险的“预览”。具体路径和命令依发行版而异。

## 本机 `/etc/default/grub` 示例

本机为 Arch Linux。检查时可读的主要设置如下（只摘录有代表性的行）：

```bash
GRUB_DEFAULT=0
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="Arch"
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 zswap.enabled=0"
GRUB_CMDLINE_LINUX=""
GRUB_PRELOAD_MODULES="part_gpt part_msdos"
GRUB_TIMEOUT_STYLE=menu
GRUB_GFXMODE=auto
GRUB_GFXPAYLOAD_LINUX=keep
GRUB_DISABLE_RECOVERY=true
GRUB_THEME="/boot/grub/themes/CyberGRUB-2077/theme.txt"
GRUB_DISABLE_BOOTNEXT=true
```

### 菜单选择与等待

- `GRUB_DEFAULT=0`：默认选中第一个菜单项，索引从 `0` 开始。
- `GRUB_TIMEOUT=5`：菜单等待 5 秒；超时后启动默认项。
- `GRUB_TIMEOUT_STYLE=menu`：显示菜单。若用 `hidden` 或 `countdown`，菜单呈现方式会不同。
- `GRUB_DISTRIBUTOR="Arch"`：供生成脚本用于菜单项命名等发行版标识。

### 传给 Linux 内核的参数

- `GRUB_CMDLINE_LINUX_DEFAULT`：添加到常规 Linux 启动项的内核命令行参数。
- `GRUB_CMDLINE_LINUX`：添加到生成的 Linux 启动项的参数；通常用于希望也应用到恢复启动项的参数。本机当前为空。
- 本机 `loglevel=3` 用于降低内核控制台日志的显示级别；`zswap.enabled=0` 关闭 zswap。它们是内核参数，不是 GRUB 自身的显示设置。

### 分区识别、图形和恢复项

- `GRUB_PRELOAD_MODULES="part_gpt part_msdos"`：预加载 GPT 与 MBR 分区表支持模块。
- `GRUB_GFXMODE=auto`：由 GRUB 自动选择图形模式。
- `GRUB_GFXPAYLOAD_LINUX=keep`：请求内核沿用 GRUB 当前的图形模式；最终效果还受固件和显卡支持影响。
- `GRUB_DISABLE_RECOVERY=true`：不生成 recovery mode 菜单项。
- `GRUB_THEME=...`：指定 GRUB 菜单主题文件；主题安装与分辨率设置见 [[linux/Linux系统管理员/启动/GRUB 菜单美化]]。
- `GRUB_DISABLE_BOOTNEXT=true`：阻止生成脚本把固件 BootNext 项加入 GRUB 菜单。

## review 生成结果时看什么

打开 `/boot/grub/grub.cfg` 后，重点核对：

1. `menuentry` 的名称、默认项和等待时间是否符合预期。
2. Linux 启动项是否指向预期的内核与 initramfs 文件。
3. `linux` / `linuxefi` 行上传给内核的参数是否正确，特别是 `root=...`、加密/LVM 参数和本机的自定义参数。
4. Windows 或其他系统的菜单项是否存在（如果需要多系统启动）。
5. 配置中引用的主题、模块、内核和 initramfs 路径是否确实存在。

检查当前内核命令行可用：

```bash
cat /proc/cmdline
```

它反映的是**本次已启动内核实际收到的参数**，可用于和 GRUB 菜单项对照；不能用它验证尚未启动的菜单项。

## 本机 `grub.cfg` 片段解读
### 文件头与 GRUB 环境

文件头说明它由 `grub-mkconfig` 根据 `/etc/grub.d` 模板和 `/etc/default/grub` 设置生成，印证了前面的配置分工。

```grub
insmod part_gpt
insmod part_msdos
...
set default="0"
...
set timeout_style=menu
set timeout=5
```

- `insmod part_gpt` / `part_msdos`：加载 GPT 与 MBR 分区表支持模块。
- `load_env` 以及 `next_entry`、`saved_entry` 相关逻辑：读取/维护 GRUB 环境块中的启动状态，支持一次性启动项或保存选择等机制；当前默认值仍由 `set default="0"` 指定。
- 菜单样式与等待时间最终生成成 `menu` 和 `5` 秒，与 `/etc/default/grub` 相符。

### 文件系统、主题与图形界面

```grub
insmod btrfs
search --no-floppy --fs-uuid --set=root 1c4cd70e-fe2b-4c6e-9e98-2daac3cd2ace
...
set theme=($root)/@/boot/grub/themes/CyberGRUB-2077/theme.txt
```

- `insmod btrfs` 表示 GRUB 需要 Btrfs 支持才能读取相应文件系统。
- `search ... --set=root UUID` 按文件系统 UUID 查找分区，并把 GRUB 自己的 `root` 变量设为该分区。**这是 GRUB 查找文件的根，不等于 Linux 内核参数中的 `root=`。**
- `($root)/@/...` 中 `@` 是 Btrfs 子卷路径的一部分；这里主题和后续启动文件位于该子卷中的 `/boot/...` 路径。
- `loadfont`、`load_video`、`gfxterm`、`gfxmenu`、`insmod png` 和 `set theme=...` 负责加载字体、图形终端和主题资源。
- GRUB 菜单的主题安装与分辨率设置详见 [[linux/Linux系统管理员/启动/GRUB 菜单美化]]。
- `terminal_input console` 配合 `terminal_output gfxterm` 表示输入走控制台、输出使用图形终端。

### Linux 菜单项

本机生成了一个普通启动项，并在“高级选项”子菜单中生成一个对应项：

```grub
menuentry 'Arch Linux' ... {
    ...
    search --no-floppy --fs-uuid --set=root 1c4cd70e-fe2b-4c6e-9e98-2daac3cd2ace
    linux /@/boot/vmlinuz-linux root=UUID=1c4cd70e-fe2b-4c6e-9e98-2daac3cd2ace rw rootflags=subvol=@ loglevel=3 zswap.enabled=0
    initrd /@/boot/amd-ucode.img /@/boot/initramfs-linux.img
}
```

- `linux /@/boot/vmlinuz-linux`：加载本机的 Linux 内核镜像。
- `root=UUID=...`：交给内核的根文件系统定位参数；它与前面的 GRUB `search --set=root` 用途不同。
- `rw`：要求以内核可读写方式挂载根文件系统。
- `rootflags=subvol=@`：告诉内核根文件系统使用 Btrfs 的 `@` 子卷。
- `loglevel=3 zswap.enabled=0`：与 `/etc/default/grub` 中的内核参数一致。
- `initrd` 行先加载 `amd-ucode.img`，再加载 `initramfs-linux.img`；前者是 AMD CPU 微码镜像，后者是 initramfs。

菜单中没有 Windows 项；`30_os-prober` 区块为空，意味着本次生成结果没有由 os-prober 生成其他操作系统菜单项。另有 `UEFI Firmware Settings` 项，它由 `30_uefi-firmware` 生成脚本提供，并仅在 GRUB 以 EFI 平台运行且固件支持时出现。

`99_cybergrub_title` 区块目前为空，所以从这份生成结果看，该脚本没有额外写入内容；主题实际由 `GRUB_THEME` 对应的配置加载。

## 阅读 GRUB 配置的思路

读启动项时，可以沿着这条链路理解：GRUB 先找到存放启动文件的分区，再加载内核和 initramfs；内核启动后，根据 `root=` 与 `rootflags=` 找到并挂载真正的根文件系统。菜单外观、默认项和等待时间则由 GRUB 自己的设置控制，不是传给内核的参数。

检查一份生成配置时，可对照其配置源确认设置是否反映在结果中，并核对菜单项引用的内核、initramfs、主题和其他系统入口是否符合预期。不同机器生成的菜单项会随文件系统、启动方式和安装的系统而变化。

通过恢复模式重设账户密码的流程见 [[忘记 Linux 账户密码恢复]]。

## 相关笔记

- 启动链路中 bootloader、内核与 initramfs 的位置见 [[linux/Linux系统管理员/启动/Linux 启动流程概述]]。
- 内核镜像、initramfs 与模块的存放位置见 [[linux/Linux系统管理员/内核/Linux 内核与模块管理]]。

## 参考资料

- [ArchWiki：GRUB](https://wiki.archlinux.org/title/GRUB)
- [ArchWiki：Kernel parameters](https://wiki.archlinux.org/title/Kernel_parameters)
- [GNU GRUB Manual 2.12：Simple configuration handling](https://www.gnu.org/software/grub/manual/grub/grub.html#Simple-configuration)
