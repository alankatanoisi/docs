## `tools`

**Path**: `tools`

**Files**: 1  ·  **Exports**: 2  ·  **Lines**: 41

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`utils.ts`](#utilsts) | 41 | 2 | — |

### Subdirectories

- [`AgentTool/`](AgentTool/README.md) — 14 files
- [`AskUserQuestionTool/`](AskUserQuestionTool/README.md) — 2 files
- [`BashTool/`](BashTool/README.md) — 18 files
- [`BriefTool/`](BriefTool/README.md) — 5 files
- [`ConfigTool/`](ConfigTool/README.md) — 5 files
- [`EnterPlanModeTool/`](EnterPlanModeTool/README.md) — 4 files
- [`EnterWorktreeTool/`](EnterWorktreeTool/README.md) — 4 files
- [`ExitPlanModeTool/`](ExitPlanModeTool/README.md) — 4 files
- [`ExitWorktreeTool/`](ExitWorktreeTool/README.md) — 4 files
- [`FileEditTool/`](FileEditTool/README.md) — 6 files
- [`FileReadTool/`](FileReadTool/README.md) — 5 files
- [`FileWriteTool/`](FileWriteTool/README.md) — 3 files
- [`GlobTool/`](GlobTool/README.md) — 3 files
- [`GrepTool/`](GrepTool/README.md) — 3 files
- [`LSPTool/`](LSPTool/README.md) — 6 files
- [`ListMcpResourcesTool/`](ListMcpResourcesTool/README.md) — 3 files
- [`MCPTool/`](MCPTool/README.md) — 4 files
- [`McpAuthTool/`](McpAuthTool/README.md) — 1 files
- [`NotebookEditTool/`](NotebookEditTool/README.md) — 4 files
- [`PowerShellTool/`](PowerShellTool/README.md) — 14 files
- [`REPLTool/`](REPLTool/README.md) — 2 files
- [`ReadMcpResourceTool/`](ReadMcpResourceTool/README.md) — 3 files
- [`RemoteTriggerTool/`](RemoteTriggerTool/README.md) — 3 files
- [`ScheduleCronTool/`](ScheduleCronTool/README.md) — 5 files
- [`SendMessageTool/`](SendMessageTool/README.md) — 4 files
- [`SkillTool/`](SkillTool/README.md) — 4 files
- [`SleepTool/`](SleepTool/README.md) — 1 files
- [`SyntheticOutputTool/`](SyntheticOutputTool/README.md) — 1 files
- [`TaskCreateTool/`](TaskCreateTool/README.md) — 3 files
- [`TaskGetTool/`](TaskGetTool/README.md) — 3 files
- [`TaskListTool/`](TaskListTool/README.md) — 3 files
- [`TaskOutputTool/`](TaskOutputTool/README.md) — 2 files
- [`TaskStopTool/`](TaskStopTool/README.md) — 3 files
- [`TaskUpdateTool/`](TaskUpdateTool/README.md) — 3 files
- [`TeamCreateTool/`](TeamCreateTool/README.md) — 4 files
- [`TeamDeleteTool/`](TeamDeleteTool/README.md) — 4 files
- [`TodoWriteTool/`](TodoWriteTool/README.md) — 3 files
- [`ToolSearchTool/`](ToolSearchTool/README.md) — 3 files
- [`WebFetchTool/`](WebFetchTool/README.md) — 5 files
- [`WebSearchTool/`](WebSearchTool/README.md) — 3 files
- [`shared/`](shared/README.md) — 2 files
- [`testing/`](testing/README.md) — 1 files

### `utils.ts`

**Lines**: 41  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `tagMessagesWithToolUseID` | function | Tags user messages with a sourceToolUseID so they stay transient until the tool resolves. |
| `getToolUseIDFromParentMessage` | function | Extracts the tool use ID from a parent message for a given tool name. |

---

