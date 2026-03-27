# 什么是 OpenClaw？

![难度](https://img.shields.io/badge/难度-初级-blue?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 理解 OpenClaw 的定位：自托管 AI 网关
- ✅ 了解 Gateway、Agent、Channel 的关系
- ✅ 熟悉核心组件及其作用

---

## 💡 核心概念对比

| 概念 | 说明 | 关联 |
|------|------|------|
| **Gateway** | 核心进程，管理所有渠道连接和消息路由 | 所有组件的中心 |
| **Agent** | AI 编码助手，执行任务、调用工具 | 依赖 Gateway |
| **Channel** | 聊天平台的连接器 | 接入 Gateway |
| **Tools** | Agent 可调用的能力（浏览器、exec、文件 I/O 等） | 被 Agent 调用 |
| **Plugins** | 扩展功能（模型提供商、渠道、工具） | 扩展 Gateway |
| **Skills** | 封装的工作流，教 Agent 如何使用工具 | 属于 Agent |
| **Nodes** | 远程设备控制（手机、桌面） | 通过 Gateway 连接 |

---

## 📖 什么是 OpenClaw？

OpenClaw 是一个**自托管网关**，将你喜欢的聊天应用（WhatsApp、Telegram、Discord、iMessage 等）与 AI 编码助手连接起来。你在自己的机器（或服务器）上运行一个 Gateway 进程，它就成为消息应用和始终在线的 AI 助手之间的桥梁。

---

## 💡 核心特性

| 特性 | 说明 |
|------|------|
| **自托管** | 运行在你的硬件上，你的规则你做主 |
| **多渠道** | 一个 Gateway 同时服务 WhatsApp、Telegram、Discord 等 |
| **原生 Agent** | 为编码助手构建，支持工具调用、会话、记忆和多 Agent 路由 |
| **开源** | MIT 许可，社区驱动 |
| **多平台** | macOS、Linux、Windows、iOS、Android |
| **扩展性强** | 支持插件和 Skills 扩展 |

---

## 🔧 系统要求

| 要求 | 说明 |
|------|------|
| **Node.js** | 24（推荐）或 22.14+ |
| **API 密钥** | 来自选定提供商 |
| **时间** | 5 分钟即可启动 |

---

## 🔄 架构与消息流

```
[WhatsApp/Telegram/Discord...]
    ↓
[Gateway] ← 接收消息
    ↓
[路由] ← 根据规则分发到对应 Agent
    ↓
[Agent + Tools] ← 执行任务
    ↓
[Gateway] → 回复到原渠道
```

Gateway 的职责：
- 维护与所有聊天渠道的连接
- 暴露 WebSocket API 给控制平面客户端
- 处理消息路由和会话管理
- 支持工具调用和插件扩展

---

## 📦 支持的平台

### 聊天渠道

WhatsApp、Telegram、Discord、iMessage、Signal、Slack、Microsoft Teams、IRC、Matrix、Nostr、LINE、Zalo、飞书

### 模型提供商（35+）

Anthropic、OpenAI、Google Gemini、DeepSeek、Ollama、本地模型等

### 节点平台

iOS、Android、macOS、Windows、Linux

---

## 🎯 检查清单

- [ ] 理解 Gateway 是 OpenClaw 的核心
- [ ] 了解 Agent、Channel、Tools 的关系
- [ ] 知道 OpenClaw 支持哪些聊天渠道
- [ ] 清楚系统要求（Node.js + API 密钥）

---

## 🔗 相关章节

- [安装指南](02-installation.md) — 环境准备
- [快速开始](03-quickstart.md) — 5 分钟启动
- [入门向导](04-onboarding.md) — 配置流程
