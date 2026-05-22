# Workspaces

A BLXCode workspace is a project folder plus the UI state needed to work inside it: terminal grid, split panes, assigned agent labels, agent timeline, embedded browser tabs, recent workspace data, and right-panel layout.

## Workspace Creation

The workspace configurator lets you:

- Select or create a project directory.
- Type `cd ...` style navigation commands for fast path movement.
- Pick a terminal-grid preset.
- Assign terminal slots to a fleet of coding tools.
- Skip agent assignment when you only want plain terminals.

The supported fleet labels are:

- `claude`
- `codex`
- `gemini`
- `opencode`
- `cursor`

<p align="center">
  <img src="https://raw.githubusercontent.com/Bitslix/BLXCode/main/docs/images/screenshot-2026-05-18_17-45-40.png" alt="Create workspace step 1: name, working directory, and terminal grid preset" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Bitslix/BLXCode/main/docs/images/screenshot-2026-05-18_17-45-53.png" alt="Create workspace step 2: assign coding agents to terminal slots" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Bitslix/BLXCode/main/docs/images/screenshot-2026-05-18_17-46-07.png" alt="New workspace with a 2x2 terminal grid running Claude Code in each slot" />
</p>

## Terminal Grids And Panes

Each workspace has a top-level terminal grid. Preset counts map to balanced grid dimensions:

| Terminals | Grid |
|---:|:---|
| 1 | 1 x 1 |
| 2 | 1 x 2 |
| 4 | 2 x 2 |
| 6 | 2 x 3 |
| 8 | 2 x 4 |
| 9 | 3 x 3 |
| 12 | 3 x 4 |
| 16 | 4 x 4 |

Individual terminal slots can also keep split-pane state. BLXCode persists pane IDs, split axis, and terminal layout so the workbench can restore the surface after restart.

### Reorder and transfer (drag & drop)

Each slot’s titlebar includes a **grip handle** (vertical dots). Drag from the handle — not from the terminal body — to avoid fighting text selection.

| Action | How |
|--------|-----|
| **Reorder within a workspace** | Drop the slot onto another slot in the same grid. BLXCode **inserts** at the drop position (slots shift; no swap). |
| **Move to another workspace** | Drop onto a **sidebar workspace row**. The slot is appended at the end of that workspace’s grid; BLXCode switches to that workspace. |
| **Move to end (same workspace)** | Drop onto the **same** sidebar row to send the slot to the last grid position. |

Cross-workspace moves **keep the running shell** (PTY session survives; xterm remounts and replays recent output). Agent session resume data and unread notification keys migrate with the slot. Moves are **blocked** when the source workspace would have zero terminals left, or when the target already has **16** slots — you get a toast explaining why.

Drag is disabled while the workspace wizard is open, while the sidebar is collapsed, and while a slot is in **fullscreen** (exit fullscreen first, or start dragging to auto-exit).

You can still **drag workspace rows** in the sidebar to reorder workspaces (separate from terminal-slot drag).

<p align="center">
  <img src="https://raw.githubusercontent.com/Bitslix/BLXCode/main/docs/images/screenshot-2026-05-18_18-10-48.png" alt="Workspace terminal grid after the agent opens two additional Claude terminal slots" />
</p>

## Shell Environment

The backend spawns PTY sessions through `portable-pty`. On Unix-like systems it uses `$SHELL`, falling back to `/bin/sh`.

BLXCode injects a few environment variables into terminal sessions when needed:

- `BLX_TERMINAL_KEY`: stable terminal/session mapping key.
- `BLX_AGENT_SLUG`: assigned agent label for the slot.
- `BLX_SESSIONS_PATH`: app-managed session mapping file path.
- `BLX_NOTIFICATIONS_PATH`: app-managed unread counter file for agent completion hooks.
- `BLX_AGENT_CONTEXT_DIR`: workspace-local directory (`<workspace>/.blxcode/agent-context`) where the handoff feature exports images and writes the manifest. Hooks may inspect this path; injection is **always** explicit via the BLXCode Agent or the titlebar dropdown.
- `BLX_AGENT_CONTEXT_MANIFEST`: JSON manifest path (`<workspace>/.blxcode/agent-context/manifest.json`) listing the most recently exported images (id, label, mime, size, on-disk filename).

