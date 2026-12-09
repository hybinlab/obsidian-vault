---
type: SOP
tags:
  - linux
  - 系统管理
  - 账户管理
---
# 忘记 Linux 账户密码恢复

## 适用范围

适用于忘记本机 Linux 用户密码、且拥有设备物理访问权的维护场景。不同发行版的启动菜单与救援工具略有不同；下列主流程使用安装介质恢复，避免依赖已忘记的密码。

> 物理访问系统通常足以从外部启动并修改未加密的磁盘。若系统使用 LUKS 等全盘加密，仍需要对应的解密口令或密钥才能访问数据。

## 先判断要重设哪个账户

- 若还能登录另一个有 sudo 权限的账户：

  ```bash
  sudo passwd 用户名
  ```

- Ubuntu 桌面/服务器通常由安装时创建的管理员用户通过 `sudo` 管理系统，root 账户默认不设置可用密码。忘记日常登录密码时，通常应重设自己的管理员用户密码，而不是启用 root 账户。
- 在其他发行版上，先确认目标账户名；只有确实需要 root 登录时才重设 root 密码。

## 方法一：使用系统提供的 Recovery/Rescue 模式

若启动菜单提供恢复模式，可尝试：

1. 重启，在 GRUB 菜单选择 **Advanced options**，再选对应内核的 **recovery mode**；其他引导程序或发行版可能使用不同名称。
2. 在恢复菜单选择 root shell / maintenance shell。
3. 如果根文件系统是只读的，先重新挂载为可读写：

   ```bash
   mount -o remount,rw /
   ```

4. 重设目标账户密码：

   ```bash
   passwd 用户名
   ```

5. 重启并用新密码验证登录。

此方法是否可用取决于发行版配置；部分系统进入维护 shell 时仍要求 root 密码。如果卡在密码提示，改用安装介质方法。

## 方法二：使用安装介质与 chroot（通用备用方案）

### 1. 启动安装介质并识别分区

从相同发行版的安装 U 盘或 Live USB 启动，打开终端并查看磁盘布局：

```bash
lsblk -f
```

确认已安装系统的根文件系统设备。若使用 LUKS、LVM、RAID 或 Btrfs 子卷，先解锁/激活相应存储，并按原系统的布局挂载正确的根文件系统；不要猜测设备名或子卷名。

### 2. 挂载目标系统

普通分区示意（将设备名换成实际根分区）：

```bash
sudo mount /dev/目标根分区 /mnt
```

若有 Btrfs 子卷，挂载时需指定原系统实际使用的子卷。仅为修改账户密码通常不需要挂载独立的 `/boot`，因为目标文件在根文件系统的 `/etc/shadow`。

### 3. 进入目标系统并重设密码

**Arch Linux：**

```bash
sudo arch-chroot /mnt
passwd 用户名
exit
```

**Ubuntu、Debian 等提供普通 `chroot` 的 Live 环境：**

```bash
for d in dev dev/pts proc sys run; do sudo mount --rbind "/$d" "/mnt/$d"; sudo mount --make-rslave "/mnt/$d"; done
sudo chroot /mnt /bin/bash
passwd 用户名
exit
```

如果目标是 root，则把 `用户名` 换成 `root`。Ubuntu 通常应重设安装时创建的管理员账户，而非 root。

### 4. 清理并验证

退出 chroot 后卸载目标系统：

```bash
sudo umount -R /mnt
sudo reboot
```

重启时移除安装介质，正常启动后使用新密码登录；若重设的是管理员用户，再验证 `sudo` 是否可用。

## 注意事项

- 设备名、根子卷、加密与 LVM 配置必须按本机实际布局确认；错误挂载会改到错误系统。
- 不要通过直接清空 `/etc/shadow` 密码字段来恢复；通过 `passwd` 更新密码更安全，也能正确处理密码散列。
- 若系统使用网络身份管理（如 LDAP/SSSD）而非本地账户，应在身份提供方重置密码，本地 `passwd`/chroot 流程可能不适用。
- 若 GRUB 菜单不可见，可参考 [[linux/Linux系统管理员/启动/GRUB 配置文件解读]]；此 SOP 的主要恢复路径仍是从安装介质启动。

## 相关笔记

- [[linux/Linux使用者/账户管理基础]]：本地账户与 `passwd` 等账户管理命令。
- [[linux/Linux系统管理员/启动/GRUB 配置文件解读]]：GRUB 菜单和启动项。

## 参考资料

- [ArchWiki：Reset lost root password](https://wiki.archlinux.org/title/Reset_lost_root_password)
- [ArchWiki：Installation guide（chroot 与账户密码）](https://wiki.archlinux.org/title/Installation_guide)
- [Ubuntu Wiki：Recovery mode](https://wiki.ubuntu.com/Recovery_mode)
- [Ubuntu Authd 文档：进入 recovery mode](https://ubuntu.com/docs/authd/stable-docs/howto/enter-recovery-mode/)
