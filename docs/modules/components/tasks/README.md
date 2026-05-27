### `components/tasks`

Shared utilities for displaying task status across different task types.

**Path**: `components` › `tasks`

**Files**: 12  ·  **Exports**: 19  ·  **Lines**: 3950

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`AsyncAgentDetailDialog.tsx`](#AsyncAgentDetailDialogtsx) | 229 | 1 | — |
| [`BackgroundTask.tsx`](#BackgroundTasktsx) | 345 | 1 | — |
| [`BackgroundTasksDialog.tsx`](#BackgroundTasksDialogtsx) | 652 | 1 | — |
| [`BackgroundTaskStatus.tsx`](#BackgroundTaskStatustsx) | 429 | 1 | — |
| [`DreamDetailDialog.tsx`](#DreamDetailDialogtsx) | 251 | 1 | — |
| [`InProcessTeammateDetailDialog.tsx`](#InProcessTeammateDetailDialogtsx) | 266 | 1 | — |
| [`RemoteSessionDetailDialog.tsx`](#RemoteSessionDetailDialogtsx) | 904 | 2 | — |
| [`RemoteSessionProgress.tsx`](#RemoteSessionProgresstsx) | 243 | 2 | — |
| [`renderToolActivity.tsx`](#renderToolActivitytsx) | 33 | 1 | — |
| [`ShellDetailDialog.tsx`](#ShellDetailDialogtsx) | 404 | 1 | — |
| [`ShellProgress.tsx`](#ShellProgresstsx) | 87 | 2 | — |
| [`taskStatusUtils.tsx`](#taskStatusUtilstsx) | 107 | 5 | Shared utilities for displaying task status across different task types. |

### `AsyncAgentDetailDialog.tsx`

**Lines**: 229  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AsyncAgentDetailDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `BackgroundTask.tsx`

**Lines**: 345  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BackgroundTask` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `BackgroundTasksDialog.tsx`

**Lines**: 652  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BackgroundTasksDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ViewState` | type |
| `Props` | type |
| `ListItem` | type |

---

### `BackgroundTaskStatus.tsx`

**Lines**: 429  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BackgroundTaskStatus` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `AgentPillProps` | type |

---

### `DreamDetailDialog.tsx`

**Lines**: 251  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DreamDetailDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `InProcessTeammateDetailDialog.tsx`

**Lines**: 266  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InProcessTeammateDetailDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `RemoteSessionDetailDialog.tsx`

**Lines**: 904  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatToolUseSummary` | function | — |
| `RemoteSessionDetailDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `MenuAction` | type |

---

### `RemoteSessionProgress.tsx`

**Lines**: 243  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatReviewStageCounts` | function | — |
| `RemoteSessionProgress` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ReviewStage` | type |

---

### `renderToolActivity.tsx`

**Lines**: 33  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolActivity` | function | — |

---

### `ShellDetailDialog.tsx`

**Lines**: 404  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ShellDetailDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `TaskOutputResult` | type |
| `ShellOutputContentProps` | type |

---

### `ShellProgress.tsx`

**Lines**: 87  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TaskStatusText` | function | — |
| `ShellProgress` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TaskStatusTextProps` | type |

---

### `taskStatusUtils.tsx`

Shared utilities for displaying task status across different task types.

**Lines**: 107  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isTerminalStatus` | function | Returns true if the given task status represents a terminal (finished) state. |
| `getTaskStatusIcon` | function | Returns the appropriate icon for a task based on status and state flags. |
| `getTaskStatusColor` | function | Returns the appropriate semantic color for a task based on status and state flags. |
| `describeTeammateActivity` | function | Derives a human-readable activity string for an in-process teammate, |
| `shouldHideTasksFooter` | function | — |

---

