## `root`

These side-effects must run before all other imports:
1. profileCheckpoint marks entry before heavy module evaluation begins
2. startMdmRawRead fires MDM subprocesses (plutil/reg query) so they run in
parallel with the remaining ~135ms of imports below
3. startKeychainPrefetch fires both macOS keychain reads (OAuth + legacy API
key) in parallel — isRemoteManagedSettingsEligible() otherwise reads them
sequentially via sync spawn inside applySafeConfigEnvironmentVariables()
(~65ms on every macOS startup)

**Files**: 18  ·  **Exports**: 171  ·  **Lines**: 11986

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`commands.ts`](#commandsts) | 755 | 19 | — |
| [`context.ts`](#contextts) | 190 | 5 | — |
| [`cost-tracker.ts`](#cost-trackerts) | 324 | 24 | — |
| [`costHook.ts`](#costHookts) | 23 | 1 | — |
| [`dialogLaunchers.tsx`](#dialogLauncherstsx) | 133 | 7 | Thin launchers for one-off dialog JSX sites in main.tsx. |
| [`history.ts`](#historyts) | 465 | 9 | — |
| [`ink.ts`](#inkts) | 86 | 38 | — |
| [`interactiveHelpers.tsx`](#interactiveHelperstsx) | 366 | 8 | — |
| [`main.tsx`](#maintsx) | 4684 | 2 | These side-effects must run before all other imports: |
| [`projectOnboardingState.ts`](#projectOnboardingStatets) | 84 | 6 | — |
| [`query.ts`](#queryts) | 1730 | 1 | — |
| [`QueryEngine.ts`](#QueryEnginets) | 1296 | 2 | — |
| [`replLauncher.tsx`](#replLaunchertsx) | 23 | 1 | — |
| [`setup.ts`](#setupts) | 478 | 1 | — |
| [`Task.ts`](#Taskts) | 126 | 11 | — |
| [`tasks.ts`](#tasksts) | 40 | 2 | — |
| [`Tool.ts`](#Toolts) | 793 | 20 | — |
| [`tools.ts`](#toolsts) | 390 | 14 | — |

### Subdirectories

- [`assistant/`](assistant/README.md) — 1 files
- [`bootstrap/`](bootstrap/README.md) — 1 files
- [`bridge/`](bridge/README.md) — 31 files
- [`buddy/`](buddy/README.md) — 6 files
- [`cli/`](cli/README.md) — 6 files
- [`commands/`](commands/README.md) — 15 files
- [`components/`](components/README.md) — 113 files
- [`constants/`](constants/README.md) — 21 files
- [`context/`](context/README.md) — 9 files
- [`coordinator/`](coordinator/README.md) — 1 files
- [`entrypoints/`](entrypoints/README.md) — 5 files
- [`hooks/`](hooks/README.md) — 83 files
- [`ink/`](ink/README.md) — 43 files
- [`keybindings/`](keybindings/README.md) — 14 files
- [`memdir/`](memdir/README.md) — 8 files
- [`migrations/`](migrations/README.md) — 11 files
- [`moreright/`](moreright/README.md) — 1 files
- [`native-ts/`](native-ts/README.md) — 0 files
- [`outputStyles/`](outputStyles/README.md) — 1 files
- [`plugins/`](plugins/README.md) — 1 files
- [`query/`](query/README.md) — 4 files
- [`remote/`](remote/README.md) — 4 files
- [`schemas/`](schemas/README.md) — 1 files
- [`screens/`](screens/README.md) — 3 files
- [`server/`](server/README.md) — 3 files
- [`services/`](services/README.md) — 16 files
- [`skills/`](skills/README.md) — 3 files
- [`state/`](state/README.md) — 6 files
- [`tasks/`](tasks/README.md) — 4 files
- [`tools/`](tools/README.md) — 1 files
- [`types/`](types/README.md) — 7 files
- [`upstreamproxy/`](upstreamproxy/README.md) — 2 files
- [`utils/`](utils/README.md) — 298 files
- [`vim/`](vim/README.md) — 5 files
- [`voice/`](voice/README.md) — 1 files

### `commands.ts`

**Lines**: 755  ·  **Exports**: 19  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `INTERNAL_ONLY_COMMANDS` | const | — |
| `builtInCommandNames` | const | — |
| `meetsAvailabilityRequirement` | function | — |
| `getCommands` | function | Returns commands available to the current user. The expensive loading is |
| `clearCommandMemoizationCaches` | function | Clears only the memoization caches for commands, WITHOUT clearing skill caches. |
| `clearCommandsCache` | function | — |
| `getMcpSkillCommands` | function | — |
| `getSkillToolCommands` | const | — |
| `getSlashCommandToolSkills` | const | — |
| `REMOTE_SAFE_COMMANDS` | const | — |
| `BRIDGE_SAFE_COMMANDS` | const | — |
| `isBridgeSafeCommand` | function | — |
| `filterCommandsForRemoteMode` | function | — |
| `findCommand` | function | — |
| `hasCommand` | function | — |
| `getCommand` | function | — |
| `formatDescriptionWithSource` | function | — |
| `getCommandName` | re-export | — |
| `isCommandEnabled` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Command` | type |

---

### `context.ts`

**Lines**: 190  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSystemPromptInjection` | function | — |
| `setSystemPromptInjection` | function | — |
| `getGitStatus` | const | — |
| `getSystemContext` | const | This context is prepended to each conversation, and cached for the duration of the conversation. |
| `getUserContext` | const | This context is prepended to each conversation, and cached for the duration of the conversation. |

---

### `cost-tracker.ts`

**Lines**: 324  ·  **Exports**: 24  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getStoredSessionCosts` | function | Gets stored cost state from project config for a specific session. |
| `restoreCostStateForSession` | function | Restores cost state from project config when resuming a session. |
| `saveCurrentSessionCosts` | function | Saves the current session's costs to project config. |
| `formatTotalCost` | function | — |
| `addToTotalSessionCost` | function | — |
| `getTotalCostUSD (as getTotalCost)` | re-export | — |
| `getTotalDuration` | re-export | — |
| `getTotalAPIDuration` | re-export | — |
| `getTotalAPIDurationWithoutRetries` | re-export | — |
| `addToTotalLinesChanged` | re-export | — |
| `getTotalLinesAdded` | re-export | — |
| `getTotalLinesRemoved` | re-export | — |
| `getTotalInputTokens` | re-export | — |
| `getTotalOutputTokens` | re-export | — |
| `getTotalCacheReadInputTokens` | re-export | — |
| `getTotalCacheCreationInputTokens` | re-export | — |
| `getTotalWebSearchRequests` | re-export | — |
| `formatCost` | re-export | — |
| `hasUnknownModelCost` | re-export | — |
| `resetStateForTests` | re-export | — |
| `resetCostState` | re-export | — |
| `setHasUnknownModelCost` | re-export | — |
| `getModelUsage` | re-export | — |
| `getUsageForModel` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `StoredCostState` | type |

---

### `costHook.ts`

**Lines**: 23  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useCostSummary` | function | — |

---

### `dialogLaunchers.tsx`

Thin launchers for one-off dialog JSX sites in main.tsx.
Each launcher dynamically imports its component and wires the `done` callback
identically to the original inline call site. Zero behavior change.

Part of the main.tsx React/JSX extraction effort. See sibling PRs
perf/extract-interactive-helpers and perf/launch-repl.

**Lines**: 133  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `launchSnapshotUpdateDialog` | function | Site ~3173: SnapshotUpdateDialog (agent memory snapshot update prompt). |
| `launchInvalidSettingsDialog` | function | Site ~3250: InvalidSettingsDialog (settings validation errors). |
| `launchAssistantSessionChooser` | function | Site ~4229: AssistantSessionChooser (pick a bridge session to attach to). |
| `launchAssistantInstallWizard` | function | — |
| `launchTeleportResumeWrapper` | function | Site ~4549: TeleportResumeWrapper (interactive teleport session picker). |
| `launchTeleportRepoMismatchDialog` | function | Site ~4597: TeleportRepoMismatchDialog (pick a local checkout of the target repo). |
| `launchResumeChooser` | function | Site ~4903: ResumeConversation mount (interactive session picker). |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ResumeConversationProps` | type |

---

### `history.ts`

**Lines**: 465  ·  **Exports**: 9  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPastedTextRefNumLines` | function | — |
| `formatPastedTextRef` | function | — |
| `formatImageRef` | function | — |
| `parseReferences` | function | — |
| `expandPastedTextRefs` | function | Replace [Pasted text #N] placeholders in input with their actual content. |
| `TimestampedHistoryEntry` | type | — |
| `addToHistory` | function | — |
| `clearPendingHistoryEntries` | function | — |
| `removeLastFromHistory` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `StoredPastedContent` | type |
| `TimestampedHistoryEntry` | type |
| `LogEntry` | type |

---

### `ink.ts`

**Lines**: 86  ·  **Exports**: 38  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `render` | function | — |
| `createRoot` | function | — |
| `color` | re-export | — |
| `default (as Box)` | re-export | — |
| `default (as Text)` | re-export | — |
| `ThemeProvider` | re-export | — |
| `usePreviewTheme` | re-export | — |
| `useTheme` | re-export | — |
| `useThemeSetting` | re-export | — |
| `Ansi` | re-export | — |
| `default (as BaseBox)` | re-export | — |
| `default (as Button)` | re-export | — |
| `default (as Link)` | re-export | — |
| `default (as Newline)` | re-export | — |
| `NoSelect` | re-export | — |
| `RawAnsi` | re-export | — |
| `default (as Spacer)` | re-export | — |
| `default (as BaseText)` | re-export | — |
| `ClickEvent` | re-export | — |
| `EventEmitter` | re-export | — |
| `Event` | re-export | — |
| `InputEvent` | re-export | — |
| `TerminalFocusEvent` | re-export | — |
| `FocusManager` | re-export | — |
| `useAnimationFrame` | re-export | — |
| `default (as useApp)` | re-export | — |
| `default (as useInput)` | re-export | — |
| `useAnimationTimer` | re-export | — |
| `useInterval` | re-export | — |
| `useSelection` | re-export | — |
| `default (as useStdin)` | re-export | — |
| `useTabStatus` | re-export | — |
| `useTerminalFocus` | re-export | — |
| `useTerminalTitle` | re-export | — |
| `useTerminalViewport` | re-export | — |
| `default (as measureElement)` | re-export | — |
| `supportsTabStatus` | re-export | — |
| `default (as wrapText)` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Instance` | type |
| `RenderOptions` | type |
| `Root` | type |

---

### `interactiveHelpers.tsx`

**Lines**: 366  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `completeOnboarding` | function | — |
| `showDialog` | function | — |
| `exitWithError` | function | — |
| `exitWithMessage` | function | — |
| `showSetupDialog` | function | Show a setup dialog wrapped in AppStateProvider + KeybindingSetup. |
| `renderAndRun` | function | Render the main UI into the root and wait for it to exit. |
| `showSetupScreens` | function | — |
| `getRenderContext` | function | — |

---

### `main.tsx`

These side-effects must run before all other imports:
1. profileCheckpoint marks entry before heavy module evaluation begins
2. startMdmRawRead fires MDM subprocesses (plutil/reg query) so they run in
parallel with the remaining ~135ms of imports below
3. startKeychainPrefetch fires both macOS keychain reads (OAuth + legacy API
key) in parallel — isRemoteManagedSettingsEligible() otherwise reads them
sequentially via sync spawn inside applySafeConfigEnvironmentVariables()
(~65ms on every macOS startup)

**Lines**: 4684  ·  **Exports**: 2  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startDeferredPrefetches` | function | — |
| `main` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PendingConnect` | type |
| `PendingAssistantChat` | type |
| `PendingSSH` | type |
| `TeammateOptions` | type |

---

### `projectOnboardingState.ts`

**Lines**: 84  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Step` | type | — |
| `getSteps` | function | — |
| `isProjectOnboardingComplete` | function | — |
| `maybeMarkProjectOnboardingComplete` | function | — |
| `shouldShowProjectOnboarding` | const | — |
| `incrementProjectOnboardingSeenCount` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Step` | type |

---

### `query.ts`

**Lines**: 1730  ·  **Exports**: 1  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `QueryParams` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AutoCompactTrackingState` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `QueryParams` | type |
| `State` | type |

---

### `QueryEngine.ts`

**Lines**: 1296  ·  **Exports**: 2  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `QueryEngineConfig` | type | eslint-enable @typescript-eslint/no-require-imports |
| `QueryEngine` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileHistoryState` | type |
| `FileStateCache` | type |
| `ProcessUserInputContext` | type |
| `ThinkingConfig` | type |
| `QueryEngineConfig` | type |

---

### `replLauncher.tsx`

**Lines**: 23  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `launchRepl` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AppWrapperProps` | type |

---

### `setup.ts`

**Lines**: 478  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setup` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `Task.ts`

**Lines**: 126  ·  **Exports**: 11  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TaskType` | type | — |
| `TaskStatus` | type | — |
| `isTerminalTaskStatus` | function | True when a task is in a terminal state and will not transition further. |
| `TaskHandle` | type | — |
| `SetAppState` | type | — |
| `TaskContext` | type | — |
| `TaskStateBase` | type | — |
| `LocalShellSpawnInput` | type | — |
| `Task` | type | — |
| `generateTaskId` | function | — |
| `createTaskStateBase` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TaskType` | type |
| `TaskStatus` | type |
| `TaskHandle` | type |
| `SetAppState` | type |
| `TaskContext` | type |
| `TaskStateBase` | type |
| `LocalShellSpawnInput` | type |
| `Task` | type |

---

### `tasks.ts`

**Lines**: 40  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getAllTasks` | function | Get all tasks. |
| `getTaskByType` | function | Get a task by its type. |

---

### `Tool.ts`

**Lines**: 793  ·  **Exports**: 20  ·  **Types**: 19

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ToolInputJSONSchema` | type | — |
| `QueryChainTracking` | type | — |
| `ValidationResult` | type | — |
| `SetToolJSXFn` | type | — |
| `ToolPermissionContext` | type | — |
| `getEmptyToolPermissionContext` | const | Stores the permission mode before model-initiated plan mode entry, so it can be restored on exit |
| `CompactProgressEvent` | type | — |
| `ToolUseContext` | type | — |
| `Progress` | type | — |
| `ToolProgress` | type | — |
| `filterToolProgressMessages` | function | — |
| `ToolResult` | type | — |
| `ToolCallProgress` | type | — |
| `AnyObject` | type | — |
| `toolMatchesName` | function | Checks if a tool matches the given name (primary name or alias). |
| `findToolByName` | function | Finds a tool by name or alias from a list of tools. |
| `Tool` | type | — |
| `Tools` | type | A collection of tools. Use this type instead of `Tool[]` to make it easier |
| `ToolDef` | type | Tool definition accepted by `buildTool`. Same shape as `Tool` but with the |
| `buildTool` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ToolInputJSONSchema` | type |
| `QueryChainTracking` | type |
| `ValidationResult` | type |
| `SetToolJSXFn` | type |
| `ToolPermissionContext` | type |
| `CompactProgressEvent` | type |
| `ToolUseContext` | type |
| `Progress` | type |
| `ToolProgress` | type |
| `ToolResult` | type |
| `ToolCallProgress` | type |
| `AnyObject` | type |
| `Tool` | type |
| `Tools` | type |
| `DefaultableToolKeys` | type |
| `ToolDef` | type |
| `BuiltTool` | type |
| `ToolDefaults` | type |
| `AnyToolDef` | type |

---

### `tools.ts`

**Lines**: 390  ·  **Exports**: 14  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TOOL_PRESETS` | const | Predefined tool presets that can be used with --tools flag |
| `ToolPreset` | type | Predefined tool presets that can be used with --tools flag |
| `parseToolPreset` | function | — |
| `getToolsForDefaultPreset` | function | — |
| `getAllBaseTools` | function | NOTE: This MUST stay in sync with https://console.statsig.com/4aF3Ewatb6xPVpCwxb5nA3/dynamic_configs |
| `filterToolsByDenyRules` | function | — |
| `getTools` | const | — |
| `assembleToolPool` | function | — |
| `getMergedTools` | function | — |
| `ALL_AGENT_DISALLOWED_TOOLS` | re-export | — |
| `CUSTOM_AGENT_DISALLOWED_TOOLS` | re-export | — |
| `ASYNC_AGENT_ALLOWED_TOOLS` | re-export | — |
| `COORDINATOR_MODE_ALLOWED_TOOLS` | re-export | — |
| `REPL_ONLY_TOOLS` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ToolPreset` | type |

---

