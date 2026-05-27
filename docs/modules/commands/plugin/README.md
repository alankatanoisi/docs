### `commands/plugin`

Post-install/post-enable config prompt.

**Path**: `commands` › `plugin`

**Files**: 17  ·  **Exports**: 26  ·  **Lines**: 7592

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`AddMarketplace.tsx`](#AddMarketplacetsx) | 162 | 1 | — |
| [`BrowseMarketplace.tsx`](#BrowseMarketplacetsx) | 802 | 1 | — |
| [`DiscoverPlugins.tsx`](#DiscoverPluginstsx) | 781 | 1 | — |
| [`index.tsx`](#indextsx) | 11 | 1 | — |
| [`ManageMarketplaces.tsx`](#ManageMarketplacestsx) | 838 | 1 | — |
| [`ManagePlugins.tsx`](#ManagePluginstsx) | 2215 | 2 | — |
| [`parseArgs.ts`](#parseArgsts) | 104 | 2 | Parse plugin subcommand arguments into structured commands |
| [`plugin.tsx`](#plugintsx) | 7 | 1 | — |
| [`pluginDetailsHelpers.tsx`](#pluginDetailsHelperstsx) | 117 | 5 | — |
| [`PluginErrors.tsx`](#PluginErrorstsx) | 124 | 2 | — |
| [`PluginOptionsDialog.tsx`](#PluginOptionsDialogtsx) | 357 | 2 | — |
| [`PluginOptionsFlow.tsx`](#PluginOptionsFlowtsx) | 135 | 2 | Post-install/post-enable config prompt. |
| [`PluginSettings.tsx`](#PluginSettingstsx) | 1072 | 1 | — |
| [`PluginTrustWarning.tsx`](#PluginTrustWarningtsx) | 32 | 1 | — |
| [`UnifiedInstalledCell.tsx`](#UnifiedInstalledCelltsx) | 565 | 1 | — |
| [`usePagination.ts`](#usePaginationts) | 172 | 1 | — |
| [`ValidatePlugin.tsx`](#ValidatePlugintsx) | 98 | 1 | — |

### `AddMarketplace.tsx`

**Lines**: 162  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AddMarketplace` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `BrowseMarketplace.tsx`

**Lines**: 802  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BrowseMarketplace` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `ViewState` | type |
| `MarketplaceInfo` | type |

---

### `DiscoverPlugins.tsx`

**Lines**: 781  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DiscoverPlugins` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `ViewState` | type |

---

### `index.tsx`

**Lines**: 11  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (plugin)` | default-export | — |

---

### `ManageMarketplaces.tsx`

**Lines**: 838  ·  **Exports**: 1  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ManageMarketplaces` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `MarketplaceState` | type |
| `InternalViewState` | type |
| `ManageMarketplacesKeyHintsProps` | type |

---

### `ManagePlugins.tsx`

**Lines**: 2215  ·  **Exports**: 2  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `filterManagedDisabledPlugins` | function | — |
| `ManagePlugins` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `FlaggedPluginInfo` | type |
| `FailedPluginInfo` | type |
| `ViewState` | type |
| `MarketplaceInfo` | type |
| `PluginState` | type |
| `PluginWithChildren` | type |

---

### `parseArgs.ts`

Parse plugin subcommand arguments into structured commands

**Lines**: 104  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ParsedCommand` | type | — |
| `parsePluginArgs` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParsedCommand` | type |

---

### `plugin.tsx`

**Lines**: 7  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `call` | function | — |

---

### `pluginDetailsHelpers.tsx`

**Lines**: 117  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InstallablePlugin` | type | Represents a plugin available for installation from a marketplace |
| `PluginDetailsMenuOption` | type | Menu option for plugin details view |
| `extractGitHubRepo` | function | Extract GitHub repo info from a plugin's source |
| `buildPluginDetailsMenuOptions` | function | Build menu options for plugin details view with scoped installation options |
| `PluginSelectionKeyHint` | function | Key hint component for plugin selection screens |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstallablePlugin` | type |
| `PluginDetailsMenuOption` | type |

---

### `PluginErrors.tsx`

**Lines**: 124  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatErrorMessage` | function | — |
| `getErrorGuidance` | function | — |

---

### `PluginOptionsDialog.tsx`

**Lines**: 357  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildFinalValues` | function | — |
| `PluginOptionsDialog` | function | Pre-fill fields when reconfiguring. Sensitive fields are not prepopulated. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `PluginOptionsFlow.tsx`

Post-install/post-enable config prompt.

Given a LoadedPlugin, checks both the top-level manifest.userConfig and the
channel-specific userConfig. Walks PluginOptionsDialog through each
unconfigured item, saving via the appropriate storage function. Calls
onDone('skipped') immediately if nothing needs filling.

**Lines**: 135  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `findPluginOptionsTarget` | function | — |
| `PluginOptionsFlow` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ConfigStep` | type |
| `Props` | type |

---

### `PluginSettings.tsx`

**Lines**: 1072  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PluginSettings` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TabId` | type |
| `ErrorRowAction` | type |
| `ErrorRow` | type |

---

### `PluginTrustWarning.tsx`

**Lines**: 32  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PluginTrustWarning` | function | — |

---

### `UnifiedInstalledCell.tsx`

**Lines**: 565  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `UnifiedInstalledCell` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `usePagination.ts`

**Lines**: 172  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `usePagination` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UsePaginationOptions` | type |
| `UsePaginationResult` | type |

---

### `ValidatePlugin.tsx`

**Lines**: 98  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ValidatePlugin` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

