# 模型提供商

![难度](https://img.shields.io/badge/难度-高级-red?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 选择适合的模型提供商
- ✅ 配置主流提供商的认证
- ✅ 理解模型 Failover 机制

---

## 💡 提供商类型对比

| 类型 | 提供商 | 特点 |
|------|--------|------|
| **API 服务** | Anthropic、OpenAI、Google、DeepSeek | 按量付费，无需本地资源 |
| **本地模型** | Ollama、vLLM、SGLang | 隐私优先，无需 API 费用 |
| **统一路由** | OpenRouter、Cloudflare AI Gateway | 一站式访问多模型 |
| **专用推理** | Groq、NVIDIA NIM | 低延迟推理 |

---

## 📖 快速开始

1. 通过 `openclaw onboard` 认证提供商
2. 设置默认模型：
```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-opus-4-6"
      }
    }
  }
}
```

---

## Anthropic (Claude)

### 认证方式对比

| 方式 | 说明 | 适用场景 |
|------|------|----------|
| **API Key** | 直接使用 key | 通用场景 |
| **Claude CLI** | 使用本地 Claude Code | 已有 Claude Code CLI |
| **Setup Token** | OAuth 流程 | 团队共享 |

### Claude 特有功能

| 功能 | 说明 |
|------|------|
| Thinking 模式 | Claude 4.6+ 支持 adaptive thinking |
| Prompt 缓存 | `none`, `short`(5min), `long`(1h) |
| 1M 上下文 | `params.context1m: true` |
| Fast Mode | `/fast on` 映射到 `service_tier: "auto"` |

---

## OpenAI

### 认证方式对比

| 方式 | 说明 |
|------|------|
| **API Key** | 直接使用 key |
| **Codex** | 使用 Codex 订阅 |

---

## Ollama（本地模型）

### 配置方式对比

| 方式 | 说明 |
|------|------|
| **隐式发现** | 设置 `OLLAMA_API_KEY` 后自动发现 |
| **显式配置** | 手动配置 baseUrl、apiKey |

```json
{
  "models": {
    "providers": {
      "ollama": {
        "baseUrl": "http://127.0.0.1:11434",
        "apiKey": "ollama-local",
        "api": "ollama"
      }
    }
  }
}
```

---

## DeepSeek

| 模型 | 说明 |
|------|------|
| `deepseek-chat` | 通用对话 (V3.2) |
| `deepseek-reasoner` | 推理模型 (R1) |

---

## 自定义/自托管提供商

```json
{
  "models": {
    "providers": {
      "custom": {
        "api": "openai-completions",
        "baseUrl": "https://your-vllm-server.com/v1",
        "apiKey": "your-key"
      }
    }
  }
}
```

---

## 模型 Failover

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-opus-4-6",
        "fallbacks": [
          "anthropic/claude-sonnet-4-6",
          "openai/gpt-4o"
        ]
      }
    }
  }
}
```

Failover 顺序：primary → fallback[0] → fallback[1] → ...

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| API Key 无效 | 检查 key 格式和余额 |
| 本地模型无法发现 | 确认 Ollama 运行中、端口正确 |
| 上下文超限 | 使用 prompt 缓存或减小上下文 |

---

## 🎯 检查清单

- [ ] 配置了主要提供商
- [ ] 理解认证方式的选择
- [ ] 理解 Failover 机制

---

## 🔗 相关章节

- [入门向导](04-onboarding.md) — 向导中配置模型
- [Gateway 运行指南](09-gateway.md) — Gateway 配置
