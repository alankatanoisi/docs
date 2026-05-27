### `services/settingsSync`

**Path**: `services` › `settingsSync`

**Files**: 2  ·  **Exports**: 10  ·  **Lines**: 650

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`index.ts`](#indexts) | 582 | 4 | Settings Sync Service |
| [`types.ts`](#typests) | 68 | 6 | Settings Sync Types |

### `index.ts`

Settings Sync Service

Syncs user settings and memory files across Claude Code environments.

- Interactive CLI: Uploads local settings to remote (incremental, only changed entries)
- CCR: Downloads remote settings to local before plugin installation

Backend API: anthropic/anthropic#218817

**Lines**: 582  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `uploadUserSettingsInBackground` | function | Upload local settings to remote (interactive CLI only). |
| `_resetDownloadPromiseForTesting` | function | Test-only: clear the cached download promise between tests. |
| `downloadUserSettings` | function | — |
| `redownloadUserSettings` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SettingsSyncFetchResult` | type |
| `SettingsSyncUploadResult` | type |

---

### `types.ts`

Settings Sync Types

Zod schemas and types for the user settings sync API.
Based on the backend API contract from anthropic/anthropic#218817.

**Lines**: 68  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `UserSyncContentSchema` | const | Content portion of user sync data - flat key-value storage. |
| `UserSyncDataSchema` | const | Full response from GET /api/claude_code/user_settings |
| `UserSyncData` | type | — |
| `SettingsSyncFetchResult` | type | Result from fetching user settings |
| `SettingsSyncUploadResult` | type | Result from uploading user settings |
| `SYNC_KEYS` | const | Keys used for sync entries |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UserSyncData` | type |
| `SettingsSyncFetchResult` | type |
| `SettingsSyncUploadResult` | type |

---

