### `tools/ConfigTool`

**Path**: `tools` › `ConfigTool`

**Files**: 5  ·  **Exports**: 15  ·  **Lines**: 814

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`ConfigTool.ts`](#ConfigToolts) | 468 | 3 | — |
| [`constants.ts`](#constantsts) | 2 | 1 | — |
| [`prompt.ts`](#promptts) | 94 | 2 | — |
| [`supportedSettings.ts`](#supportedSettingsts) | 212 | 6 | — |
| [`UI.tsx`](#UItsx) | 38 | 3 | — |

### `ConfigTool.ts`

**Lines**: 468  ·  **Exports**: 3  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Input` | type | — |
| `Output` | type | — |
| `ConfigTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `GlobalConfig` | type |
| `InputSchema` | type |
| `OutputSchema` | type |
| `Input` | type |
| `Output` | type |

---

### `constants.ts`

**Lines**: 2  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CONFIG_TOOL_NAME` | const | — |

---

### `prompt.ts`

**Lines**: 94  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DESCRIPTION` | const | — |
| `generatePrompt` | function | Generate the prompt documentation from the registry |

---

### `supportedSettings.ts`

**Lines**: 212  ·  **Exports**: 6  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SUPPORTED_SETTINGS` | const | Format value when reading/getting for display |
| `isSupported` | function | — |
| `getConfig` | function | — |
| `getAllKeys` | function | — |
| `getOptionsForSetting` | function | — |
| `getPath` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SyncableAppStateKey` | type |
| `SettingConfig` | type |

---

### `UI.tsx`

**Lines**: 38  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolUseMessage` | function | — |
| `renderToolResultMessage` | function | — |
| `renderToolUseRejectedMessage` | function | — |

---

