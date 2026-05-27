### `utils/permissions`

Pattern lists for dangerous shell-tool allow-rule prefixes.

**Path**: `utils` › `permissions`

**Files**: 24  ·  **Exports**: 202  ·  **Lines**: 9433

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`autoModeState.ts`](#autoModeStatets) | 40 | 7 | Auto mode state functions — lives in its own module so callers can |
| [`bashClassifier.ts`](#bashClassifierts) | 62 | 11 | Stub for external builds - classifier permissions feature is ANT-ONLY |
| [`bypassPermissionsKillswitch.ts`](#bypassPermissionsKillswitchts) | 156 | 6 | — |
| [`classifierDecision.ts`](#classifierDecisionts) | 99 | 1 | — |
| [`classifierShared.ts`](#classifierSharedts) | 40 | 2 | Shared infrastructure for classifier-based permission systems. |
| [`dangerousPatterns.ts`](#dangerousPatternsts) | 81 | 2 | Pattern lists for dangerous shell-tool allow-rule prefixes. |
| [`denialTracking.ts`](#denialTrackingts) | 46 | 6 | Denial tracking infrastructure for permission classifiers. |
| [`filesystem.ts`](#filesystemts) | 1778 | 29 | — |
| [`getNextPermissionMode.ts`](#getNextPermissionModets) | 102 | 2 | — |
| [`pathValidation.ts`](#pathValidationts) | 486 | 11 | — |
| [`permissionExplainer.ts`](#permissionExplainerts) | 251 | 4 | — |
| [`PermissionMode.ts`](#PermissionModets) | 142 | 14 | — |
| [`PermissionPromptToolResultSchema.ts`](#PermissionPromptToolResultSchemats) | 128 | 5 | — |
| [`PermissionResult.ts`](#PermissionResultts) | 36 | 1 | Types extracted to src/types/permissions.ts to break import cycles |
| [`PermissionRule.ts`](#PermissionRulets) | 41 | 2 | — |
| [`permissionRuleParser.ts`](#permissionRuleParserts) | 199 | 6 | — |
| [`permissions.ts`](#permissionsts) | 1487 | 17 | — |
| [`permissionSetup.ts`](#permissionSetupts) | 1533 | 35 | — |
| [`permissionsLoader.ts`](#permissionsLoaderts) | 297 | 7 | — |
| [`PermissionUpdate.ts`](#PermissionUpdatets) | 390 | 8 | — |
| [`PermissionUpdateSchema.ts`](#PermissionUpdateSchemats) | 79 | 2 | Zod schemas for permission updates. |
| [`shadowedRuleDetection.ts`](#shadowedRuleDetectionts) | 235 | 5 | — |
| [`shellRuleMatching.ts`](#shellRuleMatchingts) | 229 | 7 | Shared permission rule matching utilities for shell tools. |
| [`yoloClassifier.ts`](#yoloClassifierts) | 1496 | 12 | — |

### `autoModeState.ts`

Auto mode state functions — lives in its own module so callers can
conditionally require() it on feature('TRANSCRIPT_CLASSIFIER').

**Lines**: 40  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setAutoModeActive` | function | — |
| `isAutoModeActive` | function | — |
| `setAutoModeFlagCli` | function | — |
| `getAutoModeFlagCli` | function | — |
| `setAutoModeCircuitBroken` | function | — |
| `isAutoModeCircuitBroken` | function | — |
| `_resetForTesting` | function | — |

---

### `bashClassifier.ts`

Stub for external builds - classifier permissions feature is ANT-ONLY

**Lines**: 62  ·  **Exports**: 11  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PROMPT_PREFIX` | const | — |
| `ClassifierResult` | type | — |
| `ClassifierBehavior` | type | — |
| `extractPromptDescription` | function | — |
| `createPromptRuleContent` | function | — |
| `isClassifierPermissionsEnabled` | function | — |
| `getBashPromptDenyDescriptions` | function | — |
| `getBashPromptAskDescriptions` | function | — |
| `getBashPromptAllowDescriptions` | function | — |
| `classifyBashCommand` | function | — |
| `generateGenericDescription` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ClassifierResult` | type |
| `ClassifierBehavior` | type |

---

### `bypassPermissionsKillswitch.ts`

**Lines**: 156  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkAndDisableBypassPermissionsIfNeeded` | function | — |
| `resetBypassPermissionsCheck` | function | Reset the run-once flag for checkAndDisableBypassPermissionsIfNeeded. |
| `useKickOffCheckAndDisableBypassPermissionsIfNeeded` | function | — |
| `checkAndDisableAutoModeIfNeeded` | function | — |
| `resetAutoModeGateCheck` | function | Reset the run-once flag for checkAndDisableAutoModeIfNeeded. |
| `useKickOffCheckAndDisableAutoModeIfNeeded` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AppState` | type |

---

### `classifierDecision.ts`

**Lines**: 99  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isAutoModeAllowlistedTool` | function | — |

---

### `classifierShared.ts`

Shared infrastructure for classifier-based permission systems.

This module provides common types, schemas, and utilities used by both:
- bashClassifier.ts (semantic Bash command matching)
- yoloClassifier.ts (YOLO mode security classification)

**Lines**: 40  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `extractToolUseBlock` | function | Extract tool use block from message content by tool name. |
| `parseClassifierResponse` | function | Parse and validate classifier response from tool use block. |

---

### `dangerousPatterns.ts`

Pattern lists for dangerous shell-tool allow-rule prefixes.

An allow rule like `Bash(python:*)` or `PowerShell(node:*)` lets the model
run arbitrary code via that interpreter, bypassing the auto-mode classifier.
These lists feed the isDangerous{Bash,PowerShell}Permission predicates in
permissionSetup.ts, which strip such rules at auto-mode entry.

The matcher in each predicate handles the rule-shape variants (exact, `:*`,
trailing `*`, ` *`, ` -…*`). PS-specific cmdlet strings live in
isDangerousPowerShellPermission (permissionSetup.ts).
Cross-platform code-execution entry points present on both Unix and Windows.
Shared to prevent the two lists drifting apart on interpreter additions.

**Lines**: 81  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CROSS_PLATFORM_CODE_EXEC` | const | Cross-platform code-execution entry points present on both Unix and Windows. |
| `DANGEROUS_BASH_PATTERNS` | const | — |

---

### `denialTracking.ts`

Denial tracking infrastructure for permission classifiers.
Tracks consecutive denials and total denials to determine
when to fall back to prompting.

**Lines**: 46  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DenialTrackingState` | type | Denial tracking infrastructure for permission classifiers. |
| `DENIAL_LIMITS` | const | — |
| `createDenialTrackingState` | function | — |
| `recordDenial` | function | — |
| `recordSuccess` | function | — |
| `shouldFallbackToPrompting` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DenialTrackingState` | type |

---

### `filesystem.ts`

**Lines**: 1778  ·  **Exports**: 29  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DANGEROUS_FILES` | const | Dangerous files that should be protected from auto-editing. |
| `DANGEROUS_DIRECTORIES` | const | Dangerous directories that should be protected from auto-editing. |
| `normalizeCaseForComparison` | function | — |
| `getClaudeSkillScope` | function | — |
| `relativePath` | function | — |
| `toPosixPath` | function | — |
| `isClaudeSettingsPath` | function | — |
| `getSessionMemoryDir` | function | Returns the session memory directory path for the current session with trailing separator. |
| `getSessionMemoryPath` | function | Returns the session memory file path for the current session. |
| `isScratchpadEnabled` | function | Checks if the scratchpad directory feature is enabled. |
| `getClaudeTempDirName` | function | Returns the user-specific Claude temp directory name. |
| `getClaudeTempDir` | const | — |
| `getBundledSkillsRoot` | const | — |
| `getProjectTempDir` | function | Returns the project temp directory path with trailing separator. |
| `getScratchpadDir` | function | Returns the scratchpad directory path for the current session. |
| `ensureScratchpadDir` | function | — |
| `checkPathSafetyForAutoEdit` | function | — |
| `allWorkingDirectories` | function | — |
| `getResolvedWorkingDirPaths` | const | — |
| `pathInAllowedWorkingPath` | function | — |
| `pathInWorkingPath` | function | — |
| `normalizePatternsToPath` | function | — |
| `getFileReadIgnorePatterns` | function | — |
| `matchingRuleForInput` | function | — |
| `checkReadPermissionForTool` | function | — |
| `checkWritePermissionForTool` | function | — |
| `generateSuggestions` | function | — |
| `checkEditableInternalPath` | function | — |
| `checkReadableInternalPath` | function | Check if a path is an internal path that can be read without permission. |

---

### `getNextPermissionMode.ts`

**Lines**: 102  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getNextPermissionMode` | function | Determines the next permission mode when cycling through modes with Shift+Tab. |
| `cyclePermissionMode` | function | — |

---

### `pathValidation.ts`

**Lines**: 486  ·  **Exports**: 11  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FileOperationType` | type | — |
| `PathCheckResult` | type | — |
| `ResolvedPathCheckResult` | type | — |
| `formatDirectoryList` | function | — |
| `getGlobBaseDirectory` | function | Extracts the base directory from a glob pattern for validation. |
| `expandTilde` | function | Expands tilde (~) at the start of a path to the user's home directory. |
| `isPathInSandboxWriteAllowlist` | function | — |
| `isPathAllowed` | function | — |
| `validateGlobPattern` | function | Validates a glob pattern by checking its base directory. |
| `isDangerousRemovalPath` | function | — |
| `validatePath` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileOperationType` | type |
| `PathCheckResult` | type |
| `ResolvedPathCheckResult` | type |

---

### `permissionExplainer.ts`

**Lines**: 251  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RiskLevel` | type | — |
| `PermissionExplanation` | type | — |
| `isPermissionExplainerEnabled` | function | Check if the permission explainer feature is enabled. |
| `generatePermissionExplanation` | function | Generate a permission explanation using Haiku with structured output. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RiskLevel` | type |
| `PermissionExplanation` | type |
| `GenerateExplanationParams` | type |

---

### `PermissionMode.ts`

**Lines**: 142  ·  **Exports**: 14  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `permissionModeSchema` | const | — |
| `externalPermissionModeSchema` | const | — |
| `isExternalPermissionMode` | function | Type guard to check if a PermissionMode is an ExternalPermissionMode. |
| `toExternalPermissionMode` | function | — |
| `permissionModeFromString` | function | — |
| `permissionModeTitle` | function | — |
| `isDefaultMode` | function | — |
| `permissionModeShortTitle` | function | — |
| `permissionModeSymbol` | function | — |
| `getModeColor` | function | — |
| `EXTERNAL_PERMISSION_MODES` | re-export | — |
| `PERMISSION_MODES` | re-export | — |
| `type ExternalPermissionMode` | re-export | — |
| `type PermissionMode` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExternalPermissionMode` | type |
| `PermissionMode` | type |
| `ExternalPermissionMode` | type |
| `PermissionMode` | type |
| `ModeColorKey` | type |
| `PermissionModeConfig` | type |

---

### `PermissionPromptToolResultSchema.ts`

**Lines**: 128  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `inputSchema` | const | — |
| `Input` | type | — |
| `outputSchema` | const | — |
| `Output` | type | — |
| `permissionPromptToolResultToPermissionDecision` | function | Normalizes the result of a permission prompt tool to a PermissionDecision. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Input` | type |
| `Output` | type |

---

### `PermissionResult.ts`

Types extracted to src/types/permissions.ts to break import cycles

**Lines**: 36  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getRuleBehaviorDescription` | function | — |

---

### `PermissionRule.ts`

**Lines**: 41  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `permissionBehaviorSchema` | const | — |
| `permissionRuleValueSchema` | const | — |

---

### `permissionRuleParser.ts`

**Lines**: 199  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `normalizeLegacyToolName` | function | — |
| `getLegacyToolNames` | function | — |
| `escapeRuleContent` | function | — |
| `unescapeRuleContent` | function | — |
| `permissionRuleValueFromString` | function | — |
| `permissionRuleValueToString` | function | — |

---

### `permissions.ts`

**Lines**: 1487  ·  **Exports**: 17  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `permissionRuleSourceDisplayString` | function | — |
| `getAllowRules` | function | — |
| `createPermissionRequestMessage` | function | Creates a permission request message that explain the permission request |
| `getDenyRules` | function | — |
| `getAskRules` | function | — |
| `toolAlwaysAllowedRule` | function | Check if the entire tool is listed in the always allow rules |
| `getDenyRuleForTool` | function | Check if the tool is listed in the always deny rules |
| `getAskRuleForTool` | function | Check if the tool is listed in the always ask rules |
| `getDenyRuleForAgent` | function | Check if a specific agent is denied via Agent(agentType) syntax. |
| `filterDeniedAgents` | function | Filter agents to exclude those that are denied via Agent(agentType) syntax. |
| `getRuleByContentsForTool` | function | Map of rule contents to the associated rule for a given tool. |
| `getRuleByContentsForToolName` | function | — |
| `hasPermissionsToUseTool` | const | — |
| `checkRuleBasedPermissions` | function | — |
| `deletePermissionRule` | function | Delete a permission rule from the appropriate destination |
| `applyPermissionRulesToPermissionContext` | function | Apply permission rules to context (additive - for initial setup) |
| `syncPermissionRulesFromDisk` | function | Sync permission rules from disk (replacement - for settings changes) |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionRuleFromEditableSettings` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `DenialTrackingState` | type |
| `EditPermissionRuleArgs` | type |

---

### `permissionSetup.ts`

**Lines**: 1533  ·  **Exports**: 35  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isDangerousBashPermission` | function | — |
| `isDangerousPowerShellPermission` | function | — |
| `isDangerousTaskPermission` | function | Checks if an Agent (sub-agent) permission rule is dangerous for auto mode. |
| `DangerousPermissionInfo` | type | — |
| `findDangerousClassifierPermissions` | function | — |
| `isOverlyBroadBashAllowRule` | function | — |
| `isOverlyBroadPowerShellAllowRule` | function | — |
| `findOverlyBroadBashPermissions` | function | Finds all overly broad Bash allow rules from settings and CLI arguments. |
| `findOverlyBroadPowerShellPermissions` | function | PowerShell equivalent of findOverlyBroadBashPermissions. |
| `removeDangerousPermissions` | function | Removes dangerous permissions from the in-memory context, and optionally |
| `stripDangerousPermissionsForAutoMode` | function | Prepares a ToolPermissionContext for auto mode by stripping |
| `restoreDangerousPermissions` | function | — |
| `transitionPermissionMode` | function | — |
| `parseBaseToolsFromCLI` | function | Parse base tools specification from CLI |
| `initialPermissionModeFromCLI` | function | Safely convert CLI flags to a PermissionMode |
| `parseToolListFromCLI` | function | — |
| `initializeToolPermissionContext` | function | — |
| `AutoModeGateCheckResult` | type | — |
| `AutoModeUnavailableReason` | type | — |
| `getAutoModeUnavailableNotification` | function | — |
| `verifyAutoModeGateAccess` | function | — |
| `shouldDisableBypassPermissions` | function | Core logic to check if bypassPermissions should be disabled based on Statsig gate |
| `isAutoModeGateEnabled` | function | Checks if auto mode can be entered: circuit breaker is not active and settings |
| `getAutoModeUnavailableReason` | function | Returns the reason auto mode is currently unavailable, or null if available. |
| `AutoModeEnabledState` | type | — |
| `getAutoModeEnabledState` | function | — |
| `getAutoModeEnabledStateIfCached` | function | — |
| `hasAutoModeOptInAnySource` | function | — |
| `isBypassPermissionsModeDisabled` | function | Checks if bypassPermissions mode is currently disabled by Statsig gate or settings. |
| `createDisabledBypassPermissionsContext` | function | Creates an updated context with bypassPermissions disabled |
| `checkAndDisableBypassPermissions` | function | Asynchronously checks if the bypassPermissions mode should be disabled based on Statsig gate |
| `isDefaultPermissionModeAuto` | function | — |
| `shouldPlanUseAutoMode` | function | Whether plan mode should use auto mode semantics (classifier runs during |
| `prepareContextForPlanMode` | function | Centralized plan-mode entry. Stashes the current mode as prePlanMode so |
| `transitionPlanAutoMode` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionMode` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AdditionalWorkingDirectory` | type |
| `DangerousPermissionInfo` | type |
| `AutoModeGateCheckResult` | type |
| `AutoModeUnavailableReason` | type |
| `AutoModeEnabledState` | type |

---

### `permissionsLoader.ts`

**Lines**: 297  ·  **Exports**: 7  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `shouldAllowManagedPermissionRulesOnly` | function | Returns true if allowManagedPermissionRulesOnly is enabled in managed settings (policySettings). |
| `shouldShowAlwaysAllowOptions` | function | Returns true if "always allow" options should be shown in permission prompts. |
| `loadAllPermissionRulesFromDisk` | function | Loads all permission rules from all relevant sources (managed and project settings) |
| `getPermissionRulesForSource` | function | Loads permission rules from a specific source |
| `PermissionRuleFromEditableSettings` | type | — |
| `deletePermissionRuleFromSettings` | function | Deletes a rule from the project permissions file |
| `addPermissionRulesToSettings` | function | Adds rules to the project permissions file |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EditableSettingSource` | type |
| `SettingSource` | type |
| `PermissionRuleFromEditableSettings` | type |

---

### `PermissionUpdate.ts`

**Lines**: 390  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `extractRules` | function | — |
| `hasRules` | function | — |
| `applyPermissionUpdate` | function | — |
| `applyPermissionUpdates` | function | — |
| `supportsPersistence` | function | — |
| `persistPermissionUpdate` | function | Persists a permission update to the appropriate settings source |
| `persistPermissionUpdates` | function | Persists multiple permission updates to the appropriate settings sources |
| `createReadRuleSuggestion` | function | — |

---

### `PermissionUpdateSchema.ts`

Zod schemas for permission updates.

This file is intentionally kept minimal with no complex dependencies
so it can be safely imported by src/types/hooks.ts without creating
circular dependencies.

**Lines**: 79  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `permissionUpdateDestinationSchema` | const | PermissionUpdateDestination is where a new permission rule should be saved to. |
| `permissionUpdateSchema` | const | — |

---

### `shadowedRuleDetection.ts`

**Lines**: 235  ·  **Exports**: 5  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ShadowType` | type | Type of shadowing that makes a rule unreachable |
| `UnreachableRule` | type | Represents an unreachable permission rule with explanation |
| `DetectUnreachableRulesOptions` | type | Options for detecting unreachable rules |
| `isSharedSettingSource` | function | — |
| `detectUnreachableRules` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ShadowType` | type |
| `UnreachableRule` | type |
| `DetectUnreachableRulesOptions` | type |
| `ShadowResult` | type |

---

### `shellRuleMatching.ts`

Shared permission rule matching utilities for shell tools.

Extracts common logic for:
- Parsing permission rules (exact, prefix, wildcard)
- Matching commands against rules
- Generating permission suggestions

**Lines**: 229  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ShellPermissionRule` | type | Parsed permission rule discriminated union. |
| `permissionRuleExtractPrefix` | function | Extract prefix from legacy :* syntax (e.g., "npm:*" -> "npm") |
| `hasWildcards` | function | Check if a pattern contains unescaped wildcards (not legacy :* syntax). |
| `matchWildcardPattern` | function | — |
| `parsePermissionRule` | function | Parse a permission rule string into a structured rule object. |
| `suggestionForExactCommand` | function | Generate permission update suggestion for an exact command match. |
| `suggestionForPrefix` | function | Generate permission update suggestion for a prefix match. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ShellPermissionRule` | type |

---

### `yoloClassifier.ts`

**Lines**: 1496  ·  **Exports**: 12  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AutoModeRules` | type | Shape of the settings.autoMode config — the three classifier prompt |
| `getDefaultExternalAutoModeRules` | function | — |
| `buildDefaultExternalSystemPrompt` | function | Returns the full external classifier system prompt with default rules (no user |
| `getAutoModeClassifierErrorDumpPath` | function | Session-scoped dump file for auto mode classifier error prompts. Written on API |
| `getAutoModeClassifierTranscript` | function | — |
| `YOLO_CLASSIFIER_TOOL_NAME` | const | — |
| `TranscriptEntry` | type | — |
| `buildTranscriptEntries` | function | — |
| `buildTranscriptForClassifier` | function | Build a compact transcript string including user messages and assistant tool_use blocks. |
| `buildYoloSystemPrompt` | function | Build the system prompt for the auto mode classifier. |
| `classifyYoloAction` | function | — |
| `formatActionForClassifier` | function | Format an action for the classifier from tool name and input. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AutoModeRules` | type |
| `TranscriptBlock` | type |
| `TranscriptEntry` | type |
| `ToolLookup` | type |
| `TwoStageMode` | type |
| `AutoModeConfig` | type |
| `AutoModeOutcome` | type |

---

