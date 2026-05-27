# Bootstrap Process

How Claude Code starts: from `process.argv` to the REPL prompt. The startup is heavily optimized — MDM reads, keychain prefetch, MCP configs, and API preconnections all run in parallel.

---

## Phase 0: Module Evaluation (import time)

When Bun evaluates `main.tsx`, side-effect imports fire immediately:

```
profileCheckpoint('main_tsx_entry')     → Start benchmark timer
startMdmRawRead()                       → Fork plutil/reg.exe subprocess (MDM config)
startKeychainPrefetch()                 → Fork macOS keychain reads (OAuth + API key)
  ↓ (all three run in parallel with remaining imports)
~135ms of module evaluation (Commander, React, Ink, chalk, lodash, etc.)
```

These are critical for startup performance:
- **MDM subprocesses**: Windows `reg query` or macOS `plutil` for enterprise-managed settings — slow I/O, so they run in parallel
- **Keychain prefetch**: macOS keychain reads are ~65ms sequential, so they're fired in parallel
- **`feature()` from `bun:bundle`**: Dead-code elimination gates — modules behind disabled features are never evaluated

---

## Phase 1: `init()` — One-Time Initialization (`entrypoints/init.ts`)

Called as `Commander.preAction` hook (before any command handler). Memoized — runs only once per process.

```
init()
├── enableConfigs()                              → Validate & load settings.json
├── applySafeConfigEnvironmentVariables()        → Safe env vars (before trust dialog)
├── applyExtraCACertsFromConfig()                → NODE_EXTRA_CA_CERTS (before first TLS)
├── setupGracefulShutdown()                      → SIGINT/SIGTERM handlers
├── populateOAuthAccountInfoIfNeeded()            → Async OAuth account population
├── configureGlobalMTLS()                        → mTLS client certificates
├── configureGlobalAgents()                      → Proxy agents (HTTP_PROXY/HTTPS_PROXY)
├── setShellIfWindows()                          → Windows shell detection
├── initJetBrainsDetection()                     → JetBrains IDE detection
├── preconnectAnthropicApi()                     → Warm TLS connection to api.anthropic.com
├── ensureScratchpadDir()                        → Create scratchpad directory
├── initializePolicyLimitsLoadingPromise()       → Start loading enterprise policy limits
├── initializeRemoteManagedSettingsLoadingPromise() → Start loading remote settings
├── recordFirstStartTime()                       → First-run timestamp
└── registerCleanup(shutdownLspServerManager)    → LSP cleanup on exit
```

**Deferred until after trust dialog** (`initializeTelemetryAfterTrust()`):
```
├── Initialize OpenTelemetry (gRPC exporters lazy-loaded)
├── GrowthBook / Statsig feature flag initialization
├── First-party event logging setup
└── Meter/profiler setup
```

The trust dialog gate is important: analytics/telemetry must not run before the user accepts terms.

---

## Phase 2: `run()` — Commander Action Handler (`main.tsx`)

After `init()` completes, the Commander action handler executes:

### 2a. Validation & Setup
```
validateForceLoginOrg()              → Check org membership if --force-login
applyMCPConfigOverride()             → Apply --mcp-config CLI overrides
runMigrations()                      → Run data migrations (settings format upgrades)
loadRemoteManagedSettings()          → Fetch remote enterprise settings
```

### 2b. Tool Assembly
```
initializeToolPermissionContext()    → Load permission rules from disk
getTools()                           → Assemble tool list:
  ├── Base tools (tools/ directory, 37 tools)
  ├── MCP tools (services/mcp/client.ts)
  └── Plugin tools (plugins/bundled/)
```

### 2c. Session Setup
```
setup(cwd, permissionMode, ...)      → setup.ts:
├── setCwd() → resolve project root
├── Capture hooks config snapshot
├── Check remote managed settings eligibility
├── Handle --worktree creation (git worktree + optional tmux)
├── Initialize file-change watcher (for hooks)
├── Load plugins (initBuiltinPlugins)
├── Load skills (initBundledSkills)
├── Fire tengu_started telemetry event
└── Validate bypass-permissions safety
```

### 2d. Command & Agent Assembly
```
getCommands()                        → Assemble commands from 6+ sources
getAgentDefinitionsWithOverrides()   → Load agent definitions
```

### 2e. Mode Dispatch
```
if (--init-only):
  run setup hooks, exit

if (--print / SDK mode):
  cli/print.ts → StructuredIO → SDK stream-json → QueryEngine

if (interactive):
  createRoot()                       → Ink terminal root
  showSetupScreens()                 → Trust dialog, OAuth, onboarding dialogs
  createStore(initialAppState)       → Build immutable AppState atom
  launchRepl(root, App, REPL)        → Mount React component tree
```

---

## Phase 3: Interactive Mode — `launchRepl()` (`replLauncher.tsx`)

Mounts the full React component tree into Ink's custom terminal reconciler.

```
launchRepl(root, App, REPL)
├── <App>                         → Top-level component
│   ├── useMergedTools()           → Tools from all sources
│   ├── useMergedCommands()        → Commands from all sources
│   ├── useMergedClients()         → MCP server connections
│   ├── useReplBridge()            → Remote bridge handle
│   ├── useSwarmInitialization()   → Team context setup
│   ├── useCanUseTool()            → Permission gating
│   └── <REPL>                     → Main REPL UI
│       ├── <PromptInput>          → User input area
│       ├── <MessageHistory>       → Conversation scrollback
│       ├── <StatusLine>           → Model, mode, cost display
│       └── <PermissionDialogs>    → Ask/allow dialogs
└── root.waitUntilExit()           → Block until user exits
```

---

## Special Startup Paths

### `--continue` / `--resume`
Skips `showSetupScreens()`. Loads previous session state from disk. Reconstructs `AppState` from serialized transcript. Connects to existing tasks.

### `--print` (Headless / SDK Mode)
Skips React rendering entirely. Uses `cli/print.ts` — a pure data pipeline:
```
Input prompt → QueryEngine → Anthropic API → tool_use blocks → Tool.call() → structured JSON stdout
```

### `cc://` URL (Direct Connect)
Parses URL for session ID + endpoint. Connects directly via WebSocket bridge. Bypasses CLI flag parsing.

### `claude assistant` (KAIROS feature)
Loads assistant module via dead-code gated `require()`. Shows system tray / background process UI. Integrates with OS-level accessibility APIs.

### `claude ssh`
SSH session mode. Parses SSH connection info, sets up remote transport.

---

## Performance Checkpoints

The startup profiler (`utils/startupProfiler.ts`) records checkpoints throughout:

| Checkpoint | What just happened |
|------------|-------------------|
| `main_tsx_entry` | Module evaluation started |
| `init_function_start` | `init()` called |
| `init_configs_enabled` | Config validated & loaded |
| `init_env_vars_applied` | Environment variables set |
| `init_shutdown_registered` | Graceful shutdown handlers installed |
| `init_mtls_configured` | mTLS certs loaded |
| `init_api_preconnected` | TLS connection to Anthropic warmed |
| `init_telemetry_setup` | Telemetry initialized (post-trust) |
| `setup_tmux_created` | (if applicable) tmux session ready |
| `setup_worktree_created` | (if applicable) git worktree ready |
| `first_render` | First Ink render complete |
| `repl_interactive` | REPL accepting input |

To view startup performance: set `CLAUDE_CODE_STARTUP_PROFILE=1`.
