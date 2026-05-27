### `utils/settings`

Tracks timestamps of in-process settings-file writes so the chokidar watcher
in changeDetector.ts can ignore its own echoes.

**Path**: `utils` › `settings`

**Files**: 16  ·  **Exports**: 104  ·  **Lines**: 4051

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`allErrors.ts`](#allErrorsts) | 33 | 1 | Combines settings validation errors with MCP configuration errors. |
| [`applySettingsChange.ts`](#applySettingsChangets) | 93 | 1 | — |
| [`changeDetector.ts`](#changeDetectorts) | 489 | 6 | — |
| [`constants.ts`](#constantsts) | 203 | 12 | — |
| [`internalWrites.ts`](#internalWritests) | 38 | 3 | Tracks timestamps of in-process settings-file writes so the chokidar watcher |
| [`managedPath.ts`](#managedPathts) | 35 | 2 | — |
| [`permissionValidation.ts`](#permissionValidationts) | 263 | 2 | — |
| [`pluginOnlyPolicy.ts`](#pluginOnlyPolicyts) | 61 | 3 | — |
| [`schemaOutput.ts`](#schemaOutputts) | 9 | 1 | — |
| [`settings.ts`](#settingsts) | 1016 | 21 | — |
| [`settingsCache.ts`](#settingsCachets) | 81 | 10 | — |
| [`toolValidationConfig.ts`](#toolValidationConfigts) | 104 | 5 | Tool validation configuration |
| [`types.ts`](#typests) | 1149 | 27 | — |
| [`validateEditTool.ts`](#validateEditToolts) | 46 | 1 | — |
| [`validation.ts`](#validationts) | 266 | 6 | — |
| [`validationTips.ts`](#validationTipsts) | 165 | 3 | — |

### Subdirectories

- [`mdm/`](mdm/README.md) — 3 files

### `allErrors.ts`

Combines settings validation errors with MCP configuration errors.

This module exists to break a circular dependency:
  settings.ts → mcp/config.ts → settings.ts

By moving the MCP error aggregation here (a leaf that imports both
settings.ts and mcp/config.ts, but is imported by neither), the cycle
is eliminated.

**Lines**: 33  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSettingsWithAllErrors` | function | — |

---

### `applySettingsChange.ts`

**Lines**: 93  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `applySettingsChange` | function | — |

---

### `changeDetector.ts`

**Lines**: 489  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initialize` | function | Initialize file watching |
| `dispose` | function | — |
| `subscribe` | const | Subscribe to settings changes |
| `notifyChange` | function | Manually notify listeners of a settings change. |
| `resetForTesting` | function | — |
| `settingsChangeDetector` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ConfigChangeSource` | type |

---

### `constants.ts`

**Lines**: 203  ·  **Exports**: 12  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SETTING_SOURCES` | const | All possible sources where settings can come from |
| `SettingSource` | type | — |
| `getSettingSourceName` | function | — |
| `getSourceDisplayName` | function | Get short display name for a setting source (capitalized, for context/skills UI) |
| `getSettingSourceDisplayNameLowercase` | function | Get display name for a setting or permission rule source (lowercase, for inline use) |
| `getSettingSourceDisplayNameCapitalized` | function | Get display name for a setting or permission rule source (capitalized, for UI labels) |
| `parseSettingSourcesFlag` | function | Parse the --setting-sources CLI flag into SettingSource array |
| `getEnabledSettingSources` | function | Get enabled setting sources with policy/flag always included |
| `isSettingSourceEnabled` | function | Check if a specific source is enabled |
| `EditableSettingSource` | type | Editable setting sources (excludes policySettings and flagSettings which are read-only) |
| `SOURCES` | const | List of sources where permission rules can be saved, in display order. |
| `CLAUDE_CODE_SETTINGS_SCHEMA_URL` | const | The JSON Schema URL for Claude Code settings |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SettingSource` | type |
| `EditableSettingSource` | type |

---

### `internalWrites.ts`

Tracks timestamps of in-process settings-file writes so the chokidar watcher
in changeDetector.ts can ignore its own echoes.

Extracted from changeDetector.ts to break the settings.ts → changeDetector.ts →
hooks.ts → … → settings.ts cycle. settings.ts needs to mark "I'm about to
write" before the write lands; changeDetector needs to read the mark when
chokidar fires. The map is the only shared state — everything else in
changeDetector (chokidar, hooks, mdm polling) is irrelevant to settings.ts.

Callers pass resolved paths. The path→source resolution (getSettingsFilePathForSource)
lives in settings.ts, so settings.ts does it before calling here. No imports.

**Lines**: 38  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `markInternalWrite` | function | — |
| `consumeInternalWrite` | function | True if `path` was marked within `windowMs`. Consumes the mark on match — |
| `clearInternalWrites` | function | — |

---

### `managedPath.ts`

**Lines**: 35  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getManagedFilePath` | const | Get the path to the managed settings directory based on the current platform. |
| `getManagedSettingsDropInDir` | const | Get the path to the managed-settings.d/ drop-in directory. |

---

### `permissionValidation.ts`

**Lines**: 263  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `validatePermissionRule` | function | Validates permission rule format and content |
| `PermissionRuleSchema` | const | — |

---

### `pluginOnlyPolicy.ts`

**Lines**: 61  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CustomizationSurface` | type | — |
| `isRestrictedToPluginOnly` | function | — |
| `isSourceAdminTrusted` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CustomizationSurface` | type |

---

### `schemaOutput.ts`

**Lines**: 9  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateSettingsJSONSchema` | function | — |

---

### `settings.ts`

**Lines**: 1016  ·  **Exports**: 21  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `loadManagedFileSettings` | function | — |
| `getManagedFileSettingsPresence` | function | Check which file-based managed settings sources are present. |
| `parseSettingsFile` | function | — |
| `getSettingsRootPathForSource` | function | — |
| `getSettingsFilePathForSource` | function | — |
| `getRelativeSettingsFilePathForSource` | function | — |
| `getSettingsForSource` | function | — |
| `getPolicySettingsOrigin` | function | Get the origin of the highest-priority active policy settings source. |
| `updateSettingsForSource` | function | — |
| `settingsMergeCustomizer` | function | Custom merge function for lodash mergeWith when merging settings. |
| `getManagedSettingsKeysForLogging` | function | — |
| `getInitialSettings` | function | — |
| `getSettings_DEPRECATED` | const | @deprecated Use getInitialSettings() instead. This alias exists for backwards compatibility. |
| `SettingsWithSources` | type | @deprecated Use getInitialSettings() instead. This alias exists for backwards compatibility. |
| `getSettingsWithSources` | function | — |
| `getSettingsWithErrors` | function | — |
| `hasSkipDangerousModePermissionPrompt` | function | Returns true if any trusted settings source has accepted the bypass |
| `hasAutoModeOptIn` | function | Returns true if any trusted settings source has accepted the auto |
| `getUseAutoModeDuringPlan` | function | Returns whether plan mode should use auto mode semantics. Default true |
| `getAutoModeConfig` | function | — |
| `rawSettingsContainsKey` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EditableSettingSource` | type |
| `SettingSource` | type |
| `SettingsWithErrors` | type |
| `ValidationError` | type |
| `SettingsWithSources` | type |

---

### `settingsCache.ts`

**Lines**: 81  ·  **Exports**: 10  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSessionSettingsCache` | function | — |
| `setSessionSettingsCache` | function | — |
| `getCachedSettingsForSource` | function | — |
| `setCachedSettingsForSource` | function | — |
| `getCachedParsedFile` | function | — |
| `setCachedParsedFile` | function | — |
| `resetSettingsCache` | function | — |
| `getPluginSettingsBase` | function | — |
| `setPluginSettingsBase` | function | — |
| `clearPluginSettingsBase` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParsedSettings` | type |

---

### `toolValidationConfig.ts`

Tool validation configuration

Most tools need NO configuration - basic validation works automatically.
Only add your tool here if it has special pattern requirements.

**Lines**: 104  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ToolValidationConfig` | type | — |
| `TOOL_VALIDATION_CONFIG` | const | — |
| `isFilePatternTool` | function | — |
| `isBashPrefixTool` | function | — |
| `getCustomValidation` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ToolValidationConfig` | type |

---

### `types.ts`

**Lines**: 1149  ·  **Exports**: 27  ·  **Types**: 14

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EnvironmentVariablesSchema` | const | Schema for environment variables |
| `PermissionsSchema` | const | Schema for permissions section |
| `ExtraKnownMarketplaceSchema` | const | Schema for extra marketplaces defined in repository settings |
| `AllowedMcpServerEntrySchema` | const | Schema for allowed MCP server entry in enterprise allowlist. |
| `DeniedMcpServerEntrySchema` | const | — |
| `CUSTOMIZATION_SURFACES` | const | Surfaces lockable by `strictPluginOnlyCustomization`. Exported so the |
| `SettingsSchema` | const | — |
| `PluginHookMatcher` | type | — |
| `SkillHookMatcher` | type | Internal type for skill hooks - includes skill context for execution. |
| `AllowedMcpServerEntry` | type | — |
| `DeniedMcpServerEntry` | type | — |
| `SettingsJson` | type | — |
| `isMcpServerNameEntry` | function | Type guard for MCP server entry with serverName |
| `isMcpServerCommandEntry` | function | Type guard for MCP server entry with serverCommand |
| `isMcpServerUrlEntry` | function | Type guard for MCP server entry with serverUrl |
| `UserConfigValues` | type | User configuration values for MCPB MCP servers |
| `PluginConfig` | type | Plugin configuration stored in settings.json |
| `type AgentHook` | re-export | — |
| `type BashCommandHook` | re-export | — |
| `type HookCommand` | re-export | — |
| `HookCommandSchema` | re-export | — |
| `type HookMatcher` | re-export | — |
| `HookMatcherSchema` | re-export | — |
| `HooksSchema` | re-export | — |
| `type HooksSettings` | re-export | — |
| `type HttpHook` | re-export | — |
| `type PromptHook` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentHook` | type |
| `BashCommandHook` | type |
| `HookCommand` | type |
| `HookMatcher` | type |
| `HooksSettings` | type |
| `HttpHook` | type |
| `PromptHook` | type |
| `PluginHookMatcher` | type |
| `SkillHookMatcher` | type |
| `AllowedMcpServerEntry` | type |
| `DeniedMcpServerEntry` | type |
| `SettingsJson` | type |
| `UserConfigValues` | type |
| `PluginConfig` | type |

---

### `validateEditTool.ts`

**Lines**: 46  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `validateInputForSettingsFileEdit` | function | — |

---

### `validation.ts`

**Lines**: 266  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FieldPath` | type | Field path in dot notation (e.g., "permissions.defaultMode", "env.DEBUG") |
| `ValidationError` | type | Field path in dot notation (e.g., "permissions.defaultMode", "env.DEBUG") |
| `SettingsWithErrors` | type | Severity of the error |
| `formatZodError` | function | — |
| `validateSettingsFileContent` | function | Validates that settings file content conforms to the SettingsSchema. |
| `filterInvalidPermissionRules` | function | Filters invalid permission rules from raw parsed JSON data before schema validation. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FieldPath` | type |
| `ValidationError` | type |
| `SettingsWithErrors` | type |

---

### `validationTips.ts`

**Lines**: 165  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ValidationTip` | type | — |
| `TipContext` | type | — |
| `getValidationTip` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ZodIssueCodeType` | type |
| `ValidationTip` | type |
| `TipContext` | type |
| `TipMatcher` | type |

---

