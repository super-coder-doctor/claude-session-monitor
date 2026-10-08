# Changelog

All notable changes to the Claude Session Monitor extension are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [3.2.0] - 2026-10-08

3.1.0 put the same composer on every surface. This release makes the surfaces agree with each other: the VS Code panel, the web UI and your phone now share **one backend**, so a message sent from one shows up on the others straight away, an answered approval closes everywhere, and lists refresh themselves. A session that is running out of context can be **continued in a new one** from a handoff the old session writes itself, the web UI gets its own **memory page**, and search now looks **inside** sessions, not just at their titles. One thing to expect after upgrading: **token and cost totals in the list and dashboard will be lower** — they were inflated, see Fixed.

### Added

- **Continue in a new session** — when the context is nearly full, have Claude write a handoff document from the session's full context, review and edit it, and send it as the first message of a new session that keeps the working directory, permission mode and model. The new title is numbered `【v1】`, `【v2】`… so a chain of continuations stays easy to follow.
- **Search inside sessions** — the command palette (and **Quick Open** in VS Code) can now find a session by the bash commands it ran or the text of its messages, not only by title, repository or branch. Opening a result jumps to the first match.
- **Memory page on the web and phone** — view and edit `CLAUDE.md` and auto-memory files, global or per repository, without opening an editor.
- **Sort the sidebar by tokens, duration or cost**, alongside branch and time, from the Sessions view's `⋯` menu.
- **Stop background tasks one by one** — background sub-agents and workflows each get a stop button. Interrupting the current turn no longer kills them along with it.
- **Output style and a default reasoning effort** — the composer's settings switch the output style (written to the project's `.claude/settings.local.json`), and a reasoning effort can be saved as your default (written to your global Claude Code settings after you confirm).
- **When each response happened** — response cards show the time they were produced (`HH:MM:SS`, full date in the tooltip) in their bottom-right corner — on hover with a mouse, always on a touch screen. Assistant groups show when Claude started replying, and running sub-agents show how long they have been running.
- **Hide thinking** — the tool filter has a **Thinking** toggle, honoured by find-in-transcript as well.
- **Clickable file paths in VS Code** — paths inside the current workspace, in tool cards, Read / Write / Edit headers and diffs, open in the editor at the relevant line.
- **The same session actions everywhere** — continue, raw transcript, export and delete are offered in the panel, the web UI and on a phone; in a browser, continue copies the resume command and the raw transcript downloads. **View raw jsonl** moved from a header icon into the **More** menu, next to Export. On a phone, diff badges and expanded tools open in a bottom panel instead of doing nothing.
- **Command palette and notifications on the web** — a visible search button opens the command palette, including on a phone, and the web UI has its own notification switch (off / approvals only / all).
- **Dashboard on touch screens** — the heatmap, donut and line charts respond to touch, and Top 5 entries open the session.
- **Claude Code's own usage figures** — Claude Code 2.1.239 and later records its own running cost in the transcript; the cost popover shows it next to this extension's estimate rather than replacing it, since the two can differ and the reason isn't always known.

### Changed

- **One shared backend.** The extension now finds a backend that is already running — for example one started for the web UI — and connects to it, starting its own only when there is none; it no longer shuts down when idle. `csm.port` now defaults to `8888` and only matters when the extension has to start the backend itself. If the running backend is too old for the extension, you are offered a restart.
- **Surfaces stay in step.** With the same session open in several places, permission mode, model and reasoning effort follow the backend, a reconnect replays what was missed, a notification pops up only on the surface it is meant for, and the session list and sidebar refresh on their own when sessions or annotations change. Reasoning effort can now be changed while a turn is running.
- **The list stays current.** The backend rescans sessions every minute, so a long-running backend no longer shows the list as it was at startup. Sessions without any messages — empty files Claude Code leaves behind — are hidden from the list, tree, search and dashboard, but can still be opened directly.
- **Idle sessions are reclaimed** after 30 minutes without activity. Closing a session now gives Claude Code 5 seconds to exit cleanly before it is forced.
- **Faster.** The first web page load fell from 743 kB to 324 kB by loading session detail on demand; streaming re-renders only what changed; the detail cache is bounded by size and no longer cleared wholesale; searching is debounced.

### Fixed

