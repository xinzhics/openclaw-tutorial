# 插件系统

![难度](https://img.shields.io/badge/难度-专家-purple?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 理解插件类型（Native vs Bundle）
- ✅ 掌握插件安装和配置
- ✅ 理解插件发现优先级和插槽机制

---

## 💡 插件类型对比

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| **Native** | `openclaw.plugin.json` + 运行时模块，进程内执行 | 官方/社区插件 |
| **Bundle** | Codex/Claude/Cursor 兼容布局，映射到 OpenClaw 功能 | 第三方生态兼容 |

---

## 📖 官方插件

### npm 插件

| 插件 | 包 | 用途 |
|------|-----|------|
| Matrix | `@openclaw/matrix` | Matrix 协议 |
| Microsoft Teams | `@openclaw/msteams` | Teams 集成 |
| Nostr | `@openclaw/nostr` | 去中心化 DMs |
| Voice Call | `@openclaw/voice-call` | 电话 |
| Zalo | `@openclaw/zalo` | Zalo 消息 |

### 内置插件（默认启用）

| 类型 | 插件 |
|------|------|
| **模型提供商** | anthropic, openai, google, openrouter 等 25+ |
| **记忆** | memory-core（默认）, memory-lancedb |
| **语音** | elevenlabs, microsoft |
| **浏览器** | browser |
| **其他** | copilot-proxy（默认禁用） |

---

## 安装插件

### 安装来源对比

| 来源 | 命令 |
|------|------|
| **npm** | `openclaw plugins install @openclaw/voice-call` |
| **ClawHub** | `openclaw plugins install clawhub:@openclaw/voice-call` |
| **本地路径** | `openclaw plugins install ./my-plugin` |
| **归档** | `openclaw plugins install ./my-plugin.tgz` |

### 聊天内安装

启用 `commands.plugins: true` 后可直接在聊天中安装：
```
/plugin install clawhub:@openclaw/voice-call
/plugin show voice-call
/plugin enable voice-call
```

---

## 插件配置

```json
{
  "plugins": {
    "enabled": true,
    "allow": ["voice-call"],
    "deny": ["untrusted-plugin"],
    "load": {
      "paths": ["~/Projects/oss/voice-call-extension"]
    },
    "entries": {
      "voice-call": {
        "enabled": true,
        "config": {
          "provider": "twilio"
        }
      }
    }
  }
}
```

### 插件状态

| 状态 | 说明 |
|------|------|
| **Disabled** | 插件存在但被禁用，配置保留 |
| **Missing** | 配置引用了未发现的插件 ID |
| **Invalid** | 插件存在但配置不符合 schema |

---

## 发现与优先级

```
Config paths → Workspace extensions → Global extensions → Bundled plugins
(最高优先级)                                          (最低优先级)
```

---

## 插件插槽（独占类别）

| 插槽 | 控制 | 默认 |
|------|------|------|
| `memory` | 活跃记忆插件 | `memory-core` |
| `contextEngine` | 活跃上下文引擎 | `legacy` |

---

## 开发插件

```typescript
export default definePluginEntry({
  id: "my-plugin",
  name: "My Plugin",
  register(api) {
    api.registerProvider({ /* LLM provider */ });
    api.registerTool({ /* agent tool */ });
    api.registerChannel({ /* chat channel */ });
    api.registerHook({ /* lifecycle hook */ });
    api.registerSpeechProvider({ /* TTS/STT */ });
  }
});
```

### Hook 行为对比

| Hook | `{ block: true }` | `{ block: false }` |
|------|-----------------|-------------------|
| `before_tool_call` | 终止，低优先级跳过 | 无操作 |
| `message_sending` | 终止，低优先级跳过 | 无操作 |

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| 插件无法安装 | 检查 npm/ClawHub 连接 |
| 插件不生效 | 确认 `openclaw gateway restart` |
| 插件状态异常 | `openclaw plugins doctor` 诊断 |

---

## 🎯 检查清单

- [ ] 理解 Native vs Bundle 的区别
- [ ] 知道如何安装插件
- [ ] 理解发现优先级

---

## 🔗 相关章节

- [Skills 工作流](13-skills.md) — 工作流封装
- [CLI 完整参考](17-cli.md) — 插件命令
