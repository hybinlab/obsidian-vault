---
type: 学习笔记
tags: [linux]
summary: 在 Arch 上按任务查找软件包命令：从仓库或 AUR 安装、整机升级、反查文件归属，以及安全卸载和清理缓存。
---

仓库里有的包优先用 **pacman**；需要 [[wiki/AUR|AUR]] 的构建配方时用 **paru**。两者不是各管一套：用 paru 构建并安装的软件包，同样可以用 pacman 查询和卸载。以普通用户运行 paru；需要安装权限时它会提示，不要用 `sudo paru`。

## 找包、安装、升级

以下用 `ripgrep` 举例：**包名是 ripgrep，装好后的命令叫 rg**。

| 我想做什么 | 命令 | 怎么看 |
|---|---|---|
| 按关键词搜索 | `pacman -Ss ripgrep` / `paru -Ss ripgrep` | 前者查已配置仓库；后者也搜 AUR，注意结果的来源 |
| 安装前看详情 | `pacman -Si ripgrep` / `paru -Si 包名` | 看版本、描述、依赖 |
| 安装仓库包 | `sudo pacman -S --needed ripgrep` | 已安装且版本相同就跳过 |
| 刷新数据库、升级全系统并安装包 | `sudo pacman -Syu ripgrep` | 久未更新又要装软件时用这条 |
| 安装 AUR 包 | `paru -S 包名` | 确认来源；查看 PKGBUILD 和安装脚本再同意构建 |
| 日常完整升级 | `sudo pacman -Syu` 或 `paru -Syu` | 前者升级仓库包；后者通常还检查 AUR 更新，不必两条都跑 |

**别用 `pacman -Sy 包名` 代替 `-Syu`。** 单独刷新仓库数据库再装新包，可能让新软件与系统里的旧依赖不匹配；Arch 不支持这种局部升级。

## 查本机：装了什么、文件在哪

| 我想查什么 | 命令 |
|---|---|
| 是否已安装、版本是多少 | `pacman -Q ripgrep` |
| 按关键词搜索已安装包 | `pacman -Qs ripgrep` |
| 安装原因、依赖、哪些包需要它 | `pacman -Qi ripgrep` |
| 一个包安装了哪些文件 | `pacman -Ql ripgrep` |
| 现有文件属于哪个包 | `pacman -Qo /usr/bin/rg` |
| 命令还没装，哪个仓库包提供它 | 先用 `sudo pacman -Fy` 刷新文件数据库，再查 `pacman -F usr/bin/rg` |
| 哪些包是显式安装的 | `pacman -Qe` |
| 哪些已安装包不在当前同步仓库中 | `pacman -Qm`；包括部分 AUR 包和手动安装的本地包，不等于 AUR 专属清单 |

记法：**S 查仓库，Q 查本机，F 查仓库文件清单，R 卸载**。安装和卸载记录可查 `/var/log/pacman.log`。

## 卸载与清理

| 目的 | 命令 | 注意 |
|---|---|---|
| 只卸载指定包 | `sudo pacman -R ripgrep` | 如其他包依赖它，先看提示，不要强制绕过 |
| 同时移除不再需要的依赖 | `sudo pacman -Rs ripgrep` | 确认前核对完整移除清单；常见的 `-Rns` 还会让本应保存为 .pacsave 的配置不再备份 |
| 查看孤立依赖 | `pacman -Qdt` | 只列出，不删除；先判断自己是否仍需使用 |
| 清旧包缓存，默认每包留最近 3 个版本 | `paccache -d` 预览；确认后 `sudo paccache -r` | 来自 pacman-contrib，针对 pacman 包缓存，不清 paru 的构建目录 |

## 参考资料

- [Arch Linux：pacman(8)](https://man.archlinux.org/man/pacman.8.en)
- [paru 上游：用法示例](https://github.com/Morganamilo/paru#examples)
- [Arch Linux：paccache(8)](https://man.archlinux.org/man/paccache.8.en)
