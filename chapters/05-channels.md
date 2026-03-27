# 聊天频道配置

![难度](https://img.shields.io/badge/难度-进阶-orange?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 选择适合的聊天渠道
- ✅ 配置渠道的访问策略（dmPolicy/groupPolicy）
- ✅ 完成 WhatsApp、Telegram、Discord 的接入

---

## 💡 渠道对比

| 渠道 | 设置难度 | 特点 | 推荐场景 |
|------|----------|------|----------|
| **Telegram** | 最简（仅 Bot Token） | 快速设置 | 首选 |
| **WhatsApp** | 中等（需 QR 配对） | 广泛使用 | 需要 QR 码 |
| **Discord** | 中等（需开发者配置） | 功能丰富 | 开发者社区 |
| **BlueBubbles** | 较高（需 macOS 服务器） | iMessage 完整功能 | macOS 用户 |
| **Signal** | 中等 | 注重隐私 | 隐私敏感 |

---

## 💡 访问策略对比

### dmPolicy（私聊策略）

| 策略 | 说明 | 安全性 |
|------|------|--------|
| `pairing` | 需要配对审批 | 高（默认） |
| `allowlist` | 白名单用户 | 高 |
| `open` | 任何人 | 低 |
| `disabled` | 禁用 | - |

### groupPolicy（群组策略）

| 策略 | 说明 | 安全性 |
|------|------|--------|
| `open` | 任何人 | 低 |
| `allowlist` | 白名单 | 高 |
| `disabled` | 禁用 | - |

---

## 📖 通用访问控制

每个渠道都有两个主要策略：

- **dmPolicy** — 控制谁可以发送 DM
- **groupPolicy** — 控制群组消息

---

## WhatsApp 配置

### 快速设置流程

```
配置策略 → 链接 QR → 启动 Gateway → 批准配对
```

1. **配置访问策略**
```json
{
  "channels": {
    "whatsapp": {
      "dmPolicy": "pairing",
      "allowFrom": ["+15551234567"],
      "groupPolicy": "allowlist",
      "groupAllowFrom": ["+15551234567"]
    }
  }
}
```

2. **链接 WhatsApp（QR 码）**
```bash
openclaw channels login --channel whatsapp
```

3. **启动 Gateway**
```bash
openclaw gateway
```

4. **批准首次配对请求**
```bash
openclaw pairing list whatsapp
openclaw pairing approve whatsapp <CODE>
```

### 高级配置

```json
{
  "channels": {
    "whatsapp": {
      "dmPolicy": "pairing",
      "allowFrom": ["+15551234567"],
      "groupPolicy": "allowlist",
      "groupAllowFrom": ["+15551234567"],
      "groups": {
        "*": { "requireMention": true }
      },
      "mediaMaxMb": 50,
      "textChunkLimit": 4000,
      "chunkMode": "length",
      "ackReaction": {
        "emoji": "👀",
        "direct": true,
        "group": "mentions"
      }
    }
  }
}
```

### 多账号配置

```json
{
  "channels": {
    "whatsapp": {
      "accounts": {
        "work": {
          "dmPolicy": "allowlist",
          "allowFrom": ["+15559876543"]
        }
      }
    }
  }
}
```

---

## Telegram 配置

### 快速设置

```
创建 Bot → 配置 Token → 查找 User ID → 配置允许列表
```

1. **创建 Bot** — Telegram 搜索 @BotFather，发送 `/newbot`
2. **配置 Bot Token**
```bash
export TELEGRAM_BOT_TOKEN="YOUR_BOT_TOKEN"
openclaw config set channels.telegram.botToken --ref-provider default --ref-source env --ref-id TELEGRAM_BOT_TOKEN
openclaw config set channels.telegram.enabled true --strict-json
```

3. **查找 Telegram User ID** — DM 你的 bot，然后查看日志
4. **配置允许列表**
```json
{
  "channels": {
    "telegram": {
      "dmPolicy": "allowlist",
      "allowFrom": ["8734062810"]
    }
  }
}
```

### 流式响应对比

| 模式 | 说明 |
|------|------|
| `off` | 禁用流式（默认） |
| `partial` | 编辑单条消息作为 token 到达 |
| `block` | 按块发送草稿 |

---

## Discord 配置

### 开发者门户设置

1. 创建应用和 Bot（Discord Developer Portal）
2. 启用特权意图（Message Content Intent 必须）
3. 生成邀请 URL
4. 配置 Bot Token

### 服务器工作区配置

```json
{
  "channels": {
    "discord": {
      "groupPolicy": "allowlist",
      "guilds": {
        "YOUR_SERVER_ID": {
          "requireMention": true,
          "users": ["YOUR_USER_ID"],
          "channels": {
            "general": { "allow": true },
            "help": { "allow": true, "requireMention": true }
          }
        }
      }
    }
  }
}
```

### 角色路由

```json
{
  "bindings": [
    {
      "agentId": "opus",
      "match": {
        "channel": "discord",
        "guildId": "123456789012345678",
        "roles": ["111111111111111111"]
      }
    }
  ]
}
```

---

## BlueBubbles 配置

推荐用于 iMessage（新部署）：

```json
{
  "channels": {
    "bluebubbles": {
      "enabled": true,
      "serverUrl": "https://your-bb-server:1234",
      "apiKey": "your-api-key"
    }
  }
}
```

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| WhatsApp 未链接 | `openclaw channels login --channel whatsapp` |
| WhatsApp 断开 | `openclaw doctor` + `openclaw logs --follow` |
| Telegram Bot 无响应 | 检查 bot token、dmPolicy、allowFrom |
| 群组消息被忽略 | 检查 groupPolicy、groupAllowFrom、requireMention |

---

## 🎯 检查清单

- [ ] 选择并配置了至少一个聊天渠道
- [ ] 配置了 dmPolicy（pairing 或 allowlist）
- [ ] 测试发送消息成功

---

## 🔗 相关章节

- [入门向导](04-onboarding.md) — 了解向导配置
- [安全与访问控制](11-security.md) — 深入了解策略配置
- [Gateway 运行指南](09-gateway.md) — Gateway 管理
