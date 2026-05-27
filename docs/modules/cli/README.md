## `cli`

CLI exit helpers for subcommand handlers.

**Path**: `cli`

**Files**: 6  ·  **Exports**: 19  ·  **Lines**: 7199

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`exit.ts`](#exitts) | 32 | 2 | CLI exit helpers for subcommand handlers. |
| [`ndjsonSafeStringify.ts`](#ndjsonSafeStringifyts) | 33 | 1 | — |
| [`print.ts`](#printts) | 5595 | 12 | — |
| [`remoteIO.ts`](#remoteIOts) | 256 | 1 | — |
| [`structuredIO.ts`](#structuredIOts) | 860 | 2 | — |
| [`update.ts`](#updatets) | 423 | 1 | — |

### Subdirectories

- [`handlers/`](handlers/README.md) — 6 files
- [`transports/`](transports/README.md) — 7 files

### `exit.ts`

CLI exit helpers for subcommand handlers.

Consolidates the 4-5 line "print + lint-suppress + exit" block that was
copy-pasted ~60 times across `claude mcp *` / `claude plugin *` handlers.
The `: never` return type lets TypeScript narrow control flow at call sites
without a trailing `return`.
`return undefined as never` (not a post-exit throw) — tests spy on
process.exit and let it return. Call sites write `return cliError(...)`
where subsequent code would dereference narrowed-away values under mock.
cliError uses console.error (tests spy on console.error); cliOk uses
process.stdout.write (tests spy on process.stdout.write — Bun's console.log
doesn't route through a spied process.stdout.write).
Write an error message to stderr (if given) and exit with code 1.

**Lines**: 32  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `cliError` | function | Write an error message to stderr (if given) and exit with code 1. |
| `cliOk` | function | Write a message to stdout (if given) and exit with code 0. |

---

### `ndjsonSafeStringify.ts`

**Lines**: 33  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ndjsonSafeStringify` | function | — |

---

### `print.ts`

**Lines**: 5595  ·  **Exports**: 12  ·  **Types**: 14

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `joinPromptValues` | function | Join prompt values from multiple queued commands into one. Strings are |
| `canBatchWith` | function | — |
| `runHeadless` | function | — |
| `createCanUseToolWithPermissionPrompt` | function | Creates a CanUseToolFn that incorporates a custom permission prompt tool. |
| `getCanUseToolFn` | function | — |
| `removeInterruptedMessage` | function | — |
| `handleOrphanedPermissionResponse` | function | — |
| `DynamicMcpState` | type | — |
| `SdkMcpState` | type | State for SDK MCP servers that run in the SDK process. |
| `McpSetServersResult` | type | Result of handleMcpSetServers - contains new state and response data. |
| `handleMcpSetServers` | function | — |
| `reconcileMcpServers` | function | Reconciles the current set of dynamic MCP servers with a new desired state. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Command` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AgentDefinition` | type |
| `RequiresActionDetails` | type |
| `SessionExternalMetadata` | type |
| `TurnInterruptionState` | type |
| `PromptVariant` | type |
| `ClaudeAILimits` | type |
| `ChannelEntry` | type |
| `PromptValue` | type |
| `LoadInitialMessagesResult` | type |
| `DynamicMcpState` | type |
| `SdkMcpState` | type |
| `McpSetServersResult` | type |

---

### `remoteIO.ts`

**Lines**: 256  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RemoteIO` | class | Bidirectional streaming for SDK mode with session tracking |

---

### `structuredIO.ts`

**Lines**: 860  ·  **Exports**: 2  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SANDBOX_NETWORK_ACCESS_TOOL_NAME` | const | Synthetic tool name used when forwarding sandbox network permission |
| `StructuredIO` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Output` | type |
| `RequiresActionDetails` | type |
| `SessionExternalMetadata` | type |
| `PendingRequest` | type |

---

### `update.ts`

**Lines**: 423  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `update` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstallStatus` | type |
| `InstallMethod` | type |

---

