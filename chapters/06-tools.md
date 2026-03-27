# 工具集详解

![难度](https://img.shields.io/badge/难度-进阶-orange?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 了解 OpenClaw 的工具分层（Tools、Skills、Plugins）
- ✅ 掌握工具配置（Profile、allow/deny）
- ✅ 理解 exec 工具和审批机制

---

## 💡 OpenClaw 三层架构对比

| 层次 | 说明 | 作用 |
|------|------|------|
| **Tools** | 基础能力 | Agent 可调用的核心功能 |
| **Skills** | 工作流封装 | 教 Agent 如何组合使用工具 |
| **Plugins** | 扩展功能 | 添加新渠道、模型、工具 |

---

## 💡 工具 Profile 对比

| Profile | 包含工具 | 适用场景 |
|---------|----------|----------|
| `full` | 所有工具 | 默认，完全访问 |
| `coding` | 文件 I/O、运行时、会话、记忆、图片 | 编码任务 |
| `messaging` | 消息、会话列表/历史/发送/状态 | 消息管理 |
| `minimal` | 仅 session_status | 受限环境 |

---

## 📖 内置工具一览

| 工具 | 功能 |
|------|------|
| `exec` / `process` | 运行 shell 命令，管理后台进程 |
| `browser` | 控制 Chromium 浏览器 |
| `web_search` | 网络搜索 |
| `web_fetch` | 获取页面内容 |
| `read` / `write` / `edit` | 工作区文件 I/O |
| `apply_patch` | 多 hunks 文件补丁 |
| `message` | 跨渠道发送消息 |
| `canvas` | 驱动节点 Canvas |
| `nodes` | 发现配对设备 |
| `cron` | 管理计划作业 |
| `gateway` | 重启网关等 |
| `image` / `image_generate` | 分析或生成图片 |
| `sessions_*` | 会话管理 |
| `agents_list` / `subagents` | 多 Agent 管理 |
| `memory_*` | 记忆搜索 |
| `files_*` | 文件操作 |

---

## 🔧 工具配置

### Profile 配置

```json
{
  "tools": {
    "profile": "coding"
  }
}
```

### allow/deny 配置

```json
{
  "tools": {
    "allow": ["group:fs", "browser", "web_search"],
    "deny": ["exec"]
  }
}
```

**注意**：Deny 优先于 allow。

### 工具组

| 组 | 包含工具 |
|---|---------|
| `group:runtime` | exec, bash, process |
| `group:fs` | read, write, edit, apply_patch |
| `group:sessions` | sessions_*, subagents |
| `group:memory` | memory_search, memory_get |
| `group:web` | web_search, web_fetch |
| `group:ui` | browser, canvas |
| `group:automation` | cron, gateway |
| `group:messaging` | message |
| `group:nodes` | nodes |
| `group:openclaw` | 所有内置工具 |

### 提供商特定限制

```json
{
  "tools": {
    "profile": "coding",
    "byProvider": {
      "google-antigravity": { "profile": "minimal" }
    }
  }
}
```

---

## Exec 工具

### 基本用法

```bash
exec(command="ls -la", timeout=30000)
```

### 远程节点执行

```bash
openclaw config set tools.exec.host node
openclaw config set tools.exec.security allowlist
openclaw config set tools.exec.node "<id-or-name>"
```

### Exec 审批机制

| 模式 | 说明 |
|------|------|
| `allowlist` | 仅允许列表中的命令 |
| `ask` | 执行前询问 |
| `deny` | 全部拒绝 |

Exec 审批是**按节点主机**执行的：
```bash
openclaw approvals allowlist add --node <id> "/usr/bin/uname"
```

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| exec 工具被阻止 | 检查 `tools.deny` 配置 |
| 命令执行被拒绝 | 添加到节点主机的允许列表 |

---

## 🎯 检查清单

- [ ] 理解 Tools、Skills、Plugins 的区别
- [ ] 知道如何配置工具 Profile
- [ ] 理解 exec 审批机制

---

## 🔗 相关章节

- [浏览器自动化](07-browser.md) — 浏览器工具详解
- [Gateway 运行指南](09-gateway.md) — Gateway 配置
- [Skills 工作流](13-skills.md) — 工作流封装
- [插件系统](12-plugins.md) — 扩展功能
