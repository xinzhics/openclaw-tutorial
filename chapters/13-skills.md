# Skills 工作流

![难度](https://img.shields.io/badge/难度-专家-purple?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 理解 SKILL.md 格式和 frontmatter 字段
- ✅ 掌握 Skills 加载位置与优先级
- ✅ 理解加载过滤器和环境注入机制

---

## 💡 Skills vs Plugins vs Tools 对比

| 维度 | **Skills** | **Plugins** | **Tools** |
|------|------------|-------------|-----------|
| **格式** | `SKILL.md` 文件 | `openclaw.plugin.json` + 模块 | 代码注册 |
| **用途** | 封装复杂工作流 | 扩展系统功能 | 提供原子能力 |
| **加载时机** | 会话开始快照 | 进程启动 | 运行时注册 |
| **配置位置** | `skills.entries` | `plugins.entries` | `tools` |

---

## 📖 SKILL.md 格式

每个 Skill 是包含 YAML frontmatter 的 `.md` 文件：

```markdown
---
name: image-lab
description: Generate or edit images via a provider-backed image workflow
---
```

### Frontmatter 字段

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `name` | Skill 名称 | — |
| `description` | 描述 | — |
| `homepage` | URL（macOS Skills UI 显示为"Website"） | — |
| `user-invocable` | 是否作为 slash 命令暴露 | `true` |
| `disable-model-invocation` | 是否排除在模型 prompt 之外 | `false` |
| `command-dispatch` | `tool` 时 slash 命令直接调度到工具 | — |
| `command-tool` | `command-dispatch: tool` 时调用的工具名 | — |
| `command-arg-mode` | `raw` 时工具接收原始参数字符串 | `raw` |

### 元数据（metadata）

```markdown
---
name: gemini
description: Use Gemini CLI for coding assistance
metadata:
  {
    "openclaw": {
      "emoji": "♊️",
      "requires": { "bins": ["gemini"] },
      "install": [{ "id": "brew", "kind": "brew", "formula": "gemini-cli", "bins": ["gemini"] }]
    }
  }
---
```

---

## 加载位置与优先级

```
Workspace skills → User skills → Bundled skills → Extra dirs
(最高优先级)                                    (最低优先级)
```

| 来源 | 路径 | 可见范围 |
|------|------|----------|
| **Workspace** | `<workspace>/skills` | Per-agent（仅该 Agent） |
| **User** | `~/.openclaw/skills` | Shared（所有 Agent） |
| **Bundled** | npm/OpenClaw.app | Shared |
| **Extra dirs** | `skills.load.extraDirs` | Shared |

同名冲突时：**Workspace > User > Bundled**

---

## 多 Agent 下的 Skills 可见性

| 作用域 | 路径 | 说明 |
|--------|------|------|
| **Per-agent** | `<workspace>/skills` | 仅对该 Agent 可见 |
| **Shared** | `~/.openclaw/skills` | 所有 Agent 可见 |
| **全局共享** | `skills.load.extraDirs` | 所有 Agent 可见 |

---

## ClawHub

[ClawHub](https://clawhub.com) 是公共 Skills 市场。

### 安装与更新命令

| 操作 | 命令 |
|------|------|
| 安装到工作区 | `openclaw skills install <skill-slug>` |
| 更新全部 Skills | `openclaw skills update --all` |
| 同步发布更新 | `clawhub sync --all` |

### 内置常用 Skills

| Skill | 来源 | 用途 |
|-------|------|------|
| Lobster | 内置 | 可恢复审批的工作流 |
| LLM Task | 内置 | 结构化 JSON 输出 |
| Diffs | 内置 | Diff 查看和渲染 |
| OpenProse | ClawHub | Markdown 工作流 |

---

## 加载过滤器

OpenClaw 在加载时过滤 Skills，支持以下条件：

```markdown
---
name: image-lab
metadata:
  {
    "openclaw": {
      "requires": {
        "bins": ["uv"],
        "env": ["GEMINI_API_KEY"],
        "config": ["browser.enabled"]
      }
    }
  }
---
```

### 过滤器字段对比

| 字段 | 说明 | 示例 |
|------|------|------|
| `requires.bins` | 每个必须在 PATH 中 | `["uv", "python"]` |
| `requires.anyBins` | 至少一个在 PATH 中 | `["python3", "python"]` |
| `requires.env` | 环境变量必须存在 | `["GEMINI_API_KEY"]` |
| `requires.config` | openclaw.json 路径必须为真 | `["browser.enabled"]` |
| `os` | 平台列表 | `["darwin", "linux"]` |
| `always: true` | 始终包含（跳过其他 gate） | — |

### 安装器类型

| 类型 | 说明 |
|------|------|
| `brew` | Homebrew 包 |
| `node` | npm 包 |
| `go` | Go 包 |
| `uv` | Python uv 包 |
| `download` | 直接下载 |

---

## 配置覆盖

```json
{
  "skills": {
    "entries": {
      "image-lab": {
        "enabled": true,
        "apiKey": { "source": "env", "provider": "default", "id": "GEMINI_API_KEY" },
        "env": { "GEMINI_API_KEY": "GEMINI_KEY_HERE" },
        "config": { "endpoint": "https://example.invalid" }
      },
      "sag": { "enabled": false }
    }
  }
}
```

### 配置规则

| 规则 | 说明 |
|------|------|
| `enabled: false` | 禁用 Skill |
| `env` | 仅在变量**未设置**时注入 |
| `apiKey` | Skill 声明 `primaryEnv` 时的便捷字段 |
| 连字符 Skill 名 | 需用引号键名（如 `"image-lab"`） |

---

## 环境注入机制

```
1. 读取 Skill 元数据
2. 应用 skills.entries.<key>.env 到 process.env
3. 用符合条件的 Skills 构建系统 prompt
4. 运行结束后恢复原环境
```

**作用域**：Agent 运行期间，非全局 shell 环境。

---

## 会话快照

OpenClaw 在会话**开始时**快照符合条件的 Skills 并复用。

> 如果 Skill 文件改变，需开新会话才能生效。

---

## Skills Watcher（自动刷新）

```json
{
  "skills": {
    "load": {
      "watch": true,
      "watchDebounceMs": 250
    }
  }
}
```

开启后修改 Skill 文件会自动重新加载。

---

## Token 消耗

符合条件的 Skills 注入到系统 prompt 时会增加 token：

```
总字符数 = 195 + Σ (97 + len(name) + len(description) + len(location))
```

| 消耗项 | 估算值 |
|--------|--------|
| 每 Skill 约 | 97 字符 + 字段长度 |
| 每 Skill 约 | 24 tokens（按 4 字符/token） |

---

## 常用 Skills 命令

```bash
openclaw skills list           # 列出可用 Skills
openclaw skills info <name>   # 查看详情
openclaw skills check <name>  # 检查依赖
```

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| Skill 修改后不生效 | 会话快照机制，需开新会话 |
| 依赖检查失败 | `openclaw skills check <name>` 诊断 |
| Skill 不可见 | 检查加载位置优先级和过滤器条件 |

---

## 🎯 检查清单

- [ ] 理解 SKILL.md 格式和 frontmatter 字段
- [ ] 知道加载优先级顺序
- [ ] 理解环境注入的作用域
- [ ] 知道会话快照机制

---

## 🔗 相关章节

- [工具集详解](06-tools.md) — 工具注册机制
- [插件系统](12-plugins.md) — 插件插槽机制
- [自动化与 Cron](15-automation.md) — 定时任务
