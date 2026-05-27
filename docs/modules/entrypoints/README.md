## `entrypoints`

Main entrypoint for Claude Code Agent SDK types.

**Path**: `entrypoints`

**Files**: 5  ·  **Exports**: 35  ·  **Lines**: 1442

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`agentSdkTypes.ts`](#agentSdkTypests) | 444 | 25 | Main entrypoint for Claude Code Agent SDK types. |
| [`cli.tsx`](#clitsx) | 303 | 0 | — |
| [`init.ts`](#initts) | 341 | 2 | — |
| [`mcp.ts`](#mcpts) | 197 | 1 | — |
| [`sandboxTypes.ts`](#sandboxTypests) | 157 | 7 | Sandbox types for the Claude Code Agent SDK |

### Subdirectories

- [`sdk/`](sdk/README.md) — 3 files

### `agentSdkTypes.ts`

Main entrypoint for Claude Code Agent SDK types.

This file re-exports the public SDK API from:
- sdk/coreTypes.ts - Common serializable types (messages, configs)
- sdk/runtimeTypes.ts - Non-serializable types (callbacks, interfaces)

SDK builders who need control protocol types should import from
sdk/controlTypes.ts directly.

**Lines**: 444  ·  **Exports**: 25  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `tool` | function | — |
| `createSdkMcpServer` | function | — |
| `AbortError` | class | — |
| `query` | function | @internal |
| `query` | function | @internal |
| `query` | function | — |
| `unstable_v2_createSession` | function | V2 API - UNSTABLE |
| `unstable_v2_resumeSession` | function | V2 API - UNSTABLE |
| `unstable_v2_prompt` | function | — |
| `getSessionMessages` | function | — |
| `listSessions` | function | — |
| `getSessionInfo` | function | — |
| `renameSession` | function | — |
| `tagSession` | function | — |
| `forkSession` | function | — |
| `CronTask` | type | A scheduled task from `<dir>/.claude/scheduled_tasks.json`. |
| `CronJitterConfig` | type | — |
| `ScheduledTaskEvent` | type | Event yielded by `watchScheduledTasks()`. |
| `ScheduledTasksHandle` | type | Handle returned by `watchScheduledTasks()`. |
| `watchScheduledTasks` | function | — |
| `buildMissedTaskNotification` | function | Format missed one-shot tasks into a prompt that asks the model to confirm |
| `InboundPrompt` | type | A user message typed on claude.ai, extracted from the bridge WS. |
| `ConnectRemoteControlOptions` | type | Options for connectRemoteControl. |
| `RemoteControlHandle` | type | — |
| `connectRemoteControl` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CreateSdkMcpServerOptions` | type |
| `CronTask` | type |
| `CronJitterConfig` | type |
| `ScheduledTaskEvent` | type |
| `ScheduledTasksHandle` | type |
| `InboundPrompt` | type |
| `ConnectRemoteControlOptions` | type |
| `RemoteControlHandle` | type |

---

### `cli.tsx`

**Lines**: 303  ·  **Exports**: 0  ·  **Types**: 0

---

### `init.ts`

**Lines**: 341  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `init` | const | — |
| `initializeTelemetryAfterTrust` | function | — |

---

### `mcp.ts`

**Lines**: 197  ·  **Exports**: 1  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startMCPServer` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CallToolResult` | type |
| `ListToolsResult` | type |
| `Tool` | type |
| `ToolUseContext` | type |
| `ToolInput` | type |
| `ToolOutput` | type |

---

### `sandboxTypes.ts`

Sandbox types for the Claude Code Agent SDK

This file is the single source of truth for sandbox configuration types.
Both the SDK and the settings validation import from here.

**Lines**: 157  ·  **Exports**: 7  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SandboxNetworkConfigSchema` | const | Network configuration schema for sandbox. |
| `SandboxFilesystemConfigSchema` | const | Filesystem configuration schema for sandbox. |
| `SandboxSettingsSchema` | const | Sandbox settings schema. |
| `SandboxSettings` | type | — |
| `SandboxNetworkConfig` | type | — |
| `SandboxFilesystemConfig` | type | — |
| `SandboxIgnoreViolations` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SandboxSettings` | type |
| `SandboxNetworkConfig` | type |
| `SandboxFilesystemConfig` | type |
| `SandboxIgnoreViolations` | type |

---

