---
type: 学习笔记
tags:
  - linux
summary: 用 ip 对比宿主机和容器看到的接口、路由与回环地址，判断 localhost 指向哪里。
---

Network namespace 给进程提供独立的网络栈，包括网络接口、IP 地址、路由表、防火墙规则和端口。它不复制宿主机网卡，也不会自动接通外网。

## 为什么容器里的 localhost 连不上宿主机？

如果进程使用独立的网络命名空间，访问 127.0.0.1 就是访问**这个空间自己的回环接口**。即使宿主机有服务监听 127.0.0.1:8080，容器访问同一地址也不是在连接它。反过来，不同空间各自监听 TCP 8080 并不冲突。

## 实验：只改变临时空间的网络

先在宿主机执行 `ip -br link` 和 `ip route` 作对照，再逐行执行：

```bash
sudo unshare --net sh      # 进入新网络空间，相当于使用 CLONE_NEWNET
ip -br link                # 通常只有 lo，初始为 DOWN
ip route                   # 没有默认路由
ip link set lo up          # 开的是内层 lo，不动宿主机网卡
ping -c 1 127.0.0.1
exit
```

能 ping 通回环地址只说明这个空间的本地通信正常。若要与宿主机通信，常用一对 [[veth pair：连接两个网络命名空间|veth]] 作为虚拟网线，把两端分别放在两个空间，再配置地址和路由。

返回 [[Linux Namespace（命名空间）]]。

## 参考资料

- [network_namespaces(7)：网络资源隔离与 veth](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
