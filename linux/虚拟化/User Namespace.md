---
type: 学习笔记
tags: [linux]
summary: 读懂 UID 映射，判断为什么进程在里面是 root，在宿主机上却仍是普通用户。
---

User namespace 隔离的是 **UID、GID 的映射，以及进程能力（capabilities）的作用范围**，不是复制一份用户账号表。仅创建 User namespace 不会隔离文件系统或替换 `/etc/passwd`。

## 实验：不使用 sudo，里面为什么是 0？

在允许普通用户创建 User namespace 的机器上，以普通用户执行：

```bash
id -u
unshare --user --map-root-user sh -c 'id -u; cat /proc/self/uid_map'
id -u
```

假设外层 UID 是 1000，三次看身份依次是 **1000 → 0 → 1000**。中间的映射行 `0 1000 1` 从左往右读：内层起始 UID 为 0，父空间起始 UID 为 1000，映射长度为 1。组 ID 的映射可看 `/proc/self/gid_map`。

内层进程没有变成宿主机 root。例如它不能仅凭内层 UID 0 改写宿主机上原本无权修改的 root 文件。若创建时报 `Operation not permitted`，可能是系统安全策略限制了非特权 User namespace；不要为了验证现象而关闭限制。

返回 [[Linux Namespace（命名空间）]]。

## 参考资料

- [user_namespaces(7)：UID/GID 映射与能力](https://man7.org/linux/man-pages/man7/user_namespaces.7.html)
- [unshare(1)：--map-root-user](https://man7.org/linux/man-pages/man1/unshare.1.html)
