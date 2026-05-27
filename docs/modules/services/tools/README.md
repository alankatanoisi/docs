### `services/tools`

**Path**: `services` › `tools`

**Files**: 4  ·  **Exports**: 9  ·  **Lines**: 3117

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`StreamingToolExecutor.ts`](#StreamingToolExecutorts) | 531 | 1 | — |
| [`toolExecution.ts`](#toolExecutionts) | 1746 | 5 | — |
| [`toolHooks.ts`](#toolHooksts) | 651 | 2 | — |
| [`toolOrchestration.ts`](#toolOrchestrationts) | 189 | 1 | — |

### `StreamingToolExecutor.ts`

**Lines**: 531  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `StreamingToolExecutor` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MessageUpdate` | type |
| `ToolStatus` | type |
| `TrackedTool` | type |

---

### `toolExecution.ts`

**Lines**: 1746  ·  **Exports**: 5  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HOOK_TIMING_DISPLAY_THRESHOLD_MS` | const | Minimum total hook duration (ms) to show inline timing summary |
| `classifyToolError` | function | — |
| `MessageUpdateLazy` | type | — |
| `McpServerType` | type | — |
| `buildSchemaNotSentHint` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `Tool` | type |
| `ToolProgress` | type |
| `ToolProgressData` | type |
| `ToolUseContext` | type |
| `MessageUpdateLazy` | type |
| `McpServerType` | type |

---

### `toolHooks.ts`

**Lines**: 651  ·  **Exports**: 2  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PostToolUseHooksResult` | type | — |
| `resolveHookPermissionDecision` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `PermissionDecisionReason` | type |
| `PermissionResult` | type |
| `PostToolUseHooksResult` | type |

---

### `toolOrchestration.ts`

**Lines**: 189  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MessageUpdate` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MessageUpdate` | type |
| `Batch` | type |

---

