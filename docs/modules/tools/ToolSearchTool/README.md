### `tools/ToolSearchTool`

**Path**: `tools` › `ToolSearchTool`

**Files**: 3  ·  **Exports**: 10  ·  **Lines**: 596

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`constants.ts`](#constantsts) | 2 | 1 | — |
| [`prompt.ts`](#promptts) | 122 | 4 | — |
| [`ToolSearchTool.ts`](#ToolSearchToolts) | 472 | 5 | — |

### `constants.ts`

**Lines**: 2  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TOOL_SEARCH_TOOL_NAME` | const | — |

---

### `prompt.ts`

**Lines**: 122  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isDeferredTool` | function | — |
| `formatDeferredToolLine` | function | Format one deferred-tool line for the <available-deferred-tools> user |
| `getPrompt` | function | — |
| `TOOL_SEARCH_TOOL_NAME` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ForkMod` | type |

---

### `ToolSearchTool.ts`

**Lines**: 472  ·  **Exports**: 5  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `inputSchema` | const | — |
| `outputSchema` | const | — |
| `Output` | type | — |
| `clearToolSearchDescriptionCache` | function | — |
| `ToolSearchTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `Tool` | type |
| `ToolDef` | type |
| `Tools` | type |
| `InputSchema` | type |
| `OutputSchema` | type |
| `Output` | type |

---

