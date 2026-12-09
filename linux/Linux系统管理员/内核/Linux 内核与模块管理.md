---
type: 学习笔记
tags:
  - linux
  - 内核
---
# Linux 内核与模块管理

## 内核与模块放在哪里

- **内核镜像**通常位于 `/boot/`，具体文件名随发行版、内核包和启动配置而异；例如 Arch 常见 `vmlinuz-linux`，Debian/Ubuntu 常见 `vmlinuz-版本号`。用 `ls /boot` 查看本机。
- **可加载内核模块**通常按内核版本放在 `/lib/modules/$(uname -r)/` 下（有些系统显示为 `/usr/lib/modules/...`）。模块一般位于 `kernel/` 子目录中。
- 模块文件扩展名是 **`.ko`**（kernel object）；可能被压缩，因此还会看到 `.ko.xz`、`.ko.zst` 等。
- 并非所有内核功能都作为可加载模块存在：有些驱动/功能直接编译进内核镜像，不能用 `modprobe` 单独加载或卸载。

```bash
uname -r
ls "/lib/modules/$(uname -r)/"
find "/lib/modules/$(uname -r)/kernel" -type f | head
```

## 模块依赖与查看

模块可能依赖其他模块提供的功能或符号。模块目录中的 `modules.dep` / `modules.dep.bin` 是由 `depmod` 生成的依赖索引；`modprobe` 使用它自动处理依赖。不要手工编辑这些索引。

```bash
lsmod                       # 已加载模块（主要读取 /proc/modules）
modinfo e1000e              # 查看模块信息（示例模块名，按本机替换）
modinfo -F depends e1000e   # 查看直接依赖
modprobe --show-depends e1000e  # 查看 modprobe 计划处理的模块依赖
```

`lsmod` 看的是当前已加载模块，不是系统上所有可用模块。`modinfo` 可以检查模块元信息；`modprobe` 通常是处理加载依赖时的首选命令。

## 加载与卸载

```bash
sudo modprobe 模块名       # 加载模块；自动处理依赖
sudo modprobe -r 模块名    # 尝试卸载模块及不再需要的依赖
```

较底层的 `insmod 文件.ko` 直接插入指定文件，**不会自动解决依赖**；`rmmod 模块名` 直接请求移除模块。日常管理通常优先用 `modprobe` / `modprobe -r`。模块正在被设备或其他模块使用时，卸载可能失败；卸载关键驱动也可能让设备或系统不可用。

加载失败时可查看内核消息：

```bash
dmesg -T | tail -50
journalctl -k -b | tail -50
```

## 设置模块参数

先查看模块支持哪些参数及说明：

```bash
modinfo -p 模块名
```

临时在加载时指定参数：

```bash
sudo modprobe 模块名 参数名=值
```

要让之后由 `modprobe` 加载时使用固定选项，可在 `/etc/modprobe.d/` 下建立 `.conf` 文件，例如：

```conf
# /etc/modprobe.d/example.conf
options 模块名 参数名=值
```

这类设置不是立即修改已加载模块；通常要在模块下一次加载时生效。可用 `modprobe -r` 后重新 `modprobe`（确认卸载安全），或重启。若模块要在启动早期、initramfs 阶段加载，相关配置可能还需纳入并重新生成 initramfs，具体取决于发行版工具链。

已加载模块的参数可在 `/sys/module/模块名/parameters/` 查看；只有明确支持运行时修改的参数才可在加载后更改。内核文档列出的模块参数也可通过内核命令行以 `模块名.参数名=值` 形式传递；内建于内核的驱动参数需要走内核命令行，而非 `modprobe`。

## 速记

- `lsmod`：看当前已加载模块。
- `modinfo`：查模块信息、依赖和参数。
- `modprobe`：加载/卸载并处理依赖。
- `insmod` / `rmmod`：较底层的直接插入/移除。
- `depmod`：生成模块依赖索引。
- `/etc/modprobe.d/*.conf`：保存 modprobe 选项等配置。

内核与模块在启动流程中的位置，见 [[linux/Linux系统管理员/启动/Linux 启动流程概述]]。

## 相关笔记

- [[Linux系统管理员/启动/GRUB 配置文件解读]]

## 参考资料

- [Linux Kernel Documentation：内核命令行参数与模块参数](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)
- [modprobe(8)](https://man7.org/linux/man-pages/man8/modprobe.8.html)
- [modprobe.d(5)](https://man7.org/linux/man-pages/man5/modprobe.d.5.html)
- [modules.dep(5)](https://man7.org/linux/man-pages/man5/modules.dep.5.html)
- [modinfo(8)](https://man7.org/linux/man-pages/man8/modinfo.8.html)
