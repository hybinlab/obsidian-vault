---
tags:
  - linux
  - 用户管理
  - 安全
type: 学习笔记
---
# PAM（可插拔认证模块）

## 是什么

PAM（Pluggable Authentication Modules）是 Linux 上的一套认证框架和 API。登录、`sudo`、`su` 等支持 PAM 的程序通过统一接口请求认证；具体调用哪些模块、按什么规则处理结果，由 PAM 配置决定。

PAM 不仅能验证密码，还能检查账户是否允许登录、处理密码更新，以及执行会话建立和结束时的操作。

## 大致调用流程

```mermaid
flowchart TD
    A[应用程序调用 pam_start<br/>指定服务名和用户名，创建 PAM 上下文] --> B[pam_authenticate<br/>验证身份；必要时向用户询问凭据]
    B --> C{认证成功？}
    C -- 否 --> X[pam_end<br/>结束 PAM 事务并返回失败]
    C -- 是 --> D[pam_acct_mgmt<br/>检查账户状态和访问条件]
    D --> E{账户允许访问？}
    E -- 否 --> X
    E -- 是 --> F[按需调用 pam_setcred<br/>设置或删除用户凭据]
    F --> G[pam_open_session<br/>建立会话]
    G --> H[应用程序提供服务]
    H --> I[pam_close_session<br/>关闭会话]
    I --> J[pam_setcred 删除凭据（按需）]
    J --> K[pam_end<br/>结束 PAM 事务]
```

这是常见的概念流程；具体应用可能省略、增加或调整步骤，失败路径也可能需要清理已建立的凭据或会话。

## 配置文件位置

常见配置位于 `/etc/pam.d/`，其中配置文件名就是服务名，例如 `login`、`sudo`。若存在 `/etc/pam.d/`，Linux-PAM 通常使用目录中的配置，而忽略 `/etc/pam.conf`。

**不要随意修改 PAM 配置**：配置错误可能导致登录或 sudo 无法使用。修改前先备份，并确保保留可用的管理员会话。

## 配置行格式

`/etc/pam.d/服务名` 中的规则通常形如：

```text
type    control    module-path    module-arguments
```

例如：

```text
auth    required    pam_unix.so    try_first_pass
```

| 字段 | 作用 |
| --- | --- |
| `type` | 指明该规则属于哪类 PAM 任务。 |
| `control` | 规定模块成功或失败后，整个规则栈如何继续或返回结果。 |
| `module-path` | 要加载的 PAM 模块，例如 `pam_unix.so`。 |
| `module-arguments` | 传给模块的选项；具体含义由对应模块决定。 |

在 `/etc/pam.d/` 中，服务名由文件名提供，不写在每条规则里。

## 四类 `type`

| 类型 | 用途 | 记法 |
| --- | --- | --- |
| `auth` | 验证用户身份，也可涉及凭据授予。 | 是不是本人？ |
| `account` | 检查账户状态和访问条件，例如账户过期或登录限制。 | 现在允许使用吗？ |
| `password` | 更改密码或其他认证凭据。 | 如何更新凭据？ |
| `session` | 登录前后建立或清理会话，例如记录会话、应用资源设置。 | 登录期间要做什么？ |

## 常见 `control`

- `required`：失败最终会使整个类型的规则栈失败，但仍继续执行后续模块。
- `requisite`：失败就立即返回失败，不再执行后续模块。
- `sufficient`：模块成功且此前没有 `required` 模块失败时，可直接判定成功；失败通常被忽略并继续。
- `optional`：通常不决定最终结果，除非它是该类型下唯一的模块。
- `include`、`substack`：引入其他配置中的规则以便复用；`substack` 会把子规则的控制范围限制在该子栈内。

方括号形式（如 `[success=1 default=bad]`）是更灵活的控制语法，初学时先认识即可。

## 阅读配置的顺序

看一行时依次问：

1. `type`：正在处理认证、账户检查、改密码，还是会话？
2. `control`：这个模块成功或失败后，后续如何处理？
3. 模块名：具体由哪个模块负责？
4. 模块参数：该模块被要求采用什么选项？需要查对应模块的手册确认。

参考：[`pam.conf(5)`（Arch Linux 手册）](https://man.archlinux.org/man/pam.conf.5.en)、[`pam(3)`（Arch Linux 手册）](https://man.archlinux.org/man/core/pam/pam.3.en)。

## `pam_limits` 与资源限制

`pam_limits.so` 可在用户会话中应用资源限制，常见配置文件为 `/etc/security/limits.conf`，也可使用 `/etc/security/limits.d/*.conf`。通常需要相应服务的 PAM 会话规则调用 `pam_limits.so`，配置才会应用。

规则格式：

```text
<domain> <type> <item> <value>
```

- `domain`：作用对象，如用户名、`@组名` 或 `*`（默认匹配对象）；`%` 主要用于 `maxlogins` 限制。
- `type`：`soft` 是软限制，用户通常可在硬限制范围内调整；`hard` 是上限；`-` 同时设置软、硬限制。
- `item`：资源类型，如 `nofile`（打开文件数）、`nproc`（进程数）、`maxlogins`（同时登录数）。
- `value`：限制值。

示例：

```text
@student hard nproc 20
```

表示对 `student` 组成员设置 `nproc` 硬限制为 20。以 `#` 开头的示例行是注释，不会生效。


## 参考资料

- [Linux-PAM System Administrator’s Guide](https://www.linux-pam.org/Linux-PAM-html/)
- [pam.d(5) 手册](https://man7.org/linux/man-pages/man5/pam.d.5.html)
