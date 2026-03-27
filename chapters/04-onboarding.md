# 入门向导详解

![难度](https://img.shields.io/badge/难度-初级-blue?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 选择适合你的入门方式（CLI 或 macOS 应用）
- ✅ 理解向导的配置步骤
- ✅ 掌握非交互式入门方法

---

## 💡 入门方式对比

| 方式 | CLI 入门 | macOS 应用入门 |
|------|---------|--------------|
| **平台** | macOS、Linux、Windows (原生或 WSL2) | macOS 仅限 |
| **界面** | 终端向导 | 图形界面 |
| **适合** | 服务器、headless、完全控制 | 桌面 Mac、可视化设置 |
| **自动化** | `--non-interactive` 用于脚本 | 手动 |

---

## 📖 CLI 向导步骤

运行 `openclaw onboard`，会依次配置：

```
1. 模型/认证 → 2. 工作区 → 3. Gateway → 4. 频道 → 5. 守护进程
```

| 步骤 | 配置项 | 说明 |
|------|--------|------|
| 1 | **模型/认证** | 选择提供商（API 密钥、OAuth 或 setup token） |
| 2 | **工作区** | Agent 文件、引导模板和记忆的目录（默认 `~/.openclaw/workspace`） |
| 3 | **Gateway** | 端口（默认 18789）、绑定地址、认证模式 |
| 4 | **频道**（可选） | WhatsApp、Telegram、Discord 等 |
| 5 | **守护进程**（可选） | 后台服务自动启动 |

---

## 💡 向导模式对比

| 模式 | 特点 |
|------|------|
| **快速开始（默认）** | 本地 Gateway（loopback）、端口 18789、Token 认证、Telegram + WhatsApp DMs 允许列表 |
| **高级（完全控制）** | 暴露每个步骤的配置选项 |

---

## 🔧 非交互式入门

适用于 CI/CD 或自动化脚本：

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice anthropic-api-key \
  --anthropic-api-key "$ANTHROPIC_API_KEY"
```

---

## 🔧 管理操作

### 添加更多 Agent

```bash
# 创建新的 Agent
openclaw agents add <name>

# 查看所有 Agent
openclaw agents list
```

### 重置配置

```bash
# 重置配置（保留工作区）
openclaw onboard --reset

# 完全重置
openclaw onboard --reset-scope full
```

---

## 🔗 macOS 应用

macOS 应用提供图形化的入门体验，适合不想使用终端的用户。

---

## 🎯 检查清单

- [ ] 选择适合你的入门方式
- [ ] 完成向导配置
- [ ] 理解快速开始 vs 高级模式的区别

---

## 🔗 相关章节

- [安装指南](02-installation.md) — 安装 OpenClaw
- [聊天频道配置](05-channels.md) — 配置聊天渠道
- [模型提供商](08-models.md) — 配置 AI 模型
