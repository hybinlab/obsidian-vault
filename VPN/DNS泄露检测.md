---
tags:
  - VPN
  - 网络排障
type: SOP
---

## 真正的 DNS 泄露是什么

例如你本来应该走：

```text
浏览器
 ↓
OpenClash
 ↓
1.1.1.1
 ↓
代理
```

结果实际上变成：

```text
浏览器
 ↓
中国移动DNS
 ↓
运营商
```

这样运营商能看到：

* 你访问过什么域名
* 访问时间
* DNS 请求记录

这才叫 DNS 泄露。


---

## 对于 OpenClash 用户，最可靠的判断方法

### 第一关：看 DNS 服务器

Windows：

```cmd
nslookup www.google.com
```

如果看到：

```text
Server: 192.168.31.3
```

或者：

```text
Server: OpenWrt
Address: 192.168.31.3
```

说明：

```text
PC
 ↓
OpenWrt
```

没绕过旁路由。

你的测试已经通过。


---

### 第二关：看 Fake-IP

如果返回：

```text
198.18.x.x
```

例如：

```text
198.18.0.4
```

说明：

```text
PC
 ↓
OpenClash DNS
```

已经被 Clash 接管。

你的测试也通过。


---

### 第三关：看真实出口 IP

访问：

```text
https://ip.sb
```

或者：

```text
https://ipleak.net
```

只要看到：

```text
54.212.x.x
2600:1f14:x:x
```

（你的 VPS）

而不是：

```text
中国移动
中国电信
中国联通
```

说明这次网页请求使用了预期的公网出口；出口 IP 不能单独证明 DNS 查询也经过代理。


---

### 第四关：WebRTC

这一项查的是浏览器是否额外暴露了宽带公网 IP，不是查 DNS。为什么网页出口和通话候选地址可能不同，见 [[VPN/WebRTC 与公网 IP 暴露|WebRTC 与公网 IP 暴露]]。

访问：

```text
https://browserleaks.com/webrtc
```

如果看到：

```text
54.212.x.x
2600:1f14:x:x
```

正常。

如果看到：

```text
你的家庭宽带IP
```

这是 WebRTC 暴露本机公网地址的迹象，与 DNS 查询是否绕行是两个问题。


---

### 第五关：抓包核对局域网的 53 端口流量

下面只观察此接口上的 53 端口流量，看不到通过 HTTPS 发送的 DNS 查询，也不能据此判断路由器把查询转发给了谁。

在 OpenWrt：

```bash
tcpdump -i br-lan port 53
```

然后电脑打开：

```text
google.com
youtube.com
github.com
```

观察。

正常情况：

```text
192.168.31.41
→
192.168.31.3
```

只有发往 OpenWrt 的 DNS。

不应该看到：

```text
192.168.31.41
→
120.232.x.x:53
```

或者：

```text
192.168.31.41
→
223.5.5.5:53
```

如果目标与预期解析器不符，先核对路由器是否重定向了这次查询，再判断它是否真的从外网接口直连该地址。


---

## 相关笔记

- [[Clash Meta 配置指南#五、DNS|Clash Meta 的 DNS 配置]] — 核对当前配置所期望的解析路径。
- [[OpenClash 内网域名解析失败排查与解决]] — 区分请求绕过预期解析器与内网域名解析错误。

## 参考资料

- [Mihomo DNS 配置](https://wiki.metacubex.one/config/dns/)
- [RFC 8484：DNS over HTTPS](https://www.rfc-editor.org/rfc/rfc8484)
