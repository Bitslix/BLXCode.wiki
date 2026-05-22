# Architecture

BLXCode is a local-first Tauri desktop app with a Leptos/WASM frontend and a Rust backend. The frontend owns UI state and rendering. The backend owns native capabilities such as PTYs, filesystem access, app config storage, keyring access, browser host integration, provider HTTP calls, memory, and tasks.

## High-Level Flow

```text
Leptos UI
  -> tauri_bridge.rs invoke wrappers
  -> Tauri commands registered in src-tauri/src/lib.rs
  -> Backend modules and managed state
  -> Serialized responses/events back to the UI
```

## Frontend Entry Points

- `src/main.rs`: mounts the Leptos app.
- `src/app.rs`: sets up i18n, **ThemeService**, EULA gating, boot phase, and renders `WorkbenchShell`.
- `src/boot_loading.rs`: phased boot loading screen until workbench hydration completes.
- `src/workbench/mod.rs`: workbench context, state hydration, auto-save, embedded browser event handling.
- `src/workbench/state.rs`: workspace state, snapshots, workspace creation draft, layout and browser state, **center tab strip**, terminal slot reorder/transfer.
- `src/workbench/terminal_slot_dnd/`: terminal slot drag-and-drop (grid reorder + sidebar transfer); MIME `application/x-blxcode-terminal-slot`.
- `src/workbench/workspace_panel.rs`: terminal grid, center tabs, file preview tabs.
- `src/tauri_bridge.rs`: typed wrappers around Tauri `invoke()` calls.
- `src/agent_wire.rs`: frontend mirror of backend agent protocol types.

## Backend Entry Points

- `src-tauri/src/main.rs`: thin binary entry point.
- `src-tauri/src/lib.rs`: Tauri builder, managed state, plugin setup, command registration.
- `src-tauri/src/commands.rs`: general app commands, agent command shims, browser commands, directory picker helpers, PTY command wrappers, and git helpers.
- `src-tauri/src/workbench_state.rs`: persisted workbench snapshot/session storage.
- `src-tauri/src/pty_host.rs`: terminal session lifecycle and PTY IO.
- `src-tauri/src/browser_host.rs`: native or iframe browser embedding support.
- `src-tauri/src/voice/`: microphone recording, voice settings, STT, TTS, and voice catalog.

## Agent Subsystem

The agent subsystem lives under `src-tauri/src/agent/`. See [Agent Harness](Developer-Agent-Harness) for Better Harness; [Subagents](Developer-Subagents) for coordinated parallel runs.

### Core runtime

- `state.rs`: shared event queue, busy/cancel flags, provider environment status, and conversation state.
- `protocol.rs`: `UserTurn` and `AgentEvent` types (including subagent events).
- `session_orchestrator.rs`: loads provider settings/key, `note_workspace_change`, dispatches the turn.
- `openrouter.rs` / `anthropic.rs`: streaming tool-call loops via `tool_dispatch.rs`; emit per-round `TurnUsage` with token/cost metrics.
- `pricing.rs`: local USD cost resolution when providers omit native cost (OpenRouter uses `usage.cost` when present).
- `tools.rs`: full tool registry and sandboxed `execute_server_tool` (includes client tool `harness.ask_user`).
- `system_prompt.rs`: slim shared prompt (checklist + tool name index; docs in core skills).

### Harness extensions

- `harness_skills/*.md`: eleven embedded core skill documents.
- `tool_groups.rs` / `tool_dispatch.rs`: filtered catalogs for coordinator vs subagents.
- `environment.rs`, `shell_exec.rs`, `git_agent.rs`, `workspace_agent.rs`: server tools.
- `web_settings.rs`, `web_tools.rs`, `web_commands.rs`: Tavily/Brave keys and search.
- `subagents.rs`, `subagent_runner.rs`, `subagent_prompts.rs`: parallel subagent runs — [Subagents](Developer-Subagents).

The frontend submits turns through `agent_submit_turn` and polls `agent_poll_events`. Subagent timeline updates are debounced 50 ms ([Subagents](Developer-Subagents)). Tool results that need client execution are returned through `agent_submit_tool_result`.

Voice-originated turns set `voice_input=true`. After the provider turn finishes, the session orchestrator can synthesize the final assistant text and emit `AgentEvent::VoiceReady` for frontend playback.

When `UserTurn.image_generate` is true, the orchestrator takes an early exit: calls `src-tauri/src/image/generate.rs`, saves to `<workspace>/.blxcode/generated/`, emits `AgentEvent::ImageGenerated`, and skips the tool loop. Image settings live in the `image` envelope of `agent_provider_settings.json` (`src-tauri/src/image/settings.rs`).

