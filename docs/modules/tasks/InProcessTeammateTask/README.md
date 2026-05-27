### `tasks/InProcessTeammateTask`

InProcessTeammateTask - Manages in-process teammate lifecycle

**Path**: `tasks` › `InProcessTeammateTask`

**Files**: 2  ·  **Exports**: 12  ·  **Lines**: 248

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`InProcessTeammateTask.tsx`](#InProcessTeammateTasktsx) | 126 | 7 | InProcessTeammateTask - Manages in-process teammate lifecycle |
| [`types.ts`](#typests) | 122 | 5 | — |

### `InProcessTeammateTask.tsx`

InProcessTeammateTask - Manages in-process teammate lifecycle

This component implements the Task interface for in-process teammates.
Unlike LocalAgentTask (background agents), in-process teammates:
1. Run in the same Node.js process using AsyncLocalStorage for isolation
2. Have team-aware identity (agentName@teamName)
3. Support plan mode approval flow
4. Can be idle (waiting for work) or active (processing)

**Lines**: 126  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InProcessTeammateTask` | const | InProcessTeammateTask - Handles in-process teammate execution. |
| `requestTeammateShutdown` | function | Request shutdown for a teammate. |
| `appendTeammateMessage` | function | Append a message to a teammate's conversation history. |
| `injectUserMessageToTeammate` | function | Inject a user message to a teammate's pending queue. |
| `findTeammateTaskByAgentId` | function | — |
| `getAllInProcessTeammateTasks` | function | Get all in-process teammate tasks from AppState. |
| `getRunningTeammatesSorted` | function | — |

---

### `types.ts`

**Lines**: 122  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeammateIdentity` | type | Teammate identity stored in task state. |
| `InProcessTeammateTaskState` | type | — |
| `isInProcessTeammateTask` | function | — |
| `TEAMMATE_MESSAGES_UI_CAP` | const | — |
| `appendCappedMessage` | function | Append an item to a message array, capping the result at |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeammateIdentity` | type |
| `InProcessTeammateTaskState` | type |

---

