## `hooks`

REPL integration hook for `claude ssh` sessions.

**Path**: `hooks`

**Files**: 83  ·  **Exports**: 150  ·  **Lines**: 16559

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`fileSuggestions.ts`](#fileSuggestionsts) | 812 | 10 | — |
| [`renderPlaceholder.ts`](#renderPlaceholderts) | 52 | 1 | — |
| [`unifiedSuggestions.ts`](#unifiedSuggestionsts) | 203 | 1 | — |
| [`useAfterFirstRender.ts`](#useAfterFirstRenderts) | 18 | 1 | — |
| [`useApiKeyVerification.ts`](#useApiKeyVerificationts) | 85 | 3 | — |
| [`useArrowKeyHistory.tsx`](#useArrowKeyHistorytsx) | 229 | 2 | — |
| [`useAssistantHistory.ts`](#useAssistantHistoryts) | 251 | 1 | — |
| [`useAwaySummary.ts`](#useAwaySummaryts) | 126 | 1 | — |
| [`useBackgroundTaskNavigation.ts`](#useBackgroundTaskNavigationts) | 252 | 1 | — |
| [`useBlink.ts`](#useBlinkts) | 35 | 1 | — |
| [`useCancelRequest.ts`](#useCancelRequestts) | 277 | 1 | CancelRequestHandler component for handling cancel/escape keybinding. |
| [`useCanUseTool.tsx`](#useCanUseTooltsx) | 204 | 2 | — |
| [`useChromeExtensionNotification.tsx`](#useChromeExtensionNotificationtsx) | 50 | 1 | — |
| [`useClaudeCodeHintRecommendation.tsx`](#useClaudeCodeHintRecommendationtsx) | 129 | 1 | — |
| [`useClipboardImageHint.ts`](#useClipboardImageHintts) | 78 | 1 | — |
| [`useCommandKeybindings.tsx`](#useCommandKeybindingstsx) | 108 | 1 | — |
| [`useCommandQueue.ts`](#useCommandQueuets) | 16 | 1 | — |
| [`useCopyOnSelect.ts`](#useCopyOnSelectts) | 99 | 2 | — |
| [`useDeferredHookMessages.ts`](#useDeferredHookMessagests) | 47 | 1 | — |
| [`useDiffData.ts`](#useDiffDatats) | 111 | 3 | — |
| [`useDiffInIDE.ts`](#useDiffInIDEts) | 380 | 2 | — |
| [`useDirectConnect.ts`](#useDirectConnectts) | 230 | 1 | — |
| [`useDoublePress.ts`](#useDoublePressts) | 63 | 2 | Creates a function that calls one function on the first call and another |
| [`useDynamicConfig.ts`](#useDynamicConfigts) | 23 | 1 | — |
| [`useElapsedTime.ts`](#useElapsedTimets) | 38 | 1 | — |
| [`useExitOnCtrlCD.ts`](#useExitOnCtrlCDts) | 96 | 2 | — |
| [`useExitOnCtrlCDWithKeybindings.ts`](#useExitOnCtrlCDWithKeybindingsts) | 25 | 1 | — |
| [`useFileHistorySnapshotInit.ts`](#useFileHistorySnapshotInitts) | 26 | 1 | — |
| [`useGlobalKeybindings.tsx`](#useGlobalKeybindingstsx) | 249 | 1 | Component that registers global keybinding handlers. |
| [`useHistorySearch.ts`](#useHistorySearchts) | 304 | 1 | — |
| [`useIdeAtMentioned.ts`](#useIdeAtMentionedts) | 77 | 2 | — |
| [`useIdeConnectionStatus.ts`](#useIdeConnectionStatusts) | 34 | 2 | — |
| [`useIDEIntegration.tsx`](#useIDEIntegrationtsx) | 70 | 1 | — |
| [`useIdeLogging.ts`](#useIdeLoggingts) | 42 | 1 | — |
| [`useIdeSelection.ts`](#useIdeSelectionts) | 151 | 4 | — |
| [`useInboxPoller.ts`](#useInboxPollerts) | 970 | 1 | — |
| [`useInputBuffer.ts`](#useInputBufferts) | 133 | 4 | — |
| [`useIssueFlagBanner.ts`](#useIssueFlagBannerts) | 134 | 3 | — |
| [`useLogMessages.ts`](#useLogMessagests) | 120 | 1 | — |
| [`useLspPluginRecommendation.tsx`](#useLspPluginRecommendationtsx) | 194 | 2 | — |
| [`useMailboxBridge.ts`](#useMailboxBridgets) | 22 | 1 | — |
| [`useMainLoopModel.ts`](#useMainLoopModelts) | 35 | 1 | — |
| [`useManagePlugins.ts`](#useManagePluginsts) | 305 | 1 | — |
| [`useMemoryUsage.ts`](#useMemoryUsagets) | 40 | 3 | — |
| [`useMergedClients.ts`](#useMergedClientsts) | 24 | 2 | — |
| [`useMergedCommands.ts`](#useMergedCommandsts) | 16 | 1 | — |
| [`useMergedTools.ts`](#useMergedToolsts) | 45 | 1 | — |
| [`useMinDisplayTime.ts`](#useMinDisplayTimets) | 36 | 1 | — |
| [`useNotifyAfterTimeout.ts`](#useNotifyAfterTimeoutts) | 66 | 2 | — |
| [`useOfficialMarketplaceNotification.tsx`](#useOfficialMarketplaceNotificationtsx) | 48 | 1 | — |
| [`usePasteHandler.ts`](#usePasteHandlerts) | 286 | 1 | — |
| [`usePluginRecommendationBase.tsx`](#usePluginRecommendationBasetsx) | 105 | 2 | — |
| [`usePromptsFromClaudeInChrome.tsx`](#usePromptsFromClaudeInChrometsx) | 71 | 1 | — |
| [`usePromptSuggestion.ts`](#usePromptSuggestionts) | 178 | 1 | — |
| [`usePrStatus.ts`](#usePrStatusts) | 107 | 2 | — |
| [`useQueueProcessor.ts`](#useQueueProcessorts) | 69 | 1 | — |
| [`useRemoteSession.ts`](#useRemoteSessionts) | 606 | 1 | — |
| [`useReplBridge.tsx`](#useReplBridgetsx) | 723 | 2 | — |
| [`useScheduledTasks.ts`](#useScheduledTasksts) | 140 | 1 | — |
| [`useSearchInput.ts`](#useSearchInputts) | 365 | 1 | — |
| [`useSessionBackgrounding.ts`](#useSessionBackgroundingts) | 159 | 1 | Hook for managing session backgrounding (Ctrl+B to background/foreground sessions). |
| [`useSettings.ts`](#useSettingsts) | 18 | 2 | — |
| [`useSettingsChange.ts`](#useSettingsChangets) | 26 | 1 | — |
| [`useSkillImprovementSurvey.ts`](#useSkillImprovementSurveyts) | 106 | 1 | — |
| [`useSkillsChange.ts`](#useSkillsChangets) | 63 | 1 | — |
| [`useSSHSession.ts`](#useSSHSessionts) | 242 | 1 | REPL integration hook for `claude ssh` sessions. |
| [`useSwarmInitialization.ts`](#useSwarmInitializationts) | 82 | 1 | Swarm Initialization Hook |
| [`useSwarmPermissionPoller.ts`](#useSwarmPermissionPollerts) | 331 | 11 | Swarm Permission Poller Hook |
| [`useTaskListWatcher.ts`](#useTaskListWatcherts) | 222 | 1 | — |
| [`useTasksV2.ts`](#useTasksV2ts) | 251 | 2 | — |
| [`useTeammateViewAutoExit.ts`](#useTeammateViewAutoExitts) | 64 | 1 | — |
| [`useTeleportResume.tsx`](#useTeleportResumetsx) | 85 | 3 | — |
| [`useTerminalSize.ts`](#useTerminalSizets) | 16 | 1 | — |
| [`useTextInput.ts`](#useTextInputts) | 530 | 2 | — |
| [`useTimeout.ts`](#useTimeoutts) | 15 | 1 | — |
| [`useTurnDiffs.ts`](#useTurnDiffsts) | 214 | 3 | — |
| [`useTypeahead.tsx`](#useTypeaheadtsx) | 1385 | 6 | — |
| [`useUpdateNotification.ts`](#useUpdateNotificationts) | 35 | 3 | — |
| [`useVimInput.ts`](#useVimInputts) | 317 | 1 | — |
| [`useVirtualScroll.ts`](#useVirtualScrollts) | 722 | 2 | — |
| [`useVoice.ts`](#useVoicets) | 1145 | 4 | React hook for hold-to-talk voice input using Anthropic voice_stream STT. |
| [`useVoiceEnabled.ts`](#useVoiceEnabledts) | 26 | 1 | — |
| [`useVoiceIntegration.tsx`](#useVoiceIntegrationtsx) | 677 | 3 | — |

### Subdirectories

- [`notifs/`](notifs/README.md) — 16 files
- [`toolPermission/`](toolPermission/README.md) — 2 files

### `fileSuggestions.ts`

**Lines**: 812  ·  **Exports**: 10  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `onIndexBuildComplete` | const | — |
| `clearFileSuggestionCaches` | function | Clear all file suggestion caches. |
| `pathListSignature` | function | — |
| `getDirectoryNames` | function | — |
| `getDirectoryNamesAsync` | function | Async variant: yields every ~10k files so 270k+ file lists don't block |
| `getPathsForSuggestions` | function | Gets both files and their directory paths for providing path suggestions |
| `findLongestCommonPrefix` | function | Finds the longest common prefix among an array of suggestion items |
| `startBackgroundCacheRefresh` | function | — |
| `generateFileSuggestions` | function | Generate file suggestions for the current input and cursor position |
| `applyFileSuggestion` | function | Apply a file suggestion to the input |

---

### `renderPlaceholder.ts`

**Lines**: 52  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderPlaceholder` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PlaceholderRendererProps` | type |

---

### `unifiedSuggestions.ts`

**Lines**: 203  ·  **Exports**: 1  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateUnifiedSuggestions` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileSuggestionSource` | type |
| `McpResourceSuggestionSource` | type |
| `AgentSuggestionSource` | type |
| `SuggestionSource` | type |
| `ScoredSource` | type |

---

### `useAfterFirstRender.ts`

**Lines**: 18  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useAfterFirstRender` | function | — |

---

### `useApiKeyVerification.ts`

**Lines**: 85  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `VerificationStatus` | type | — |
| `ApiKeyVerificationResult` | type | — |
| `useApiKeyVerification` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `VerificationStatus` | type |
| `ApiKeyVerificationResult` | type |

---

### `useArrowKeyHistory.tsx`

**Lines**: 229  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HistoryMode` | type | — |
| `useArrowKeyHistory` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HistoryMode` | type |

---

### `useAssistantHistory.ts`

**Lines**: 251  ·  **Exports**: 1  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useAssistantHistory` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RefObject` | type |
| `HistoryAuthCtx` | type |
| `HistoryPage` | type |
| `Props` | type |
| `Result` | type |

---

### `useAwaySummary.ts`

**Lines**: 126  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useAwaySummary` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetMessages` | type |

---

### `useBackgroundTaskNavigation.ts`

**Lines**: 252  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useBackgroundTaskNavigation` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AppState` | type |
| `InProcessTeammateTaskState` | type |

---

### `useBlink.ts`

**Lines**: 35  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useBlink` | function | — |

---

### `useCancelRequest.ts`

CancelRequestHandler component for handling cancel/escape keybinding.

Must be rendered inside KeybindingSetup to have access to the keybinding context.
This component renders nothing - it just registers the cancel keybinding handler.

**Lines**: 277  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CancelRequestHandler` | function | Component that handles cancel requests via keybinding. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CancelRequestHandlerProps` | type |

---

### `useCanUseTool.tsx`

**Lines**: 204  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CanUseToolFn` | type | — |
| `default (useCanUseTool)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CanUseToolFn` | type |

---

### `useChromeExtensionNotification.tsx`

**Lines**: 50  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useChromeExtensionNotification` | function | — |

---

### `useClaudeCodeHintRecommendation.tsx`

**Lines**: 129  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useClaudeCodeHintRecommendation` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UseClaudeCodeHintRecommendationResult` | type |

---

### `useClipboardImageHint.ts`

**Lines**: 78  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useClipboardImageHint` | function | — |

---

### `useCommandKeybindings.tsx`

**Lines**: 108  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CommandKeybindingHandlers` | function | Registers keybinding handlers for all "command:*" actions found in the |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `useCommandQueue.ts`

**Lines**: 16  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useCommandQueue` | function | React hook to subscribe to the unified command queue. |

---

### `useCopyOnSelect.ts`

**Lines**: 99  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useCopyOnSelect` | function | — |
| `useSelectionBgColor` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Selection` | type |

---

### `useDeferredHookMessages.ts`

**Lines**: 47  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useDeferredHookMessages` | function | — |

---

### `useDiffData.ts`

**Lines**: 111  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DiffFile` | type | — |
| `DiffData` | type | — |
| `useDiffData` | function | Hook to fetch current git diff data on demand. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `GitDiffResult` | type |
| `GitDiffStats` | type |
| `DiffFile` | type |
| `DiffData` | type |

---

### `useDiffInIDE.ts`

**Lines**: 380  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useDiffInIDE` | function | — |
| `computeEditsFromContents` | function | Re-computes the edits from the old and new contents. This is necessary |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `useDirectConnect.ts`

**Lines**: 230  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useDirectConnect` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DirectConnectConfig` | type |
| `UseDirectConnectResult` | type |
| `UseDirectConnectProps` | type |

---

### `useDoublePress.ts`

Creates a function that calls one function on the first call and another
function on the second call within a certain timeout

**Lines**: 63  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DOUBLE_PRESS_TIMEOUT_MS` | const | — |
| `useDoublePress` | function | — |

---

### `useDynamicConfig.ts`

**Lines**: 23  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useDynamicConfig` | function | React hook for dynamic config values. |

---

### `useElapsedTime.ts`

**Lines**: 38  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useElapsedTime` | function | — |

---

### `useExitOnCtrlCD.ts`

**Lines**: 96  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ExitState` | type | — |
| `useExitOnCtrlCD` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExitState` | type |
| `KeybindingOptions` | type |
| `UseKeybindingsHook` | type |

---

### `useExitOnCtrlCDWithKeybindings.ts`

**Lines**: 25  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useExitOnCtrlCDWithKeybindings` | function | — |

---

### `useFileHistorySnapshotInit.ts`

**Lines**: 26  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useFileHistorySnapshotInit` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileHistorySnapshot` | type |
| `FileHistoryState` | type |

---

### `useGlobalKeybindings.tsx`

Component that registers global keybinding handlers.

Must be rendered inside KeybindingSetup to have access to the keybinding context.
This component renders nothing - it just registers the keybinding handlers.

**Lines**: 249  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `GlobalKeybindingHandlers` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `useHistorySearch.ts`

**Lines**: 304  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useHistorySearch` | function | — |

---

### `useIdeAtMentioned.ts`

**Lines**: 77  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `IDEAtMentioned` | type | — |
| `useIdeAtMentioned` | function | A hook that tracks IDE at-mention notifications by directly registering |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `IDEAtMentioned` | type |

---

### `useIdeConnectionStatus.ts`

**Lines**: 34  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `IdeStatus` | type | — |
| `useIdeConnectionStatus` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `IdeStatus` | type |
| `IdeConnectionResult` | type |

---

### `useIDEIntegration.tsx`

**Lines**: 70  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useIDEIntegration` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UseIDEIntegrationProps` | type |

---

### `useIdeLogging.ts`

**Lines**: 42  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useIdeLogging` | function | — |

---

### `useIdeSelection.ts`

**Lines**: 151  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SelectionPoint` | type | — |
| `SelectionData` | type | — |
| `IDESelection` | type | — |
| `useIdeSelection` | function | A hook that tracks IDE text selection information by directly registering |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SelectionPoint` | type |
| `SelectionData` | type |
| `IDESelection` | type |

---

### `useInboxPoller.ts`

**Lines**: 970  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useInboxPoller` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AppState` | type |
| `TeammateMessage` | type |
| `Props` | type |

---

### `useInputBuffer.ts`

**Lines**: 133  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BufferEntry` | type | — |
| `UseInputBufferProps` | type | — |
| `UseInputBufferResult` | type | — |
| `useInputBuffer` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BufferEntry` | type |
| `UseInputBufferProps` | type |
| `UseInputBufferResult` | type |

---

### `useIssueFlagBanner.ts`

**Lines**: 134  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isSessionContainerCompatible` | function | — |
| `hasFrictionSignal` | function | — |
| `useIssueFlagBanner` | function | — |

---

### `useLogMessages.ts`

**Lines**: 120  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useLogMessages` | function | — |

---

### `useLspPluginRecommendation.tsx`

**Lines**: 194  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LspRecommendationState` | type | — |
| `useLspPluginRecommendation` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LspRecommendationState` | type |
| `UseLspPluginRecommendationResult` | type |

---

### `useMailboxBridge.ts`

**Lines**: 22  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useMailboxBridge` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `useMainLoopModel.ts`

**Lines**: 35  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useMainLoopModel` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelName` | type |

---

### `useManagePlugins.ts`

**Lines**: 305  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useManagePlugins` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `useMemoryUsage.ts`

**Lines**: 40  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MemoryUsageStatus` | type | — |
| `MemoryUsageInfo` | type | — |
| `useMemoryUsage` | function | Hook to monitor Node.js process memory usage. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MemoryUsageStatus` | type |
| `MemoryUsageInfo` | type |

---

### `useMergedClients.ts`

**Lines**: 24  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `mergeClients` | function | — |
| `useMergedClients` | function | — |

---

### `useMergedCommands.ts`

**Lines**: 16  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useMergedCommands` | function | — |

---

### `useMergedTools.ts`

**Lines**: 45  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useMergedTools` | function | — |

---

### `useMinDisplayTime.ts`

**Lines**: 36  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useMinDisplayTime` | function | — |

---

### `useNotifyAfterTimeout.ts`

**Lines**: 66  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEFAULT_INTERACTION_THRESHOLD_MS` | const | — |
| `useNotifyAfterTimeout` | function | — |

---

### `useOfficialMarketplaceNotification.tsx`

**Lines**: 48  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useOfficialMarketplaceNotification` | function | Hook that handles official marketplace auto-installation and shows |

---

### `usePasteHandler.ts`

**Lines**: 286  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `usePasteHandler` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PasteHandlerProps` | type |

---

### `usePluginRecommendationBase.tsx`

**Lines**: 105  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `usePluginRecommendationBase` | function | — |
| `installPluginAndNotify` | function | Look up plugin, run install(), emit standard success/failure notification. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AddNotification` | type |
| `PluginData` | type |

---

### `usePromptsFromClaudeInChrome.tsx`

**Lines**: 71  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `usePromptsFromClaudeInChrome` | function | A hook that listens for prompt notifications from the Claude for Chrome extension, |

---

### `usePromptSuggestion.ts`

**Lines**: 178  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `usePromptSuggestion` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `Props` | type |

---

### `usePrStatus.ts`

**Lines**: 107  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PrStatusState` | type | — |
| `usePrStatus` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PrStatusState` | type |

---

### `useQueueProcessor.ts`

**Lines**: 69  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useQueueProcessor` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UseQueueProcessorParams` | type |

---

### `useRemoteSession.ts`

**Lines**: 606  ·  **Exports**: 1  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useRemoteSession` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RemotePermissionResponse` | type |
| `RemoteSessionConfig` | type |
| `StreamingToolUse` | type |
| `UseRemoteSessionProps` | type |
| `UseRemoteSessionResult` | type |

---

### `useReplBridge.tsx`

**Lines**: 723  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BRIDGE_FAILURE_DISMISS_MS` | const | How long after a failure before replBridgeEnabled is auto-cleared (stops retries). |
| `useReplBridge` | function | — |

---

### `useScheduledTasks.ts`

**Lines**: 140  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useScheduledTasks` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `useSearchInput.ts`

**Lines**: 365  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSearchInput` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UseSearchInputOptions` | type |
| `UseSearchInputReturn` | type |

---

### `useSessionBackgrounding.ts`

Hook for managing session backgrounding (Ctrl+B to background/foreground sessions).

Handles:
- Calling onBackgroundQuery to spawn a background task for the current query
- Re-backgrounding foregrounded tasks
- Syncing foregrounded task messages/state to main view

**Lines**: 159  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSessionBackgrounding` | function | Call when user wants to background (Ctrl+B) |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UseSessionBackgroundingProps` | type |
| `UseSessionBackgroundingResult` | type |

---

### `useSettings.ts`

**Lines**: 18  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ReadonlySettings` | type | Settings type as stored in AppState (DeepImmutable wrapped). |
| `useSettings` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ReadonlySettings` | type |

---

### `useSettingsChange.ts`

**Lines**: 26  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSettingsChange` | function | — |

---

### `useSkillImprovementSurvey.ts`

**Lines**: 106  ·  **Exports**: 1  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSkillImprovementSurvey` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `SkillImprovementSuggestion` | type |
| `SetMessages` | type |

---

### `useSkillsChange.ts`

**Lines**: 63  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSkillsChange` | function | — |

---

### `useSSHSession.ts`

REPL integration hook for `claude ssh` sessions.

Sibling to useDirectConnect — same shape (isRemoteMode/sendMessage/
cancelRequest/disconnect), same REPL wiring, but drives an SSH child
process instead of a WebSocket. Kept separate rather than generalizing
useDirectConnect because the lifecycle differs: the ssh process and auth
proxy are created BEFORE this hook runs (during startup, in main.tsx) and
handed in; useDirectConnect creates its WebSocket inside the effect.

**Lines**: 242  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSSHSession` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UseSSHSessionResult` | type |
| `UseSSHSessionProps` | type |

---

### `useSwarmInitialization.ts`

Swarm Initialization Hook

Initializes swarm features: teammate hooks and context.
Handles both fresh spawns and resumed teammate sessions.

This hook is conditionally loaded to allow dead code elimination when swarms are disabled.

**Lines**: 82  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSwarmInitialization` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetAppState` | type |

---

### `useSwarmPermissionPoller.ts`

Swarm Permission Poller Hook

This hook polls for permission responses from the team leader when running
as a worker agent in a swarm. When a response is received, it calls the
appropriate callback (onAllow/onReject) to continue execution.

This hook should be used in conjunction with the worker-side integration
in useCanUseTool.ts, which creates pending requests that this hook monitors.

**Lines**: 331  ·  **Exports**: 11  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PermissionResponseCallback` | type | Callback signature for handling permission responses |
| `registerPermissionCallback` | function | Register a callback for a pending permission request |
| `unregisterPermissionCallback` | function | Unregister a callback (e.g., when the request is resolved locally or times out) |
| `hasPermissionCallback` | function | Check if a request has a registered callback |
| `clearAllPendingCallbacks` | function | Clear all pending callbacks (both permission and sandbox). |
| `processMailboxPermissionResponse` | function | — |
| `SandboxPermissionResponseCallback` | type | Callback signature for handling sandbox permission responses |
| `registerSandboxPermissionCallback` | function | Register a callback for a pending sandbox permission request |
| `hasSandboxPermissionCallback` | function | Check if a sandbox request has a registered callback |
| `processSandboxPermissionResponse` | function | — |
| `useSwarmPermissionPoller` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionUpdate` | type |
| `PermissionResponse` | type |
| `PermissionResponseCallback` | type |
| `PendingCallbackRegistry` | type |
| `SandboxPermissionResponseCallback` | type |

---

### `useTaskListWatcher.ts`

**Lines**: 222  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useTaskListWatcher` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Task` | type |
| `Props` | type |

---

### `useTasksV2.ts`

**Lines**: 251  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useTasksV2` | function | — |
| `useTasksV2WithCollapseEffect` | function | Same as useTasksV2, plus collapses the expanded task view when the list |

---

### `useTeammateViewAutoExit.ts`

**Lines**: 64  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useTeammateViewAutoExit` | function | Auto-exits teammate viewing mode when the viewed teammate |

---

### `useTeleportResume.tsx`

**Lines**: 85  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeleportResumeError` | type | — |
| `TeleportSource` | type | — |
| `useTeleportResume` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeleportResumeError` | type |
| `TeleportSource` | type |

---

### `useTerminalSize.ts`

**Lines**: 16  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useTerminalSize` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TerminalSize` | type |

---

### `useTextInput.ts`

**Lines**: 530  ·  **Exports**: 2  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `UseTextInputProps` | type | — |
| `useTextInput` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MaybeCursor` | type |
| `InputHandler` | type |
| `InputMapper` | type |
| `UseTextInputProps` | type |

---

### `useTimeout.ts`

**Lines**: 15  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useTimeout` | function | — |

---

### `useTurnDiffs.ts`

**Lines**: 214  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TurnFileDiff` | type | — |
| `TurnDiff` | type | — |
| `useTurnDiffs` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TurnFileDiff` | type |
| `TurnDiff` | type |
| `FileEditResult` | type |
| `TurnDiffCache` | type |

---

### `useTypeahead.tsx`

**Lines**: 1385  ·  **Exports**: 6  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `extractSearchToken` | function | Extract search token from a completion token by removing @ prefix and quotes |
| `formatReplacementValue` | function | — |
| `applyShellSuggestion` | function | Apply a shell completion suggestion by replacing the current word |
| `applyDirectorySuggestion` | function | — |
| `extractCompletionToken` | function | — |
| `useTypeahead` | function | Hook for handling typeahead functionality for both commands and file paths |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `UseTypeaheadResult` | type |

---

### `useUpdateNotification.ts`

**Lines**: 35  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSemverPart` | function | — |
| `shouldShowUpdateNotification` | function | — |
| `useUpdateNotification` | function | — |

---

### `useVimInput.ts`

**Lines**: 317  ·  **Exports**: 1  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useVimInput` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OperatorContext` | type |
| `PersistentState` | type |
| `RecordedChange` | type |
| `VimState` | type |
| `UseVimInputProps` | type |

---

### `useVirtualScroll.ts`

**Lines**: 722  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `VirtualScrollResult` | type | — |
| `useVirtualScroll` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `VirtualScrollResult` | type |

---

### `useVoice.ts`

React hook for hold-to-talk voice input using Anthropic voice_stream STT.

Hold the keybinding to record; release to stop and submit.  Auto-repeat
key events reset an internal timer — when no keypress arrives within
RELEASE_TIMEOUT_MS the recording stops automatically.  Uses the native
audio module (macOS) or SoX for recording, and Anthropic's voice_stream
endpoint (conversation_engine) for STT.

**Lines**: 1145  ·  **Exports**: 4  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `normalizeLanguageForSTT` | function | — |
| `FIRST_PRESS_FALLBACK_MS` | const | — |
| `computeLevel` | function | — |
| `useVoice` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `FinalizeSource` | type |
| `VoiceStreamConnection` | type |
| `VoiceModule` | type |
| `VoiceState` | type |
| `UseVoiceOptions` | type |
| `UseVoiceReturn` | type |

---

### `useVoiceEnabled.ts`

**Lines**: 26  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useVoiceEnabled` | function | — |

---

### `useVoiceIntegration.tsx`

**Lines**: 677  ·  **Exports**: 3  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useVoiceIntegration` | function | — |
| `useVoiceKeybindingHandler` | function | — |
| `VoiceKeybindingHandler` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InsertTextHandle` | type |
| `UseVoiceIntegrationArgs` | type |
| `InterimRange` | type |
| `StripOpts` | type |
| `UseVoiceIntegrationResult` | type |

---

