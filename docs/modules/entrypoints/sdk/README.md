### `entrypoints/sdk`

SDK Core Types - Common serializable types used by both SDK consumers and SDK builders.

**Path**: `entrypoints` › `sdk`

**Files**: 3  ·  **Exports**: 179  ·  **Lines**: 2617

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`controlSchemas.ts`](#controlSchemasts) | 664 | 42 | SDK Control Schemas - Zod schemas for the control protocol. |
| [`coreSchemas.ts`](#coreSchemasts) | 1890 | 135 | SDK Core Schemas - Zod schemas for serializable SDK data types. |
| [`coreTypes.ts`](#coreTypests) | 63 | 2 | SDK Core Types - Common serializable types used by both SDK consumers and SDK builders. |

### `controlSchemas.ts`

SDK Control Schemas - Zod schemas for the control protocol.

These schemas define the control protocol between SDK implementations and the CLI.
Used by SDK builders (e.g., Python SDK) to communicate with the CLI process.

SDK consumers should use coreSchemas.ts instead.

**Lines**: 664  ·  **Exports**: 42  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `JSONRPCMessagePlaceholder` | const | — |
| `SDKHookCallbackMatcherSchema` | const | — |
| `SDKControlInitializeRequestSchema` | const | — |
| `SDKControlInitializeResponseSchema` | const | — |
| `SDKControlInterruptRequestSchema` | const | — |
| `SDKControlPermissionRequestSchema` | const | — |
| `SDKControlSetPermissionModeRequestSchema` | const | — |
| `SDKControlSetModelRequestSchema` | const | — |
| `SDKControlSetMaxThinkingTokensRequestSchema` | const | — |
| `SDKControlMcpStatusRequestSchema` | const | — |
| `SDKControlMcpStatusResponseSchema` | const | — |
| `SDKControlGetContextUsageRequestSchema` | const | — |
| `SDKControlGetContextUsageResponseSchema` | const | — |
| `SDKControlRewindFilesRequestSchema` | const | — |
| `SDKControlRewindFilesResponseSchema` | const | — |
| `SDKControlCancelAsyncMessageRequestSchema` | const | — |
| `SDKControlCancelAsyncMessageResponseSchema` | const | — |
| `SDKControlSeedReadStateRequestSchema` | const | — |
| `SDKHookCallbackRequestSchema` | const | — |
| `SDKControlMcpMessageRequestSchema` | const | — |
| `SDKControlMcpSetServersRequestSchema` | const | — |
| `SDKControlMcpSetServersResponseSchema` | const | — |
| `SDKControlReloadPluginsRequestSchema` | const | — |
| `SDKControlReloadPluginsResponseSchema` | const | — |
| `SDKControlMcpReconnectRequestSchema` | const | — |
| `SDKControlMcpToggleRequestSchema` | const | — |
| `SDKControlStopTaskRequestSchema` | const | — |
| `SDKControlApplyFlagSettingsRequestSchema` | const | — |
| `SDKControlGetSettingsRequestSchema` | const | — |
| `SDKControlGetSettingsResponseSchema` | const | — |
| `SDKControlElicitationRequestSchema` | const | — |
| `SDKControlElicitationResponseSchema` | const | — |
| `SDKControlRequestInnerSchema` | const | — |
| `SDKControlRequestSchema` | const | — |
| `ControlResponseSchema` | const | — |
| `ControlErrorResponseSchema` | const | — |
| `SDKControlResponseSchema` | const | — |
| `SDKControlCancelRequestSchema` | const | — |
| `SDKKeepAliveMessageSchema` | const | — |
| `SDKUpdateEnvironmentVariablesMessageSchema` | const | — |
| `StdoutMessageSchema` | const | — |
| `StdinMessageSchema` | const | — |

---

### `coreSchemas.ts`

SDK Core Schemas - Zod schemas for serializable SDK data types.

These schemas are the single source of truth for SDK data types.
TypeScript types are generated from these schemas and committed for IDE support.

@see scripts/generate-sdk-types.ts for type generation

**Lines**: 1890  ·  **Exports**: 135  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelUsageSchema` | const | — |
| `OutputFormatTypeSchema` | const | — |
| `BaseOutputFormatSchema` | const | — |
| `JsonSchemaOutputFormatSchema` | const | — |
| `OutputFormatSchema` | const | — |
| `ApiKeySourceSchema` | const | — |
| `ConfigScopeSchema` | const | — |
| `SdkBetaSchema` | const | — |
| `ThinkingAdaptiveSchema` | const | — |
| `ThinkingEnabledSchema` | const | — |
| `ThinkingDisabledSchema` | const | — |
| `ThinkingConfigSchema` | const | — |
| `McpStdioServerConfigSchema` | const | — |
| `McpSSEServerConfigSchema` | const | — |
| `McpHttpServerConfigSchema` | const | — |
| `McpSdkServerConfigSchema` | const | — |
| `McpServerConfigForProcessTransportSchema` | const | — |
| `McpClaudeAIProxyServerConfigSchema` | const | — |
| `McpServerStatusConfigSchema` | const | — |
| `McpServerStatusSchema` | const | — |
| `McpSetServersResultSchema` | const | — |
| `PermissionUpdateDestinationSchema` | const | — |
| `PermissionBehaviorSchema` | const | — |
| `PermissionRuleValueSchema` | const | — |
| `PermissionUpdateSchema` | const | — |
| `PermissionDecisionClassificationSchema` | const | — |
| `PermissionResultSchema` | const | — |
| `PermissionModeSchema` | const | — |
| `HOOK_EVENTS` | const | — |
| `HookEventSchema` | const | — |
| `BaseHookInputSchema` | const | — |
| `PreToolUseHookInputSchema` | const | — |
| `PermissionRequestHookInputSchema` | const | — |
| `PostToolUseHookInputSchema` | const | — |
| `PostToolUseFailureHookInputSchema` | const | — |
| `PermissionDeniedHookInputSchema` | const | — |
| `NotificationHookInputSchema` | const | — |
| `UserPromptSubmitHookInputSchema` | const | — |
| `SessionStartHookInputSchema` | const | — |
| `SetupHookInputSchema` | const | — |
| `StopHookInputSchema` | const | — |
| `StopFailureHookInputSchema` | const | — |
| `SubagentStartHookInputSchema` | const | — |
| `SubagentStopHookInputSchema` | const | — |
| `PreCompactHookInputSchema` | const | — |
| `PostCompactHookInputSchema` | const | — |
| `TeammateIdleHookInputSchema` | const | — |
| `TaskCreatedHookInputSchema` | const | — |
| `TaskCompletedHookInputSchema` | const | — |
| `ElicitationHookInputSchema` | const | — |
| `ElicitationResultHookInputSchema` | const | — |
| `CONFIG_CHANGE_SOURCES` | const | — |
| `ConfigChangeHookInputSchema` | const | — |
| `INSTRUCTIONS_LOAD_REASONS` | const | — |
| `INSTRUCTIONS_MEMORY_TYPES` | const | — |
| `InstructionsLoadedHookInputSchema` | const | — |
| `WorktreeCreateHookInputSchema` | const | — |
| `WorktreeRemoveHookInputSchema` | const | — |
| `CwdChangedHookInputSchema` | const | — |
| `FileChangedHookInputSchema` | const | — |
| `EXIT_REASONS` | const | — |
| `ExitReasonSchema` | const | — |
| `SessionEndHookInputSchema` | const | — |
| `HookInputSchema` | const | — |
| `AsyncHookJSONOutputSchema` | const | — |
| `PreToolUseHookSpecificOutputSchema` | const | — |
| `UserPromptSubmitHookSpecificOutputSchema` | const | — |
| `SessionStartHookSpecificOutputSchema` | const | — |
| `SetupHookSpecificOutputSchema` | const | — |
| `SubagentStartHookSpecificOutputSchema` | const | — |
| `PostToolUseHookSpecificOutputSchema` | const | — |
| `PostToolUseFailureHookSpecificOutputSchema` | const | — |
| `PermissionDeniedHookSpecificOutputSchema` | const | — |
| `NotificationHookSpecificOutputSchema` | const | — |
| `PermissionRequestHookSpecificOutputSchema` | const | — |
| `CwdChangedHookSpecificOutputSchema` | const | — |
| `FileChangedHookSpecificOutputSchema` | const | — |
| `SyncHookJSONOutputSchema` | const | — |
| `ElicitationHookSpecificOutputSchema` | const | — |
| `ElicitationResultHookSpecificOutputSchema` | const | — |
| `WorktreeCreateHookSpecificOutputSchema` | const | — |
| `HookJSONOutputSchema` | const | — |
| `PromptRequestOptionSchema` | const | — |
| `PromptRequestSchema` | const | — |
| `PromptResponseSchema` | const | — |
| `SlashCommandSchema` | const | — |
| `AgentInfoSchema` | const | — |
| `ModelInfoSchema` | const | — |
| `AccountInfoSchema` | const | — |
| `AgentMcpServerSpecSchema` | const | — |
| `AgentDefinitionSchema` | const | — |
| `SettingSourceSchema` | const | — |
| `SdkPluginConfigSchema` | const | — |
| `RewindFilesResultSchema` | const | — |
| `APIUserMessagePlaceholder` | const | Placeholder for APIUserMessage from @anthropic-ai/sdk |
| `APIAssistantMessagePlaceholder` | const | Placeholder for APIAssistantMessage from @anthropic-ai/sdk |
| `RawMessageStreamEventPlaceholder` | const | Placeholder for RawMessageStreamEvent from @anthropic-ai/sdk |
| `UUIDPlaceholder` | const | Placeholder for UUID from crypto |
| `NonNullableUsagePlaceholder` | const | Placeholder for NonNullableUsage (mapped type over Usage) |
| `SDKAssistantMessageErrorSchema` | const | — |
| `SDKStatusSchema` | const | — |
| `SDKUserMessageSchema` | const | — |
| `SDKUserMessageReplaySchema` | const | — |
| `SDKRateLimitInfoSchema` | const | — |
| `SDKAssistantMessageSchema` | const | — |
| `SDKRateLimitEventSchema` | const | — |
| `SDKStreamlinedTextMessageSchema` | const | — |
| `SDKStreamlinedToolUseSummaryMessageSchema` | const | — |
| `SDKPermissionDenialSchema` | const | — |
| `SDKResultSuccessSchema` | const | — |
| `SDKResultErrorSchema` | const | — |
| `SDKResultMessageSchema` | const | — |
| `SDKSystemMessageSchema` | const | — |
| `SDKPartialAssistantMessageSchema` | const | — |
| `SDKCompactBoundaryMessageSchema` | const | — |
| `SDKStatusMessageSchema` | const | — |
| `SDKPostTurnSummaryMessageSchema` | const | — |
| `SDKAPIRetryMessageSchema` | const | — |
| `SDKLocalCommandOutputMessageSchema` | const | — |
| `SDKHookStartedMessageSchema` | const | — |
| `SDKHookProgressMessageSchema` | const | — |
| `SDKHookResponseMessageSchema` | const | — |
| `SDKToolProgressMessageSchema` | const | — |
| `SDKAuthStatusMessageSchema` | const | — |
| `SDKFilesPersistedEventSchema` | const | — |
| `SDKTaskNotificationMessageSchema` | const | — |
| `SDKTaskStartedMessageSchema` | const | — |
| `SDKSessionStateChangedMessageSchema` | const | — |
| `SDKTaskProgressMessageSchema` | const | — |
| `SDKToolUseSummaryMessageSchema` | const | — |
| `SDKElicitationCompleteMessageSchema` | const | — |
| `SDKPromptSuggestionMessageSchema` | const | @internal |
| `SDKSessionInfoSchema` | const | — |
| `SDKMessageSchema` | const | — |
| `FastModeStateSchema` | const | — |

---

### `coreTypes.ts`

SDK Core Types - Common serializable types used by both SDK consumers and SDK builders.

Types are generated from Zod schemas in coreSchemas.ts.
To modify types:
1. Edit Zod schemas in coreSchemas.ts
2. Run: bun scripts/generate-sdk-types.ts

Schemas are available in coreSchemas.ts for runtime validation but are not
part of the public API.
Re-export sandbox types for SDK consumers

**Lines**: 63  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HOOK_EVENTS` | const | — |
| `EXIT_REASONS` | const | — |

---

