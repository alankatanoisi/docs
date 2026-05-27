### `tools/AgentTool`

Shared utilities for displaying agent information.
Used by both the CLI `claude agents` handler and the interactive `/agents` command.

**Path**: `tools` › `AgentTool`

**Files**: 14  ·  **Exports**: 89  ·  **Lines**: 6086

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`agentColorManager.ts`](#agentColorManagerts) | 67 | 5 | — |
| [`agentDisplay.ts`](#agentDisplayts) | 105 | 7 | Shared utilities for displaying agent information. |
| [`agentMemory.ts`](#agentMemoryts) | 178 | 6 | — |
| [`agentMemorySnapshot.ts`](#agentMemorySnapshotts) | 198 | 5 | — |
| [`AgentTool.tsx`](#AgentTooltsx) | 1398 | 5 | — |
| [`agentToolUtils.ts`](#agentToolUtilsts) | 687 | 12 | — |
| [`builtInAgents.ts`](#builtInAgentsts) | 73 | 2 | — |
| [`constants.ts`](#constantsts) | 13 | 4 | — |
| [`forkSubagent.ts`](#forkSubagentts) | 211 | 7 | — |
| [`loadAgentsDir.ts`](#loadAgentsDirts) | 756 | 18 | — |
| [`prompt.ts`](#promptts) | 288 | 3 | — |
| [`resumeAgent.ts`](#resumeAgentts) | 266 | 2 | — |
| [`runAgent.ts`](#runAgentts) | 974 | 1 | — |
| [`UI.tsx`](#UItsx) | 872 | 12 | — |

### Subdirectories

- [`built-in/`](built-in/README.md) — 6 files

### `agentColorManager.ts`

**Lines**: 67  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentColorName` | type | — |
| `AGENT_COLORS` | const | — |
| `AGENT_COLOR_TO_THEME_COLOR` | const | — |
| `getAgentColor` | function | — |
| `setAgentColor` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentColorName` | type |

---

### `agentDisplay.ts`

Shared utilities for displaying agent information.
Used by both the CLI `claude agents` handler and the interactive `/agents` command.

**Lines**: 105  ·  **Exports**: 7  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentSourceGroup` | type | — |
| `AGENT_SOURCE_GROUPS` | const | Ordered list of agent source groups for display. |
| `ResolvedAgent` | type | — |
| `resolveAgentOverrides` | function | — |
| `resolveAgentModelDisplay` | function | Resolve the display model string for an agent. |
| `getOverrideSourceLabel` | function | Get a human-readable label for the source that overrides an agent. |
| `compareAgentsByName` | function | Compare agents alphabetically by name (case-insensitive). |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SettingSource` | type |
| `AgentSource` | type |
| `AgentSourceGroup` | type |
| `ResolvedAgent` | type |

---

### `agentMemory.ts`

**Lines**: 178  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentMemoryScope` | type | — |
| `getAgentMemoryDir` | function | — |
| `isAgentMemoryPath` | function | — |
| `getAgentMemoryEntrypoint` | function | Returns the agent memory file path for a given agent type and scope. |
| `getMemoryScopeDisplay` | function | — |
| `loadAgentMemoryPrompt` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentMemoryScope` | type |

---

### `agentMemorySnapshot.ts`

**Lines**: 198  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSnapshotDirForAgent` | function | Returns the path to the snapshot directory for an agent in the current project. |
| `checkAgentMemorySnapshot` | function | Check if a snapshot exists and whether it's newer than what we last synced. |
| `initializeFromSnapshot` | function | Initialize local agent memory from a snapshot (first-time setup). |
| `replaceFromSnapshot` | function | Replace local agent memory with the snapshot. |
| `markSnapshotSynced` | function | Mark the current snapshot as synced without changing local memory. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SyncedMeta` | type |

---

### `AgentTool.tsx`

**Lines**: 1398  ·  **Exports**: 5  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `inputSchema` | const | — |
| `outputSchema` | const | — |
| `RemoteLaunchedOutput` | type | — |
| `Progress` | type | — |
| `AgentTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InputSchema` | type |
| `AgentToolInput` | type |
| `OutputSchema` | type |
| `Output` | type |
| `TeammateSpawnedOutput` | type |
| `RemoteLaunchedOutput` | type |
| `InternalOutput` | type |
| `Progress` | type |

---

### `agentToolUtils.ts`

**Lines**: 687  ·  **Exports**: 12  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ResolvedAgentTools` | type | — |
| `filterToolsForAgent` | function | — |
| `resolveAgentTools` | function | Resolves and validates agent tools against available tools |
| `agentToolResultSchema` | const | — |
| `AgentToolResult` | type | — |
| `countToolUses` | function | — |
| `finalizeAgentTool` | function | — |
| `getLastToolUseName` | function | Returns the name of the last tool_use block in an assistant message, |
| `emitTaskProgress` | function | — |
| `classifyHandoffIfNeeded` | function | — |
| `extractPartialResult` | function | Extract a partial result string from an agent's accumulated messages. |
| `runAsyncAgentLifecycle` | function | Drives a background agent from spawn to terminal notification. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ProgressTracker` | type |
| `ResolvedAgentTools` | type |
| `AgentToolResult` | type |
| `SetAppState` | type |

---

### `builtInAgents.ts`

**Lines**: 73  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `areExplorePlanAgentsEnabled` | function | — |
| `getBuiltInAgents` | function | — |

---

### `constants.ts`

**Lines**: 13  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AGENT_TOOL_NAME` | const | — |
| `LEGACY_AGENT_TOOL_NAME` | const | — |
| `VERIFICATION_AGENT_TYPE` | const | — |
| `ONE_SHOT_BUILTIN_AGENT_TYPES` | const | — |

---

### `forkSubagent.ts`

**Lines**: 211  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isForkSubagentEnabled` | function | — |
| `FORK_SUBAGENT_TYPE` | const | Synthetic agent type name used for analytics when the fork path fires. |
| `FORK_AGENT` | const | — |
| `isInForkChild` | function | Guard against recursive forking. Fork children keep the Agent tool in their |
| `buildForkedMessages` | function | — |
| `buildChildMessage` | function | — |
| `buildWorktreeNotice` | function | Notice injected into fork children running in an isolated worktree. |

---

### `loadAgentsDir.ts`

**Lines**: 756  ·  **Exports**: 18  ·  **Types**: 13

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentMcpServerSpec` | type | — |
| `BaseAgentDefinition` | type | — |
| `BuiltInAgentDefinition` | type | — |
| `CustomAgentDefinition` | type | — |
| `PluginAgentDefinition` | type | — |
| `AgentDefinition` | type | — |
| `isBuiltInAgent` | function | — |
| `isCustomAgent` | function | — |
| `isPluginAgent` | function | — |
| `AgentDefinitionsResult` | type | — |
| `getActiveAgentsFromList` | function | — |
| `hasRequiredMcpServers` | function | — |
| `filterAgentsByMcpRequirements` | function | — |
| `getAgentDefinitionsWithOverrides` | const | — |
| `clearAgentDefinitionsCache` | function | — |
| `parseAgentFromJson` | function | Parses agent definition from JSON data |
| `parseAgentsFromJson` | function | Parses multiple agents from a JSON object |
| `parseAgentFromMarkdown` | function | Parses agent definition from markdown file data |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `McpServerConfig` | type |
| `EffortValue` | type |
| `PermissionMode` | type |
| `AgentColorName` | type |
| `AgentMcpServerSpec` | type |
| `BaseAgentDefinition` | type |
| `BuiltInAgentDefinition` | type |
| `CustomAgentDefinition` | type |
| `PluginAgentDefinition` | type |
| `AgentDefinition` | type |
| `AgentDefinitionsResult` | type |
| `IsolationMode` | type |

---

### `prompt.ts`

**Lines**: 288  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatAgentLine` | function | Format one agent line for the agent_listing_delta attachment message: |
| `shouldInjectAgentListInMessages` | function | — |
| `getPrompt` | function | — |

---

### `resumeAgent.ts`

**Lines**: 266  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ResumeAgentResult` | type | — |
| `resumeAgentBackground` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ResumeAgentResult` | type |

---

### `runAgent.ts`

**Lines**: 974  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `filterIncompleteToolCalls` | function | Filters out assistant messages with incomplete tool calls (tool uses without results). |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CacheSafeParams` | type |
| `SystemPrompt` | type |
| `QueryMessage` | type |

---

### `UI.tsx`

**Lines**: 872  ·  **Exports**: 12  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentPromptDisplay` | function | — |
| `AgentResponseDisplay` | function | — |
| `renderToolResultMessage` | function | — |
| `renderToolUseMessage` | function | — |
| `renderToolUseTag` | function | — |
| `renderToolUseProgressMessage` | function | — |
| `renderToolUseRejectedMessage` | function | — |
| `renderToolUseErrorMessage` | function | — |
| `renderGroupedAgentToolUse` | function | — |
| `userFacingName` | function | — |
| `userFacingNameBackgroundColor` | function | — |
| `extractLastToolInfo` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SummaryMessage` | type |
| `ProcessedMessage` | type |
| `Output` | type |
| `VerboseAgentTranscriptProps` | type |

---

