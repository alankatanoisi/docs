### `tools/LSPTool`

**Path**: `tools` › `LSPTool`

**Files**: 6  ·  **Exports**: 21  ·  **Lines**: 2011

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`formatters.ts`](#formattersts) | 593 | 8 | — |
| [`LSPTool.ts`](#LSPToolts) | 861 | 3 | — |
| [`prompt.ts`](#promptts) | 22 | 2 | — |
| [`schemas.ts`](#schemasts) | 216 | 3 | — |
| [`symbolContext.ts`](#symbolContextts) | 91 | 1 | — |
| [`UI.tsx`](#UItsx) | 228 | 4 | — |

### `formatters.ts`

**Lines**: 593  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatGoToDefinitionResult` | function | Formats goToDefinition result |
| `formatFindReferencesResult` | function | Formats findReferences result |
| `formatHoverResult` | function | Formats hover result |
| `formatDocumentSymbolResult` | function | Formats documentSymbol result (hierarchical outline) |
| `formatWorkspaceSymbolResult` | function | Formats workspaceSymbol result (flat list of symbols) |
| `formatPrepareCallHierarchyResult` | function | Formats prepareCallHierarchy result |
| `formatIncomingCallsResult` | function | Formats incomingCalls result |
| `formatOutgoingCallsResult` | function | Formats outgoingCalls result |

---

### `LSPTool.ts`

**Lines**: 861  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Output` | type | — |
| `Input` | type | — |
| `LSPTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InputSchema` | type |
| `OutputSchema` | type |
| `Output` | type |
| `Input` | type |

---

### `prompt.ts`

**Lines**: 22  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LSP_TOOL_NAME` | const | — |
| `DESCRIPTION` | const | — |

---

### `schemas.ts`

**Lines**: 216  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `lspToolInputSchema` | const | Discriminated union of all LSP operations |
| `LSPToolInput` | type | TypeScript type for LSPTool input |
| `isValidLSPOperation` | function | Type guard to check if an operation is a valid LSP operation |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LSPToolInput` | type |

---

### `symbolContext.ts`

**Lines**: 91  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSymbolAtPosition` | function | — |

---

### `UI.tsx`

**Lines**: 228  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `userFacingName` | function | — |
| `renderToolUseMessage` | function | — |
| `renderToolUseErrorMessage` | function | — |
| `renderToolResultMessage` | function | — |

---

