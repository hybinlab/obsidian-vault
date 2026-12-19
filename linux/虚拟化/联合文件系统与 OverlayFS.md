---
type: 学习笔记
tags: [linux]
aliases: [Union File System, OverlayFS]
summary: 用两个容器共用一份配置文件的例子，理解分层读取、写时复制和删除标记。
---

**联合文件系统（Union File System）把多个目录层叠成一棵可见的目录树。** 合并的是视图，不是把文件预先复制到一起。OverlayFS 是 Linux 上的一种实现。

## 两个容器读同一个配置，改了会串吗？

假设容器 A 和 B 用 OverlayFS 组织根目录：两个容器共享只读镜像层（lowerdir），各自有可写层（upperdir）。进程访问的是合并后的目录（merged），不必知道文件实际在哪一层。

| 在 A 里做什么 | 层里发生什么 | B 里看到什么 |
| --- | --- | --- |
| 读镜像自带的 /etc/app.conf | A 的上层没有这个文件，读取下层原件 | 同一份原件 |
| 第一次写入文件内容 | OverlayFS 把下层文件复制到 A 的上层（copy-up），修改上层副本；之后读取时上层优先 | 仍是原件 |
| 删除该文件 | A 的上层用删除标记（whiteout）遮住下层同名文件，使它在 A 的视图中消失 | 仍能读到原件 |

两个层的同名目录通常会合并目录项；同名普通文件则取上层版本，不会把两份内容拼接。这也是多个容器能共用镜像文件、又能独立修改根目录的原因。上例只针对联合挂载，不适用于另行挂入的共享数据卷。

与 [[Mount Namespace]] 的区别：挂载命名空间决定进程看到哪些挂载点；OverlayFS 决定其中一个挂载点如何呈现多层文件。

## 参考资料

- [Linux 内核文档：Overlay Filesystem](https://docs.kernel.org/filesystems/overlayfs.html)
