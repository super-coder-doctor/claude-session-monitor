# Claude Session Monitor

Browse, analyze and continue your [Claude Code](https://docs.claude.com/en/docs/claude-code) sessions — right inside VS Code.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![VS Code](https://img.shields.io/badge/VS%20Code-%5E1.84-007ACC?logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/)

<!-- After publishing, enable the Marketplace badges:
[![Version](https://img.shields.io/visual-studio-marketplace/v/PUBLISHER.claude-session-monitor)](https://marketplace.visualstudio.com/items?itemName=PUBLISHER.claude-session-monitor)
[![Installs](https://img.shields.io/visual-studio-marketplace/i/PUBLISHER.claude-session-monitor)](https://marketplace.visualstudio.com/items?itemName=PUBLISHER.claude-session-monitor)
-->

> This repository hosts the **public documentation, release notes and changelog** for the
> Claude Session Monitor VS Code extension. The extension itself is distributed through the
> VS Code Marketplace.

Claude Code stores every session as a JSONL file under `~/.claude/projects/`. Claude Session
Monitor scans them and gives you a fast, native way to explore what you've done across
**repositories → branches → sessions**, with per-session token / cost / duration detail and a
cross-session analytics dashboard.

## Features

- **Sessions sidebar** — a dedicated activity-bar view listing your sessions, grouped by repository and git branch (or a flat, time-sorted list). Live counts, star/favorite, and a favorites group.
- **Scope toggle** — show sessions from **all repositories** or **only the current workspace repository**.
- **Session detail** — open any session in a rich, themed panel: full transcript, tool calls, sub-agents, token/context and cost breakdown.
- **Analytics dashboard** — cost, token trends, tool distribution, activity heatmap and cross-session aggregation.
- **Quick Open** — fuzzy-search any session by title / repo / branch and jump straight to its detail (`Ctrl+Alt+S` / `Cmd+Alt+S`).
- **Session actions** — per-session hover actions: **Resume** (reopen via the integrated/external terminal or the Claude Code extension), **Star**, **Rename**, and a recoverable soft **Delete**.
- **Auto-refresh** — the list updates automatically as sessions change on disk.
- **Status bar** — shows the current session count; click to open the dashboard.
- **Native theming** — follows your VS Code color theme (light / dark / high-contrast) and display language.
- **Local-first** — a bundled local service (bound to `127.0.0.1`) reads your session files on your machine; your session content stays local.
- **Restores on reload** — detail and dashboard panels come back after a window reload.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed, with at least one session recorded under `~/.claude/projects/`.
- VS Code `^1.84.0`.

## Install

Search for **“Claude Session Monitor”** in the VS Code Marketplace (Extensions view → search →
Install), or install from the command line once published:

```bash
code --install-extension <publisher>.claude-session-monitor
```

Cursor / VSCodium / Windsurf users can install the same extension from [Open VSX](https://open-vsx.org).

## Extension Settings

| Setting | Default | Description |
| --- | --- | --- |
| `csm.scanDirectory` | `""` | Directory to scan for sessions. Empty uses `~/.claude/projects`. Changing it requires a window reload. |
| `csm.autoRefresh` | `true` | Automatically refresh the list when session files change on disk. |
| `csm.port` | `52847` | Fixed loopback port for the shared local backend. All VS Code windows share one backend on this port; change it only if the port conflicts with another app. |

## Commands & Keybindings

| Command | Keybinding | Where |
| --- | --- | --- |
| `CSM: Quick Open Session…` | `Ctrl+Alt+S` / `Cmd+Alt+S` | anywhere |
| `CSM: Refresh Sessions` | `Ctrl+R` / `Cmd+R` | when the Sessions view is focused |
| `CSM: Open Dashboard` | — | Command Palette / view title |

The Sessions view title bar also offers scope, sort, collapse-all and refresh actions.

## Languages

The interface is available in English, 简体中文 (Simplified Chinese), Español, 日本語 (Japanese)
and 한국어 (Korean), following your VS Code display language.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
