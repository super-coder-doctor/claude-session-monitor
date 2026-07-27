# Changelog

All notable changes to the Claude Session Monitor extension are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [1.3.0] - 2026-07-27

### Added
- **See the code Claude changed, per response** — every assistant response header now carries a **`N files +X −Y`** badge when that response touched code. Click it to review the changes:
  - In VS Code, the changes open in the **native multi-file diff editor**, so you get the editor you already know — side-by-side or inline, navigation between files, your own diff settings.
  - On the web, a **changes viewer** opens in the right panel: a file tree (switchable to a flat list, with a filter box) beside a full diff with line numbers, hunk headers, syntax highlighting and word-level highlighting of what actually changed inside a line.
  - Changes are aggregated **per file**: a file edited five times in one response is shown as a single net diff, not five fragments.
- **Change markers in the turn outline** — the left-hand turn list marks every turn that touched code with the same `N files +X −Y` badge, so you can spot where the work happened without scrolling the timeline.

### Changed
- **File paths are shown relative to the project** — `web/src/lib/types.ts` instead of `/home/you/work/project/web/src/lib/types.ts`. Paths outside the session's project fall back to `~/…`. The full path is still available on hover, and now also reaches the native diff editor.
- **Tidier turn outline** — the per-turn line now shows tokens · cost · changes on a single row (the timestamp and duration moved out; both remain in the session header and response headers).
- **Steadier "in progress" dot** — the sidebar green dot now stays lit while a session's transcript has been written within the last 5 minutes, instead of flickering off during a pause.

### Fixed
- **Sub-agent usage is no longer missing from session totals** — tokens and cost from sub-agent transcripts (`subagents/agent-*.jsonl`) are now included, each priced with its own model. Across a real 117-session library this recovered **~7.5%** of total tokens that were previously invisible; individual sessions were off by up to 50%.
- **Claude Sonnet 5 introductory pricing** — usage before 2026-09-01 is now billed at the introductory $2 / $10 per MTok instead of the standard $3 / $15, so cost estimates match your invoice. (Opus 5 was already priced correctly.)
- **Opening a diff no longer moves your place in the transcript** — showing the native diff editor briefly re-lays out the panel, which used to shift the reading position by hundreds of pixels.
- **No more blank gaps or overlapping cards on first open** — row measurements are no longer discarded when the scrollbar changes the panel width.
- **Turn navigation highlights the turn you clicked** — including the last turn, which previously stayed stuck on an earlier one when the remaining transcript was shorter than the panel.

## [1.2.0] - 2026-07-21

### Added
- **Continue a session from the Detail toolbar** — a split **Continue** button (left of Refresh) resumes the conversation with `claude --resume`. Choose where it opens — VS Code integrated terminal, external terminal, or the official Claude Code extension — and optionally **set your choice as the default** (`csm.resumeMethod`) so it stops asking. The `∨` beside it re-opens the picker to change the method.

### Changed
- **Detail redesign** — assistant replies now sit in calm cards; the header stat bar became a compact icon rail (token / cost / context / duration / messages / time range) with the cost & token breakdown still one click away; inline code is quieter and body text a touch smaller.
- **Per-response markers show context size** — the right-edge marker on each reply now reflects that response's context size (prompt = input + cache write + cache read), matching the header's **Context** stat. It previously showed only generated tokens, which read as single digits for tool-heavy sub-agents whose weight is in the context they read.
- **Fable 5 pricing** is now shown in the cost breakdown.

### Fixed
- **Parallel sub-agents no longer inflate the turn list** — a spawned agent's "finished" notification is no longer counted as its own turn nor rendered in the main timeline; the agent's work stays viewable via its Agent card / sub-agent transcript. (Extends the 1.0.1 fix to the parallel-agent case.)
- **Long content wraps in tool viewers** — long unbroken strings in Bash output, Edit diffs and code blocks now wrap instead of overflowing the content edge.
- **Card action icons** — the Resume (play) icon is now sized consistently with the edit / delete / star icons.

### Removed
- **Session tags** — the per-session tag input and chips were removed.
- **Collapsible header** — the header is now compact, so its collapse handle was removed.

## [1.1.0] - 2026-07-10

### Added
- **Memory view** — a new sidebar view listing your Claude Code memory files, grouped into **global** (`~/.claude/CLAUDE.md` and `~/.claude/memory/`) and the **current project** (`CLAUDE.md` plus `~/.claude/projects/<repo>/memory/`). CLAUDE.md and memory entries use distinct icons; click any file to open it in the editor.

