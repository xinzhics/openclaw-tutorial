# CLI 完整参考

![难度](https://img.shields.io/badge/难度-专家-purple?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 掌握 Gateway 启停和管理命令
- ✅ 掌握频道、节点、设备管理命令
- ✅ 掌握诊断和调试命令

---

## 全局选项

| 选项 | 说明 |
|------|------|
| `--dev` | 开发模式（`~/.openclaw-dev`） |
| `--profile <name>` | 指定配置文件（`~/.openclaw-<name>`） |
| `--no-color` | 禁用颜色输出 |
| `--json` | JSON 输出 |
| `--version` | 显示版本 |

---

## Gateway

### 启动与停止

| 命令 | 说明 |
|------|------|
| `openclaw gateway` | 启动 |
| `openclaw gateway --port 18789` | 指定端口 |
| `openclaw gateway --bind tailnet` | 绑定模式 |
| `openclaw gateway --token <token>` | 设置 token |
| `openclaw gateway --verbose` | 详细输出 |
| `openclaw gateway --force` | 强制启动 |

### 服务管理

| 命令 | 说明 |
|------|------|
| `openclaw gateway status` | 状态 |
| `openclaw gateway status --deep` | 深度状态 |
| `openclaw gateway status --json` | JSON 输出 |
| `openclaw gateway install` | 安装服务 |
| `openclaw gateway uninstall` | 卸载服务 |
| `openclaw gateway start` | 启动 |
| `openclaw gateway stop` | 停止 |
| `openclaw gateway restart` | 重启 |

---

## 频道

| 命令 | 说明 |
|------|------|
| `openclaw channels list` | 列出频道 |
| `openclaw channels status` | 状态 |
| `openclaw channels status --probe` | 探测频道 |
| `openclaw channels logs` | 日志 |
| `openclaw channels add --channel telegram --token $TOKEN` | 添加频道 |
| `openclaw channels remove --channel discord` | 移除频道 |
| `openclaw channels login --channel whatsapp` | 登录 |
| `openclaw channels logout --channel whatsapp` | 登出 |

---

## 模型

| 命令 | 说明 |
|------|------|
| `openclaw models list` | 列出模型 |
| `openclaw models status` | 模型状态 |
| `openclaw models set <model>` | 设置默认模型 |
| `openclaw models auth add` | 添加认证 |
| `openclaw models auth setup-token --provider anthropic` | 设置 Token |

---

## 节点

| 命令 | 说明 |
|------|------|
| `openclaw nodes list` | 列出节点 |
| `openclaw nodes status` | 节点状态 |
| `openclaw nodes approve <id>` | 批准节点 |
| `openclaw nodes invoke --node <id> --command <cmd>` | 调用命令 |

### 节点服务

| 命令 | 说明 |
|------|------|
| `openclaw node run` | 运行节点 |
| `openclaw node start` | 启动节点 |
| `openclaw node stop` | 停止节点 |
| `openclaw node install` | 安装节点服务 |

---

## 设备

| 命令 | 说明 |
|------|------|
| `openclaw devices list` | 列出设备 |
| `openclaw devices approve <id>` | 批准设备 |
| `openclaw devices reject <id>` | 拒绝设备 |

---

## 配对

| 命令 | 说明 |
|------|------|
| `openclaw pairing list [channel]` | 列出待审批请求 |
| `openclaw pairing approve <channel> <id>` | 批准 |
| `openclaw pairing deny <channel> <id>` | 拒绝 |

---

## 会话

| 命令 | 说明 |
|------|------|
| `openclaw sessions list` | 列出会话 |
| `openclaw sessions history <id>` | 会话历史 |
| `openclaw sessions send <id>` | 发送消息 |
| `openclaw sessions spawn` | 创建会话 |

---

## 浏览器

### 基本操作

| 命令 | 说明 |
|------|------|
| `openclaw browser start` | 启动浏览器 |
| `openclaw browser stop` | 停止浏览器 |
| `openclaw browser status` | 状态 |
| `openclaw browser tabs` | 列出标签 |

### 页面操作

| 命令 | 说明 |
|------|------|
| `openclaw browser screenshot` | 截图 |
| `openclaw browser screenshot --full-page` | 全页截图 |
| `openclaw browser snapshot` | 页面快照 |
| `openclaw browser snapshot --interactive` | 交互式快照 |
| `openclaw browser navigate <url>` | 导航 |
| `openclaw browser click <ref>` | 点击 |
| `openclaw browser type <ref> <text>` | 输入 |
| `openclaw browser press <key>` | 按键 |

### 等待条件

| 命令 | 说明 |
|------|------|
| `openclaw browser wait --text "..."` | 等待文本 |
| `openclaw browser wait --url "..."` | 等待 URL |

### 高级设置

| 命令 | 说明 |
|------|------|
| `openclaw browser cookies` | Cookie |
| `openclaw browser set offline on` | 离线 |
| `openclaw browser set geo <lat> <lon>` | 地理位置 |
| `openclaw browser set device "iPhone 14"` | 设备模拟 |
| `openclaw browser doctor` | 诊断 |

---

## Cron

| 命令 | 说明 |
|------|------|
| `openclaw cron list` | 列出任务 |
| `openclaw cron status` | 状态 |
| `openclaw cron add --name <name> --at "<cron>"` | 添加任务 |
| `openclaw cron edit <id>` | 编辑 |
| `openclaw cron rm <id>` | 删除 |
| `openclaw cron enable <id>` | 启用 |
| `openclaw cron disable <id>` | 禁用 |
| `openclaw cron run <id>` | 手动运行 |

---

## 插件

### 查看与管理

| 命令 | 说明 |
|------|------|
| `openclaw plugins list` | 列出 |
| `openclaw plugins inspect <id>` | 详情 |
| `openclaw plugins status` | 状态 |
| `openclaw plugins doctor` | 诊断 |

### 安装来源对比

| 来源 | 命令 |
|------|------|
| **npm** | `openclaw plugins install <pkg>` |
| **ClawHub** | `openclaw plugins install clawhub:<pkg>` |
| **本地路径** | `openclaw plugins install <path>` |
| **链接（开发）** | `openclaw plugins install -l <path>` |

### 更新与启用

| 命令 | 说明 |
|------|------|
| `openclaw plugins update <id>` | 更新 |
| `openclaw plugins update --all` | 更新全部 |
| `openclaw plugins enable <id>` | 启用 |
| `openclaw plugins disable <id>` | 禁用 |

---

## Skills

| 命令 | 说明 |
|------|------|
| `openclaw skills list` | 列出 |
| `openclaw skills info <name>` | 详情 |
| `openclaw skills check <name>` | 检查依赖 |
| `openclaw skills install <slug>` | 安装 |
| `openclaw skills update --all` | 更新全部 |

---

## 配置

| 命令 | 说明 |
|------|------|
| `openclaw config get <path>` | 获取值 |
| `openclaw config set <path> <value>` | 设置值 |
| `openclaw config unset <path>` | 取消设置 |
| `openclaw config file` | 查看配置文件 |
| `openclaw config validate` | 验证配置 |

---

## 审批

| 命令 | 说明 |
|------|------|
| `openclaw approvals allowlist add --node <id> "/path/to/command"` | 添加到白名单 |
| `openclaw approvals list --node <id>` | 列出 |
| `openclaw approvals clear --node <id>` | 清除 |

---

## 仪表板

| 命令 | 说明 |
|------|------|
| `openclaw dashboard` | 打开控制面板 |

---

## 诊断

| 命令 | 说明 |
|------|------|
| `openclaw doctor` | 诊断问题 |
| `openclaw doctor --generate-gateway-token` | 生成 gateway token |
| `openclaw logs --follow` | 实时日志 |
| `openclaw logs` | 退出日志 |
| `openclaw security audit` | 安全审计 |
| `openclaw security audit --deep` | 深度审计 |
| `openclaw security audit --fix` | 自动修复 |
| `openclaw secrets reload` | 重载密钥 |

---

## 其他

| 命令 | 说明 |
|------|------|
| `openclaw memory search "<query>"` | 搜索记忆 |
| `openclaw update` | 更新 OpenClaw |
| `openclaw onboard` | 入门向导 |
| `openclaw onboard --reset` | 重置配置 |
| `openclaw onboard --non-interactive` | 非交互式 |
| `openclaw help` | 帮助 |

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| 命令不识别 | 检查 OpenClaw 是否正确安装 |
| 权限被拒绝 | 使用 `sudo` 或检查文件权限 |
| 配置不生效 | 确认配置文件路径 `--profile` 是否正确 |

---

## 🎯 检查清单

- [ ] 掌握 Gateway 启停和管理命令
- [ ] 掌握频道配置命令
- [ ] 掌握节点和设备管理命令
- [ ] 掌握诊断和日志命令

---

## 🔗 相关章节

- [Gateway 运行指南](09-gateway.md) — Gateway 配置
- [插件系统](12-plugins.md) — 插件管理
- [自动化与 Cron](15-automation.md) — 定时任务
- [节点配置](14-nodes.md) — 节点命令
