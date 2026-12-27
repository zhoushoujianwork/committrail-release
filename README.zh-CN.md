# Commit Trail

**AI 写代码，你看方向。**

[English](README.md) · [简体中文](README.zh-CN.md) · [本机 MCP 文档](MCP.md) · [中文官网](https://committrail.app/zh.html?ref=github_release)

![Commit Trail 界面预览](https://committrail.app/app-graph-zh.webp)

**Commit Trail** 是面向 AI 并行开发时代的原生 SwiftUI macOS Git 仓库与 Worktree 指挥台（Universal 通用包约 16MB，已通过 Apple 公证，支持 macOS 14+），帮助使用 **Claude Code、Codex、Antigravity、Cursor、Copilot、Devin、Gemini** 的开发者在一屏内看清多个项目、关联 Worktree、提交图、词级 Diff 与 AI 会话状态。

> 本仓库为公开分发、版本记录、MCP 文档与问题反馈入口（不含源码）。

## 安装方式（macOS 14+ · Apple Silicon & Intel）

### 方式一：Homebrew 一键安装
```bash
brew install --cask zhoushoujianwork/committrail/commit-trail
```

### 方式二：官网直链下载（已通过 Apple 公证）
- **最新版 v1.3.0 (Build 53)**：[Commit-Trail-macOS.zip](https://committrail.app/releases/Commit-Trail-macOS.zip)（约 16.1 MB）
- **SHA-256**：`69b43071a977c6822741e95292eb145463c24153f9a1854c8b3df7e88c37e898`（[校验文件](https://committrail.app/releases/SHA256SUMS.txt)）
- **自动更新**：内置 Sparkle（Ed25519 签名验证）

## v1.3.0 (Build 53) 更新亮点

- **三端 AI 任务状态 + 悬停滚动预览上轮问答**：在仓库列表和终端标签实时查看 **Codex、Claude Code、Antigravity** 任务状态；悬停可滚动阅读上一轮问答，点击任务直达对应标签。
- **侧栏待处理 PR / MR 预览 + 精简工具栏**：侧栏直接预览开放中的 PR / MR；仓库工具栏收拢重复操作，同时保留自定义常用快捷项。
- **内置 AI 终端 `⌘V` 粘贴截图 + 按目录记忆抽屉宽度**：支持图片的内置 AI 终端可直接 `⌘V` 粘贴截图；切换项目时右侧抽屉自动恢复该目录上次宽度。
- **提交图自适应可见分支列宽**：窄屏/分屏时优先保住分支连线和提交说明。

## 核心亮点

- **多仓库与 Worktree 自动分组（无需全盘访问权限）**：只扫描你手动授权的目录（最多 6 层），自动按 GitHub / GitLab / 自托管主机区分同名项目，橙点高亮未提交改动，`⌘K` 全局秒搜仓库、分支、提交与 AI 会话。
- **彩色提交图 + 词级 Diff + 文件预览**：支持 Git Graph 风格单节点 Stash、多作者筛选、并排/统一词级对比，双击文件直接预览 Markdown / 代码 / SVG / 图片 / 音视频。
- **原生内置终端与 AI 会话恢复（`⌘J`）**：自动识别 `claude/`、`codex/`、`cursor/`、`copilot/`、`devin/`、`gemini/` 分支徽章；右侧/底部可拖拽停靠终端，重启后自动恢复终端标签与本机 Claude Code / Codex / Antigravity 会话。
- **一键安全清理（Pro）**：先 `fetch origin`，后台自动清理已合并且干净的 Worktree 与分支，严格跳过脏目录、锁定项、未跟踪/被忽略文件（如 `.env`）以及 squash/cherry-pick 歧义，支持分支删除撤销。
- **本机 MCP Server（Pro）**：内置 Go stdio helper（`commit-trail-mcp`），让 AI 直接读取工作区改动、Diff、CLI 会话并进行无屏录权限窗口截图，详见 [MCP.md](MCP.md)。

## 定价与免费政策（一次性买断，无订阅）

- **免费基础版（永久免费）**：最多 3 个仓库（关联 Worktree 共享主仓库名额），保留提交图、Diff、Worktree 浏览与自动更新。
- **30 天全功能 Pro 试用**：首次邮箱验证即送，不绑卡、不自动扣费。
- **Pro v1 买断**：首发 ¥68（支持应用内支付宝直接购买，最多 3 台个人 Mac，含全部 v1.x 更新，14 天无理由退款）。
- **邀请裂变**：邀请 3 位好友打开仓库，直接免费解锁 **终身 Pro**。

## 反馈与指南

- 提 Bug / 许愿新功能：[提交 Issue](https://github.com/zhoushoujianwork/committrail-release/issues)
- 实战指南：[安全清理 Git Worktree](https://committrail.app/cleanup.html?ref=github_release) · [整理本机 Git 仓库](https://committrail.app/organize.html?ref=github_release) · [AI 并行 Worktree 管理](https://committrail.app/parallel.html?ref=github_release)