### Changed
- **Favorites follow the scope toggle** — the Favorites view now respects the Sessions view's **all repositories / current repository** switch, showing only the current workspace repository's favorites when scoped to it.

### Fixed
- **Delete confirmation wording** — the delete confirmation no longer points at `/tmp`; a deleted session is moved to a recoverable trash folder under the extension's config directory (`claude-session-monitor/trash`).

## [1.0.1] - 2026-07-09

### Added
- **Keyboard shortcuts inside panels** — global VS Code shortcuts (Command Palette `Ctrl/Cmd+Shift+P`, Quick Open `Ctrl/Cmd+P`, sidebar toggle, etc.) now work while a Session Detail or Dashboard panel is focused. The panel embeds the UI in a cross-origin iframe that previously swallowed keypresses; modifier / function-key chords are now forwarded to VS Code.

### Fixed
- **Long inline code no longer overflows** — inline code with long unbroken strings (e.g. JSON payloads) in the transcript now wraps instead of running past the content edge.
- **Sub-agent spawn links** — in-process teammate sub-agents spawned via the Agent tool are now clickable through to their sub-agent transcript.
- **Detail pagination crash** — fixed a crash when a session's incremental slice ended exactly on a turn boundary.
- **Orphaned background-command notices hidden** — a stopped background shell command with no completion record (Claude Code's "No completion record was found…" notice) is no longer shown as its own extra timeline turn.

### Changed
- **Teammate reports are no longer duplicated** — a teammate / sub-agent's returned report is no longer rendered as its own extra turn in the main timeline; its work remains viewable via the Agent spawn card.

## [1.0.0] - 2026-07-08

### Fixed
- **Session export now works inside the panel** — the Detail page's Export (.md / .json) previously used `window.open` / `target="_blank"`, which VS Code webviews block, so nothing happened. It now fetches the file and triggers a download via a Blob, working both in the extension panel and the web app.

### Changed
- **Token totals now include cache tokens** — the token count shown on cards, detail and dashboard now sums input + output + cache-write + cache-read, matching the cost basis. Previously it counted only input + output, which for cache-heavy sessions could be under 1% of the billable total and looked inconsistent with the cost.

### Added
- **Separate Favorites view** — starred sessions now live in their own collapsible "Favorites" view in the activity bar, instead of a group inside the main list.
- **Active session highlight** — the session shown in the focused editor tab is highlighted in the sidebar (and Favorites) with a selection background and accent bar; follows tab switches.
- **In-view search** — a search box at the top of the Sessions view filters live by title, repository or branch (complements the `Ctrl+Alt+S` quick-open).
- **Relative timestamps** — within 30 days shown as `just now / 5m ago / 1h3m ago / 3d ago` (two units in the hour range); older sessions fall back to an absolute date.
- **Branch coloring** — branch names in the tree are tinted with the theme link color to stand out from repository names and titles.
- **Session card actions** — each session in the sidebar now has hover actions: **Resume** (▷), **Star** (★), **Rename** (✎), **Delete** (🗑).
  - *Resume* offers a picker to reopen the session in the VS Code integrated terminal, an external system terminal, or the official Claude Code extension (`claude --resume <id>` in the session's original working directory).
  - *Rename* edits the session title inline.
  - *Delete* is a soft-delete: the session's `.jsonl` is moved to `/tmp/csm-trash/` (recoverable) rather than erased.
- **Shared single backend across windows** — all VS Code windows reuse one local backend on a fixed loopback port (`csm.port`, default 52847), discovered via a health signature. The backend is spawned detached by the first window, shared by the rest, and auto-exits shortly after the last window closes (heartbeat + idle timeout). Fixes running one ~288MB process per window.
- Sessions sidebar (activity-bar webview view) grouped by repository → branch, with flat time-sorted mode, favorites, and star toggle.
- Scope toggle between all repositories and the current workspace repository.
- Session detail panel and analytics dashboard panel, embedded from a bundled local service and themed to VS Code.
- **Quick Open** command with fuzzy search over session title / repo / branch (`Ctrl+Alt+S` / `Cmd+Alt+S`).
- **Auto-refresh** — a `FileSystemWatcher` refreshes the list when session files change on disk (`csm.autoRefresh`).
- **Status bar** item showing the current session count; opens the dashboard on click.
- **Panel restore** — detail and dashboard panels are restored after a window reload via `WebviewPanelSerializer`.
- **Persisted preferences** — scope / sort / collapse state are remembered across sessions via `globalState`.
- Configurable scan directory (`csm.scanDirectory`).
- Localization: English (default) and 简体中文.

### Notes
- Panel restore re-derives the local service URL on each launch, since the service binds to a fresh port every start.
