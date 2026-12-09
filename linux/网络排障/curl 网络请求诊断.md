---
type: SOP
tags:
  - linux
  - 网络排障
publish: true
---
# curl 网络请求诊断

## 目标与适用范围

用 `curl` 从客户端视角检查 HTTP(S) 请求，逐步判断 DNS、连接、TLS、HTTP 响应或应用层哪个阶段异常。此流程适用于有权访问的服务；对可能修改数据的请求先确认操作影响。

若需从主机整体网络状态开始排查，先用 [[linux/网络排障/网络故障排查]]；本 Runbook 聚焦 curl 能观察到的请求过程。

## 1. 建立可重复的基线请求

```bash
curl -v --connect-timeout 5 --max-time 15 https://example.com/
```

- `-v`（`--verbose`）显示连接、TLS 和 HTTP 请求过程。
- `--connect-timeout` 限制建立连接所用时间；`--max-time` 限制整个传输时间，防止命令一直等待。
- 先使用真实业务 URL 和无副作用的请求；记录时间、客户端网络、URL、退出码和响应状态。

Verbose 输出可能包含请求头、Cookie、认证信息或内部地址。分享日志前先检查并脱敏；有敏感头时不要直接把完整输出贴到工单或聊天中。

## 2. 用错误阶段缩小范围

结合 `-v` 输出判断请求停在哪个阶段：

- **解析失败**（如 `Could not resolve host`）：检查 URL/主机名、系统 DNS 和代理设置；可单独用 `getent ahosts 主机名` 对照系统解析。
- **连接失败或超时**：检查目标 IP/端口、路由、防火墙、安全组、代理和服务器监听。`Connection refused` 通常是主动拒绝，超时则表示没有及时收到连接结果，两者都不能单独定位根因。
- **TLS/证书错误**：检查系统时间、证书链、证书主机名和信任库。不要把 `-k` 当修复方法；仅可短暂用于诊断“是否只是证书校验导致失败”，不能据此认定连接安全。
- **收到 HTTP 状态码**：说明已收到 HTTP 响应，再检查状态码、响应头、响应体、认证、反向代理和应用日志。4xx/5xx 是 HTTP 层响应，不是 curl 的网络连接失败。

## 3. 分开验证 IPv4/IPv6

```bash
curl -4 -v --connect-timeout 5 --max-time 15 https://example.com/
curl -6 -v --connect-timeout 5 --max-time 15 https://example.com/
```

若一族成功、另一族失败，检查对应 DNS 记录、地址、路由、监听和防火墙。不同 curl 构建或系统网络条件可能影响可用协议族。

## 4. 绕过 DNS，验证指定服务器 IP

```bash
curl -v --resolve example.com:443:203.0.113.10 https://example.com/
```

`--resolve` 为指定主机名和端口临时指定 IP，同时 URL 中的主机名仍保留，因此 TLS SNI 与 HTTP 主机名仍使用 `example.com`。这适合检查某个后端 IP 或 DNS 切换；将示例地址替换成目标实际 IP。测试结果要与正常 DNS 请求对照。

## 5. 观察 HTTP 状态与耗时

只看状态和关键耗时、丢弃响应体：

```bash
curl -sS -o /dev/null \
  --connect-timeout 5 --max-time 15 \
  -w '\nstatus=%{http_code} remote_ip=%{remote_ip} dns=%{time_namelookup}s connect=%{time_connect}s tls=%{time_appconnect}s first_byte=%{time_starttransfer}s total=%{time_total}s\n' \
  https://example.com/
```

这些计时点是从请求开始计算的阶段时间，可比较不同请求的变化；不要简单把它们相加。`status=000` 常表示没有得到 HTTP 响应，应结合 curl 退出码和错误信息区分解析、连接或 TLS 失败。

如需查看响应头，可用 `-D -`：

```bash
curl -sS -D - -o /dev/null https://example.com/
```

## 6. 检查重定向、HEAD 与代理

- curl 默认不自动跟随重定向；用 `-L` 跟随，并注意查看最终 URL/状态。若排查重定向链，可结合 `-v`。
- `-I` 发送 HEAD 请求，不等同于普通 GET；部分服务对 HEAD 的处理不同或不支持。需要确认真实 GET 行为时，直接请求并用 `-o /dev/null` 丢弃响应体。
- 检查代理环境变量：

  ```bash
  env | grep -i proxy
  ```

  输出可能含代理凭据，分享前脱敏。若要比较是否由代理引起，可对照 `curl --noproxy '*' ...` 直接连接（前提是网络策略允许）。

## 7. 请求方法与数据：先确认副作用

GET 示例适合基本连通性测试。POST、PUT、PATCH、DELETE 等请求可能创建、修改或删除数据；测试前确认接口、权限、请求体和重复提交风险。不要为了“测一下”反复重放生产写请求。

发送 JSON 的示意：

```bash
curl -sS -D - \
  -H 'Content-Type: application/json' \
  --data '{"example":"value"}' \
  https://api.example.com/endpoint
```

按 API 要求添加认证头或令牌时，避免把秘密直接写入可共享的 shell 历史、截图或日志。

## 结果解释速查

| 观察结果 | 优先方向 |
| --- | --- |
| 无法解析主机名 | URL、系统 DNS、代理解析方式 |
| 连接拒绝 | 端口、服务监听、主动拒绝规则 |
| 连接超时 | 路由、丢包、防火墙静默丢弃、安全组、代理 |
| TLS 校验失败 | 系统时间、证书链、名称匹配、信任库 |
| HTTP 3xx | `Location` 与是否需要 `-L` |
| HTTP 4xx | URL、认证、授权、请求方法/参数 |
| HTTP 5xx | 上游服务、反向代理、应用日志与依赖 |
| curl 成功但浏览器失败 | 浏览器代理、证书/策略、缓存、浏览器差异 |

curl 结果仅代表本次请求的客户端侧观察；服务器日志、`ss`、防火墙规则和抓包可提供另一侧证据。抓包分析见 [[linux/网络排障/tcpdump 抓包排障.md]]。

## 相关笔记

- [[linux/网络排障/网络故障排查]]：从接口、路由、DNS 到服务和防火墙的整体排查顺序。
- [[linux/网络排障/tcpdump 抓包排障.md]]：当 curl 输出不足以判断包是否到达时，使用抓包验证。

## 参考资料

- [curl 官方手册](https://curl.se/docs/manpage.html)
- [Everything curl：Verbose 模式](https://everything.curl.dev/usingcurl/verbose/)
- [curl 官方文档：HTTP scripting](https://curl.se/docs/httpscripting.html)