```mermaid
sequenceDiagram
  participant UI as AgentPanel
  participant IPC as Tauri
  participant Orch as session_orchestrator
  participant API as Provider

  UI->>IPC: agent_submit_turn
  IPC->>Orch: dispatch_user_turn
  alt image_generate
    Orch->>API: image API
    Orch-->>UI: ImageGenerated + Done
  else chat turn
    Orch->>API: stream + tools
    loop poll
      UI->>IPC: agent_poll_events
      IPC-->>UI: AgentEvent stream
    end
  end
```

Client-only tools (context attach, plan context, image context list, **`harness.ask_user`**) execute in the frontend; results return via `agent_submit_tool_result`. Ask-user rows render as `TimelineItem::AskUser` in `ask_user_card/` and persist only answered/cancelled states across reload.

Per-turn usage metrics render in `agent_panel/turn_metrics_bar/`; session totals in the chat header `SessionCostChip`. A monotonic `turn_generation` counter drops stale events after **Reset conversation**.

## Voice Subsystem

The voice subsystem lives under `src-tauri/src/voice/` with frontend support in `src/workbench/agent_panel/voice_orb/` and `src/workbench/harness_voice_pane/`.

It captures microphone audio with `cpal`, writes temporary mono WAV files with `hound`, sends STT requests to OpenAI or OpenRouter, and sends TTS requests to OpenAI. Voice settings are persisted as a `voice` sub-object inside `agent_provider_settings.json` and reuse the existing provider keyring entries.

See [Voice Architecture](Developer-Voice) for the detailed flow.

## Workbench State

Workbench snapshots are serialized from frontend state and saved through backend commands. The snapshot version is defined by `WORKBENCH_SNAPSHOT_VERSION` in `src/workbench/state.rs`.

The state model includes workspaces (with per-row **color**), active workspace ID, recent workspaces, sidebar/right-panel layout, browser tabs, agent timeline, terminal pane layout, and **center workbench tabs** (`center_tabs`, `center_active_tab_id`).

### Center tabs and file preview

The workspace pane hosts a tab strip above the terminal grid. The pinned **Terminals** tab keeps PTY/xterm instances mounted but hidden when other tabs are active. Dynamic tabs include **Settings** (`SettingsDock`) and **file preview** tabs opened from the sidebar explorer.

File reads use Tauri command `read_workspace_text_file` (`fs_entries.rs`): sandboxed under the workspace root, UTF-8 only, capped at 512 KiB. Frontend: `TextFilePreview` + `tauri_bridge::read_workspace_text_file`.

### Terminal slot drag and drop

`terminal_slot_dnd/` coordinates grid reorder (insert semantics) and cross-workspace transfer via sidebar drop targets. `WorkbenchService::transfer_terminal_slot` preserves live PTYs (`pty_preserve_on_unmount` / `attach_existing_pty` in `terminal_cell.rs`). Session resume keys and unread notification prefixes migrate asynchronously via `workbench_extract_sessions_prefix`, `workbench_merge_sessions_workspace`, and **`workbench_rewrite_notifications_prefix`**.

## Memory And Tasks

Memory lives in `src-tauri/src/memory.rs` and `src-tauri/src/agents_layout.rs`. Notes are stored under `<workspace>/.agents/memory/` and learnings under `<workspace>/.agents/learnings/` (API paths `learnings/…`). Legacy `.blxcode/memory/` is migrated on workspace bootstrap via `workspace_ensure_agents`.

```mermaid
flowchart LR
  subgraph frontend [Frontend]
    Panel[MemoryPanel]
    PlansPanel[PlansPanel]
    Bridge[tauri_bridge.rs]
  end
  subgraph backend [Backend]
    Ensure[workspace_ensure_agents]
    MemCmd[memory_* commands]
    PlanCmd[plan_* commands]
    Layout[agents_layout.rs]
    MemMod[memory.rs]
    PlansMod[plans.rs]
  end
  subgraph storage [Workspace]
    MemDir[".agents/memory"]
    LearnDir[".agents/learnings"]
    PlansDir[".agents/plans"]
    Legacy[".blxcode/memory"]
    TasksJson[".blxcode/tasks"]
  end
  Panel --> Bridge
  PlansPanel --> Bridge
  Bridge --> Ensure
  Bridge --> MemCmd
  Bridge --> PlanCmd
  Ensure --> Layout
  MemCmd --> MemMod
  PlanCmd --> PlansMod
  Layout --> MemDir
  Layout --> LearnDir
  Layout --> PlansDir
  Layout -.->|migrate if empty| Legacy
  MemMod --> MemDir
  MemMod --> LearnDir
  PlansMod --> PlansDir
  PlansMod --> TasksJson
```

