# Commit Trail

**AI writes the code. You see where it goes.**  
**AI 写代码，你看方向。**

[English](README.md) · [简体中文](README.zh-CN.md) · [Local MCP Guide](MCP.md) · [Website](https://committrail.app/?ref=github_release)

![Commit Trail overview](https://committrail.app/app-graph-en.webp)

**Commit Trail** is a lightweight (~16 MB), Apple-notarized native SwiftUI macOS app built for developers overseeing multiple local Git repositories and parallel AI coding worktrees (**Claude Code, Codex, Antigravity, Cursor, Copilot, Devin, Gemini**).

> This public repository hosts release metadata, Homebrew instructions, local MCP documentation, and public issue/feature tracking (no source code).

## Install (macOS 14+ · Apple Silicon & Intel)

### Option 1: Homebrew
```bash
brew install --cask zhoushoujianwork/committrail/commit-trail
```

### Option 2: Direct Download (Apple Notarized)
- **Latest v1.3.0 (Build 53)**: [Commit-Trail-macOS.zip](https://committrail.app/releases/Commit-Trail-macOS.zip) (~16.1 MB)
- **SHA-256**: `69b43071a977c6822741e95292eb145463c24153f9a1854c8b3df7e88c37e898` ([SHA256SUMS.txt](https://committrail.app/releases/SHA256SUMS.txt))
- **Auto-updates**: Built-in Sparkle (Ed25519 verified)

## What's New in v1.3.0 (Build 53)

- **Live AI Task Badges & Hover Exchange Preview**: Track **Codex, Claude Code, and Antigravity** tasks right in the repository list and terminal tabs. Hover to scroll through the last exchange, or click a task to jump directly to its tab.
- **Sidebar Open PR / MR Previews & Cleaner Toolbar**: Preview open pull requests and merge requests in the sidebar; the repository toolbar groups duplicate actions while keeping your custom shortcuts.
- **⌘V Screenshot Paste & Per-Repo Drawer Width**: Paste screenshots directly with `⌘V` in supported built-in AI terminals; the right sidebar remembers its width per working directory.
- **Adaptive Commit Graph Width**: The graph automatically adapts to visible branches, prioritizing branch lines and commit messages in narrow split windows.

## Key Features

- **Multi-Repo & Worktree Grouping (No Full Disk Access)**: Grant only the folders you choose (scans up to 6 levels deep). Main repos and linked worktrees group automatically, same-name repos disambiguate by remote host (GitHub, GitLab, self-hosted), and orange dots mark uncommitted changes.
- **Commit Graph, Stash & Word-Level Diff**: Multi-branch graph with Git Graph-style single-node Stash support, multi-author filtering, side-by-side / unified word-level diffs, double-click revision preview (Markdown, code, SVG, images, media), and `⌘K` global jump.
- **Built for Parallel AI Agents**: Auto-detects `claude/`, `codex/`, `cursor/`, `copilot/`, `devin/`, `gemini/` branch badges; dockable native terminal (`⌘J`) restores local Claude Code, Codex, and Antigravity CLI sessions on restart.
- **Safe One-Click Cleanup (Pro)**: Fetches `origin` and removes only merged, clean worktrees & branches in the background—strictly skipping dirty worktrees, locks, untracked/ignored files (`.env`), and squash/cherry-pick ambiguity, with branch-deletion undo.
- **Local MCP Server (Pro)**: Bundled Go stdio helper (`commit-trail-mcp`) lets agents read working changes, diffs, CLI sessions, and capture in-process UI screenshots without Screen Recording permission. See [MCP.md](MCP.md).

## Pricing (No Subscriptions)

- **Free Basic (Forever)**: Up to 3 repositories (linked worktrees share their parent repo slot), including commit graph, diffs, worktree browsing, and auto-updates.
- **30-Day Full Pro Trial**: Unlocked on first email sign-in—no credit card, no auto-charge.
- **Pro v1 (One-Time Purchase)**: ¥68 / $9.99 launch price (up to 3 personal Macs, includes all v1.x updates).
- **Referral Reward**: Invite 3 friends who open a Git repo in Commit Trail to unlock **Lifetime Pro** for free.

## Feedback & Issues

- Found a bug or want a feature? [Open an Issue](https://github.com/zhoushoujianwork/committrail-release/issues).
- Guides: [Safe Worktree Cleanup](https://committrail.app/cleanup-en.html?ref=github_release) · [Organize Local Repos](https://committrail.app/organize-en.html?ref=github_release) · [Parallel AI Worktrees](https://committrail.app/parallel-en.html?ref=github_release)
