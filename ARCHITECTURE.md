# Claude Code — Architecture Overview

This document describes the layered architecture of Claude Code, Anthropic's interactive CLI-based AI coding agent. The codebase is ~512K lines of TypeScript across ~1,900 files in ~300 directories, running on the Bun runtime.

---

## Layered Architecture

```
┌─────────────────────────────────────────────────────┐
│                 Entry Point (main.tsx)               │
│   Commander CLI parser, mode dispatch, lifecycle     │
├─────────────────────────────────────────────────────┤
│  Bootstrap (entrypoints/init.ts, setup.ts)          │
│  Config, env, OAuth, mTLS, proxy, telemetry         │
├─────────────────────────────────────────────────────┤
│  Coordinator Layer (coordinator/)                   │
│  Multi-agent orchestration mode                      │
├─────────────────────────────────────────────────────┤
│  Context Assembly (context.ts, context/)             │
│  System context (git), user context (CLAUDE.md),     │
│  memory files                                        │
├─────────────────────────────────────────────────────┤
│  State Management (state/)                           │
│  Single immutable AppState atom with subscriptions   │
├──────────┬──────────┬──────────┬────────────────────┤
│  Tools   │ Commands │ Skills   │ Plugins & Hooks    │
│ (tools/) │(commands/)│(skills/)│ (plugins/, hooks/) │
├──────────┴──────────┴──────────┴────────────────────┤
│               Services (services/)                   │
│  API client, MCP, Analytics, OAuth, LSP, Compact,   │
│  Policy Limits, Settings Sync, Team Memory           │
├─────────────────────────────────────────────────────┤
│         Terminal Rendering (ink/, ink.ts)            │
│  Custom React reconciler for TTY output              │
├─────────────────────────────────────────────────────┤
│        CLI Transport (cli/)                          │
│  Headless mode (--print/SDK), remote sessions,       │
│  structured JSON streaming                           │
├─────────────────────────────────────────────────────┤
│        Bridge Layer (bridge/)                        │
│  Remote session ingress from claude.ai web/mobile    │
└─────────────────────────────────────────────────────┘
```

---

## Application Lifecycle

### 1. Module Evaluation (import time)
- `profileCheckpoint('main_tsx_entry')` — benchmarking starts immediately
- `startMdmRawRead()` — MDM (enterprise management) config read starts in subprocess
- `startKeychainPrefetch()` — macOS keychain reads fire in parallel
- Heavy imports (~135ms of module initialization) proceed concurrently

### 2. `main()` — Entry Point
Parses CLI args via Commander. Detects special modes:
- `cc://` URLs (direct connect)
- `claude assistant` subcommand
- `claude ssh` subcommand
- Interactive vs non-interactive (`--print`/SDK mode)
- Calls `run()` with parsed options

### 3. `run()` — Core Setup (Commander action handler)
```
preAction hook:
  ├── init() — config, env vars, mTLS, proxy, telemetry, preconnect APIs
  ├── Load remote managed settings
  └── Run data migrations

Action handler:
  ├── validateForceLoginOrg()
  ├── initializeToolPermissionContext()
  ├── getTools() — assemble all tools (base + MCP + plugins)
  ├── setup() — CWD, worktree, hooks snapshot, plugin/skill loading
  ├── getCommands() — all slash commands from 6 sources
  ├── getAgentDefinitionsWithOverrides()
  └── resolve model/thinking/advisor settings

Branch on mode:
  ├── --init-only → run setup hooks, exit
  ├── --print (headless) → cli/print.ts → StructuredIO → SDK stream-json
  └── Interactive:
      ├── createRoot() — Ink terminal root
      ├── showSetupScreens() — trust dialog, OAuth, onboarding
      ├── createStore(initialState) — AppState atom
      └── launchRepl(root, App, REPL) — mount React component tree
```