Tasks live in `src-tauri/src/tasks.rs` and store JSON under `<workspace>/.blxcode/tasks/index.json`. `plan_load` replaces tasks matching a plan path; `tasks_update` can write status markers back into plan Markdown.

```mermaid
flowchart LR
  PlanMd["plan.md ## Tasks"]
  PlanLoad[plan_load]
  TasksMod[tasks.rs]
  TaskUpdate[tasks_update]
  PlanMd --> PlanLoad
  PlanLoad --> TasksMod
  TasksMod --> TaskUpdate
  TaskUpdate --> PlanMd
```

## Plans

`src-tauri/src/plans.rs` parses and writes the canonical `## Tasks` / `## Todos` section. `PLANS.md` is protected. Path traversal is rejected relative to the plans root.

## Skills And Rules

`src-tauri/src/skills_rules/` implements list/read/write, enable flags in `index.json`, and install staging (`git`, `npm`, local). **Core skills** are embedded via `CORE_SKILLS` in `store.rs` (`SkillSourceKind::Core`) and merged into `skills_list` on every workspace. `skills_rules_bootstrap` runs on workspace open via `workspace_ensure_agents` / layout helpers.

## Sidebar Explorer And Git Graph

- `src-tauri/src/fs_entries.rs` — `list_path_entries` (sandboxed directory listing for the explorer tree) and **`read_workspace_text_file`** (UTF-8 preview, 512 KiB cap).
- `src-tauri/src/git_graph.rs` — `git_is_repository`, `git_commit_graph` (lane layout, unit-tested).

Frontend: `src/workbench/sidebar_view_section/`, explorer and graph panels in the workbench sidebar.

## Terminal Context Handoff

- Frontend: `src/workbench/agent_context_handoff.rs` — `render_agent_context_block`, `HandoffMenu`, `perform_handoff` (single renderer for tool and UI).
- Backend: `agent_export_context_images` writes `<workspace>/.blxcode/agent-context/images/` plus manifest JSON.
- PTY env: `BLX_AGENT_CONTEXT_DIR`, `BLX_AGENT_CONTEXT_MANIFEST`.

```mermaid
flowchart LR
  UI[HandoffMenu]
  Bridge[tauri_bridge]
  Export[agent_export_context_images]
  Render[render_agent_context_block]
  Pty[pty_write]
  UI --> Bridge
  Bridge --> Export
  Bridge --> Render
  Export --> Render
  Render --> Pty
```

Both memory and plan modules validate workspace paths and sandbox file operations to workspace-local directories.

## Browser Embedding

The browser host supports native child webviews on platforms where Tauri's unstable child-webview API works well. Linux currently uses iframe fallback. The frontend stores the detected embedding kind in `BrowserEmbedSurface`.

## Internationalization

The i18n service lives under `src/i18n/` and `src/service/`. Locale tables are Rust source files, while EULA source content is Markdown under `content/eula/`.

## Theming

Themes are frontend-only. `ThemeService` (`src/workbench/theme_service.rs`) sets `html[data-theme]` from `themes/tokens.css` and persists to `localStorage`. The Appearance settings pane reads the catalog from `src/theme/catalog.rs`. JavaScript subsystems (xterm, 3D memory graph) listen for `blxcode-theme-changed` and read computed CSS variables.

See [Themes](Developer-Themes) and [Theme exceptions](https://github.com/Bitslix/BLXCode/blob/main/docs/THEME_EXCEPTIONS.md).

## App updates

Tauri v2 updater + process plugins poll signed GitHub Releases metadata (`latest.json`). Backend commands: `app_version`, `updater_check`, `updater_install_start`, `updater_poll_progress`, `app_relaunch`. Frontend: `UpdateService`, startup banner, themed install dialog; Settings → App exposes auto-check and manual check. Linux `.deb`/`.rpm` remain manual downloads; macOS/Windows install signed updater artifacts when published.

## API keys

Centralized secrets live in `src-tauri/src/api_keys.rs` with Tauri commands `api_keys_status` and `api_keys_apply`. Keys use the OS keyring (`BLXCode` service accounts) with `BLX_*` env fallback; resolve order is keyring-first. Settings UI: `src/workbench/api_keys_pane/`.

## Boundaries To Preserve

- UI code should not perform native filesystem or keyring operations directly.
- Backend modules should not depend on Leptos signals or DOM concepts.
- `src-tauri/src/lib.rs` should register and wire modules, not accumulate feature implementation.
- Shared protocol types should be mirrored intentionally, as with `agent_wire.rs` and `agent/protocol.rs`.
