# 社区案例展示

![难度](https://img.shields.io/badge/难度-各级-yellow?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 了解 OpenClaw 的典型应用场景
- ✅ 发现适合自己需求的案例
- ✅ 学习如何提交自己的项目

---

## 💡 案例分类速览

| 类别 | 难度 | 示例 |
|------|------|------|
| **自动化与工作流** | 进阶 | PR 审查、购物自动化 |
| **开发者工具** | 高级 | iOS 构建、CLI 集成 |
| **硬件控制** | 高级 | 3D 打印、扫地机器人 |
| **语音与电话** | 高级 | Vapi 桥接、TTS |
| **基础设施** | 高级 | Home Assistant、Nix |
| **家庭自动化** | 进阶 | 自动化 + 仪表板 |

---

## 自动化与工作流

### PR Review to Telegram Feedback

**难度**：进阶 | **作者**：@bangnokia

```
OpenCode 完成更改 → 打开 PR → OpenClaw 审查 diff → Telegram 回复审查意见
```

### Tesco Shop Autopilot

**难度**：进阶 | **作者**：@marchattonhere

```
每周膳食计划 → 常规采购 → 自动下单 → 确认订单
```

> 无需 API，仅用浏览器控制

### ParentPay School Meals

**难度**：进阶 | **作者**：@George5562

通过 ParentPay 自动预订英国学校餐食

### Job Search Agent

**难度**：进阶 | **作者**：@attol8

搜索职位列表，根据 CV 关键词匹配，返回相关机会和链接

---

## 开发者工具

### iOS App via Telegram

**难度**：高级 | **作者**：@coard

通过 Telegram 聊天构建完整的 iOS 应用（带地图和语音录制），部署到 TestFlight

### Linear CLI

**难度**：高级 | **作者**：@NessZerra

与 agent 工作流集成的 Linear CLI，管理 issues、projects 和 workflows

### TradingView Analysis

**难度**：高级 | **作者**：@bheem1798

通过浏览器自动化登录 TradingView，截图图表，执行技术分析

---

## 硬件控制

### Bambu 3D Printer Control

**难度**：高级 | **作者**：@tobiasbischoff

控制 BambuLab 打印机：状态、任务、相机、AMS、校准

### Roborock Vacuum

**难度**：高级 | **作者**：@joshp123

通过自然对话控制 Roborock 扫地机器人

### Winix Air Purifier Control

**难度**：高级 | **作者**：@antonplex

Claude Code 发现控制器，OpenClaw 管理房间空气质量

---

## 语音与电话

### Clawdia Phone Bridge

**难度**：高级 | **作者**：@alejandroOPI

```
Vapi 语音助手 ↔ OpenClaw HTTP 桥接
```

实现近实时电话对话

### Telegram Voice Notes

**难度**：高级 | **来源**：社区

使用 papla.media TTS 发送 Telegram 语音笔记

---

## 基础设施与部署

### Home Assistant Add-on

**难度**：高级 | **作者**：@ngutman

在 Home Assistant OS 上运行 OpenClaw gateway，支持 SSH 隧道

### Nix Packaging

**难度**：高级 | **来源**：官方

Nix 封装的 OpenClaw 配置，实现可复现部署

### Fly.io 部署

**难度**：高级 | **来源**：官方

完整的 Fly.io 部署指南和故障排除

---

## 家庭自动化

### GoHome Automation

**难度**：进阶 | **作者**：@joshp123

Nix 原生家庭自动化，OpenClaw 作为界面 + Grafana 仪表板

---

## 提交你的项目

1. 在 [Discord #showcase](https://discord.gg/clawd) 或 Twitter [@openclaw](https://x.com/openclaw) 分享
2. 包含详情：功能、repo/demo 链接、截图
3. 优秀项目将被添加到官方文档

---

## 更多资源

| 资源 | 链接 |
|------|------|
| 官方文档 | https://docs.openclaw.ai/ |
| GitHub | https://github.com/openclaw/openclaw |
| Discord | https://discord.com/invite/clawd |
| ClawHub | https://clawhub.com |
| Twitter | https://x.com/openclaw |

---

## 🎯 检查清单

- [ ] 了解各类应用场景
- [ ] 找到感兴趣的方向
- [ ] 考虑自己的用例

---

## 🔗 相关章节

- [自动化与 Cron](15-automation.md) — 定时任务
- [节点配置](14-nodes.md) — 硬件控制
- [远程访问与部署](16-deployment.md) — 部署方式
