### `tools/FileReadTool`

Read tool output limits.  Two caps apply to text reads:

**Path**: `tools` › `FileReadTool`

**Files**: 5  ·  **Exports**: 28  ·  **Lines**: 1607

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`FileReadTool.ts`](#FileReadToolts) | 1184 | 7 | — |
| [`imageProcessor.ts`](#imageProcessorts) | 95 | 4 | — |
| [`limits.ts`](#limitsts) | 93 | 3 | Read tool output limits.  Two caps apply to text reads: |
| [`prompt.ts`](#promptts) | 50 | 8 | — |
| [`UI.tsx`](#UItsx) | 185 | 6 | — |

### `FileReadTool.ts`

**Lines**: 1184  ·  **Exports**: 7  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerFileReadListener` | function | — |
| `MaxFileReadTokenExceededError` | class | — |
| `Input` | type | — |
| `Output` | type | — |
| `FileReadTool` | const | — |
| `CYBER_RISK_MITIGATION_REMINDER` | const | Format file content with line numbers. |
| `readImageWithTokenBudget` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ImageDimensions` | type |
| `FileReadListener` | type |
| `InputSchema` | type |
| `Input` | type |
| `OutputSchema` | type |
| `Output` | type |
| `ImageResult` | type |

---

### `imageProcessor.ts`

**Lines**: 95  ·  **Exports**: 4  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SharpInstance` | type | — |
| `SharpFunction` | type | — |
| `getImageProcessor` | function | — |
| `getImageCreator` | function | Get image creator for generating new images from scratch. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SharpInstance` | type |
| `SharpFunction` | type |
| `SharpCreatorOptions` | type |
| `SharpCreator` | type |
| `MaybeDefault` | type |

---

### `limits.ts`

Read tool output limits.  Two caps apply to text reads:

  | limit         | default | checks                    | cost          | on overflow     |
  |---------------|---------|---------------------------|---------------|-----------------|
  | maxSizeBytes  | 256 KB  | TOTAL FILE SIZE (not out) | 1 stat        | throws pre-read |
  | maxTokens     | 25000   | actual output tokens      | API roundtrip | throws post-read|

Known mismatch: maxSizeBytes gates on total file size, not the slice.
Tested truncating instead of throwing for explicit-limit reads that
exceed the byte cap (#21841, Mar 2026).  Reverted: tool error rate
dropped but mean tokens rose — the throw path yields a ~100-byte error
tool-result while truncation yields ~25K tokens of content at the cap.

**Lines**: 93  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEFAULT_MAX_OUTPUT_TOKENS` | const | — |
| `FileReadingLimits` | type | — |
| `getDefaultFileReadingLimits` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileReadingLimits` | type |

---

### `prompt.ts`

**Lines**: 50  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FILE_READ_TOOL_NAME` | const | — |
| `FILE_UNCHANGED_STUB` | const | — |
| `MAX_LINES_TO_READ` | const | — |
| `DESCRIPTION` | const | — |
| `LINE_FORMAT_INSTRUCTION` | const | — |
| `OFFSET_INSTRUCTION_DEFAULT` | const | — |
| `OFFSET_INSTRUCTION_TARGETED` | const | — |
| `renderPromptTemplate` | function | Renders the Read tool prompt template.  The caller (FileReadTool) supplies |

---

### `UI.tsx`

**Lines**: 185  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolUseMessage` | function | — |
| `renderToolUseTag` | function | — |
| `renderToolResultMessage` | function | — |
| `renderToolUseErrorMessage` | function | — |
| `userFacingName` | function | — |
| `getToolUseSummary` | function | — |

---