- **Token and cost totals in the list and dashboard were 2.5–4.7× too high.** Claude Code writes one API response as several transcript lines, each repeating the same usage; the list and dashboard added them all up, while the detail page already counted each request once. They now agree, the dashboard's per-model breakdown included.
- **Prices corrected** for Opus 5.5, Fable 5.1, Sonnet 5 and Opus 4 to match official pricing.
- **Session detail stuck on "Loading…"** — a single client that stopped reading a response, such as a background tab, could block every detail request after it, on every surface.
- **The web "New session" picker offered no repositories**, and the memory page couldn't find a repository's root `CLAUDE.md`, whenever the session index came from cache.
- **Backend restarts no longer race.** Taking over from a running backend waits for it to hand over, a discovery file left by a crashed backend is ignored, and installing the extension asks the old backend to exit instead of leaving the extension connected to a stale one.
- **Detail header and title stay current** — header stats keep up while a turn runs, a rename shows up immediately (and on other surfaces), and a brand-new session no longer floods the console with 404s before its first message.
- **Composer settings** — changing two settings in quick succession no longer reverts the first.
- **Approvals cancelled by Claude Code** are closed on every surface instead of lingering.
- **Mobile** — the turn outline drawer is no longer covered by the composer, rows no longer overlap after switching between narrow and wide layouts, returning to the page fetches the latest sessions, and scrolling no longer drags the activity bar along.
- **Translations** — 28 missing strings added for 简体中文, 日本語, Español and 한국어.
- **Security** — the live-update channel only accepts same-origin connections, and the backend's shutdown endpoint always requires its token.

## [3.1.0] - 2026-08-24

3.0.0 brought the composer to the web. This release finishes the job: you can now **start** a session from the browser too, not just from the VS Code sidebar — and a brand-new session's composer is finally a complete one, with slash-command completion and `@` file references working before you send the first message rather than after. Every response also gets a copy button, and the phone layout got another pass.

### Added

- **Start a new session from the web UI** — the **+** button was VS Code-only; the browser header now has it as well. VS Code picks the directory from your workspace folders, which a browser has no equivalent of, so the web version offers the repositories already present in your session history — all of them real directories on the machine running the service.
- **Copy any response** — every response card carries a copy button in its top-right corner, matching the one your own messages already had. It copies the answer text only; thinking blocks and tool calls are left out, since the reason to copy a response is to paste the answer somewhere else.

### Changed

- **The Claude Agent SDK is now the only driver.** The CLI fallback introduced in 2.0.0 is gone. That fallback was silent: when the SDK failed to start, the panel quietly dropped to the Claude Code CLI and model switching, reasoning effort, queued delivery, context usage, plan quota, file rewind and slash-command completion all disappeared with nothing to explain why. The Node runtime and the sidecar are now resolved at startup and a failure is reported immediately instead of degrading behind your back. Nothing changes for extension users — the extension supplies VS Code's own Node runtime.
- **The SDK sidecar ships inside the binary** and is extracted to a cache directory keyed by content hash, so the service no longer depends on a sidecar file sitting next to it.

### Fixed

- **A brand-new session's composer is no longer half-dead** — slash-command completion, `@` file references and the model list returned nothing until the first message had been sent. Those endpoints only recognised sessions already written to disk, while a session created with **+** exists only in memory until you send something. In Claude Code `/` works from the very first keystroke; now it does here too.
- **Mobile: the dashboard fits a phone screen** — stat cards no longer wrap their labels one character per line, and charts are no longer clipped at the right edge; below 1024px the grids drop to fewer columns.
- **Mobile: more room for the content** — the whole UI scales to 0.85, the header yields its width to the session title and collapses as you scroll, and padding and type sizes are tightened.

## [3.0.0] - 2026-08-21

2.0.0 made the VS Code panel interactive. This release makes **everywhere else** interactive too. The web UI is no longer the read-only sibling — it has the same composer as the panel, down to slash-command completion and file references — and on a phone the composer becomes a bottom sheet that stays above the software keyboard. Sessions can now be **started** from the panel rather than only resumed from a terminal, you get notified when a turn needs you, and the multi-file diff finally points back at the real files on disk.

### Added

- **Start a new session from the sidebar** — the **+** button opens a fresh conversation in the panel without going back to a terminal. The empty state lets you name it right away; the name is written into the transcript once the session lands on disk.
- **Notifications when a turn needs you** — a tool is waiting for approval, or a turn finished while you were elsewhere. Configurable via `csm.notifications` (all / approvals only / off), and suppressed while the panel is focused so it never talks over you.
- **The web composer matches the panel** — slash-command completion, `@` file references and permission-mode switching are no longer VS Code-only.
- **Mobile support** — below 1024px the composer becomes a bottom sheet that avoids the software keyboard (its height is measured and fed into the layout), Enter always inserts a newline and sending goes through the button. The detail page uses `100dvh` with `viewport-fit=cover`, so iOS address-bar collapse no longer pushes the input out of the viewport.
- **Read-only when the working directory isn't on this machine** — a session whose `cwd` doesn't exist locally is marked read-only on entry, instead of letting you type a paragraph and discover it on send.
- **Find in the transcript** (`Ctrl`/`Cmd`+`F`) with match navigation and highlighting, plus **Open raw transcript** to open the session's `.jsonl` in the editor.
- **Mermaid diagrams get two actions** — copy the source, or open it in Mermaid Live.
- **Queued messages leave a receipt** — messages sent with **Queue** or **Add context** while a turn runs now appear above the composer with their delivery mode, so they don't vanish into a black box. They can't be edited or withdrawn (the SDK has no way to un-queue), and the receipt says so.
- **Multi-file diff rows point at the real file** — each row in the native diff editor now carries the actual `file://` URI, so **Open File**, the breadcrumb and path label all resolve to the source on disk. Both sides of the diff remain the historical snapshot of that turn, so what you're comparing is still "what this response changed", not "history vs. now". Files created in a turn are marked as additions rather than diffed against an empty file.
- **Opening a session lands on the newest turn** — the transcript starts at the bottom instead of the beginning, since a session is usually opened to see what just happened. Your own scrolling is never overridden afterwards.
- **Live plan quota** — 5-hour and 7-day rate-limit utilization now updates from the SDK's push events as soon as the source changes, instead of waiting for the next turn to end.

