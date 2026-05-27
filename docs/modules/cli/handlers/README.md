### `cli/handlers`

Plugin and marketplace subcommand handlers — extracted from main.tsx for lazy loading.
These are dynamically imported only when `claude plugin *` or `claude plugin marketplace *` runs.

**Path**: `cli` › `handlers`

**Files**: 6  ·  **Exports**: 32  ·  **Lines**: 1924

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`agents.ts`](#agentsts) | 71 | 1 | Agents subcommand handler — prints the list of configured agents. |
| [`auth.ts`](#authts) | 331 | 4 | — |
| [`autoMode.ts`](#autoModets) | 171 | 3 | Auto mode subcommand handlers — dump default/merged classifier rules and |
| [`mcp.tsx`](#mcptsx) | 362 | 7 | MCP subcommand handlers — extracted from main.tsx for lazy loading. |
| [`plugins.ts`](#pluginsts) | 879 | 14 | Plugin and marketplace subcommand handlers — extracted from main.tsx for lazy loading. |
| [`util.tsx`](#utiltsx) | 110 | 3 | — |

### `agents.ts`

Agents subcommand handler — prints the list of configured agents.
Dynamically imported only when `claude agents` runs.

**Lines**: 71  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `agentsHandler` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ResolvedAgent` | type |

---

### `auth.ts`

**Lines**: 331  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `installOAuthTokens` | function | Shared post-token-acquisition logic. Saves tokens, fetches profile/roles, |
| `authLogin` | function | — |
| `authStatus` | function | — |
| `authLogout` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `autoMode.ts`

Auto mode subcommand handlers — dump default/merged classifier rules and
critique user-written rules. Dynamically imported when `claude auto-mode ...` runs.

**Lines**: 171  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `autoModeDefaultsHandler` | function | — |
| `autoModeConfigHandler` | function | — |
| `autoModeCritiqueHandler` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AutoModeRules` | type |

---

### `mcp.tsx`

MCP subcommand handlers — extracted from main.tsx for lazy loading.
These are dynamically imported only when the corresponding `claude mcp *` command runs.

**Lines**: 362  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `mcpServeHandler` | function | — |
| `mcpRemoveHandler` | function | — |
| `mcpListHandler` | function | — |
| `mcpGetHandler` | function | — |
| `mcpAddJsonHandler` | function | — |
| `mcpAddFromDesktopHandler` | function | — |
| `mcpResetChoicesHandler` | function | — |

---

### `plugins.ts`

Plugin and marketplace subcommand handlers — extracted from main.tsx for lazy loading.
These are dynamically imported only when `claude plugin *` or `claude plugin marketplace *` runs.

**Lines**: 879  ·  **Exports**: 14  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `handleMarketplaceError` | function | Helper function to handle marketplace command errors consistently. |
| `pluginValidateHandler` | function | — |
| `pluginListHandler` | function | — |
| `marketplaceAddHandler` | function | — |
| `marketplaceListHandler` | function | — |
| `marketplaceRemoveHandler` | function | — |
| `marketplaceUpdateHandler` | function | — |
| `pluginInstallHandler` | function | — |
| `pluginUninstallHandler` | function | — |
| `pluginEnableHandler` | function | — |
| `pluginDisableHandler` | function | — |
| `pluginUpdateHandler` | function | — |
| `VALID_INSTALLABLE_SCOPES` | re-export | — |
| `VALID_UPDATE_SCOPES` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `ValidationResult` | type |

---

### `util.tsx`

**Lines**: 110  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setupTokenHandler` | function | — |
| `doctorHandler` | function | — |
| `installHandler` | function | — |

---

