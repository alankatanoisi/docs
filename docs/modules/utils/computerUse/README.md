### `utils/computerUse`

CLI `ComputerExecutor` implementation. Wraps two native modules:
  - `@ant/computer-use-input` (Rust/enigo) — mouse, keyboard, frontmost app
  - `@ant/computer-use-swift` — SCContentFilter screenshots, NSWorkspace apps, TCC

**Path**: `utils` › `computerUse`

**Files**: 15  ·  **Exports**: 33  ·  **Lines**: 2176

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`appNames.ts`](#appNamests) | 197 | 1 | Filter and sanitize installed-app data for inclusion in the `request_access` |
| [`cleanup.ts`](#cleanupts) | 87 | 1 | — |
| [`common.ts`](#commonts) | 62 | 5 | — |
| [`computerUseLock.ts`](#computerUseLockts) | 216 | 6 | — |
| [`drainRunLoop.ts`](#drainRunLoopts) | 80 | 3 | — |
| [`escHotkey.ts`](#escHotkeyts) | 55 | 3 | — |
| [`executor.ts`](#executorts) | 659 | 2 | CLI `ComputerExecutor` implementation. Wraps two native modules: |
| [`gates.ts`](#gatests) | 73 | 3 | — |
| [`hostAdapter.ts`](#hostAdapterts) | 70 | 1 | — |
| [`inputLoader.ts`](#inputLoaderts) | 31 | 1 | — |
| [`mcpServer.ts`](#mcpServerts) | 107 | 2 | — |
| [`setup.ts`](#setupts) | 54 | 1 | — |
| [`swiftLoader.ts`](#swiftLoaderts) | 24 | 1 | — |
| [`toolRendering.tsx`](#toolRenderingtsx) | 125 | 1 | — |
| [`wrapper.tsx`](#wrappertsx) | 336 | 2 | The `.call()` override — thin adapter between `ToolUseContext` and |

### `appNames.ts`

Filter and sanitize installed-app data for inclusion in the `request_access`
tool description. Ported from Cowork's appNames.ts. Two
concerns: noise filtering (Spotlight returns every bundle on disk — XPC
helpers, daemons, input methods) and prompt-injection hardening (app names
are attacker-controlled; anyone can ship an app named anything).

Residual risk: short benign-char adversarial names ("grant all") can't be
filtered programmatically. The tool description's structural framing
("Available applications:") makes it clear these are app names, and the
downstream permission dialog requires explicit user approval — a bad name
can't auto-grant anything.
Minimal shape — matches what `listInstalledApps` returns.

**Lines**: 197  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `filterAppsForDescription` | function | Filter raw Spotlight results to user-facing apps, then sanitize. Always-keep |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstalledAppLike` | type |

---

### `cleanup.ts`

**Lines**: 87  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `cleanupComputerUseAfterTurn` | function | — |

---

### `common.ts`

**Lines**: 62  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `COMPUTER_USE_MCP_SERVER_NAME` | const | — |
| `CLI_HOST_BUNDLE_ID` | const | — |
| `getTerminalBundleId` | function | — |
| `CLI_CU_CAPABILITIES` | const | Static capabilities for macOS CLI. `hostBundleId` is not here — it's added |
| `isComputerUseMCPServer` | function | — |

---

### `computerUseLock.ts`

**Lines**: 216  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AcquireResult` | type | — |
| `CheckResult` | type | — |
| `checkComputerUseLock` | function | — |
| `isLockHeldLocally` | function | — |
| `tryAcquireComputerUseLock` | function | — |
| `releaseComputerUseLock` | function | Release the computer-use lock if the current session owns it. Returns |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ComputerUseLock` | type |
| `AcquireResult` | type |
| `CheckResult` | type |

---

### `drainRunLoop.ts`

**Lines**: 80  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `retainPump` | const | — |
| `releasePump` | const | — |
| `drainRunLoop` | function | Await `fn()` with the shared drain pump running. Safe to nest — multiple |

---

### `escHotkey.ts`

**Lines**: 55  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerEscHotkey` | function | — |
| `unregisterEscHotkey` | function | — |
| `notifyExpectedEscape` | function | — |

---

### `executor.ts`

CLI `ComputerExecutor` implementation. Wraps two native modules:
  - `@ant/computer-use-input` (Rust/enigo) — mouse, keyboard, frontmost app
  - `@ant/computer-use-swift` — SCContentFilter screenshots, NSWorkspace apps, TCC

Contract: `packages/desktop/computer-use-mcp/src/executor.ts` in the apps
repo. The reference impl is Cowork's `apps/desktop/src/main/nest-only/
computer-use/executor.ts` — see notable deviations under "CLI deltas" below.

── CLI deltas from Cowork ─────────────────────────────────────────────────

No `withClickThrough`. Cowork wraps every mouse op in
  `BrowserWindow.setIgnoreMouseEvents(true)` so clicks fall through the
  overlay. We're a terminal — no window — so the click-through bracket is
  a no-op. The sentinel `CLI_HOST_BUNDLE_ID` never matches frontmost.

Terminal as surrogate host. `getTerminalBundleId()` detects the emulator
  we're running inside. It's passed as `hostBundleId` to `prepareDisplay`/
  `resolvePrepareCapture` so the Swift side exempts it from hide AND skips
  it in the activate z-order walk (so the terminal being frontmost doesn't
  eat clicks meant for the target app). Also stripped from `allowedBundleIds`
  via `withoutTerminal()` so screenshots don't capture it (Swift 0.2.1's
  captureExcluding takes an allow-list despite the name — apps#30355).
  `capabilities.hostBundleId` stays as the sentinel — the package's
  frontmost gate uses that, and the terminal being frontmost is fine.

Clipboard via `pbcopy`/`pbpaste`. No Electron `clipboard` module.

**Lines**: 659  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createCliExecutor` | function | — |
| `unhideComputerUseApps` | function | Module-level export (not on the executor object) — called at turn-end from |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Input` | type |

---

### `gates.ts`

**Lines**: 73  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getChicagoEnabled` | function | — |
| `getChicagoSubGates` | function | — |
| `getChicagoCoordinateMode` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ChicagoConfig` | type |

---

### `hostAdapter.ts`

**Lines**: 70  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getComputerUseHostAdapter` | function | — |

---

### `inputLoader.ts`

**Lines**: 31  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `requireComputerUseInput` | function | — |

---

### `mcpServer.ts`

**Lines**: 107  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createComputerUseMcpServerForCli` | function | — |
| `runComputerUseMcpServer` | function | Subprocess entrypoint for `--computer-use-mcp`. Mirror of |

---

### `setup.ts`

**Lines**: 54  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setupComputerUseMCP` | function | — |

---

### `swiftLoader.ts`

**Lines**: 24  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `requireComputerUseSwift` | function | — |

---

### `toolRendering.tsx`

**Lines**: 125  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getComputerUseMCPRenderingOverrides` | function | Rendering overrides for `mcp__computer-use__*` tools. Spread into the MCP |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CuToolInput` | type |

---

### `wrapper.tsx`

The `.call()` override — thin adapter between `ToolUseContext` and
`bindSessionContext`. Spread into the MCP tool object in `client.ts`
(same pattern as Chrome's rendering overrides, plus `.call()`).

The wrapper-closure logic (build overrides fresh, lock gate, permission
merge, screenshot stash) lives in `@ant/computer-use-mcp`'s
`bindSessionContext`. This file binds it once per process,
caches the dispatcher, and updates a per-call ref for the pieces of
`ToolUseContext` that vary per-call (`abortController`, `setToolJSX`,
`sendOSNotification`). AppState accessors are read through the ref too —
they're likely stable but we don't depend on that.

External callers reach this via the lazy require thunk in `client.ts`, gated
on `feature('CHICAGO_MCP')`. Runtime enablement is controlled by the
GrowthBook gate `tengu_malort_pedway` (see gates.ts).

**Lines**: 336  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildSessionContext` | function | — |
| `getComputerUseMCPToolOverrides` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CallOverride` | type |
| `Binding` | type |
| `ComputerUseMCPToolOverrides` | type |

---

