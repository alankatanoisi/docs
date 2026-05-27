## `types`

Pure permission type definitions extracted to break import cycles.

**Path**: `types`

**Files**: 7  ·  **Exports**: 114  ·  **Lines**: 2078

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`command.ts`](#commandts) | 217 | 15 | — |
| [`hooks.ts`](#hooksts) | 291 | 16 | — |
| [`ids.ts`](#idsts) | 45 | 5 | Branded types for session and agent IDs. |
| [`logs.ts`](#logsts) | 331 | 25 | — |
| [`permissions.ts`](#permissionsts) | 442 | 31 | Pure permission type definitions extracted to break import cycles. |
| [`plugin.ts`](#plugints) | 364 | 8 | — |
| [`textInputTypes.ts`](#textInputTypests) | 388 | 14 | — |

### Subdirectories

- [`generated/`](generated/README.md) — 0 files

### `command.ts`

**Lines**: 217  ·  **Exports**: 15  ·  **Types**: 15

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LocalCommandResult` | type | — |
| `PromptCommand` | type | — |
| `LocalCommandCall` | type | The call signature for a local command implementation. |
| `LocalCommandModule` | type | Module shape returned by load() for lazy-loaded local commands. |
| `LocalJSXCommandContext` | type | — |
| `ResumeEntrypoint` | type | — |
| `CommandResultDisplay` | type | — |
| `LocalJSXCommandOnDone` | type | — |
| `LocalJSXCommandCall` | type | The call signature for a local JSX command implementation. |
| `LocalJSXCommandModule` | type | Module shape returned by load() for lazy-loaded commands. |
| `CommandAvailability` | type | — |
| `CommandBase` | type | — |
| `Command` | type | Defaults to `name`. Only override when the displayed name differs (e.g. plugin prefix stripping). |
| `getCommandName` | function | Resolves the user-visible name, falling back to `cmd.name` when not overridden. |
| `isCommandEnabled` | function | Resolves whether the command is enabled, defaulting to true. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LocalCommandResult` | type |
| `PromptCommand` | type |
| `LocalCommandCall` | type |
| `LocalCommandModule` | type |
| `LocalCommand` | type |
| `LocalJSXCommandContext` | type |
| `ResumeEntrypoint` | type |
| `CommandResultDisplay` | type |
| `LocalJSXCommandOnDone` | type |
| `LocalJSXCommandCall` | type |
| `LocalJSXCommandModule` | type |
| `LocalJSXCommand` | type |
| `CommandAvailability` | type |
| `CommandBase` | type |
| `Command` | type |

---

### `hooks.ts`

**Lines**: 291  ·  **Exports**: 16  ·  **Types**: 16

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isHookEvent` | function | — |
| `promptRequestSchema` | const | — |
| `PromptRequest` | type | — |
| `PromptResponse` | type | — |
| `syncHookResponseSchema` | const | — |
| `hookJSONOutputSchema` | const | — |
| `isSyncHookJSONOutput` | function | — |
| `isAsyncHookJSONOutput` | function | — |
| `HookCallbackContext` | type | Context passed to callback hooks for state access |
| `HookCallback` | type | Hook that is a callback. |
| `HookCallbackMatcher` | type | Internal hooks (e.g. session file access analytics) are excluded from tengu_run_hook metrics |
| `HookProgress` | type | — |
| `HookBlockingError` | type | — |
| `PermissionRequestResult` | type | — |
| `HookResult` | type | — |
| `AggregatedHookResult` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HookEvent` | type |
| `HookInput` | type |
| `PermissionUpdate` | type |
| `PromptRequest` | type |
| `PromptResponse` | type |
| `SchemaHookJSONOutput` | type |
| `Assert` | type |
| `_assertSDKTypesMatch` | type |
| `HookCallbackContext` | type |
| `HookCallback` | type |
| `HookCallbackMatcher` | type |
| `HookProgress` | type |
| `HookBlockingError` | type |
| `PermissionRequestResult` | type |
| `HookResult` | type |
| `AggregatedHookResult` | type |

---

### `ids.ts`

Branded types for session and agent IDs.
These prevent accidentally mixing up session IDs and agent IDs at compile time.
A session ID uniquely identifies a Claude Code session.
Returned by getSessionId().

**Lines**: 45  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SessionId` | type | A session ID uniquely identifies a Claude Code session. |
| `AgentId` | type | An agent ID uniquely identifies a subagent within a session. |
| `asSessionId` | function | Cast a raw string to SessionId. |
| `asAgentId` | function | Cast a raw string to AgentId. |
| `toAgentId` | function | Validate and brand a string as AgentId. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionId` | type |
| `AgentId` | type |

---

### `logs.ts`

**Lines**: 331  ·  **Exports**: 25  ·  **Types**: 24

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SerializedMessage` | type | — |
| `LogOption` | type | — |
| `SummaryMessage` | type | — |
| `CustomTitleMessage` | type | — |
| `AiTitleMessage` | type | — |
| `LastPromptMessage` | type | — |
| `TaskSummaryMessage` | type | — |
| `TagMessage` | type | — |
| `AgentNameMessage` | type | — |
| `AgentColorMessage` | type | — |
| `AgentSettingMessage` | type | — |
| `PRLinkMessage` | type | PR link message stored in session transcript. |
| `ModeEntry` | type | — |
| `PersistedWorktreeSession` | type | — |
| `WorktreeStateEntry` | type | — |
| `ContentReplacementEntry` | type | — |
| `FileHistorySnapshotMessage` | type | — |
| `FileAttributionState` | type | Per-file attribution state tracking Claude's character contributions. |
| `AttributionSnapshotMessage` | type | Attribution snapshot message stored in session transcript. |
| `TranscriptMessage` | type | — |
| `SpeculationAcceptMessage` | type | — |
| `ContextCollapseCommitEntry` | type | — |
| `ContextCollapseSnapshotEntry` | type | — |
| `Entry` | type | Spawn trigger state — so the +interval clock picks up where it left off. |
| `sortLogs` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SerializedMessage` | type |
| `LogOption` | type |
| `SummaryMessage` | type |
| `CustomTitleMessage` | type |
| `AiTitleMessage` | type |
| `LastPromptMessage` | type |
| `TaskSummaryMessage` | type |
| `TagMessage` | type |
| `AgentNameMessage` | type |
| `AgentColorMessage` | type |
| `AgentSettingMessage` | type |
| `PRLinkMessage` | type |
| `ModeEntry` | type |
| `PersistedWorktreeSession` | type |
| `WorktreeStateEntry` | type |
| `ContentReplacementEntry` | type |
| `FileHistorySnapshotMessage` | type |
| `FileAttributionState` | type |
| `AttributionSnapshotMessage` | type |
| `TranscriptMessage` | type |
| `SpeculationAcceptMessage` | type |
| `ContextCollapseCommitEntry` | type |
| `ContextCollapseSnapshotEntry` | type |
| `Entry` | type |

---

### `permissions.ts`

Pure permission type definitions extracted to break import cycles.

This file contains only type definitions and constants with no runtime dependencies.
Implementation files remain in src/utils/permissions/ but can now import from here
to avoid circular dependencies.

**Lines**: 442  ·  **Exports**: 31  ·  **Types**: 28

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EXTERNAL_PERMISSION_MODES` | const | — |
| `ExternalPermissionMode` | type | — |
| `InternalPermissionMode` | type | — |
| `PermissionMode` | type | — |
| `INTERNAL_PERMISSION_MODES` | const | — |
| `PERMISSION_MODES` | const | — |
| `PermissionBehavior` | type | — |
| `PermissionRuleSource` | type | Where a permission rule originated from. |
| `PermissionRuleValue` | type | The value of a permission rule - specifies which tool and optional content |
| `PermissionRule` | type | A permission rule with its source and behavior |
| `PermissionUpdateDestination` | type | Where a permission update should be persisted |
| `PermissionUpdate` | type | Update operations for permission configuration |
| `WorkingDirectorySource` | type | Source of an additional working directory permission. |
| `AdditionalWorkingDirectory` | type | An additional directory included in permission scope |
| `PermissionCommandMetadata` | type | Minimal command shape for permission metadata. |
| `PermissionMetadata` | type | Metadata attached to permission decisions |
| `PermissionAllowDecision` | type | Result when permission is granted |
| `PendingClassifierCheck` | type | Metadata for a pending classifier check that will run asynchronously. |
| `PermissionAskDecision` | type | Result when user should be prompted |
| `PermissionDenyDecision` | type | Result when permission is denied |
| `PermissionDecision` | type | A permission decision - allow, ask, or deny |
| `PermissionResult` | type | Permission result with additional passthrough option |
| `PermissionDecisionReason` | type | Explanation of why a permission decision was made |
| `ClassifierResult` | type | — |
| `ClassifierBehavior` | type | — |
| `ClassifierUsage` | type | — |
| `YoloClassifierResult` | type | — |
| `RiskLevel` | type | — |
| `PermissionExplanation` | type | — |
| `ToolPermissionRulesBySource` | type | Mapping of permission rules by their source |
| `ToolPermissionContext` | type | Context needed for permission checking in tools |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExternalPermissionMode` | type |
| `InternalPermissionMode` | type |
| `PermissionMode` | type |
| `PermissionBehavior` | type |
| `PermissionRuleSource` | type |
| `PermissionRuleValue` | type |
| `PermissionRule` | type |
| `PermissionUpdateDestination` | type |
| `PermissionUpdate` | type |
| `WorkingDirectorySource` | type |
| `AdditionalWorkingDirectory` | type |
| `PermissionCommandMetadata` | type |
| `PermissionMetadata` | type |
| `PermissionAllowDecision` | type |
| `PendingClassifierCheck` | type |
| `PermissionAskDecision` | type |
| `PermissionDenyDecision` | type |
| `PermissionDecision` | type |
| `PermissionResult` | type |
| `PermissionDecisionReason` | type |
| `ClassifierResult` | type |
| `ClassifierBehavior` | type |
| `ClassifierUsage` | type |
| `YoloClassifierResult` | type |
| `RiskLevel` | type |
| `PermissionExplanation` | type |
| `ToolPermissionRulesBySource` | type |
| `ToolPermissionContext` | type |

---

### `plugin.ts`

**Lines**: 364  ·  **Exports**: 8  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BuiltinPluginDefinition` | type | Definition for a built-in plugin that ships with the CLI. |
| `PluginRepository` | type | Default enabled state before the user sets a preference (defaults to true) |
| `PluginConfig` | type | — |
| `LoadedPlugin` | type | — |
| `PluginComponent` | type | — |
| `PluginError` | type | — |
| `PluginLoadResult` | type | — |
| `getPluginErrorMessage` | function | Helper function to get a display message from any PluginError |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BuiltinPluginDefinition` | type |
| `PluginRepository` | type |
| `PluginConfig` | type |
| `LoadedPlugin` | type |
| `PluginComponent` | type |
| `PluginError` | type |
| `PluginLoadResult` | type |

---

### `textInputTypes.ts`

**Lines**: 388  ·  **Exports**: 14  ·  **Types**: 12

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InlineGhostText` | type | Inline ghost text for mid-input command autocomplete |
| `BaseTextInputProps` | type | Base props for text input components |
| `VimTextInputProps` | type | Extended props for VimTextInput |
| `VimMode` | type | Vim editor modes |
| `BaseInputState` | type | Common properties for input hook results |
| `TextInputState` | type | State for text input |
| `VimInputState` | type | State for vim input with mode |
| `PromptInputMode` | type | Input modes for the prompt |
| `EditablePromptInputMode` | type | — |
| `QueuePriority` | type | — |
| `QueuedCommand` | type | Queued command type |
| `isValidImagePaste` | function | — |
| `getImagePasteIds` | function | Extract image paste IDs from a QueuedCommand's pastedContents. |
| `OrphanedPermission` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InlineGhostText` | type |
| `BaseTextInputProps` | type |
| `VimTextInputProps` | type |
| `VimMode` | type |
| `BaseInputState` | type |
| `TextInputState` | type |
| `VimInputState` | type |
| `PromptInputMode` | type |
| `EditablePromptInputMode` | type |
| `QueuePriority` | type |
| `QueuedCommand` | type |
| `OrphanedPermission` | type |

---

