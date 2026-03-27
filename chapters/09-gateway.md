# Gateway 运行指南

![难度](https://img.shields.io/badge/难度-高级-red?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 理解 Gateway 的核心职责和架构
- ✅ 掌握热重载模式的选择
- ✅ 理解端口绑定模式

---

## 💡 端口绑定模式对比

| 模式 | 说明 | 安全性 |
|------|------|--------|
| `loopback` | 仅 127.0.0.1（默认） | 高 |
| `tailnet` | Tailscale IP | 高 |
| `lan` | 0.0.0.0 | 低（需认证） |
| `auto` | 优先 loopback | 高 |
| `custom` | 自定义地址 | 取决于地址 |

---

## 💡 热重载模式对比

| 模式 | 行为 | 适用场景 |
|------|------|----------|
| `off` | 无配置重载 | 稳定环境 |
| `hot` | 仅热安全更改 | 频繁配置变更 |
| `restart` | 更改时重启 | 需要完全重载 |
| `hybrid`（默认） | 安全时热应用，需要时重启 | 通用场景 |

---

## 📖 核心概念

Gateway 是 OpenClaw 的核心组件：

- 一个常驻进程负责路由、控制平面和频道连接
- 单一多路复用端口（默认 18789）
- WebSocket 控制/RPC + HTTP API + OpenAI 兼容端点 + Control UI
- 默认绑定模式：loopback
- 默认需要认证

---

## 启动 Gateway

```bash
# 基本启动
openclaw gateway

# 指定端口
openclaw gateway --port 18789

# 详细输出
openclaw gateway --verbose

# 强制启动（忽略状态）
openclaw gateway --force
```

---

## 服务管理

### 系统服务安装

```bash
openclaw gateway install
```

| 系统 | 服务类型 |
|------|----------|
| macOS | LaunchAgent (`ai.openclaw.gateway`) |
| Linux | systemd user service (`openclaw-gateway.service`) |

### 服务命令

| 命令 | 说明 |
|------|------|
| `openclaw gateway status` | 查看状态 |
| `openclaw gateway restart` | 重启 |
| `openclaw gateway stop` | 停止 |
| `openclaw gateway start` | 启动 |

---

## OpenAI 兼容端点

| 端点 | 说明 |
|------|------|
| `GET /v1/models` | 列出模型 |
| `GET /v1/models/{id}` | 获取模型详情 |
| `POST /v1/embeddings` | 嵌入向量 |
| `POST /v1/chat/completions` | 聊天完成 |
| `POST /v1/responses` | 响应生成 |
| `POST /v1/tools/invoke` | 工具调用 |

---

## 端口优先级

| 优先级 | 来源 |
|--------|------|
| 1 | `--port` CLI 参数 |
| 2 | `OPENCLAW_GATEWAY_PORT` 环境变量 |
| 3 | `gateway.port` 配置 |
| 4 | 默认 18789 |

---

## 多 Gateway

大多数设置应运行**一个** Gateway。需要多实例时：

```bash
OPENCLAW_CONFIG_PATH=~/.openclaw/a.json \
OPENCLAW_STATE_DIR=~/.openclaw-a \
openclaw gateway --port 19001
```

---

## 健康检查

```bash
openclaw gateway status
openclaw status
openclaw health
```

健康基线：`Runtime: running` 和 `RPC probe: ok`。

---

## 日志

```bash
# 实时日志
openclaw logs --follow

# 退出日志
openclaw logs
```

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| 端口冲突 | `lsof -i :18789` 检查端口占用 |
| 认证错误 | 非 loopback 绑定需要配置 token/password |
| 热重载不工作 | 检查配置或手动重启 |

---

## 🎯 检查清单

- [ ] 理解 Gateway 的核心职责
- [ ] 知道如何选择热重载模式
- [ ] 理解端口绑定模式的选择

---

## 🔗 相关章节

- [Web 控制台](10-webui.md) — 界面详解
- [安全与访问控制](11-security.md) — 认证配置
- [远程访问与部署](16-deployment.md) — 部署到服务器
