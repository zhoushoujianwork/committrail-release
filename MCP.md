# Commit Trail Local MCP Server (`commit-trail-mcp`)

Commit Trail bundles a local Go stdio MCP server (`commit-trail-mcp`) so AI coding agents (Claude Code, Codex, Antigravity, Cursor) can inspect your local repositories, working tree diffs, and CLI sessions directly through the running macOS app.

## Enable in Commit Trail

1. Install and open **Commit Trail** (macOS 14+).
2. Enable **Local MCP** from the app menu (or launch with `--mcp`).
3. Point your MCP client to the bundled `commit-trail-mcp` stdio helper inside `Commit Trail.app`.

## Available Read & UI Tools

- `list_projects` — List discovered repositories and linked worktree checkouts.
- `get_repository_view` — Inspect branches, commit graph state, and active checkout.
- `get_working_changes` — Read staged, unstaged, and untracked changes with file status tones.
- `open_commit_diff` / `close_commit_diff` / `get_diff_state` — Open and inspect inline or standalone commit diffs.
- `list_cli_sessions` — List local Claude Code, Codex, and Antigravity CLI sessions for the selected directory.
- `trigger_app_action` — Trigger allowlisted safe UI actions (refresh, rescan, toggle sidebar/AI session drawer).
- `capture_window` — Capture an in-process PNG screenshot of the Commit Trail window without requiring macOS Screen Recording permission.
- `check_folder_access` — Verify configured scan folders from the app process.

> Safety note: The local MCP server is strictly read/UI-inspection oriented and does not expose destructive delete, cleanup, or arbitrary shell execution tools.
