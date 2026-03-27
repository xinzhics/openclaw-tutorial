# 远程访问与部署

![难度](https://img.shields.io/badge/难度-高级-red?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 选择适合的部署方式
- ✅ 配置远程访问（Tailscale/SSH）
- ✅ 理解各部署方案的优缺点

---

## 💡 部署方式对比

| 方式 | 适用场景 | 复杂度 | 成本 |
|------|----------|--------|------|
| **本地** | 开发测试 | 低 | 免费 |
| **SSH 隧道** | 临时访问 | 低 | 免费 |
| **Tailscale** | 日常远程访问 | 中 | 免费/低 |
| **Docker** | 生产环境 | 中 | 取决于主机 |
| **Fly.io** | 无服务器部署 | 中 | 按需付费 |
| **VPS** | 完全控制 | 高 | 月费 |

---

## 💡 Tailscale 模式对比

| 模式 | 访问范围 | 认证 |
|------|----------|------|
| **Serve** | 仅 Tailnet | Tailscale 身份 |
| **Funnel** | 公网 HTTPS | 需配置密码 |
| **Tailnet 绑定** | Tailnet IP | Token |

---

## 📖 SSH 隧道

```bash
ssh -N -L 18789:127.0.0.1:18789 user@host
```

然后连接 `ws://127.0.0.1:18789`。

---

## Tailscale

### Serve 模式（仅 Tailnet）

```bash
openclaw gateway --tailscale serve
```

打开：`https://<magicdns>/`

### Funnel 模式（公共 HTTPS）

```bash
openclaw gateway --tailscale funnel --auth password
```

> Funnel 模式需要 `gateway.auth.mode: "password"`。

### Tailnet 绑定 + Token

```json
{
  "gateway": {
    "bind": "tailnet",
    "controlUi": { "enabled": true },
    "auth": { "mode": "token", "token": "your-token" }
  }
}
```

打开：`http://<tailscale-ip>:18789/`

---

## Fly.io 部署

### 基本步骤

```bash
# 克隆仓库
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 创建 Fly app
fly apps create my-openclaw

# 创建持久卷
fly volumes create openclaw_data --size 1 --region iad

# 设置Secrets
fly secrets set OPENCLAW_GATEWAY_TOKEN=$(openssl rand -hex 32)
fly secrets set ANTHROPIC_API_KEY=sk-ant-...

# 部署
fly deploy
```

---

## Docker 部署

### 基本运行

```bash
docker run -d \
  --name openclaw \
  -p 18789:18789 \
  -v ~/.openclaw:/data \
  -e OPENCLAW_GATEWAY_TOKEN=your-token \
  ghcr.io/openclaw/openclaw
```

### Docker Compose

```yaml
services:
  openclaw:
    image: ghcr.io/openclaw/openclaw
    ports:
      - "18789:18789"
    volumes:
      - ~/.openclaw:/data
    environment:
      - OPENCLAW_GATEWAY_TOKEN=${TOKEN}
```

---

## VPS 部署

### Hetzner

```bash
# 安装
curl -fsSL https://openclaw.ai/install.sh | bash

# 配置 systemd
openclaw gateway install
```

### 系统服务

```bash
openclaw gateway install
```

| 系统 | 服务类型 |
|------|----------|
| macOS | LaunchAgent (`ai.openclaw.gateway`) |
| Linux | systemd user service (`openclaw-gateway.service`) |

---

## ⚠️ 安全注意事项

- Gateway 默认**需要认证**（非 loopback 绑定必须配置 token/password）
- Control UI 是管理界面，**不要公网暴露**
- 使用 Tailscale Serve（推荐）或 SSH 隧道进行远程访问

---

## 🎯 检查清单

- [ ] 选择适合的部署方式
- [ ] 配置远程访问
- [ ] 理解安全注意事项

---

## 🔗 相关章节

- [Gateway 运行指南](09-gateway.md) — Gateway 配置
- [安全与访问控制](11-security.md) — 认证配置
