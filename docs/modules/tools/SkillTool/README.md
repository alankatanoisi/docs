### `tools/SkillTool`

**Path**: `tools` › `SkillTool`

**Files**: 4  ·  **Exports**: 21  ·  **Lines**: 1481

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`constants.ts`](#constantsts) | 2 | 1 | — |
| [`prompt.ts`](#promptts) | 242 | 11 | — |
| [`SkillTool.ts`](#SkillToolts) | 1109 | 4 | — |
| [`UI.tsx`](#UItsx) | 128 | 5 | — |

### `constants.ts`

**Lines**: 2  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SKILL_TOOL_NAME` | const | — |

---

### `prompt.ts`

**Lines**: 242  ·  **Exports**: 11  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SKILL_BUDGET_CONTEXT_PERCENT` | const | — |
| `CHARS_PER_TOKEN` | const | — |
| `DEFAULT_CHAR_BUDGET` | const | — |
| `MAX_LISTING_DESC_CHARS` | const | — |
| `getCharBudget` | function | — |
| `formatCommandsWithinBudget` | function | — |
| `getPrompt` | const | — |
| `getSkillToolInfo` | function | — |
| `getLimitedSkillToolCommands` | function | — |
| `clearPromptCache` | function | — |
| `getSkillInfo` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `SkillTool.ts`

**Lines**: 1109  ·  **Exports**: 4  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `inputSchema` | const | — |
| `outputSchema` | const | — |
| `Output` | type | — |
| `SkillTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PromptCommand` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `InputSchema` | type |
| `OutputSchema` | type |
| `Output` | type |

---

### `UI.tsx`

**Lines**: 128  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolResultMessage` | function | — |
| `renderToolUseMessage` | function | — |
| `renderToolUseProgressMessage` | function | — |
| `renderToolUseRejectedMessage` | function | — |
| `renderToolUseErrorMessage` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Input` | type |

---

