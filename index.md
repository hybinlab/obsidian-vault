---
title: 阿B的知识库
publish: true
---

我希望未来五年、十年，甚至二十年以后，我还能像现在一样喜欢这个行业，热爱这个领域。

来了这边以后，我反而慢慢想明白了很多以前没有想明白的事。我发现自己终归还是不甘心就这么放弃计算机这口饭。

也是到现在，我才越来越清楚自己到底喜欢什么、擅长什么、想学什么，以及以后想成为一个什么样的人。

可能暂时我已经不在这个行业里了，但我想，我应该还会回来的。

---

## 关于这里

这是我的个人技术知识库，记录我在运维、网络安全、自动化和 Homelab 折腾过程中的学习笔记与实践经验。不追求面面俱到，只求能沉淀真正理解了的东西。

## 导航

### 🖥️ 基础设施

- [[linux/网络排障/网络故障排查.md|Linux 网络排障]] — 网络连通性排查流程与常用诊断工具
- [[homelab/00-现状总览.md|homelab]] — 我的 Homelab 架构、服务部署与网络拓扑
- [[homelab/网络/WireGuard 异地访问部署方案.md|WireGuard 异地访问]] — 手机接入家庭内网，并经 OpenClash 按规则上网
- [[VPN/主流 VPN 协议指南.md|VPN]] — 代理与隧道相关
- [[监控告警链路追踪/Alloy/Grafana Alloy 概述.md|监控告警链路追踪]] — Prometheus/Loki 监控日志体系，Alloy 采集实战与踩坑记录

### 🔧 自动化与工程实践

- [[ansible/Ansible 概念.md|ansible]] — Ansible 自动化配置管理
- [[homelab/AI Agent/Hermes 告警诊断 Webhook 接入 SOP.md|Hermes 告警诊断]] — Alertmanager 触发只读排查并回传微信
- [[homelab/AI Agent/Hindsight/Hindsight 官方文档速查.md|Hindsight 官方文档速查]] — 三层记忆模型、mental model 刷新机制、关键配置与运维接口
- [[homelab/AI Agent/Hindsight/Hindsight 1.2.1 升级与调优记录.md|Hindsight 升级与调优]] — 0.10.1→1.2.1 迁移链、reranker 换模型 A/B、mental model 刷新调参
- [[SRE/SRE 学习路径.md|SRE]] — SRE 学习路线、能力地图与实践资料索引
  - [[ansible/Ansible 概念.md|Ansible]] — 配置管理
  - [[监控告警链路追踪/Alloy/Grafana Alloy 概述.md|监控与告警]] — 指标、日志与采集链路
  - [[linux/网络排障/网络故障排查.md|网络排障]] — 网络连通性诊断流程
  - [[linux/防火墙/防火墙总览.md|防火墙]] — Linux 防火墙工具与架构
  - [[linux/性能指标与硬件参数/Linux 性能分析 60 秒.md|性能排查]] — Linux 性能快速检查方法
- [[claude code/最佳实践.md|claude code最佳实践]] — AI 辅助工程的工作流与技巧
- [[codex/Codex 常用命令.md|codex]] — Codex CLI 常用命令、会话管理与操作速查
- [[速查手册/Git 常用命令使用指南.md|速查手册]] — 命令、语法、配置速查

### 🧪 项目与探索

- [[hermes/安装指南 (Installation).md|hermes学习笔记]] — Hermes Agent 项目相关
- [[hermes/Webhooks（事件触发与消息投递）.md|Hermes Webhooks]] — 事件接入、路由、会话与消息投递
- [[hermes/Lightpanda 安装与使用.md|Lightpanda]] — Hermes 本地浏览器引擎与终端网页提取
- [[hermes/Pets（宠物与氛围互动）.md|Hermes Pets]] — 界面宠物、爱心互动与终端展示
- [[macOS/macOS 开发环境配置文档.md|mac学习使用之旅]] — macOS 使用技巧与开发环境
- [[macOS/Ghostty SSH 终端类型报错修复.md|Ghostty SSH 排障]] — 修复 xterm-ghostty 未识别与 terminfo 缺失
- [[macOS/Ghostty 常用快捷键与使用技巧.md|Ghostty 快捷键与技巧]] — 标签页、分屏、配置与多 VM 使用
- [[知识库quartz/个人知识库方案备忘.md|个人知识库方案备忘]] — Obsidian、Git、Syncthing 与 Quartz 的知识库架构及安全发布流程
