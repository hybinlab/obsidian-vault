---
type: 学习笔记
tags:
  - linux
  - arch
summary: 区分 AUR 构建配方与 Arch 官方仓库中的二进制包，理解 paru 安装前为什么要审查脚本。
---

**AUR（Arch User Repository，Arch 用户仓库）** 是社区用户分享软件包构建配方的地方。与官方仓库直接提供打好的包不同，AUR 提供 PKGBUILD 等文件，描述从哪里取源码或预编译文件、怎样把它们打成 pacman 可安装的软件包。

这些配方不是官方审核的软件包，构建过程可以执行脚本。安装或更新时应先看配方及其改动；paru 帮你完成下载和构建，但不替你判断配方是否可信。

命令示例：[[速查手册/Arch Linux 软件包管理：pacman 与 paru|pacman 与 paru 常用命令]]。

## 参考资料

- [ArchWiki：Arch User Repository](https://wiki.archlinux.org/title/Arch_User_Repository)
