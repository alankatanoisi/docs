### `tasks/LocalAgentTask`

**Path**: `tasks` › `LocalAgentTask`

**Files**: 1  ·  **Exports**: 28  ·  **Lines**: 683

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`LocalAgentTask.tsx`](#LocalAgentTasktsx) | 683 | 28 | — |

### `LocalAgentTask.tsx`

**Lines**: 683  ·  **Exports**: 28  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ToolActivity` | type | — |
| `AgentProgress` | type | Pre-computed: true if this is a read operation (Read, cat, etc.) |
| `ProgressTracker` | type | — |
| `createProgressTracker` | function | — |
| `getTokenCountFromTracker` | function | — |
| `ActivityDescriptionResolver` | type | Resolver function that returns a human-readable activity description |
| `updateProgressFromMessage` | function | — |
| `getProgressUpdate` | function | — |
| `createActivityDescriptionResolver` | function | Creates an ActivityDescriptionResolver from a tools list. |
| `LocalAgentTaskState` | type | — |
| `isLocalAgentTask` | function | — |
| `isPanelAgentTask` | function | — |
| `queuePendingMessage` | function | — |
| `appendMessageToLocalAgent` | function | — |
| `drainPendingMessages` | function | — |
| `enqueueAgentNotification` | function | Enqueue an agent notification to the message queue. |
| `LocalAgentTask` | const | — |
| `killAsyncAgent` | function | Kill an agent task. No-op if already killed/completed. |
| `killAllRunningAgentTasks` | function | Kill all running agent tasks. |
| `markAgentsNotified` | function | Mark a task as notified without enqueueing a notification. |
| `updateAgentProgress` | function | Update progress for an agent task. |
| `updateAgentSummary` | function | Update the background summary for an agent task. |
| `completeAgentTask` | function | Complete an agent task with result. |
| `failAgentTask` | function | Fail an agent task with error. |
| `registerAsyncAgent` | function | — |
| `registerAgentForeground` | function | Register a foreground agent task that could be backgrounded later. |
| `backgroundAgentTask` | function | Background a specific foreground agent task. |
| `unregisterAgentForeground` | function | Unregister a foreground agent task when the agent completes without being backgrounded. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ToolActivity` | type |
| `AgentProgress` | type |
| `ProgressTracker` | type |
| `ActivityDescriptionResolver` | type |
| `LocalAgentTaskState` | type |

---