### 4. REPL Loop (interactive mode)
```
User submits prompt:
  → processUserInput() → handlePromptSubmit()
  → hooks (PreToolUse, etc.)
  → query.ts / QueryEngine.ts → services/api/claude.ts
  → Anthropic API → streaming response → tool_use blocks
  → toolExecution.ts → Tool.call() → ToolResult
  → renderToolUseMessage / renderToolResultMessage
  → Repeat until model stops
```

---

## Major Subsystems

### `cli/` — CLI Transport Layer
Handles non-interactive mode (`--print` / SDK mode), structured JSON streaming output, remote session I/O. Contains transports for WebSocket, SSE, and hybrid (SSE + WS) connections. The `print.ts` file (5,594 lines) is the headless execution engine.

### `bridge/` — Remote Session Bridge
Enables session ingress from claude.ai web and mobile clients. Manages bridge environments, WebSocket connections, hybrid transport, message relay (inbound/outbound), trusted-device enrollment, and capacity waking. The bridge is the mechanism by which remote users control a local Claude Code session.

### `coordinator/` — Multi-Agent Orchestration
Orchestrates multi-agent task execution. The "coordinator" receives user instructions, spawns async workers via `AgentTool`, synthesizes results, and relays to the user. Workers use a restricted tool set (Bash, Read, Edit, or full async-agent defaults).

### `context.ts` + `context/` — Context Assembly
Assembles data sent to the model at the start of each conversation turn:
- **System context**: git status, git log, git branch, working directory info
- **User context**: CLAUDE.md files (project-level instructions), memory files
- **React contexts**: Shared UI state (notifications, modals, overlays, message queue, stats, mailboxes)

### `state/` — State Management
A minimal immutable state store (`Store<T>`) with `getState()`, `setState(updater)`, and `subscribe()`. The `AppState` type is the single source of truth (~450 fields) covering: settings, model config, tools, MCP clients, plugins, agents, tasks, notifications, team/swarm context, bridge state, computer-use state, and more.

### `services/` — Service Layer (20 subdirectories)
- **`api/`**: Anthropic API client, error handling, retries, token estimation
- **`mcp/`**: Model Context Protocol — server configs, client connections, channel permissions
- **`analytics/`**: Statsig/GrowthBook feature flags, event logging
- **`compact/`**: Context compaction (auto-compact, micro-compact)
- **`oauth/`**: OAuth client for claude.ai authentication
- **`lsp/`**: LSP server management for IDE-like diagnostics
- **`plugins/`**: Plugin CLI commands and lifecycle
- **`policyLimits/`**, **`remoteManagedSettings/`**: Enterprise policy enforcement
- **`SessionMemory/`**, **`teamMemorySync/`**: Memory management
- **`tools/`**: Tool orchestration (execution, hooks, streaming)

### `tools/` — Agent Tools (37 tools)
Each tool is a self-contained directory implementing the `Tool` interface. Key tools:
- **BashTool**: Shell command execution
- **FileReadTool**, **FileEditTool**, **FileWriteTool**: File I/O
- **GrepTool**, **GlobTool**: Search
- **AgentTool**: Spawn sub-agents for parallel work
- **MCPTool**: MCP-provided external tools
- **SkillTool**: Invoke skills/slash commands
- **WebFetchTool**, **WebSearchTool**: Web access
- **TaskCreateTool** through **TaskStopTool**: Async task lifecycle
- **TeamCreateTool**, **TeamDeleteTool**: Multi-agent swarm management
- **SyntheticOutputTool**: Structured JSON output validation

### `commands/` — Slash Commands (84 commands)
Each command is a directory with an `index.ts` barrel export. Three types:
- **PromptCommand**: Expands to content blocks sent to the model (skills)
- **LocalCommand**: Synchronous text output
- **LocalJSXCommand**: Returns React nodes (full TUI dialogs)

### `hooks/` — React Hooks for the TUI (105 files)
React-style hooks for the Ink-based terminal UI (NOT the plugin hook system). Includes tool/command merging, input handling, session transport management, permission checking, and swarm initialization.

