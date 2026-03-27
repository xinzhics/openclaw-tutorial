# 浏览器自动化

![难度](https://img.shields.io/badge/难度-进阶-orange?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 掌握浏览器的基本操作命令
- ✅ 理解快照引用机制（数字 ref vs 角色 ref）
- ✅ 配置远程 CDP（Browserless/Browserbase）

---

## 💡 快照模式对比

| 模式 | 格式 | 用法 |
|------|------|------|
| **AI 快照** | `aria-ref="1"` | `openclaw browser click 12` |
| **Role 快照** | `[ref=e12]` | `openclaw browser click e12` |

---

## 📖 基本命令

```bash
# 启动浏览器
openclaw browser start

# 查看状态
openclaw browser status

# 截图
openclaw browser screenshot

# 获取页面快照
openclaw browser snapshot

# 导航
openclaw browser navigate https://example.com

# 点击元素
openclaw browser click 12

# 输入文本
openclaw browser type 23 "hello"

# 按键
openclaw browser press Enter
```

---

## 🔄 快照与引用机制

**快照流程**：
```
snapshot → 获取 ref → click/type 使用 ref
```

**AI 快照（数字引用）**
```
openclaw browser snapshot
# 输出: aria-ref="1", aria-ref="2" ...
openclaw browser click 12
```

**Role 快照（角色引用）**
```
openclaw browser snapshot --interactive
# 输出: [ref=e12]
openclaw browser click e12
```

**注意**：引用来自快照，不支持 CSS 选择器。

---

## 🔧 浏览器配置

```json
{
  "browser": {
    "enabled": true,
    "defaultProfile": "openclaw",
    "profiles": {
      "openclaw": {
        "color": "#FF5A2D"
      },
      "chrome": {
        "driver": "existing-session",
        "userDataDir": "~/Library/Application Support/Google/Chrome",
        "color": "#4285F4"
      }
    }
  }
}
```

### 浏览器选择顺序

本地启动时按顺序查找：
1. Chrome → 2. Brave → 3. Edge → 4. Chromium → 5. Chrome Canary

---

## 🌐 远程 CDP 对比

| 服务 | 配置项 | 说明 |
|------|--------|------|
| **Browserless** | `cdpUrl` | Browserless.io 云服务 |
| **Browserbase** | `cdpUrl` | Browserbase 云服务 |
| **自定义** | `cdpUrl` | 自托管 CDP 端点 |

```json
{
  "browser": {
    "profiles": {
      "browserless": {
        "cdpUrl": "https://production-sfo.browserless.io?token=<API_KEY>"
      }
    }
  }
}
```

---

## 等待功能

```bash
# 等待文本
openclaw browser wait --text "Done"

# 等待 URL
openclaw browser wait --url "**/dash"

# 等待加载状态
openclaw browser wait --load networkidle

# 等待 JS 条件
openclaw browser wait --fn "window.ready===true"

# 组合条件
openclaw browser wait "#main" --url "**/dash" --load networkidle --timeout-ms 15000
```

---

## 状态操作

| 操作 | 命令 |
|------|------|
| Cookie | `openclaw browser cookies` |
| 存储 | `openclaw browser storage local set theme dark` |
| 离线 | `openclaw browser set offline on` |
| 地理位置 | `openclaw browser set geo 37.7749 -122.4194` |
| 媒体 | `openclaw browser set media dark` |
| 设备 | `openclaw browser set device "iPhone 14"` |

---

## 安全建议

```json
{
  "browser": {
    "ssrfPolicy": {
      "dangerouslyAllowPrivateNetwork": false,
      "hostnameAllowlist": ["*.example.com"]
    }
  }
}
```

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| 浏览器无法启动 | `openclaw browser doctor` + `npx playwright install chromium` |
| 点击无效 | 先执行 snapshot 获取 ref |

---

## 🎯 检查清单

- [ ] 掌握快照 → click/type 的工作流程
- [ ] 能够配置远程 CDP
- [ ] 理解等待条件的用法

---

## 🔗 相关章节

- [工具集详解](06-tools.md) — 工具基础
- [节点配置](14-nodes.md) — Canvas 控制
