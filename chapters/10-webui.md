# Web 控制台

![难度](https://img.shields.io/badge/难度-进阶-orange?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 理解 Control UI、Dashboard、WebChat 的区别
- ✅ 掌握 Dashboard 认证流程
- ✅ 了解各界面的适用场景

---

## 💡 界面类型对比

| 界面 | 说明 | 适用场景 |
|------|------|----------|
| **Control UI** | 浏览器控制面板 | 全面管理、配置 |
| **Dashboard** | Control UI 主界面 | 会话、日志、插件状态 |
| **WebChat** | 原生聊天 UI | 直接对话 |
| **TUI** | 终端文本界面 | 无浏览器环境 |

---

## 📖 Control UI

Control UI 是浏览器控制面板，默认在 `http://127.0.0.1:18789/`。

### 快速打开

```bash
openclaw dashboard
```

### 配置

```json
{
  "gateway": {
    "controlUi": { "enabled": true, "basePath": "/openclaw" }
  }
}
```

---

## Dashboard

Dashboard 是 Control UI 的主界面，提供：
- 会话管理
- 插件状态
- Gateway 配置
- 日志查看

### Token 认证流程

```
打开 Dashboard → 输入 Token → 连接成功
```

- **本地**: 打开 `http://127.0.0.1:18789/`
- **Token 来源**: `gateway.auth.token`
- **生成 Token**: `openclaw doctor --generate-gateway-token`

### 远程访问方式对比

| 方式 | 说明 |
|------|------|
| **Tailscale Serve** | 推荐，简单安全 |
| **SSH 隧道** | `ssh -N -L 18789:127.0.0.1:18789 user@host` |
| **Tailnet 绑定** | 绑定到 Tailscale IP |

### 认证错误排查

| 错误码 | 原因 | 解决 |
|--------|------|------|
| unauthorized/1008 | Token 无效或缺失 | 检查 Token 配置 |
| 连接失败 | Gateway 未运行 | `openclaw gateway status` |

---

## WebChat

WebChat 是原生聊天 UI，与 Gateway WebSocket 直连。

### 特性对比

| 特性 | WebChat | Control UI |
|------|---------|------------|
| 会话来源 | Gateway | Gateway |
| 路由 | 确定性 | 确定性 |
| 依赖 | 无嵌入式浏览器 | 有浏览器 |

### 工作原理

- UI 连接到 Gateway WebSocket，使用 `chat.history`、`chat.send`、`chat.inject`
- `chat.history` 有边界限制以确保稳定性
- `chat.inject` 直接追加助手备注到对话记录
- 历史始终从 Gateway 获取

### 远程使用

远程模式通过 SSH/Tailscale 隧道传输 Gateway WebSocket，无需运行单独的 WebChat 服务器。

---

## TUI

TUI 是终端内的文本用户界面：

```bash
openclaw tui
```

适用于无浏览器环境或喜欢终端操作的用户。

---

## ⚠️ 安全注意事项

- Control UI 是**管理界面**（聊天、配置、exec 审批）
- **不要公网暴露**
- UI 将 token 保存在 sessionStorage 中，而非 localStorage
- 建议使用 localhost、Tailscale Serve 或 SSH 隧道

---

## 🎯 检查清单

- [ ] 能够打开 Dashboard
- [ ] 理解各界面的区别
- [ ] 了解安全注意事项

---

## 🔗 相关章节

- [Gateway 运行指南](09-gateway.md) — Gateway 配置
- [安全与访问控制](11-security.md) — 认证配置
