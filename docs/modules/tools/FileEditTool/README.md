### `tools/FileEditTool`

In its own file to avoid circular dependencies

**Path**: `tools` › `FileEditTool`

**Files**: 6  ·  **Exports**: 38  ·  **Lines**: 1818

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`constants.ts`](#constantsts) | 12 | 4 | In its own file to avoid circular dependencies |
| [`FileEditTool.ts`](#FileEditToolts) | 626 | 1 | — |
| [`prompt.ts`](#promptts) | 29 | 1 | — |
| [`types.ts`](#typests) | 86 | 8 | — |
| [`UI.tsx`](#UItsx) | 289 | 6 | — |
| [`utils.ts`](#utilsts) | 776 | 18 | — |

### `constants.ts`

In its own file to avoid circular dependencies

**Lines**: 12  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FILE_EDIT_TOOL_NAME` | const | — |
| `CLAUDE_FOLDER_PERMISSION_PATTERN` | const | — |
| `GLOBAL_CLAUDE_FOLDER_PERMISSION_PATTERN` | const | — |
| `FILE_UNEXPECTEDLY_MODIFIED_ERROR` | const | — |

---

### `FileEditTool.ts`

**Lines**: 626  ·  **Exports**: 1  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FileEditTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LineEndingType` | type |
| `ToolUseDiff` | type |
| `FileEditInput` | type |
| `FileEditOutput` | type |

---

### `prompt.ts`

**Lines**: 29  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getEditToolDescription` | function | — |

---

### `types.ts`

**Lines**: 86  ·  **Exports**: 8  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FileEditInput` | type | — |
| `EditInput` | type | — |
| `FileEdit` | type | — |
| `hunkSchema` | const | — |
| `gitDiffSchema` | const | — |
| `FileEditOutput` | type | — |
| `inputSchema` | re-export | — |
| `outputSchema` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InputSchema` | type |
| `FileEditInput` | type |
| `EditInput` | type |
| `FileEdit` | type |
| `OutputSchema` | type |
| `FileEditOutput` | type |

---

### `UI.tsx`

**Lines**: 289  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `userFacingName` | function | — |
| `getToolUseSummary` | function | — |
| `renderToolUseMessage` | function | — |
| `renderToolResultMessage` | function | — |
| `renderToolUseRejectedMessage` | function | — |
| `renderToolUseErrorMessage` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RejectionDiffData` | type |

---

### `utils.ts`

**Lines**: 776  ·  **Exports**: 18  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LEFT_SINGLE_CURLY_QUOTE` | const | — |
| `RIGHT_SINGLE_CURLY_QUOTE` | const | — |
| `LEFT_DOUBLE_CURLY_QUOTE` | const | — |
| `RIGHT_DOUBLE_CURLY_QUOTE` | const | — |
| `normalizeQuotes` | function | Normalizes quotes in a string by converting curly quotes to straight quotes |
| `stripTrailingWhitespace` | function | Strips trailing whitespace from each line in a string while preserving line endings |
| `findActualString` | function | — |
| `preserveQuoteStyle` | function | — |
| `applyEditToFile` | function | Transform edits to ensure replace_all always has a boolean value |
| `getPatchForEdit` | function | Applies an edit to a file and returns the patch and updated file. |
| `getPatchForEdits` | function | — |
| `getSnippetForTwoFileDiff` | function | Used for attachments, to show snippets when files change. |
| `getSnippetForPatch` | function | — |
| `getSnippet` | function | — |
| `getEditsForPatch` | function | — |
| `normalizeFileEditInput` | function | Normalize the input for the FileEditTool |
| `areFileEditsEquivalent` | function | Compare two sets of edits to determine if they are equivalent |
| `areFileEditsInputsEquivalent` | function | Unified function to check if two file edit inputs are equivalent. |

---

