### `tools/MCPTool`

Classify an MCP tool as a search/read operation for UI collapsing.
Returns { isSearch: false, isRead: false } for tools that should not
collapse (e.g., send_message, create_*, update_*).

**Path**: `tools` › `MCPTool`

**Files**: 4  ·  **Exports**: 13  ·  **Lines**: 1090

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`classifyForCollapse.ts`](#classifyForCollapsets) | 605 | 1 | Classify an MCP tool as a search/read operation for UI collapsing. |
| [`MCPTool.ts`](#MCPToolts) | 78 | 4 | — |
| [`prompt.ts`](#promptts) | 4 | 2 | Actual prompt and description are overridden in mcpClient.ts |
| [`UI.tsx`](#UItsx) | 403 | 6 | — |

### `classifyForCollapse.ts`

Classify an MCP tool as a search/read operation for UI collapsing.
Returns { isSearch: false, isRead: false } for tools that should not
collapse (e.g., send_message, create_*, update_*).

Uses explicit per-tool allowlists for the most common MCP servers.
Tool names are stable across installs (even when the server name varies,
e.g., "slack" vs "claude_ai_Slack"), so matching is keyed on the tool
name alone after normalizing camelCase/kebab-case to snake_case.
Unknown tool names don't collapse (conservative).
prettier-ignore

**Lines**: 605  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `classifyMcpToolForCollapse` | function | — |

---

### `MCPTool.ts`

**Lines**: 78  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `inputSchema` | const | — |
| `outputSchema` | const | — |
| `Output` | type | — |
| `MCPTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InputSchema` | type |
| `OutputSchema` | type |
| `Output` | type |

---

### `prompt.ts`

Actual prompt and description are overridden in mcpClient.ts

**Lines**: 4  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PROMPT` | const | — |
| `DESCRIPTION` | const | — |

---

### `UI.tsx`

**Lines**: 403  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolUseMessage` | function | — |
| `renderToolUseProgressMessage` | function | — |
| `renderToolResultMessage` | function | — |
| `tryFlattenJson` | function | If content parses as a JSON object where every value is a scalar or a |
| `tryUnwrapTextPayload` | function | — |
| `trySlackSendCompact` | function | — |

---

