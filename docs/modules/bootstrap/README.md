## `bootstrap`

**Path**: `bootstrap`

**Files**: 1  ·  **Exports**: 215  ·  **Lines**: 1759

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`state.ts`](#statets) | 1759 | 215 | — |

### `state.ts`

**Lines**: 1759  ·  **Exports**: 215  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ChannelEntry` | type | — |
| `AttributedCounter` | type | — |
| `getSessionId` | function | — |
| `regenerateSessionId` | function | — |
| `getParentSessionId` | function | — |
| `switchSession` | function | — |
| `onSessionSwitch` | const | — |
| `getSessionProjectDir` | function | Project directory the current session's transcript lives in, or `null` if |
| `getOriginalCwd` | function | — |
| `getProjectRoot` | function | — |
| `setOriginalCwd` | function | — |
| `setProjectRoot` | function | Only for --worktree startup flag. Mid-session EnterWorktreeTool must NOT |
| `getCwdState` | function | — |
| `setCwdState` | function | — |
| `getDirectConnectServerUrl` | function | — |
| `setDirectConnectServerUrl` | function | — |
| `addToTotalDurationState` | function | — |
| `resetTotalDurationStateAndCost_FOR_TESTS_ONLY` | function | — |
| `addToTotalCostState` | function | — |
| `getTotalCostUSD` | function | — |
| `getTotalAPIDuration` | function | — |
| `getTotalDuration` | function | — |
| `getTotalAPIDurationWithoutRetries` | function | — |
| `getTotalToolDuration` | function | — |
| `addToToolDuration` | function | — |
| `getTurnHookDurationMs` | function | — |
| `addToTurnHookDuration` | function | — |
| `resetTurnHookDuration` | function | — |
| `getTurnHookCount` | function | — |
| `getTurnToolDurationMs` | function | — |
| `resetTurnToolDuration` | function | — |
| `getTurnToolCount` | function | — |
| `getTurnClassifierDurationMs` | function | — |
| `addToTurnClassifierDuration` | function | — |
| `resetTurnClassifierDuration` | function | — |
| `getTurnClassifierCount` | function | — |
| `getStatsStore` | function | — |
| `setStatsStore` | function | — |
| `updateLastInteractionTime` | function | — |
| `flushInteractionTime` | function | If an interaction was recorded since the last flush, update the timestamp |
| `addToTotalLinesChanged` | function | — |
| `getTotalLinesAdded` | function | — |
| `getTotalLinesRemoved` | function | — |
| `getTotalInputTokens` | function | — |
| `getTotalOutputTokens` | function | — |
| `getTotalCacheReadInputTokens` | function | — |
| `getTotalCacheCreationInputTokens` | function | — |
| `getTotalWebSearchRequests` | function | — |
| `getTurnOutputTokens` | function | — |
| `getCurrentTurnTokenBudget` | function | — |
| `snapshotOutputTokensForTurn` | function | — |
| `getBudgetContinuationCount` | function | — |
| `incrementBudgetContinuationCount` | function | — |
| `setHasUnknownModelCost` | function | — |
| `hasUnknownModelCost` | function | — |
| `getLastMainRequestId` | function | — |
| `setLastMainRequestId` | function | — |
| `getLastApiCompletionTimestamp` | function | — |
| `setLastApiCompletionTimestamp` | function | — |
| `markPostCompaction` | function | Mark that a compaction just occurred. The next API success event will |
| `consumePostCompaction` | function | Consume the post-compaction flag. Returns true once after compaction, |
| `getLastInteractionTime` | function | — |
| `markScrollActivity` | function | Mark that a scroll event just happened. Background intervals gate on |
| `getIsScrollDraining` | function | True while scroll is actively draining (within 150ms of last event). |
| `waitForScrollIdle` | function | Await this before expensive one-shot work (network, subprocess) that could |
| `getModelUsage` | function | — |
| `getUsageForModel` | function | — |
| `getMainLoopModelOverride` | function | Gets the model override set from the --model CLI flag or after the user |
| `getInitialMainLoopModel` | function | — |
| `setMainLoopModelOverride` | function | — |
| `setInitialMainLoopModel` | function | — |
| `getSdkBetas` | function | — |
| `setSdkBetas` | function | — |
| `resetCostState` | function | — |
| `setCostStateForRestore` | function | Sets cost state values for session restore. |
| `resetStateForTests` | function | — |
| `getModelStrings` | function | — |
| `setModelStrings` | function | — |
| `resetModelStringsForTestingOnly` | function | — |
| `setMeter` | function | — |
| `getMeter` | function | — |
| `getSessionCounter` | function | — |
| `getLocCounter` | function | — |
| `getPrCounter` | function | — |
| `getCommitCounter` | function | — |
| `getCostCounter` | function | — |
| `getTokenCounter` | function | — |
| `getCodeEditToolDecisionCounter` | function | — |
| `getActiveTimeCounter` | function | — |
| `getLoggerProvider` | function | — |
| `setLoggerProvider` | function | — |
| `getEventLogger` | function | — |
| `setEventLogger` | function | — |
| `getMeterProvider` | function | — |
| `setMeterProvider` | function | — |
| `getTracerProvider` | function | — |
| `setTracerProvider` | function | — |
| `getIsNonInteractiveSession` | function | — |
| `getIsInteractive` | function | — |
| `setIsInteractive` | function | — |
| `getClientType` | function | — |
| `setClientType` | function | — |
| `getSdkAgentProgressSummariesEnabled` | function | — |
| `setSdkAgentProgressSummariesEnabled` | function | — |
| `getKairosActive` | function | — |
| `setKairosActive` | function | — |
| `getStrictToolResultPairing` | function | — |
| `setStrictToolResultPairing` | function | — |
| `getUserMsgOptIn` | function | — |
| `setUserMsgOptIn` | function | — |
| `getSessionSource` | function | — |
| `setSessionSource` | function | — |
| `getQuestionPreviewFormat` | function | — |
| `setQuestionPreviewFormat` | function | — |
| `getAgentColorMap` | function | — |
| `getFlagSettingsPath` | function | — |
| `setFlagSettingsPath` | function | — |
| `getFlagSettingsInline` | function | — |
| `setFlagSettingsInline` | function | — |
| `getSessionIngressToken` | function | — |
| `setSessionIngressToken` | function | — |
| `getOauthTokenFromFd` | function | — |
| `setOauthTokenFromFd` | function | — |
| `getApiKeyFromFd` | function | — |
| `setApiKeyFromFd` | function | — |
| `setLastAPIRequest` | function | — |
| `getLastAPIRequest` | function | — |
| `setLastAPIRequestMessages` | function | — |
| `getLastAPIRequestMessages` | function | — |
| `setLastClassifierRequests` | function | — |
| `getLastClassifierRequests` | function | — |
| `setCachedClaudeMdContent` | function | — |
| `getCachedClaudeMdContent` | function | — |
| `addToInMemoryErrorLog` | function | — |
| `getAllowedSettingSources` | function | — |
| `setAllowedSettingSources` | function | — |
| `preferThirdPartyAuthentication` | function | — |
| `setInlinePlugins` | function | — |
| `getInlinePlugins` | function | — |
| `setChromeFlagOverride` | function | — |
| `getChromeFlagOverride` | function | — |
| `setUseCoworkPlugins` | function | — |
| `getUseCoworkPlugins` | function | — |
| `setSessionBypassPermissionsMode` | function | — |
| `getSessionBypassPermissionsMode` | function | — |
| `setScheduledTasksEnabled` | function | — |
| `getScheduledTasksEnabled` | function | — |
| `SessionCronTask` | type | — |
| `getSessionCronTasks` | function | — |
| `addSessionCronTask` | function | — |
| `removeSessionCronTasks` | function | Returns the number of tasks actually removed. Callers use this to skip |
| `setSessionTrustAccepted` | function | — |
| `getSessionTrustAccepted` | function | — |
| `setSessionPersistenceDisabled` | function | — |
| `isSessionPersistenceDisabled` | function | — |
| `hasExitedPlanModeInSession` | function | — |
| `setHasExitedPlanMode` | function | — |
| `needsPlanModeExitAttachment` | function | — |
| `setNeedsPlanModeExitAttachment` | function | — |
| `handlePlanModeTransition` | function | — |
| `needsAutoModeExitAttachment` | function | — |
| `setNeedsAutoModeExitAttachment` | function | — |
| `handleAutoModeTransition` | function | — |
| `hasShownLspRecommendationThisSession` | function | — |
| `setLspRecommendationShownThisSession` | function | — |
| `setInitJsonSchema` | function | — |
| `getInitJsonSchema` | function | — |
| `registerHookCallbacks` | function | — |
| `getRegisteredHooks` | function | — |
| `clearRegisteredHooks` | function | — |
| `clearRegisteredPluginHooks` | function | — |
| `resetSdkInitState` | function | — |
| `getPlanSlugCache` | function | — |
| `getSessionCreatedTeams` | function | — |
| `setTeleportedSessionInfo` | function | — |
| `getTeleportedSessionInfo` | function | — |
| `markFirstTeleportMessageLogged` | function | — |
| `InvokedSkillInfo` | type | — |
| `addInvokedSkill` | function | — |
| `getInvokedSkills` | function | — |
| `getInvokedSkillsForAgent` | function | — |
| `clearInvokedSkills` | function | — |
| `clearInvokedSkillsForAgent` | function | — |
| `addSlowOperation` | function | — |
| `getSlowOperations` | function | — |
| `getMainThreadAgentType` | function | — |
| `setMainThreadAgentType` | function | — |
| `getIsRemoteMode` | function | — |
| `setIsRemoteMode` | function | — |
| `getSystemPromptSectionCache` | function | — |
| `setSystemPromptSectionCacheEntry` | function | — |
| `clearSystemPromptSectionState` | function | — |
| `getLastEmittedDate` | function | — |
| `setLastEmittedDate` | function | — |
| `getAdditionalDirectoriesForClaudeMd` | function | — |
| `setAdditionalDirectoriesForClaudeMd` | function | — |
| `getAllowedChannels` | function | — |
| `setAllowedChannels` | function | — |
| `getHasDevChannels` | function | — |
| `setHasDevChannels` | function | — |
| `getPromptCache1hAllowlist` | function | — |
| `setPromptCache1hAllowlist` | function | — |
| `getPromptCache1hEligible` | function | — |
| `setPromptCache1hEligible` | function | — |
| `getAfkModeHeaderLatched` | function | — |
| `setAfkModeHeaderLatched` | function | — |
| `getFastModeHeaderLatched` | function | — |
| `setFastModeHeaderLatched` | function | — |
| `getCacheEditingHeaderLatched` | function | — |
| `setCacheEditingHeaderLatched` | function | — |
| `getThinkingClearLatched` | function | — |
| `setThinkingClearLatched` | function | — |
| `clearBetaHeaderLatches` | function | Reset beta header latches to null. Called on /clear and /compact so a |
| `getPromptId` | function | — |
| `setPromptId` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RegisteredHookMatcher` | type |
| `ChannelEntry` | type |
| `AttributedCounter` | type |
| `State` | type |
| `SessionCronTask` | type |
| `InvokedSkillInfo` | type |

---

