### `services/plugins`

Core plugin operations (install, uninstall, enable, disable, update)

**Path**: `services` › `plugins`

**Files**: 3  ·  **Exports**: 26  ·  **Lines**: 1619

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`pluginCliCommands.ts`](#pluginCliCommandsts) | 345 | 8 | CLI command wrappers for plugin operations |
| [`PluginInstallationManager.ts`](#PluginInstallationManagerts) | 185 | 1 | Background plugin and marketplace installation manager |
| [`pluginOperations.ts`](#pluginOperationsts) | 1089 | 17 | Core plugin operations (install, uninstall, enable, disable, update) |

### `pluginCliCommands.ts`

CLI command wrappers for plugin operations

This module provides thin wrappers around the core plugin operations
that handle CLI-specific concerns like console output and process exit.

For the core operations (without CLI side effects), see pluginOperations.ts

**Lines**: 345  ·  **Exports**: 8  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `installPlugin` | function | CLI command: Install a plugin non-interactively |
| `uninstallPlugin` | function | CLI command: Uninstall a plugin non-interactively |
| `enablePlugin` | function | CLI command: Enable a plugin non-interactively |
| `disablePlugin` | function | CLI command: Disable a plugin non-interactively |
| `disableAllPlugins` | function | CLI command: Disable all enabled plugins non-interactively |
| `updatePluginCli` | function | CLI command: Update a plugin non-interactively |
| `VALID_INSTALLABLE_SCOPES` | re-export | — |
| `VALID_UPDATE_SCOPES` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `InstallableScope` | type |
| `PluginCliCommand` | type |

---

### `PluginInstallationManager.ts`

Background plugin and marketplace installation manager

This module handles automatic installation of plugins and marketplaces
from trusted sources (repository and user settings) without blocking startup.

**Lines**: 185  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `performBackgroundPluginInstallations` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetAppState` | type |

---

### `pluginOperations.ts`

Core plugin operations (install, uninstall, enable, disable, update)

This module provides pure library functions that can be used by both:
- CLI commands (`claude plugin install/uninstall/enable/disable/update`)
- Interactive UI (ManagePlugins.tsx)

Functions in this module:
- Do NOT call process.exit()
- Do NOT write to console
- Return result objects indicating success/failure with messages
- Can throw errors for unexpected failures

**Lines**: 1089  ·  **Exports**: 17  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `VALID_INSTALLABLE_SCOPES` | const | Valid installable scopes (excludes 'managed' which can only be installed from managed-settings.json) |
| `InstallableScope` | type | Installation scope type derived from VALID_INSTALLABLE_SCOPES |
| `VALID_UPDATE_SCOPES` | const | Valid scopes for update operations (includes 'managed' since managed plugins can be updated) |
| `assertInstallableScope` | function | Assert that a scope is a valid installable scope at runtime |
| `isInstallableScope` | function | Type guard to check if a scope is an installable scope (not 'managed'). |
| `getProjectPathForScope` | function | Get the project path for scopes that are project-specific. |
| `isPluginEnabledAtProjectScope` | function | — |
| `PluginOperationResult` | type | Result of a plugin operation |
| `PluginUpdateResult` | type | Result of a plugin update operation |
| `getPluginInstallationFromV2` | function | Get the most relevant installation for a plugin from V2 data. |
| `installPluginOp` | function | — |
| `uninstallPluginOp` | function | — |
| `setPluginEnabledOp` | function | — |
| `enablePluginOp` | function | — |
| `disablePluginOp` | function | — |
| `disableAllPluginsOp` | function | Disable all enabled plugins |
| `updatePluginOp` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstallableScope` | type |
| `PluginOperationResult` | type |
| `PluginUpdateResult` | type |

---

