# OpenClaw 教程开源到 GitHub — 设计方案

## 1. 目标

将 openclaw 目录下的中文教程项目开源到 GitHub，仓库名为 `openclaw-tutorial`，目标读者为中文开发者/AI 爱好者。

## 2. 仓库元信息

| 项目 | 内容 |
|------|------|
| 仓库名 | `openclaw-tutorial` |
| 描述 | 📖 完整的中文 OpenClaw 教程，5 分钟上手，自托管 AI 网关指南 |
| License | MIT（独立新建 LICENSE 文件） |

## 3. 执行方案（方案 A：轻量适配）

### 3.1 README.md 改动

在文件顶部（标题下方）新增一行 shields.io badges：
- 难度：初级
- 更新时间
- License：MIT

改动前后对比：

**改动前：**
```markdown
# OpenClaw 完整使用教程

> _"EXFOLIATE! EXFOLIATE!"_ — 一只太空龙虾如是说
```

**改动后：**
```markdown
# OpenClaw 完整使用教程

![难度](https://img.shields.io/badge/难度-初级-blue?style=flat)
![更新时间](https://img.shields.io/badge/更新于-2026年3月-white?style=flat&labelColor=555)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

> _"EXFOLIATE! EXFOLIATE!"_ — 一只太空龙虾如是说
```

### 3.2 新建文件

- `LICENSE` — MIT 许可证内容

### 3.3 Git 操作

- 初始化 git 仓库（openclaw 目录下）
- 添加所有文件并做一次 commit
- 添加 remote 指向新建的 GitHub 仓库
- 推送到 GitHub

## 4. GitHub 仓库创建方式

由用户在 GitHub 网页上手动创建空的 `openclaw-tutorial` 仓库（避免 gh CLI 认证问题），拿到仓库 URL 后本地添加 remote 并推送。

## 5. 暂不包含的内容

- CONTRIBUTING.md
- 翻译英文版
- 重构 README 结构
