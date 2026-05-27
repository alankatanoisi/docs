## `tasks`

LocalMainSessionTask - Handles backgrounding the main session query.

**Path**: `tasks`

**Files**: 4  ·  **Exports**: 13  ·  **Lines**: 711

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`LocalMainSessionTask.ts`](#LocalMainSessionTaskts) | 480 | 6 | LocalMainSessionTask - Handles backgrounding the main session query. |
| [`pillLabel.ts`](#pillLabelts) | 83 | 2 | — |
| [`stopTask.ts`](#stopTaskts) | 101 | 2 | Shared logic for stopping a running task. |
| [`types.ts`](#typests) | 47 | 3 | Union of all concrete task state types |

### Subdirectories

- [`DreamTask/`](DreamTask/README.md) — 1 files
- [`InProcessTeammateTask/`](InProcessTeammateTask/README.md) — 2 files
- [`LocalAgentTask/`](LocalAgentTask/README.md) — 1 files
- [`LocalShellTask/`](LocalShellTask/README.md) — 3 files
- [`RemoteAgentTask/`](RemoteAgentTask/README.md) — 1 files

### `LocalMainSessionTask.ts`

LocalMainSessionTask - Handles backgrounding the main session query.

When user presses Ctrl+B twice during a query, the session is "backgrounded":
- The query continues running in the background
- The UI clears to a fresh prompt
- A notification is sent when the query completes

This reuses the LocalAgentTask state structure since the behavior is similar.

**Lines**: 480  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LocalMainSessionTaskState` | type | — |
| `registerMainSessionTask` | function | — |
| `completeMainSessionTask` | function | Complete the main session task and send notification. |
| `foregroundMainSessionTask` | function | Foreground a main session task - mark it as foregrounded so its output |
| `isMainSessionTask` | function | Check if a task is a main session task (vs a regular agent task). |
| `startBackgroundSession` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SubagentContext` | type |
| `LocalMainSessionTaskState` | type |
| `ToolActivity` | type |

---

### `pillLabel.ts`

**Lines**: 83  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPillLabel` | function | Produces the compact footer-pill label for a set of background tasks. |
| `pillNeedsCta` | function | True when the pill should show the dimmed " · ↓ to view" call-to-action. |

---

### `stopTask.ts`

Shared logic for stopping a running task.
Used by TaskStopTool (LLM-invoked) and SDK stop_task control request.

**Lines**: 101  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `StopTaskError` | class | — |
| `stopTask` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `StopTaskContext` | type |
| `StopTaskResult` | type |

---

### `types.ts`

Union of all concrete task state types
Use this for components that need to work with any task type

**Lines**: 47  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TaskState` | type | — |
| `BackgroundTaskState` | type | — |
| `isBackgroundTask` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TaskState` | type |
| `BackgroundTaskState` | type |

---

