# 快速开始

![难度](https://img.shields.io/badge/难度-初级-blue?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 5 分钟内启动本地 Gateway
- ✅ 打开 Control UI 发送消息
- ✅ 了解关键环境变量

**预计时间：5 分钟**

---

## 📖 5 分钟启动流程

```
安装 → 运行向导 → 验证状态 → 打开面板 → 发消息
  1        2          3           4         5
```

### 步骤 1：安装 OpenClaw

```bash
npm install -g openclaw@latest
```

### 步骤 2：运行入门向导

```bash
openclaw onboard --install-daemon
```

向导会引导你选择模型提供商、设置 API 密钥和配置 Gateway，大约需要 2 分钟。

### 步骤 3：验证 Gateway 运行状态

```bash
openclaw gateway status
```

你应该看到 Gateway 在端口 18789 上监听。

### 步骤 4：打开控制面板

```bash
openclaw dashboard
```

这会在浏览器中打开 Control UI。

### 步骤 5：发送第一条消息

在 Control UI 聊天框中输入消息，你应该会收到 AI 回复。

---

## ⚙️ 关键环境变量

| 变量 | 说明 |
|------|------|
| `OPENCLAW_HOME` | 内部路径解析的主目录 |
| `OPENCLAW_STATE_DIR` | 覆盖状态目录 |
| `OPENCLAW_CONFIG_PATH` | 覆盖配置文件路径 |

---

## ✅ 成功标志

以下全部满足表示启动成功：

- [ ] `openclaw gateway status` 显示 `running`
- [ ] `openclaw dashboard` 在浏览器打开
- [ ] 发送消息收到 AI 回复

---

## 🎯 检查清单

- [ ] Gateway 状态为 running
- [ ] Control UI 可访问
- [ ] 能够发送消息并收到回复

---

## 🔗 相关章节

- [入门向导详解](04-onboarding.md) — 了解完整配置选项
- [聊天频道配置](05-channels.md) — 连接你的聊天应用
- [Gateway 运行指南](09-gateway.md) — 深入了解 Gateway
