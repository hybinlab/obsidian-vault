---
tags:
  - linux
  - SELinux
  - 安全
type: 学习笔记
---
# SELinux 概述

## SELinux 是什么

**SELinux**（Security-Enhanced Linux）是 Linux 的一种安全机制，用来实现**强制访问控制（MAC）**。它在传统文件权限之外，根据安全策略判断进程能否访问文件、端口等资源。

因此，即使进程以 `root` 身份运行，SELinux 策略仍可能限制它能做的事。常见用途是限制服务进程的访问范围，降低服务被入侵后的影响。

## DAC 与 MAC

- **DAC（自主访问控制）**：传统 Linux 权限模型。系统依据用户/组身份以及文件的属主、属组、读写执行权限（也可包括 ACL）判断访问。文件所有者通常可以修改自己文件的权限。
- **MAC（强制访问控制）**：系统依据管理员制定的策略控制访问；普通用户和进程不能自行放宽策略。策略可结合进程身份、资源标签等信息进行判断。

**对比记忆**：DAC 主要看“用户是谁、资源权限如何”；MAC 还看“这个进程按系统策略是否获准访问该资源”。SELinux 是 Linux 实现 MAC 的一种机制。

另一种常见的 Linux MAC 机制是 [[linux/Linux使用者/Apparmor/AppArmor 概述.md|AppArmor]]；两者目标相似，但策略模型不同。

> SELinux 与传统 DAC 权限是叠加关系：访问通常需要同时通过相应的权限检查，并非 SELinux 取代了文件权限。

## SELinux 的访问检查

访问控制涉及几个概念：

- **主体（Subject）**：发起访问的进程，例如运行中的 Nginx。
- **目标（Object）**：被访问的资源，例如文件、目录、端口或设备。
- **安全上下文（Security Context）**：主体和目标各自的安全标签，描述其 SELinux 身份与类型等属性。
- **策略（Policy）**：规定哪些主体可以对哪些目标执行哪些操作。

访问检查可以简化为下面的流程：

```mermaid
flowchart LR
    A[进程尝试访问资源] --> B[DAC 检查<br/>传统用户/组与权限]
    A --> C[SELinux 检查]
    C --> D[读取主体与目标的安全上下文]
    D --> E[按策略判断是否允许该操作]
    B --> F{两种检查都允许？}
    E --> F
    F -->|是| G[允许访问]
    F -->|否| H[拒绝访问]
```

这是简化示意：**访问需要通过 DAC 和 SELinux 两类检查**；DAC 允许不代表 SELinux 一定允许。

**类比安检/门禁验证**：进程是来访者，资源是要进入的区域，策略是放行规则。更准确地说，SELinux 检查的不是来访者是否真实身份，而是该进程是否被允许对该资源执行这项操作。例如，策略可以允许 Nginx 读取网页文件，却不允许它读取用户的 SSH 私钥。这不是网络协议式的握手，而是访问发生时由内核进行的授权检查。

## 参考资料

- [Red Hat Enterprise Linux 9：Using SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index)：SELinux 基础、上下文、策略与管理。
- [ArchWiki：SELinux](https://wiki.archlinux.org/title/SELinux)：Arch 上的支持状态、组成与配置概览；具体部署前应核对页面最新说明。
- [Debian Wiki：SELinux](https://wiki.debian.org/SELinux)：Debian 上的支持与配置资料。
