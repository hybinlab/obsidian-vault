---
type: 学习笔记
tags: [linux, Docker]
summary: 从一次 docker compose up -d 区分谁读取应用配置、谁管理本机容器，以及为什么命令退出后服务仍在运行。
---

**Compose 读的是一套应用的配置；containerd 管的是一台机器上的容器。** 在 [[homelab/初始化环境/docker安装|Docker 安装命令]]里，`docker-compose-plugin` 和 `containerd.io` 一起出现，是因为它们在不同层工作，不是二选一。

## 一次启动，谁做什么？

假设 `compose.yaml` 定义了 Web 和 Redis 两个服务。执行 `docker compose up -d` 时：

| 角色 | 在这个例子里做什么 |
| --- | --- |
| Docker Compose | 读取 YAML，向 Docker Engine 请求创建所需网络，并创建、启动两个服务的容器。 |
| Docker Engine（`dockerd`） | 接收 Compose 的请求，管理 Docker 的容器和网络等对象，把运行容器的工作交给 containerd。 |
| containerd | 常驻本机，管理容器生命周期。一个 containerd 可以同时管理 Web 和 Redis，不需要为每个容器各启动一个。 |
| runc | 常见 Linux 配置下，由 containerd 通过 shim 调用，按运行配置设置命名空间、资源限制等，启动容器进程。 |

**container 是容器实例；containerd 是管理它的守护进程。** 可以像记 `sshd` 一样记住末尾的 `d`（daemon）。

## 为什么命令结束了，Web 还能访问？

`-d` 表示后台运行。Compose 发起启动并返回终端，不需要一直开着来维持 Web 服务。反过来，`systemctl status containerd` 显示 `active`，只说明守护进程在运行；要看这个项目里的 Web、Redis 是否运行或已经退出，在项目目录执行 `docker compose ps -a`。

## 参考资料

- [Docker 文档：docker compose up](https://docs.docker.com/reference/cli/docker/compose/up/)
- [containerd：宿主机上的容器生命周期管理](https://containerd.io/)
- [runc：按 OCI 规范创建和运行容器](https://github.com/opencontainers/runc)
