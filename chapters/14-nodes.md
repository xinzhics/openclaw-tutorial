# 节点配置

![难度](https://img.shields.io/badge/难度-高级-red?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)

---

## 📌 学习目标

学完本章后，你将掌握：
- ✅ 理解节点与 Gateway 的关系
- ✅ 掌握节点配对流程
- ✅ 理解 exec 审批机制

---

## 💡 节点类型对比

| 类型 | 平台 | 特点 |
|------|------|------|
| **iOS 节点** | iOS | Canvas、摄像头、屏幕录制、位置、语音 |
| **Android 节点** | Android | 聊天、语音、Canvas、摄像头 |
| **macOS 节点** | macOS | 完整功能 |
| **Headless 节点** | Linux/Windows | system.run/system.which |

> **注意**：节点是**外设**，不是 Gateway。它们不运行 Gateway 服务。

---

## 📖 配对与状态

### 配对流程

```
启动节点 → Gateway 创建请求 → 审批 → 连接成功
```

```bash
openclaw devices list
openclaw devices approve <requestId>
openclaw devices reject <requestId>
openclaw nodes status
```

---

## 远程节点主机

### 运行位置对比

| 组件 | 职责 |
|------|------|
| **Gateway 主机** | 接收消息，运行模型，路由工具调用 |
| **节点主机** | 在节点机器上执行 `system.run`/`system.which` |

### 启动方式

| 方式 | 命令 |
|------|------|
| **前台** | `openclaw node run --host <gateway-host> --port 18789` |
| **服务** | `openclaw node install --host <gateway-host> --port 18789` |

### SSH 隧道连接

```bash
# 终端 A：转发
ssh -N -L 18790:127.0.0.1:18789 user@gateway-host

# 终端 B：连接
export OPENCLAW_GATEWAY_TOKEN="<token>"
openclaw node run --host 127.0.0.1 --port 18790
```

---

## Exec 审批机制

### 审批模式对比

| 模式 | 说明 |
|------|------|
| `allowlist` | 仅允许列表中的命令 |
| `ask` | 执行前询问 |
| `deny` | 全部拒绝 |

Exec 审批是**按节点主机**的：
```bash
openclaw approvals allowlist add --node <id> "/usr/bin/uname"
```

---

## 节点命令

### Canvas 控制

| 命令 | 说明 |
|------|------|
| `canvas present` | 显示网页/文件 |
| `canvas hide` | 隐藏 |
| `canvas navigate` | 导航 |
| `canvas eval` | 执行 JS |

### 相机控制

| 命令 | 说明 |
|------|------|
| `camera list` | 列出相机 |
| `camera snap` | 拍照 |
| `camera clip` | 视频剪辑（最长 60s） |

### 屏幕录制

```bash
openclaw nodes screen record --node <id> --duration 10s --fps 10
```

> 最长 60s。

### 位置

```bash
openclaw nodes location get --node <id>
```

> 默认关闭，需要系统权限。

---

## ⚠️ 常见问题

| 问题 | 解决 |
|------|------|
| 节点无法连接 | 检查 Gateway 状态、配对请求 |
| exec 审批被拒绝 | 添加命令到节点允许列表 |

---

## 🎯 检查清单

- [ ] 理解节点与 Gateway 的关系
- [ ] 完成节点配对
- [ ] 理解 exec 审批机制

---

## 🔗 相关章节

- [工具集详解](06-tools.md) — exec 工具
- [浏览器自动化](07-browser.md) — Canvas 控制
