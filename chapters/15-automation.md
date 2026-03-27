# 自动化与 Cron

![难度](https://img.shields.io/badge/难度-高级-red?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 掌握 Cron 任务配置
- ✅ 理解 Hook 触发机制
- ✅ 理解自动化类型的选择

---

## 💡 自动化类型对比

| 类型 | 触发方式 | 用途 |
|------|----------|------|
| **Cron** | 固定时间表 | 定时提醒、报告 |
| **Hook** | 事件触发 | 拦截、处理事件 |
| **Webhook** | 外部回调 | 外部系统集成 |
| **Standing Orders** | 持续运行 | 长期自动化任务 |

---

## 📖 Cron 任务

### 基本命令

```bash
# 列出定时任务
openclaw cron list

# 添加定时任务
openclaw cron add --name "morning-briefing" \
  --at "0 9 * * *" \
  --prompt "给我一个今日简报"

# 启用/禁用
openclaw cron enable <id>
openclaw cron disable <id>

# 手动运行
openclaw cron run <id>
```

### Cron 格式

```
┌───────────── 分钟 (0-59)
│ ┌─────────── 小时 (0-23)
│ │ ┌───────── 日 (1-31)
│ │ │ ┌─────── 月 (1-12)
│ │ │ │ ┌───── 星期 (0-6, 周日=0)
│ │ │ │ │
* * * * *
```

### 常用表达式

| 表达式 | 说明 |
|--------|------|
| `0 9 * * *` | 每天 9:00 |
| `*/15 * * * *` | 每 15 分钟 |
| `0 */2 * * *` | 每 2 小时 |

---

## Hooks

### 触发时机对比

| Hook | 触发时机 |
|------|----------|
| `before_tool_call` | 工具调用前 |
| `after_tool_call` | 工具调用后 |
| `message_sending` | 消息发送前 |
| `message_received` | 消息接收后 |
| `agent_started` | Agent 启动时 |
| `agent_finished` | Agent 完成时 |

### Hook 行为

| Hook | `{ block: true }` | `{ block: false }` |
|------|-----------------|-------------------|
| `before_tool_call` | 终止，低优先级跳过 | 无操作 |
| `message_sending` | 终止，低优先级跳过 | 无操作 |

---

## Webhooks

```json
{
  "webhooks": {
    "entries": [
      {
        "id": "my-webhook",
        "url": "https://example.com/webhook",
        "events": ["message_received", "agent_finished"]
      }
    ]
  }
}
```

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| Cron 不执行 | 检查时间表达式格式 |
| Hook 不触发 | 检查事件类型配置 |

---

## 🎯 检查清单

- [ ] 掌握 Cron 表达式格式
- [ ] 理解 Hook 的 block 行为
- [ ] 知道如何选择自动化类型

---

## 🔗 相关章节

- [Gateway 运行指南](09-gateway.md) — Gateway 配置
- [Skills 工作流](13-skills.md) — 工作流封装
