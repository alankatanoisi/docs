### `tools/FileWriteTool`

**Path**: `tools` › `FileWriteTool`

**Files**: 3  ·  **Exports**: 14  ·  **Lines**: 859

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`FileWriteTool.ts`](#FileWriteToolts) | 435 | 3 | — |
| [`prompt.ts`](#promptts) | 19 | 3 | — |
| [`UI.tsx`](#UItsx) | 405 | 8 | — |

### `FileWriteTool.ts`

**Lines**: 435  ·  **Exports**: 3  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Output` | type | — |
| `FileWriteToolInput` | type | — |
| `FileWriteTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ToolUseDiff` | type |
| `InputSchema` | type |
| `OutputSchema` | type |
| `Output` | type |
| `FileWriteToolInput` | type |

---

### `prompt.ts`

**Lines**: 19  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FILE_WRITE_TOOL_NAME` | const | — |
| `DESCRIPTION` | const | — |
| `getWriteToolDescription` | function | — |

---

### `UI.tsx`

**Lines**: 405  ·  **Exports**: 8  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `countLines` | function | Count visible lines in file content. A trailing newline is treated as a |
| `userFacingName` | function | — |
| `isResultTruncated` | function | Gates fullscreen click-to-expand. Only `create` truncates (to |
| `getToolUseSummary` | function | — |
| `renderToolUseMessage` | function | — |
| `renderToolUseRejectedMessage` | function | — |
| `renderToolUseErrorMessage` | function | — |
| `renderToolResultMessage` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RejectionDiffData` | type |

---

