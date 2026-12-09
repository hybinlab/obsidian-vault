---
tags:
  - linux
  - 权限管理
type: 学习笔记
---
# ACL（访问控制列表）

ACL 可在传统的文件所有者、所属组和其他人权限之外，为特定用户或组单独设置权限。

## 查看与修改

- `getfacl 文件`：查看文件的 ACL。
- `setfacl -m u:用户名:r-- 文件`：为指定用户添加读取权限。
- `setfacl -m g:组名:rw- 文件`：为指定组添加读写权限。
- `setfacl -x u:用户名 文件`：移除指定用户的 ACL 条目。

权限字母：`r`（读）、`w`（写）、`x`（执行）。查看 `getfacl` 输出时留意 `mask`，它会限制组类 ACL 条目实际生效的权限。建议先在临时文件上练习。

## 支持情况

`dmesg` 中出现 systemd 的 `+ACL`，表示该 systemd 构建启用了 ACL 支持，但不能单独证明当前文件系统支持并启用了 ACL。可在目标文件系统的临时文件上用 `setfacl` 设置，再用 `getfacl` 验证。


## 参考资料

- [acl(5) 手册](https://man7.org/linux/man-pages/man5/acl.5.html)
- [getfacl(1) 手册](https://man7.org/linux/man-pages/man1/getfacl.1.html)
- [setfacl(1) 手册](https://man7.org/linux/man-pages/man1/setfacl.1.html)
