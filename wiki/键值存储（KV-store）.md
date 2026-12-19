---
type: 学习笔记
tags: [数据库]
aliases: [KV-store, 键值存储]
summary: 区分键值存储这个概念和 etcd 这一具体实现，并用 IP 地址分配理解原子条件写入。
---

**键值存储（KV-store）是一类按键存取值的存储系统；etcd 是其中一种分布式实现。** 键值存储不一定是分布式的，就像关系型数据库不特指 PostgreSQL。

以 [[跨主机容器网络：IPAM、封包与路由|跨主机 IPAM]] 为例，可以把 `ipam/10.244.1.2` 当作键，把“节点 A 的 web 容器”作为值。IPAM 决定如何分配和回收地址，KV-store 保存分配记录；数据包转发不需要经过它。

**共享账本不等于不会重复分配。** 如果 A、B 都先查后写，两边都可能读到“空闲”。用 etcd 事务把判断和写入合成一步：“仅当这个键不存在才创建”。两个节点同时申请时，只有一个能成功。

用 Linux 文件作类比：从 `/etc/hosts` 按主机名查静态 IP，像是按键取值；而 `/etc/resolv.conf` 的 `nameserver` 指定的是向谁查询 DNS，不是主机名到 IP 的映射表。

## 参考资料

- [etcd 官方文档：键值 API 与事务](https://etcd.io/docs/v3.6/learning/api/)
