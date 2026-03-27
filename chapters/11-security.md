# 安全与访问控制

![难度](https://img.shields.io/badge/难度-高级-red?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 理解 Gateway 认证模式
- ✅ 掌握设备配对流程
- ✅ 理解信任边界的概念

---

## 💡 认证模式对比

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| `token` | Bearer token（默认） | 通用场景 |
| `password` | 共享密码 | 团队共享 |

---

## 📖 安全审计

```bash
# 基本审计
openclaw security audit

# 深度审计
openclaw security audit --deep

# 自动修复
openclaw security audit --fix
```

---

## 认证配置

```json
{
  "gateway": {
    "auth": {
      "mode": "token",
      "token": "your-secure-token"
    }
  }
}
```

### 非 loopback 绑定要求

非 loopback 绑定**必须**配置共享 token/password：

```json
{
  "gateway": {
    "bind": "tailnet",
    "auth": { "mode": "password", "password": "replace-me" }
  }
}
```

### Tailscale 身份认证

| 配置 | 说明 |
|------|------|
| `allowTailscale: true` | Tailscale 身份头可满足 Control UI/WebSocket 认证 |
| `allowTailscale: false` | 需要显式凭证（默认） |

```json
{
  "gateway": {
    "bind": "loopback",
    "tailscale": { "mode": "serve" },
    "auth": { "allowTailscale": true }
  }
}
```

---

## 设备配对

### 配对命令

```bash
# 列出待审批设备
openclaw pairing list

# 批准设备
openclaw pairing approve <requestId>

# 拒绝设备
openclaw pairing deny <requestId>
```

---

## 频道安全

每个频道的 `allowFrom` 控制谁可以发送消息：

```json
{
  "channels": {
    "whatsapp": {
      "allowFrom": ["+15551234567"]
    },
    "telegram": {
      "allowFrom": ["8734062810"]
    },
    "discord": {
      "guilds": {
        "SERVER_ID": {
          "users": ["USER_ID"]
        }
      }
    }
  }
}
```

---

## 信任边界

| 概念 | 说明 |
|------|------|
| **信任边界** | OpenClaw 假设一个 Gateway 一个信任边界 |
| **多用户隔离** | 不适用于对抗性多用户隔离 |
| **多用户需求** | 需要分开部署 |
| **Webhook/内容处理** | 使用强模型 + 严格工具策略 |

---

## SecretRef 凭证来源对比

| 来源 | 说明 |
|------|------|
| `env` | 环境变量 |
| `file` | 文件内容 |
| `exec` | 命令输出 |

```json
{
  "env": {
    "ANTHROPIC_API_KEY": { "source": "env", "provider": "default", "id": "ANTHROPIC_API_KEY" }
  }
}
```

---

## ⚠️ 安全注意事项

- **信任边界**：一个 Gateway 一个信任边界
- **不适用**：对抗性多用户隔离
- **多用户**：需要分开部署

---

## 🎯 检查清单

- [ ] 配置了 Gateway 认证
- [ ] 理解信任边界的概念
- [ ] 知道如何管理设备配对

---

## 🔗 相关章节

- [Gateway 运行指南](09-gateway.md) — Gateway 配置
- [聊天频道配置](05-channels.md) — 频道访问控制
