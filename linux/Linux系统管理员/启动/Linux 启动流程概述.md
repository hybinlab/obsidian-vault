---
type: 学习笔记
tags:
  - linux
  - 系统管理
  - 启动流程
---
# Linux 启动流程概述

## 一句话流程

```text
固件（BIOS/UEFI）
       ↓
引导程序（GRUB、systemd-boot 等）
       ↓
Linux 内核 + initramfs
       ↓
挂载真正的根文件系统并切换过去
       ↓
启动 PID 1（常见为 systemd）及系统服务
```

这是帮助理解的简化模型。固件、引导方式、发行版和启动配置不同，具体步骤会有差异。

## 各阶段做什么

### 1. BIOS/UEFI：固件开始启动

固件在开机后初始化硬件，并依据启动顺序选择启动设备或启动项。

- **传统 BIOS**：通常从启动设备的引导代码开始执行。
- **UEFI**：固件中的启动管理器可选择并运行 EFI 系统分区（ESP）中的 `.efi` 程序。

### 2. Bootloader：装载内核

引导程序（bootloader）负责选择要启动的系统/内核，并把 Linux 内核及通常配套的 initramfs 放入内存，然后把控制权交给内核。常见引导程序有 GRUB 和 systemd-boot。

GRUB 的配置分工及本机示例见 [[linux/Linux系统管理员/启动/GRUB 配置文件解读]]。

双系统中往往有多个可启动项。若默认启动 GRUB，GRUB 菜单可以提供 Linux 和 Windows 的入口；UEFI 模式下也可以由固件启动菜单直接选择不同的启动项。**MBR/GPT 是分区表格式，不是 bootloader**；UEFI 通常使用 ESP。详见 [[linux/存储与分区/fdisk 分区与格式化速查]]。

### 3. 内核：接管硬件并准备早期用户空间

内核解压并初始化自身，识别硬件、加载内建驱动，并准备早期用户空间。内核镜像通常在 `/boot/` 下，文件名随发行版和内核包而不同；可用 `ls /boot` 查看。内核模块通常按内核版本放在 `/lib/modules/$(uname -r)/`（有些系统实际显示为 `/usr/lib/modules/...`）。 模块的查看、依赖、加载和参数配置详见 [[linux/Linux系统管理员/内核/Linux 内核与模块管理]]。

### 4. initramfs：临时启动环境

引导程序通常会连同内核一起加载 initramfs。内核将其展开为内存中的早期文件系统，并运行其中的 `/init`。它不是“真正的根分区”，而是一个临时的启动环境，里面可以包含启动早期所需的驱动、工具和脚本。

为什么先经过它？真正的根文件系统可能位于加密磁盘、LVM、软件 RAID 或需要额外驱动的设备上。若访问根分区所需的驱动或解锁/组装工具本身要从根分区读取，就会陷入“还没挂载根分区，却需要先从根分区取工具”的循环。initramfs 提供这个临时工具箱，让系统先准备好根设备。

基本过程：

```text
内核启动 initramfs 中的早期程序
             ↓
加载必要驱动、解锁磁盘、组装 RAID/LVM（按需）
             ↓
找到并挂载真正的根文件系统
             ↓
切换根目录（常见机制为 switch_root）
             ↓
启动真实根文件系统中的 PID 1
```

并非所有机器都需要复杂的 initramfs；若内核已具备直接访问根文件系统所需的支持，具体过程可以更简单。历史术语 **initrd** 仍常被教材和文件名使用，但现代发行版通常使用 initramfs；不要把 `/boot/initrd` 当作固定路径或唯一文件名。

### 5. PID 1：systemd 按默认目标启动系统

切换到真正根文件系统后，内核启动第一个用户空间程序（PID 1）。常见 systemd 系统中，这个程序是 systemd。systemd 读取默认目标 `default.target`，再依据 unit 之间的依赖关系拉起需要的服务、挂载等资源。

`default.target` 通常是一个指向其他 target 的别名，例如服务器常用 `multi-user.target`，桌面系统常用 `graphical.target`。target 可以把一组需要启动的 unit 组织起来，但启动不只是“按清单逐项执行”：systemd 会综合 `Wants=`、`Requires=` 等依赖关系以及 `Before=`、`After=` 等顺序关系安排工作。

```bash
systemctl get-default     # 查看默认 target
systemctl list-dependencies default.target  # 查看依赖关系
```

详见 [[linux/Linux系统管理员/系统服务/systemd 概述]]。

### `sysinit.target` 与 `basic.target`：基础初始化阶段

systemd 启动后，会按依赖关系逐步完成系统初始化。可把常见主线简化为：

```text
sysinit.target → basic.target → multi-user.target → graphical.target（桌面系统常见）
```

- **`sysinit.target`**：组织早期、全系统级的初始化工作，例如设备管理、必要的文件系统挂载、交换空间、临时文件初始化和内核参数设置等。实际启动哪些 unit 由系统配置与依赖决定。
- **`basic.target`**：表示基础系统已准备到可以继续启动常规服务的阶段；它会依赖一些基础设施 unit（例如 sockets、timers、paths、slices，以及其他基础设置）。它不是“所有基础服务都启动完毕”的绝对标记。
- **后续 target**：如 `multi-user.target` 组织多用户命令行系统所需的服务；`graphical.target` 通常在其基础上再拉起图形登录相关 unit。

这些 target 主要用于组织依赖和同步启动阶段，不是一个接一个执行的脚本。多个 unit 在依赖允许时可以并行启动；具体关系可用 `systemctl list-dependencies` 查看。不同发行版和本机配置会改变依赖图，因此应把上面的顺序当作常见概念模型，而不是每台机器完全相同的固定清单。

```bash
systemctl list-dependencies sysinit.target
systemctl list-dependencies basic.target
systemctl list-dependencies default.target
```

## 记忆版

- **固件**：从哪里启动？
- **Bootloader**：加载哪个内核？
- **内核**：接管硬件，启动早期环境。
- **initramfs**：帮忙准备并挂载真正的根文件系统。
- **PID 1**：在真实根文件系统上启动并管理用户空间服务。

## 参考资料

- [Linux Kernel Documentation：Ramfs, rootfs and initramfs](https://www.kernel.org/doc/html/latest/filesystems/ramfs-rootfs-initramfs.html)
- [systemd.bootup：systemd 系统的启动流程](https://www.freedesktop.org/software/systemd/man/latest/bootup.html)
- [UEFI Specification：Boot Manager](https://uefi.org/specs/UEFI/2.11/03_Boot_Manager.html)