These values support session capture, notification hooks, and the terminal-agent context handoff feature.

## Center workbench tabs

Above the terminal grid, each workspace has a **tab strip** (VS Code–style):

| Tab | Behavior |
|-----|----------|
| **Terminals** | Pinned, non-closeable. Shows the terminal grid described above. |
| **Settings** | Opens the harness settings UI inline (command palette → **Open Settings**). One settings tab per workspace; reopening focuses the existing tab. |
| **File preview** | Opens when you click a **file** row in Project Files (not folders). Shows UTF-8 text up to **512 KiB**; binary or non-UTF-8 files show an error. Reuses an existing tab when you open the same path again. |

Switching tabs **hides** the terminal grid without unmounting it, so PTY sessions and xterm instances stay alive. Terminal focus and resize observers run only while the **Terminals** tab is active.

Tab state (`center_tabs`, `center_active_tab_id`) persists per workspace in the workbench snapshot.

## Sidebar

The left sidebar combines the workspace list with a resizable bottom panel for project tooling.

<p align="center">
  <img src="https://raw.githubusercontent.com/Bitslix/BLXCode/main/docs/images/sidebar-explorer-git.png" alt="Sidebar with Project Files tree and Git Commits graph" />
</p>

### Layout and resize

- **Sidebar width** — drag the right edge of the sidebar (default **260px**, persisted as `blxcode_sidebar_width_px_v1`).
- **Workspace list vs. bottom panel** — drag the horizontal handle between the workspace list and the combined Explorer/Git block (default **50%** of sidebar height, `blxcode_sidebar_panels_height_pct_v1`).
- **Project Files vs. Git** — drag the inner handle between Explorer and graph (`blxcode_sidebar_explorer_height_pct_v1`, clamped 15–85%).

### Workspace list

Each row shows:

- A **color dot** (`--workspace-color`) — unique per workspace; new workspaces rotate through **Settings → Workspace → Category colors** presets.
- An optional **terminal count** prefix (e.g. `2`) when the workspace has more than one terminal slot.
- The workspace **title** and a **×** close control.
- A **total unread** badge (when agent hooks report completions) tinted with the workspace color.

