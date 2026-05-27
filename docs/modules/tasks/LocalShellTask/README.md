### `tasks/LocalShellTask`

Pure (non-React) kill helpers for LocalShellTask.
Extracted so runAgent.ts can kill agent-scoped bash tasks without pulling
React/Ink into its module graph (same rationale as guards.ts).

**Path**: `tasks` › `LocalShellTask`

**Files**: 3  ·  **Exports**: 15  ·  **Lines**: 642

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`guards.ts`](#guardsts) | 42 | 3 | Pure type + type guard for LocalShellTask state. |
| [`killShellTasks.ts`](#killShellTasksts) | 77 | 2 | Pure (non-React) kill helpers for LocalShellTask. |
| [`LocalShellTask.tsx`](#LocalShellTasktsx) | 523 | 10 | — |

### `guards.ts`

Pure type + type guard for LocalShellTask state.
Extracted from LocalShellTask.tsx so non-React consumers (stopTask.ts via
print.ts) don't pull React/ink into the module graph.

**Lines**: 42  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BashTaskKind` | type | — |
| `LocalShellTaskState` | type | — |
| `isLocalShellTask` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BashTaskKind` | type |
| `LocalShellTaskState` | type |

---

### `killShellTasks.ts`

Pure (non-React) kill helpers for LocalShellTask.
Extracted so runAgent.ts can kill agent-scoped bash tasks without pulling
React/Ink into its module graph (same rationale as guards.ts).

**Lines**: 77  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `killTask` | function | — |
| `killShellTasksForAgent` | function | Kill all running bash tasks spawned by a given agent. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetAppStateFn` | type |

---

### `LocalShellTask.tsx`

**Lines**: 523  ·  **Exports**: 10  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BACKGROUND_BASH_SUMMARY_PREFIX` | const | Prefix that identifies a LocalShellTask summary to the UI collapse transform. |
| `looksLikePrompt` | function | — |
| `LocalShellTask` | const | — |
| `spawnShellTask` | function | — |
| `registerForeground` | function | Register a foreground task that could be backgrounded later. |
| `hasForegroundTasks` | function | Check if there are any foreground tasks (bash or agent) that can be backgrounded. |
| `backgroundAll` | function | — |
| `backgroundExistingForegroundTask` | function | — |
| `markTaskNotified` | function | Mark a task as notified to suppress a pending enqueueShellNotification. |
| `unregisterForeground` | function | Unregister a foreground task when the command completes without being backgrounded. |

---

