### `tools/ExitPlanModeTool`

External stub for ExitPlanModeTool prompt - excludes Ant-only allowedPrompts section
Hardcoded to avoid relative import issues in stub

**Path**: `tools` › `ExitPlanModeTool`

**Files**: 4  ·  **Exports**: 11  ·  **Lines**: 609

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`constants.ts`](#constantsts) | 3 | 2 | — |
| [`ExitPlanModeV2Tool.ts`](#ExitPlanModeV2Toolts) | 494 | 5 | — |
| [`prompt.ts`](#promptts) | 30 | 1 | External stub for ExitPlanModeTool prompt - excludes Ant-only allowedPrompts section |
| [`UI.tsx`](#UItsx) | 82 | 3 | — |

### `constants.ts`

**Lines**: 3  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EXIT_PLAN_MODE_TOOL_NAME` | const | — |
| `EXIT_PLAN_MODE_V2_TOOL_NAME` | const | — |

---

### `ExitPlanModeV2Tool.ts`

**Lines**: 494  ·  **Exports**: 5  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AllowedPrompt` | type | — |
| `_sdkInputSchema` | const | SDK-facing input schema - includes fields injected by normalizeToolInput. |
| `outputSchema` | const | — |
| `Output` | type | — |
| `ExitPlanModeV2Tool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Tool` | type |
| `ToolDef` | type |
| `AllowedPrompt` | type |
| `InputSchema` | type |
| `OutputSchema` | type |
| `Output` | type |

---

### `prompt.ts`

External stub for ExitPlanModeTool prompt - excludes Ant-only allowedPrompts section
Hardcoded to avoid relative import issues in stub

**Lines**: 30  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EXIT_PLAN_MODE_V2_TOOL_PROMPT` | const | — |

---

### `UI.tsx`

**Lines**: 82  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolUseMessage` | function | — |
| `renderToolResultMessage` | function | — |
| `renderToolUseRejectedMessage` | function | — |

---

