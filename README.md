# Claude Session Monitor

Browse, analyze and continue your [Claude Code](https://docs.claude.com/en/docs/claude-code) sessions — right inside VS Code.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![VS Code](https://img.shields.io/badge/VS%20Code-%5E1.84-007ACC?logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/)

### 📖 Documentation, tutorials & live demo → **[www.ququ123.top/claude-session-monitor](https://www.ququ123.top/claude-session-monitor/)**

[![VS Marketplace](https://img.shields.io/badge/VS%20Marketplace-Install-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=super-coder-doctor.claude-session-monitor)

> This repository hosts the **public documentation, release notes and changelog** for the
> Claude Session Monitor VS Code extension. The extension itself is distributed through the
> VS Code Marketplace.

Claude Code stores every session as a JSONL file under `~/.claude/projects/`. Claude Session
Monitor scans them and gives you a fast, native way to explore what you've done across
**repositories → branches → sessions**, with per-session token / cost / duration detail and a
cross-session analytics dashboard.

## 📖 Documentation & Tutorials

Full, bilingual (English / 简体中文) step-by-step guides live at
**[www.ququ123.top/claude-session-monitor](https://www.ququ123.top/claude-session-monitor/)** — covering install,
quickstart, the sessions sidebar, session detail, the analytics dashboard, session actions and privacy/FAQ.

## 🖼️ Screenshots

<table>
  <tr>
    <td align="center"><b>Session detail</b> — dark</td>
    <td align="center"><b>Session detail</b> — light</td>
  </tr>
  <tr>
    <td><a href="https://www.ququ123.top/claude-session-monitor/csm-detail.html"><img src="https://raw.githubusercontent.com/super-coder-doctor/claude-session-monitor/main/screenshots/csm-session-detail-dark.png" width="100%" alt="Session detail panel (dark theme)"></a></td>
    <td><a href="https://www.ququ123.top/claude-session-monitor/csm-detail.html"><img src="https://raw.githubusercontent.com/super-coder-doctor/claude-session-monitor/main/screenshots/csm-session-detail-light.png" width="100%" alt="Session detail panel (light theme)"></a></td>
  </tr>
  <tr>
    <td align="center"><b>Analytics dashboard</b> — dark</td>
    <td align="center"><b>Analytics dashboard</b> — light</td>
  </tr>
  <tr>
    <td><a href="https://www.ququ123.top/claude-session-monitor/csm-dashboard.html"><img src="https://raw.githubusercontent.com/super-coder-doctor/claude-session-monitor/main/screenshots/csm-dashboard-dark.png" width="100%" alt="Analytics dashboard (dark theme)"></a></td>
    <td><a href="https://www.ququ123.top/claude-session-monitor/csm-dashboard.html"><img src="https://raw.githubusercontent.com/super-coder-doctor/claude-session-monitor/main/screenshots/csm-dashboard-light.png" width="100%" alt="Analytics dashboard (light theme)"></a></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><b>Memory view</b> — global &amp; per-project memory</td>
    <td align="center"><b>Token breakdown</b> — input / output / cache</td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.ququ123.top/claude-session-monitor/csm-sidebar.html"><img src="https://raw.githubusercontent.com/super-coder-doctor/claude-session-monitor/main/screenshots/csm-memory-view.png" height="240" alt="Memory view — global and per-project CLAUDE.md and memory files"></a></td>
    <td align="center"><a href="https://www.ququ123.top/claude-session-monitor/csm-detail.html"><img src="https://raw.githubusercontent.com/super-coder-doctor/claude-session-monitor/main/screenshots/csm-token-breakdown.png" height="240" alt="Token breakdown — input, output and cache tokens"></a></td>
  </tr>
</table>

_Click any screenshot for the full walkthrough at [www.ququ123.top/claude-session-monitor](https://www.ququ123.top/claude-session-monitor/)._

## Features

- **Sessions sidebar** — a dedicated activity-bar view listing your sessions, grouped by repository and git branch (or a flat, time-sorted list). Live counts, star/favorite, and a favorites group.
- **Scope toggle** — show sessions (and favorites) from **all repositories** or **only the current workspace repository**.
- **Memory view** — a dedicated view listing your Claude Code memory files: **global** (`~/.claude/CLAUDE.md`, `~/.claude/memory/`) and the **current project** (`CLAUDE.md`, `~/.claude/projects/<repo>/memory/`), with CLAUDE.md and memory entries under distinct icons. Click any file to open it in the editor.
- **Session detail** — open any session in a rich, themed panel: full transcript, tool calls, sub-agents, token/context and cost breakdown (hover a token stat for the input / output / cache split).
- **Code changes, per response** — every assistant response that touched code carries a **`N files +X −Y`** badge. Click it to open the changes in VS Code's **native multi-file diff editor**. Edits are aggregated per file, so a file changed five times in one response shows as one net diff. The turn outline marks which turns touched code, and file paths are shown relative to the project.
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
code --install-extension super-coder-doctor.claude-session-monitor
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

## Support & Issues

Found a bug or have a feature request? Please open an issue:
**[claude-session-monitor/issues](https://github.com/super-coder-doctor/claude-session-monitor/issues)**

Prefer a manual or offline install — or need a specific/older version? Download the packaged `.vsix` for each release from
**[Releases](https://github.com/super-coder-doctor/claude-session-monitor/releases)**, then in the Extensions view use the `⋯` menu → **Install from VSIX…**.

## License

[MIT](LICENSE)
