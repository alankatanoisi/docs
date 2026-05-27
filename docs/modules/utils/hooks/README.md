### `utils/hooks`

Hook event system for broadcasting hook execution events.

**Path**: `utils` › `hooks`

**Files**: 17  ·  **Exports**: 83  ·  **Lines**: 3738

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`apiQueryHookHelper.ts`](#apiQueryHookHelperts) | 142 | 4 | — |
| [`AsyncHookRegistry.ts`](#AsyncHookRegistryts) | 310 | 7 | — |
| [`execAgentHook.ts`](#execAgentHookts) | 340 | 1 | — |
| [`execHttpHook.ts`](#execHttpHookts) | 243 | 1 | — |
| [`execPromptHook.ts`](#execPromptHookts) | 212 | 1 | — |
| [`fileChangedWatcher.ts`](#fileChangedWatcherts) | 192 | 5 | — |
| [`hookEvents.ts`](#hookEventsts) | 193 | 12 | Hook event system for broadcasting hook execution events. |
| [`hookHelpers.ts`](#hookHelpersts) | 84 | 4 | — |
| [`hooksConfigManager.ts`](#hooksConfigManagerts) | 401 | 7 | — |
| [`hooksConfigSnapshot.ts`](#hooksConfigSnapshotts) | 134 | 6 | — |
| [`hooksSettings.ts`](#hooksSettingsts) | 272 | 10 | — |
| [`postSamplingHooks.ts`](#postSamplingHooksts) | 71 | 5 | — |
| [`registerFrontmatterHooks.ts`](#registerFrontmatterHooksts) | 68 | 1 | — |
| [`registerSkillHooks.ts`](#registerSkillHooksts) | 65 | 1 | — |
| [`sessionHooks.ts`](#sessionHooksts) | 448 | 13 | — |
| [`skillImprovement.ts`](#skillImprovementts) | 268 | 3 | — |
| [`ssrfGuard.ts`](#ssrfGuardts) | 295 | 2 | — |

### `apiQueryHookHelper.ts`

**Lines**: 142  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ApiQueryHookContext` | type | — |
| `ApiQueryHookConfig` | type | — |
| `ApiQueryResult` | type | — |
| `createApiQueryHook` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ApiQueryHookContext` | type |
| `ApiQueryHookConfig` | type |
| `ApiQueryResult` | type |

---

### `AsyncHookRegistry.ts`

**Lines**: 310  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PendingAsyncHook` | type | — |
| `registerPendingAsyncHook` | function | — |
| `getPendingAsyncHooks` | function | — |
| `checkForAsyncHookResponses` | function | — |
| `removeDeliveredAsyncHooks` | function | — |
| `finalizePendingAsyncHooks` | function | — |
| `clearAllAsyncHooks` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PendingAsyncHook` | type |

---

### `execAgentHook.ts`

**Lines**: 340  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `execAgentHook` | function | Execute an agent-based hook using a multi-turn LLM query |

---

### `execHttpHook.ts`

**Lines**: 243  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `execHttpHook` | function | — |

---

### `execPromptHook.ts`

**Lines**: 212  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `execPromptHook` | function | Execute a prompt-based hook using an LLM |

---

### `fileChangedWatcher.ts`

**Lines**: 192  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setEnvHookNotifier` | function | — |
| `initializeFileChangedWatcher` | function | — |
| `updateWatchPaths` | function | — |
| `onCwdChangedForHooks` | function | — |
| `resetFileChangedWatcherForTesting` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HookOutsideReplResult` | type |

---

### `hookEvents.ts`

Hook event system for broadcasting hook execution events.

This module provides a generic event system that is separate from the
main message stream. Handlers can register to receive events and decide
what to do with them (e.g., convert to SDK messages, log, etc.).

**Lines**: 193  ·  **Exports**: 12  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HookStartedEvent` | type | — |
| `HookProgressEvent` | type | — |
| `HookResponseEvent` | type | — |
| `HookExecutionEvent` | type | — |
| `HookEventHandler` | type | — |
| `registerHookEventHandler` | function | — |
| `emitHookStarted` | function | — |
| `emitHookProgress` | function | — |
| `startHookProgressInterval` | function | — |
| `emitHookResponse` | function | — |
| `setAllHookEventsEnabled` | function | Enable emission of all hook event types (beyond SessionStart and Setup). |
| `clearHookEventState` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HookStartedEvent` | type |
| `HookProgressEvent` | type |
| `HookResponseEvent` | type |
| `HookExecutionEvent` | type |
| `HookEventHandler` | type |

---

### `hookHelpers.ts`

**Lines**: 84  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `hookResponseSchema` | const | Schema for hook responses (shared by prompt and agent hooks) |
| `addArgumentsToPrompt` | function | Add hook input JSON to prompt, either replacing $ARGUMENTS placeholder or appending. |
| `createStructuredOutputTool` | function | Create a StructuredOutput tool configured for hook responses. |
| `registerStructuredOutputEnforcement` | function | Register a function hook that enforces structured output via SyntheticOutputTool. |

---

### `hooksConfigManager.ts`

**Lines**: 401  ·  **Exports**: 7  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MatcherMetadata` | type | — |
| `HookEventMetadata` | type | — |
| `getHookEventMetadata` | const | — |
| `groupHooksByEventAndMatcher` | function | — |
| `getSortedMatchersForEvent` | function | — |
| `getHooksForMatcher` | function | — |
| `getMatcherMetadata` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `IndividualHookConfig` | type |
| `MatcherMetadata` | type |
| `HookEventMetadata` | type |

---

### `hooksConfigSnapshot.ts`

**Lines**: 134  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `shouldAllowManagedHooksOnly` | function | — |
| `shouldDisableAllHooksIncludingManaged` | function | Check if all hooks (including managed) should be disabled. |
| `captureHooksConfigSnapshot` | function | Capture a snapshot of the current hooks configuration |
| `updateHooksConfigSnapshot` | function | Update the hooks configuration snapshot |
| `getHooksConfigFromSnapshot` | function | Get the current hooks configuration from snapshot |
| `resetHooksConfigSnapshot` | function | Reset the hooks configuration snapshot (useful for testing) |

---

### `hooksSettings.ts`

**Lines**: 272  ·  **Exports**: 10  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HookSource` | type | — |
| `IndividualHookConfig` | interface | — |
| `isHookEqual` | function | Check if two hooks are equal (comparing only command/prompt content, not timeout) |
| `getHookDisplayText` | function | Get the display text for a hook |
| `getAllHooks` | function | — |
| `getHooksForEvent` | function | — |
| `hookSourceDescriptionDisplayString` | function | — |
| `hookSourceHeaderDisplayString` | function | — |
| `hookSourceInlineDisplayString` | function | — |
| `sortMatchersByPriority` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HookSource` | type |
| `IndividualHookConfig` | interface |

---

### `postSamplingHooks.ts`

**Lines**: 71  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `REPLHookContext` | type | — |
| `PostSamplingHook` | type | — |
| `registerPostSamplingHook` | function | Register a post-sampling hook that will be called after model sampling completes |
| `clearPostSamplingHooks` | function | Clear all registered post-sampling hooks (for testing) |
| `executePostSamplingHooks` | function | Execute all registered post-sampling hooks |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `REPLHookContext` | type |
| `PostSamplingHook` | type |

---

### `registerFrontmatterHooks.ts`

**Lines**: 68  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerFrontmatterHooks` | function | — |

---

### `registerSkillHooks.ts`

**Lines**: 65  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerSkillHooks` | function | — |

---

### `sessionHooks.ts`

**Lines**: 448  ·  **Exports**: 13  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FunctionHookCallback` | type | Function hook callback - returns true if check passes, false to block |
| `FunctionHook` | type | Function hook type with callback embedded. |
| `SessionStore` | type | — |
| `SessionHooksState` | type | — |
| `addSessionHook` | function | Add a command or prompt hook to the session. |
| `addFunctionHook` | function | Add a function hook to the session. |
| `removeFunctionHook` | function | Remove a function hook by ID from the session. |
| `removeSessionHook` | function | — |
| `SessionDerivedHookMatcher` | type | — |
| `getSessionHooks` | function | — |
| `getSessionFunctionHooks` | function | — |
| `getSessionHookCallback` | function | Get the full hook entry (including callbacks) for a specific session hook |
| `clearSessionHooks` | function | Clear all session hooks for a specific session |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OnHookSuccess` | type |
| `FunctionHookCallback` | type |
| `FunctionHook` | type |
| `SessionHookMatcher` | type |
| `SessionStore` | type |
| `SessionHooksState` | type |
| `SessionDerivedHookMatcher` | type |
| `FunctionHookMatcher` | type |

---

### `skillImprovement.ts`

**Lines**: 268  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SkillUpdate` | type | — |
| `initSkillImprovement` | function | — |
| `applySkillImprovement` | function | Apply skill improvements by calling a side-channel LLM to rewrite the skill file. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `ApiQueryHookConfig` | type |
| `SkillUpdate` | type |

---

### `ssrfGuard.ts`

**Lines**: 295  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isBlockedAddress` | function | — |
| `ssrfGuardedLookup` | function | — |

---

