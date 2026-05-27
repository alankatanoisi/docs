### `utils/task`

**Path**: `utils` › `task`

**Files**: 5  ·  **Exports**: 33  ·  **Lines**: 1228

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`diskOutput.ts`](#diskOutputts) | 452 | 16 | — |
| [`framework.ts`](#frameworkts) | 309 | 11 | — |
| [`outputFormatting.ts`](#outputFormattingts) | 39 | 4 | — |
| [`sdkProgress.ts`](#sdkProgressts) | 37 | 1 | — |
| [`TaskOutput.ts`](#TaskOutputts) | 391 | 1 | — |

### `diskOutput.ts`

**Lines**: 452  ·  **Exports**: 16  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MAX_TASK_OUTPUT_BYTES` | const | Disk cap for task output files. In file mode (bash), a watchdog polls |
| `MAX_TASK_OUTPUT_BYTES_DISPLAY` | const | — |
| `getTaskOutputDir` | function | — |
| `_resetTaskOutputDirForTest` | function | Test helper — clears the memoized dir. |
| `getTaskOutputPath` | function | Get the output file path for a task |
| `DiskTaskOutput` | class | — |
| `_clearOutputsForTest` | function | — |
| `appendTaskOutput` | function | Append output to a task's disk file asynchronously. |
| `flushTaskOutput` | function | Wait for all pending writes for a task to complete. |
| `evictTaskOutput` | function | Evict a task's DiskTaskOutput from the in-memory map after flushing. |
| `getTaskOutputDelta` | function | Get delta (new content) since last read. |
| `getTaskOutput` | function | Get output for a task, reading the tail of the file. |
| `getTaskOutputSize` | function | Get the current size (offset) of a task's output file. |
| `cleanupTaskOutput` | function | Clean up a task's output file and write queue. |
| `initTaskOutput` | function | Initialize output file for a new task. |
| `initTaskOutputAsSymlink` | function | Initialize output file as a symlink to another file (e.g., agent transcript). |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileHandle` | type |

---

### `framework.ts`

**Lines**: 309  ·  **Exports**: 11  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `POLL_INTERVAL_MS` | const | — |
| `STOPPED_DISPLAY_MS` | const | — |
| `PANEL_GRACE_MS` | const | — |
| `TaskAttachment` | type | — |
| `updateTaskState` | function | Update a task's state in AppState. |
| `registerTask` | function | Register a new task in AppState. |
| `evictTerminalTask` | function | — |
| `getRunningTasks` | function | Get all running tasks. |
| `generateTaskAttachments` | function | Generate attachments for tasks with new output or status changes. |
| `applyTaskOffsetsAndEvictions` | function | Apply the outputOffset patches and evictions from generateTaskAttachments. |
| `pollTasks` | function | Poll all running tasks and check for updates. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TaskStatus` | type |
| `TaskType` | type |
| `TaskAttachment` | type |
| `SetAppState` | type |

---

### `outputFormatting.ts`

**Lines**: 39  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TASK_MAX_OUTPUT_UPPER_LIMIT` | const | — |
| `TASK_MAX_OUTPUT_DEFAULT` | const | — |
| `getMaxTaskOutputLength` | function | — |
| `formatTaskOutput` | function | Format task output for API consumption, truncating if too large. |

---

### `sdkProgress.ts`

**Lines**: 37  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `emitTaskProgress` | function | — |

---

### `TaskOutput.ts`

**Lines**: 391  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TaskOutput` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ProgressCallback` | type |

---

