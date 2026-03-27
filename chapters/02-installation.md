# 安装指南

![难度](https://img.shields.io/badge/难度-初级-blue?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 选择适合你的安装方式
- ✅ 完成 OpenClaw 安装
- ✅ 验证安装是否成功

---

## 💡 安装方式对比

| 方式 | 适用场景 | 特点 |
|------|----------|------|
| **安装脚本** | macOS/Linux/WSL2 首选 | 自动检测系统、安装 Node、自动运行向导 |
| **npm/pnpm** | 已有 Node.js 环境 | 手动控制，适合开发者 |
| **源码** | 需要定制或参与开发 | 获取最新功能 |
| **install-cli.sh** | 不依赖系统 Node | 自包含，适合服务器 |
| **Docker** | 容器化部署 | 环境隔离，适合生产环境 |

---

## 📖 安装步骤

### 方法一：安装脚本（推荐）

**macOS / Linux / WSL2**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (PowerShell)**
```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

安装脚本会自动检测操作系统、安装 Node.js（如需要）、安装 OpenClaw 并运行入门向导。

---

### 方法二：npm 安装

```bash
# npm
npm install -g openclaw@latest
openclaw onboard --install-daemon

# pnpm
pnpm add -g openclaw@latest
pnpm approve-builds -g
openclaw onboard --install-daemon
```

---

### 方法三：从源码安装

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install && pnpm ui:build && pnpm build
pnpm link --global
openclaw onboard --install-daemon
```

---

### 方法四：install-cli.sh（自包含）

适用于不想依赖系统 Node 的环境：
```bash
curl -fsSL https://openclaw.ai/install-cli.sh | bash
# 自定义前缀和版本
curl -fsSL https://openclaw.ai/install-cli.sh | bash -s -- --prefix /opt/openclaw --version latest
```

---

### 方法五：Docker 安装

```bash
docker pull ghcr.io/openclaw/openclaw
docker run -d -p 18789:18789 \
  -v ~/.openclaw:/data \
  ghcr.io/openclaw/openclaw
```

#### Docker Compose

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

## ⚙️ 安装脚本选项

| 选项 | 说明 |
|------|------|
| `--install-method npm\|git` | 选择安装方式（默认 npm） |
| `--version <版本>` | 指定版本 |
| `--no-onboard` | 跳过入门向导 |
| `--dry-run` | 仅打印操作不执行 |

---

## ✅ 验证安装

```bash
openclaw --version      # 确认 CLI 可用
openclaw doctor         # 检查配置问题
openclaw gateway status # 验证 Gateway 是否运行
```

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| 找不到 `openclaw` 命令 | 检查 PATH，或运行 `export PATH="$(npm prefix -g)/bin:$PATH"` |
| sharp/libvips 错误 | 运行 `SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g openclaw@latest` |
| Node 版本不对 | 安装 Node.js 24（推荐）或 22.14+ |

---

## 🎯 检查清单

- [ ] 选择适合你的安装方式
- [ ] 安装成功，无错误
- [ ] `openclaw --version` 返回版本号
- [ ] `openclaw doctor` 无致命问题

---

## 🔗 相关章节

- [快速开始](03-quickstart.md) — 5 分钟启动
- [入门向导](04-onboarding.md) — 向导配置流程
