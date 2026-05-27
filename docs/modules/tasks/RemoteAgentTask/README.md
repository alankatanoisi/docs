### `tasks/RemoteAgentTask`

**Path**: `tasks` › `RemoteAgentTask`

**Files**: 1  ·  **Exports**: 15  ·  **Lines**: 856

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`RemoteAgentTask.tsx`](#RemoteAgentTasktsx) | 856 | 15 | — |

### `RemoteAgentTask.tsx`

**Lines**: 856  ·  **Exports**: 15  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RemoteAgentTaskState` | type | — |
| `RemoteTaskType` | type | — |
| `AutofixPrRemoteTaskMetadata` | type | — |
| `RemoteTaskMetadata` | type | — |
| `RemoteTaskCompletionChecker` | type | Called on every poll tick for tasks with a matching remoteTaskType. Return a |
| `registerCompletionChecker` | function | Register a completion checker for a remote task type. Invoked on every poll |
| `RemoteAgentPreconditionResult` | type | — |
| `checkRemoteAgentEligibility` | function | Check eligibility for creating a remote agent session. |
| `formatPreconditionError` | function | Format precondition error for display. |
| `extractPlanFromLog` | function | Extract the plan content from the remote session log. |
| `enqueueUltraplanFailureNotification` | function | Enqueue an ultraplan-specific failure notification. Unlike enqueueRemoteNotification |
| `registerRemoteAgentTask` | function | Register a remote agent task in the unified task framework. |
| `restoreRemoteAgentTasks` | function | — |
| `RemoteAgentTask` | const | — |
| `getRemoteTaskSessionUrl` | function | Get the session URL for a remote task. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RemoteAgentTaskState` | type |
| `RemoteTaskType` | type |
| `AutofixPrRemoteTaskMetadata` | type |
| `RemoteTaskMetadata` | type |
| `RemoteTaskCompletionChecker` | type |
| `RemoteAgentPreconditionResult` | type |

---

