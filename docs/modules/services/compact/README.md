### `services/compact`

EXPERIMENT: Session memory compaction

**Path**: `services` › `compact`

**Files**: 11  ·  **Exports**: 72  ·  **Lines**: 3971

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`apiMicrocompact.ts`](#apiMicrocompactts) | 154 | 3 | — |
| [`autoCompact.ts`](#autoCompactts) | 352 | 11 | — |
| [`compact.ts`](#compactts) | 1706 | 25 | — |
| [`compactWarningHook.ts`](#compactWarningHookts) | 17 | 1 | — |
| [`compactWarningState.ts`](#compactWarningStatets) | 19 | 3 | — |
| [`grouping.ts`](#groupingts) | 64 | 1 | — |
| [`microCompact.ts`](#microCompactts) | 531 | 11 | — |
| [`postCompactCleanup.ts`](#postCompactCleanupts) | 78 | 1 | — |
| [`prompt.ts`](#promptts) | 375 | 4 | — |
| [`sessionMemoryCompact.ts`](#sessionMemoryCompactts) | 631 | 10 | EXPERIMENT: Session memory compaction |
| [`timeBasedMCConfig.ts`](#timeBasedMCConfigts) | 44 | 2 | — |

### `apiMicrocompact.ts`

**Lines**: 154  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ContextEditStrategy` | type | — |
| `ContextManagementConfig` | type | — |
| `getAPIContextManagement` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ContextEditStrategy` | type |
| `ContextManagementConfig` | type |

---

### `autoCompact.ts`

**Lines**: 352  ·  **Exports**: 11  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getEffectiveContextWindowSize` | function | — |
| `AutoCompactTrackingState` | type | — |
| `AUTOCOMPACT_BUFFER_TOKENS` | const | — |
| `WARNING_THRESHOLD_BUFFER_TOKENS` | const | — |
| `ERROR_THRESHOLD_BUFFER_TOKENS` | const | — |
| `MANUAL_COMPACT_BUFFER_TOKENS` | const | — |
| `getAutoCompactThreshold` | function | — |
| `calculateTokenWarningState` | function | — |
| `isAutoCompactEnabled` | function | — |
| `shouldAutoCompact` | function | — |
| `autoCompactIfNeeded` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CompactionResult` | type |
| `RecompactionInfo` | type |
| `AutoCompactTrackingState` | type |

---

### `compact.ts`

**Lines**: 1706  ·  **Exports**: 25  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `POST_COMPACT_MAX_FILES_TO_RESTORE` | const | — |
| `POST_COMPACT_TOKEN_BUDGET` | const | — |
| `POST_COMPACT_MAX_TOKENS_PER_FILE` | const | — |
| `POST_COMPACT_MAX_TOKENS_PER_SKILL` | const | — |
| `POST_COMPACT_SKILLS_TOKEN_BUDGET` | const | — |
| `stripImagesFromMessages` | function | — |
| `stripReinjectedAttachments` | function | — |
| `ERROR_MESSAGE_NOT_ENOUGH_MESSAGES` | const | — |
| `truncateHeadForPTLRetry` | function | — |
| `ERROR_MESSAGE_PROMPT_TOO_LONG` | const | — |
| `ERROR_MESSAGE_USER_ABORT` | const | — |
| `ERROR_MESSAGE_INCOMPLETE_RESPONSE` | const | — |
| `CompactionResult` | interface | — |
| `RecompactionInfo` | type | Diagnosis context passed from autoCompactIfNeeded into compactConversation. |
| `buildPostCompactMessages` | function | Build the base post-compact messages array from a CompactionResult. |
| `annotateBoundaryWithPreservedSegment` | function | — |
| `mergeHookInstructions` | function | Merges user-supplied custom instructions with hook-provided instructions. |
| `compactConversation` | function | Creates a compact version of a conversation by summarizing older messages |
| `partialCompactConversation` | function | — |
| `createCompactCanUseTool` | function | — |
| `createPostCompactFileAttachments` | function | — |
| `createPlanAttachmentIfNeeded` | function | Creates a plan file attachment if a plan file exists for the current session. |
| `createSkillAttachmentIfNeeded` | function | — |
| `createPlanModeAttachmentIfNeeded` | function | — |
| `createAsyncAgentAttachmentsIfNeeded` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CacheSafeParams` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `CompactionResult` | interface |
| `RecompactionInfo` | type |

---

### `compactWarningHook.ts`

**Lines**: 17  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useCompactWarningSuppression` | function | — |

---

### `compactWarningState.ts`

**Lines**: 19  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `compactWarningStore` | const | Tracks whether the "context left until autocompact" warning should be suppressed. |
| `suppressCompactWarning` | function | Suppress the compact warning. Call after successful compaction. |
| `clearCompactWarningSuppression` | function | Clear the compact warning suppression. Called at start of new compact attempt. |

---

### `grouping.ts`

**Lines**: 64  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `groupMessagesByApiRound` | function | — |

---

### `microCompact.ts`

**Lines**: 531  ·  **Exports**: 11  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TIME_BASED_MC_CLEARED_MESSAGE` | const | — |
| `consumePendingCacheEdits` | function | Get new pending cache edits to be included in the next API request. |
| `getPinnedCacheEdits` | function | Get all previously-pinned cache edits that must be re-sent at their |
| `pinCacheEdits` | function | Pin a new cache_edits block to a specific user message position. |
| `markToolsSentToAPIState` | function | Marks all registered tools as sent to the API. |
| `resetMicrocompactState` | function | — |
| `estimateMessageTokens` | function | Estimate token count for messages by extracting text content |
| `PendingCacheEdits` | type | — |
| `MicrocompactResult` | type | — |
| `microcompactMessages` | function | — |
| `evaluateTimeBasedTrigger` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `TimeBasedMCConfig` | type |
| `PendingCacheEdits` | type |
| `MicrocompactResult` | type |

---

### `postCompactCleanup.ts`

**Lines**: 78  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `runPostCompactCleanup` | function | — |

---

### `prompt.ts`

**Lines**: 375  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPartialCompactPrompt` | function | — |
| `getCompactPrompt` | function | — |
| `formatCompactSummary` | function | — |
| `getCompactUserSummaryMessage` | function | — |

---

### `sessionMemoryCompact.ts`

EXPERIMENT: Session memory compaction

**Lines**: 631  ·  **Exports**: 10  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SessionMemoryCompactConfig` | type | Configuration for session memory compaction thresholds |
| `DEFAULT_SM_COMPACT_CONFIG` | const | Maximum tokens to preserve after compaction (hard cap) |
| `setSessionMemoryCompactConfig` | function | Set the session memory compact configuration |
| `getSessionMemoryCompactConfig` | function | Get the current session memory compact configuration |
| `resetSessionMemoryCompactConfig` | function | Reset config state (useful for testing) |
| `hasTextBlocks` | function | Check if a message contains text blocks (text content for user/assistant interaction) |
| `adjustIndexToPreserveAPIInvariants` | function | — |
| `calculateMessagesToKeepIndex` | function | — |
| `shouldUseSessionMemoryCompaction` | function | Check if we should use session memory for compaction |
| `trySessionMemoryCompaction` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CompactionResult` | type |
| `SessionMemoryCompactConfig` | type |

---

### `timeBasedMCConfig.ts`

**Lines**: 44  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TimeBasedMCConfig` | type | — |
| `getTimeBasedMCConfig` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TimeBasedMCConfig` | type |

---

