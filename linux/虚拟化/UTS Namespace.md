---
type: 学习笔记
tags: [linux]
summary: 通过修改临时主机名，验证 UTS 空间的初始值相同但后续修改互不影响。
---

UTS 隔离运行时主机名和 NIS 域名（不是 DNS 域名）。教材中的 `CLONE_NEWUTS` 让新启动的 sh 使用独立的 UTS 空间，不改变它所在的 PID 空间。

## 实验：只改里面的主机名

逐行运行：

```bash
uname -n                  # 记下宿主机名
sudo unshare --uts sh
uname -n                  # 仍是原名：新空间复制了初始值
hostname uts-demo
uname -n                  # uts-demo
exit
uname -n                  # 宿主机仍是原名
```

隔离不是「一开始就不同」，而是「修改这一份不影响另一份」。这里用 hostname 改内核中的运行时名称，不要改 /etc/hostname：这个实验没有隔离文件系统。

返回 [[Linux Namespace（命名空间）]]。

## 参考资料

- 《自己动手写 Docker》，第 2 章。
- [uts_namespaces(7)](https://man7.org/linux/man-pages/man7/uts_namespaces.7.html)