### `plugins/` + `skills/` — Extensibility
- **Plugins**: Ship with the CLI, loaded from `.claude/plugins/` directories
- **Skills**: Prompt templates that expand into model instructions
- Both are loaded at startup and merged into tools/commands

### `ink/` + `ink.ts` — Terminal Rendering
A custom React reconciler for terminal output. Includes: DOM abstraction, layout engine (Yoga), focus management, event system, ANSI handling, text measurement, line-wrapping. All UI is rendered through this layer.

### `utils/` — Cross-cutting Utilities (565 files, 30+ subdirectories)
The largest module. Key subdirectories:
- **`bash/`**: Shell execution primitives
- **`permissions/`**: Permission modes, rules, denial tracking
- **`plugins/`**: Plugin loading and lifecycle (44 files)
- **`settings/`**: Settings file management, MDM enterprise config
- **`model/`**: Model selection, cost tracking
- **`swarm/`**: Multi-agent swarm backends
- **`git/`**, **`github/`**: Git/GitHub integration
- **`sandbox/`**: Execution sandboxing
- **`telemetry/`**: OpenTelemetry instrumentation
- **`mcp/`**: MCP utilities
- **`shell/`**: Shell integration
- **`hooks/`**: Plugin hook execution engine
- **`teleport/`**: Remote session migration
- **`computerUse/`**: Computer use utilities
- **`memory/`**: Memory/CLAUDE.md management

---

## Data Flow Diagrams

### Tool Invocation Flow
```
Model responds with tool_use block
  → toolExecution.ts
  → Tool.checkPermissions(input, context) → PermissionResult
  → (if allowed) Tool.call(input, context, canUseTool) → ToolResult
  → ToolResult rendered in terminal
  → ToolResult sent back to model as tool_result block
```

### Remote Session Flow (Bridge)
```
claude.ai web/mobile
  → WebSocket to Anthropic servers
  → Bridge API (bridgeApi.ts)
  → ReplBridge (replBridge.ts)
  → Message relay to local REPL
  → REPL processes prompt, runs tools
  → Results relayed back through bridge
  → Rendered on claude.ai
```

### Permission Flow
```
Tool invocation
  → Tool.checkPermissions()
  → PermissionContext.getDecision()
  → Check permission mode (default/acceptEdits/plan/bypass)
  → Check global rules (settings.json)
  → Check project rules (.claude/settings.json, SECURITY.md)
  → Check workspace trust
  → Return Allow / Ask / Deny
  → (if Ask) Render permission dialog → user decision
```

---

## Key Files

| File | Lines | Purpose |
|------|-------|---------|
| `main.tsx` | 4,684 | Entry point, CLI parsing, app lifecycle |
| `setup.ts` | 477 | Session/project setup |
| `entrypoints/init.ts` | 340 | One-time initialization (config, env, telemetry) |
| `commands.ts` | 754 | Central command registry |
| `Tool.ts` | 792 | Tool interface definition |
| `Task.ts` | 125 | Task type definitions and lifecycle |
| `context.ts` | — | System/user context assembly |
| `state/AppStateStore.ts` | 569 | AppState type and default state |
| `cli/print.ts` | 5,594 | Headless execution engine |
| `bridge/replBridge.ts` | 2,407 | Remote session bridge core |
| `ink.ts` | — | Terminal renderer instance |
| `query.ts` | — | API query client |
| `QueryEngine.ts` | — | Agentic query loop |

---

## Import Architecture Notes

- **`src/` path alias**: Internal imports use `src/` prefix (e.g., `import { ... } from 'src/services/analytics/index.js'`)
- **`bun:bundle`**: Uses `import { feature } from 'bun:bundle'` for dead-code elimination of feature-gated modules
- **Require-based lazy loading**: Circular dependencies are broken with `require()` inside functions (see `main.tsx` lines 69-81)
- **Dynamic imports**: Heavy modules (telemetry, React dialogs) are `import()`ed lazily
- **Barrel files**: 103 `index.ts`/`index.js` files serve as public API boundaries