**Right-click** a row → **Edit workspace** to change the display name and color (preset swatches + hex picker). **Drag** rows to reorder workspaces. **Drop** a terminal slot (from the grid grip handle) onto a row to transfer or reorder terminals — see [Reorder and transfer](#reorder-and-transfer-drag--drop).

### Project Files (Explorer)

- Lazy file tree for the active workspace `cwd` (sandboxed under the workspace root).
- **Click a file** to open a **center preview tab** with the file contents (see [Center workbench tabs](#center-workbench-tabs)).
- **Refresh** toolbar action.
- **Show/hide hidden files** — eye toggle for dot-prefixed entries (`blxcode_sidebar_explorer_show_hidden_v1`, default off).
- Click a folder row to expand or collapse; chevron still works without double-toggling.

### Git Commits

- Swim-lane commit graph (up to 100 commits) when `.git` is present.
- Ref badges and author/time metadata.
- If `git` is not on `PATH`, the section stays visible with a hint instead of an empty graph.

Explorer and Git section open/collapsed state restores per workspace after reload.

## Workspace settings

**Settings** (center tab) → **Workspace**:

| Section | Purpose |
|---------|---------|
| **Paths & sandbox** | Default directory for new workspaces; agent sandbox root for file tools |
| **Embedded browser** | Default URL when opening the Browser tab |
| **Category colors** | Named color presets for Memory categories (sidebar dots, graph accents) |

One **Save** / **Discard** footer applies path and browser changes together. Category color edits save immediately when you change a swatch or label.

See [Settings](User-Settings).

## Terminal Agent Context Handoff

Each terminal cell exposes a share icon in its titlebar. The menu lists every live terminal in the workspace, a separator, and **Send to BLXCode Agent**.

<p align="center">
  <img src="https://raw.githubusercontent.com/Bitslix/BLXCode/main/docs/images/terminal-handoff.png" alt="Terminal titlebar handoff dropdown listing peer terminals" />
</p>

- **Pick a terminal** → BLXCode renders a Markdown context block and writes it into that terminal's PTY. The block can include workspace root, attached memory/plans/tasks, and image paths. Image bytes are exported to `<workspace>/.blxcode/agent-context/images/` with a JSON manifest; base64 is never written into the prompt.
- **Send to BLXCode Agent** → attaches workspace context (from a terminal: slot title + preview; from Memory: selected note or category).

The same menu is available from the Memory **Graph** note preview ([memory-graph-handoff.png](https://raw.githubusercontent.com/Bitslix/BLXCode/main/docs/images/memory-graph-handoff.png) in [Memory And Tasks](User-Memory-And-Tasks)).

**Feedback:** successful handoffs show a bottom-right toast (optional) and optional short sound. Configure under **BLXCode Settings** → **App** → **Notifications** — see [Keyboard Shortcuts](User-Keyboard-Shortcuts). Errors always show an error toast.

The BLXCode Agent can trigger handoff via `harness.send_agent_context` with optional `includeKinds`: `memory`, `plans`, `tasks`, `images` (default: all four). The rendered Markdown includes an **Attached plans / tasks** section when those kinds are included. See [Agent Providers](User-Agent-Providers).

## Session resume

With agent hooks installed, BLXCode records each terminal slot’s external agent session id in `sessions.json`. When you reopen a slot in the same workspace (same agent label and working directory), the launch command uses the provider’s resume syntax—for example `claude --resume <id>` or `codex resume <id>`—so you pick up where the CLI left off instead of starting a blank session.

Captured session titles appear on terminal chrome (for example **Test session setup**, **Just a test**, **sandbox**, **Chat Pal**), so a multi-slot grid gives you an at-a-glance overview of running agents across Claude, Codex, Cursor, and the rest of the fleet.

## Agent completion badges

When agent hooks are installed (Settings → App → Terminal hooks), each terminal CLI fires a **Stop** (or OpenCode `session.idle`) hook when a turn finishes. The hook increments an unread counter in `notifications.json`.

The workspace sidebar shows a **total unread** badge on each workspace row when any terminal in that workspace has pending completions. The badge uses the workspace’s **color**. Counts clear when you **focus** the corresponding terminal cell. A short beep plays when a task completes in a background workspace or unfocused terminal.

Re-run **Install agent hooks** after upgrading BLXCode so notify hooks stay registered alongside title and session-capture hooks.

<p align="center">
  <img src="https://raw.githubusercontent.com/Bitslix/BLXCode/main/docs/images/screenshot-2026-05-19_00-34-22.png" alt="BLXCode workspace with resumed agent sessions, terminal titles, and a workspace notification badge tinted with the workspace color" />
</p>

*Example: four resumed sessions in a 2×2 grid; the **Test** workspace shows **18** total unread completions (badge uses the workspace color).*

## Embedded Browser

BLXCode captures HTTP and HTTPS links from markdown, terminal integration events, and DOM clicks, then opens them in the embedded browser area.

On Windows and macOS, the backend can use native child webviews through Tauri unstable APIs. On Linux, BLXCode falls back to an iframe-based embedded surface because native child inset support is disabled.

Some websites block iframe embedding through `X-Frame-Options` or `Content-Security-Policy: frame-ancestors`. BLXCode probes these headers and can route around blocked embeds when possible.

## Persistence

Workbench state is saved through Tauri commands with a short debounce. BLXCode also performs a best-effort save when the window is closing.

Persisted state includes:

- Open workspaces.
- Active workspace.
- Recent workspaces.
- Sidebar and right-panel collapsed state.
- Right-panel width and active tab.
- Embedded browser tabs.
- Workspace terminal and pane layout (including slot order).
- Per-workspace center tab strip (Terminals, settings, file previews).
- Agent timeline and compose draft.

If a saved snapshot has an unsupported schema version, BLXCode ignores it and starts with defaults rather than crashing.

## See also

- [Memory And Tasks](User-Memory-And-Tasks) — memory panel and graph handoff
- [Plans](User-Plans) — plan files included in handoff
- [Keyboard Shortcuts](User-Keyboard-Shortcuts) — tmux/legacy chords and notification settings
- [Agent Providers](User-Agent-Providers) — `harness.send_agent_context`