### Fixed

- **The last part of an answer no longer requires a refresh** — when a response ended with tool calls followed by a final passage, that passage could stay missing until you refreshed. The transcript is now re-read until the file stops growing, rather than guessing at a delay.
- **Context statistics refresh when a turn ends**, instead of waiting for a manual refresh.

## [2.0.0] - 2026-08-04

The panel stops being read-only. Until now Claude Session Monitor could show you what happened in a session; from this release you can **continue the session right where you are reading it** — send a message, approve tools, switch model or permission mode, and watch the answer stream into the same transcript. This is powered by the [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview), which ships inside the extension; nothing extra to install, and no second copy of the conversation in a terminal.

### Added

- **Chat with Claude from the session panel** — a composer at the bottom of the detail panel continues the session in place, streaming the reply token by token into the transcript you already browse, alongside the tool calls and sub-agent cards it produces.
  - **Tool approvals inline** — when a tool needs your OK, an approval card appears under the transcript showing the tool and its input: **Allow**, **Always allow** (persists the rule for the rest of the session), or **Reject**. Clarifying questions from Claude arrive the same way, as an inline questionnaire.
  - **Permission modes** — choose how much you want to be asked: **Manual** (approval before every edit), **Edit automatically** (file edits pass, everything else still asks), **Plan mode** (explore and propose without editing files), **Auto** (Claude classifies each call — safe ones pass, risky ones pause and ask), plus **Allow everything** and **Deny everything**. Switching applies to the running session, not only to the next one.
  - **Interrupt** a turn while it runs, from a stop button beside the composer.
- **Slash commands with completion** — `/` opens your command list (skills, plugins, built-ins), fuzzy-matched and ranked by relevance, `Tab` or `Enter` to accept. Each entry shows where it comes from (`project` / `user` / plugin), and commands sharing a name are deduplicated by the precedence Claude Code actually applies — so the one you pick is the one that runs.
- **`@` file references** — `@` completes paths from the session's repository with the same fuzzy matching, mid-sentence included.
- **Images** — paste from the clipboard, drag files onto the composer, or attach with **+**. JPEG / PNG / GIF / WebP.
- **Model and reasoning effort** — switch the model mid-conversation, and pick a reasoning effort across five levels. Both are remembered per session, and a new conversation inherits whatever you used last.
- **Queue input while Claude is working** — the send button offers **Queue** (handled after the current turn) and **Add context** (reaches Claude without interrupting the turn).
- **Rewind files to a point in the conversation** — every message of yours offers *Rewind files to here*, in two phases: a preview of exactly what would change, and the restore only after you confirm it.
- **Context usage** — a pie in the composer toolbar, with the full per-category breakdown behind it, read from the SDK instead of estimated from the transcript.
- **Plan quota** — 5-hour and 7-day rate-limit utilization for claude.ai subscriptions, shown beside the context pie.

### Changed

- **Refresh moved to the floating buttons** at the bottom-right of the transcript, next to *back to top* / *scroll to bottom* — refreshing lands you at the newest content, so it belongs with the position controls rather than in the toolbar.
- **One send button, two meanings** — while a turn is running, the send button keeps its place and appearance and opens the queue / add-context choice; the only thing that appears is the spinning stop button beside it, which goes away when the turn ends.
- **Graceful fallback** — if the SDK can't start, the panel falls back to the Claude Code CLI and keeps working; the features above are simply not offered, instead of the panel failing.

### Fixed

- **The 7-day quota no longer disappears in narrow panels** — it used to be hidden below a width threshold, which read as missing data; both windows now stack vertically instead.
- **The "in progress" dot only tracks real transcript growth** — it no longer lights up because a background process touched the file, and no longer flickers on unrelated writes.
- **Context breakdown waits for the exact data** — when the SDK is available the popover no longer falls back to the estimated breakdown for a moment before showing the real one.
- **Context size skips sub-agent records**, which are not part of the main conversation's resident context.
- **The Continue dialog matches your workspace** — it only offers the official Claude Code extension when the session's directory is actually open, and the integrated terminal now changes into the session's directory explicitly.
- **No duplicate "Default" entry** in the model picker.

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
