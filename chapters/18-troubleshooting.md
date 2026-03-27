# 常见问题与故障排除

![难度](https://img.shields.io/badge/难度-各级-yellow?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 诊断 Gateway 常见启动和连接问题
- ✅ 排查频道配置和连接问题
- ✅ 掌握日志分析和恢复操作

---

## Gateway 问题

### 诊断命令

```bash
openclaw doctor
openclaw logs --follow
```

### 端口冲突

```bash
# 检查是否已有 Gateway 运行
openclaw gateway status

# 或者端口被占用
lsof -i :18789
```

### 认证错误

```
refusing to bind gateway ... without auth
```

**原因**：非 loopback 绑定需要 token/password

**解决**：配置 `gateway.auth.mode: "token"` 或 `"password"`

### 热重载不工作

```bash
# 检查配置
openclaw config file

# 重启 Gateway
openclaw gateway restart
```

---

## 频道问题

### 问题分类速查

| 问题 | 检查项 |
|------|--------|
| WhatsApp 未链接 | `openclaw channels login --channel whatsapp` |
| WhatsApp 断开 | `openclaw doctor` + `openclaw logs --follow` |
| Telegram Bot 无响应 | bot token、dmPolicy、allowFrom |
| Discord 消息被阻止 | groupPolicy、服务器白名单、requireMention |
| 群组消息被忽略 | channels.<channel>.groups、requireMention |

### Telegram Bot 无响应

- 检查 bot token 是否正确
- 确认 bot 已启用
- 检查 `dmPolicy` 设置
- 确认用户 ID 在 `allowFrom` 中

### Discord 消息被阻止

- 验证 `groupPolicy` 设置
- 检查服务器是否在白名单
- 确认 `requireMention` 行为
- 验证 `users` 允许列表

### 群组消息被忽略

- 检查 `channels.<channel>.groups` 配置
- 确认 `requireMention` 是否需要

---

## 工具问题

### 浏览器工具不工作

```bash
openclaw browser start
openclaw browser status
```

### exec 工具被阻止

**原因**：检查 `tools.deny` 配置

### 浏览器无法启动

```bash
# 检查 Playwright
openclaw browser doctor

# 安装 Playwright
npx playwright install chromium
```

---

## 节点问题

### 节点无法连接

```bash
# 检查 Gateway 状态
openclaw gateway status

# 检查节点状态
openclaw nodes status

# 检查配对请求
openclaw devices list
```

### exec 审批被拒绝

```bash
# 添加命令到允许列表
openclaw approvals allowlist add --node <id> "/path/to/command"

# 查看当前允许列表
openclaw approvals list --node <id>
```

---

## 日志分析

| 命令 | 用途 |
|------|------|
| `openclaw logs --follow` | 实时日志 |
| `openclaw logs \| grep -i error` | 查看错误 |
| `openclaw gateway status --deep` | Gateway 深度状态 |
| `openclaw channels status --probe` | 频道状态探测 |

---

## 恢复操作

### Gateway 状态重置

```bash
openclaw gateway stop
# 删除锁文件
rm -f ~/.openclaw/gateway.*.lock
openclaw gateway start
```

### 频道连接重置

```bash
openclaw channels logout --channel whatsapp
openclaw channels login --channel whatsapp
```

### 节点配对重置

```bash
openclaw devices list
openclaw devices reject <requestId>
# 在节点上重新配对
```

---

## 健康检查

| 命令 | 说明 |
|------|------|
| `openclaw health` | 基本健康检查 |
| `openclaw gateway status` | Gateway 状态 |
| `openclaw doctor --deep` | 深度诊断 |

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| Gateway 无法启动 | `openclaw doctor` 诊断，检查端口占用 |
| 频道无响应 | 检查配置 `allowFrom` 和 token |
| 工具不工作 | 检查 `tools.deny` 和依赖 |
| 节点无法连接 | 检查配对请求和审批 |
| 热重载不生效 | 重启 Gateway |

---

## 🎯 检查清单

- [ ] 掌握 Gateway 诊断命令
- [ ] 知道频道问题排查思路
- [ ] 掌握日志分析方法
- [ ] 知道恢复操作步骤

---

## 🔗 相关章节

- [Gateway 运行指南](09-gateway.md) — Gateway 配置
- [聊天频道配置](05-channels.md) — 频道配置
- [节点配置](14-nodes.md) — 节点问题
- [CLI 完整参考](17-cli.md) — 诊断命令
