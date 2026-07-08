# Changelog

All notable changes to the Claude Session Monitor extension are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-07-08

Initial public release.

### Highlights

- **Sessions sidebar** — activity-bar view grouped by repository → git branch, with a flat time-sorted mode, favorites, live counts and a star toggle.
- **Scope toggle** — switch between all repositories and the current workspace repository.
- **Session detail** — rich, themed panel with the full transcript, tool calls, sub-agents, and a token / context / cost breakdown.
- **Analytics dashboard** — cost, token trends, tool distribution, activity heatmap and cross-session aggregation.
- **Quick Open** — fuzzy search over session title / repo / branch (`Ctrl+Alt+S` / `Cmd+Alt+S`).
- **Session actions** — per-session **Resume** (integrated / external terminal or the Claude Code extension), **Star**, **Rename**, and a recoverable soft **Delete**.
- **Shared single backend** — all VS Code windows reuse one local backend on a fixed loopback port, spawned on demand and auto-exiting shortly after the last window closes.
- **Auto-refresh** — the session list updates automatically when session files change on disk.
- **Status bar** — shows the current session count; opens the dashboard on click.
- **Panel restore** — detail and dashboard panels are restored after a window reload.
- **Token totals include cache tokens** — token counts sum input + output + cache-write + cache-read, matching the cost basis.
- **Native theming** — follows the VS Code light / dark / high-contrast theme.
- **Localization** — English, 简体中文, Español, 日本語, 한국어.
