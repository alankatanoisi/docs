### `utils/plugins`

**Path**: `utils` › `plugins`

**Files**: 44  ·  **Exports**: 321  ·  **Lines**: 20565

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`addDirPluginSettings.ts`](#addDirPluginSettingsts) | 72 | 2 | Reads plugin-related settings (enabledPlugins, extraKnownMarketplaces) |
| [`cacheUtils.ts`](#cacheUtilsts) | 197 | 4 | — |
| [`dependencyResolver.ts`](#dependencyResolverts) | 306 | 9 | Plugin dependency resolution — pure functions, no I/O. |
| [`fetchTelemetry.ts`](#fetchTelemetryts) | 136 | 4 | Telemetry for plugin/marketplace fetches that hit the network. |
| [`gitAvailability.ts`](#gitAvailabilityts) | 70 | 3 | Utility for checking git availability. |
| [`headlessPluginInstall.ts`](#headlessPluginInstallts) | 175 | 1 | Plugin installation for headless/CCR mode. |
| [`hintRecommendation.ts`](#hintRecommendationts) | 165 | 6 | Plugin-hint recommendations. |
| [`installCounts.ts`](#installCountsts) | 293 | 2 | Plugin install counts data layer |
| [`installedPluginsManager.ts`](#installedPluginsManagerts) | 1269 | 26 | Manages plugin installation metadata stored in installed_plugins.json |
| [`loadPluginAgents.ts`](#loadPluginAgentsts) | 349 | 2 | — |
| [`loadPluginCommands.ts`](#loadPluginCommandsts) | 947 | 4 | — |
| [`loadPluginHooks.ts`](#loadPluginHooksts) | 288 | 6 | — |
| [`loadPluginOutputStyles.ts`](#loadPluginOutputStylests) | 179 | 2 | — |
| [`lspPluginIntegration.ts`](#lspPluginIntegrationts) | 388 | 5 | — |
| [`lspRecommendation.ts`](#lspRecommendationts) | 375 | 6 | LSP Plugin Recommendation Utility |
| [`managedPlugins.ts`](#managedPluginsts) | 28 | 1 | — |
| [`marketplaceHelpers.ts`](#marketplaceHelpersts) | 593 | 15 | — |
| [`marketplaceManager.ts`](#marketplaceManagerts) | 2644 | 25 | Marketplace manager for Claude Code plugins |
| [`mcpbHandler.ts`](#mcpbHandlerts) | 969 | 12 | — |
| [`mcpPluginIntegration.ts`](#mcpPluginIntegrationts) | 635 | 7 | — |
| [`officialMarketplace.ts`](#officialMarketplacets) | 26 | 2 | Constants for the official Anthropic plugins marketplace. |
| [`officialMarketplaceGcs.ts`](#officialMarketplaceGcsts) | 217 | 2 | inc-5046: fetch the official marketplace from a GCS mirror instead of |
| [`officialMarketplaceStartupCheck.ts`](#officialMarketplaceStartupCheckts) | 440 | 5 | Auto-install logic for the official Anthropic marketplace. |
| [`orphanedPluginFilter.ts`](#orphanedPluginFilterts) | 115 | 2 | Provides ripgrep glob exclusion patterns for orphaned plugin versions. |
| [`parseMarketplaceInput.ts`](#parseMarketplaceInputts) | 163 | 1 | — |
| [`performStartupChecks.tsx`](#performStartupCheckstsx) | 70 | 1 | — |
| [`pluginAutoupdate.ts`](#pluginAutoupdatets) | 285 | 5 | Background plugin autoupdate functionality |
| [`pluginBlocklist.ts`](#pluginBlocklistts) | 128 | 2 | Plugin delisting detection. |
| [`pluginDirectories.ts`](#pluginDirectoriests) | 179 | 6 | Centralized plugin directory configuration. |
| [`pluginFlagging.ts`](#pluginFlaggingts) | 209 | 6 | Flagged plugin tracking utilities |
| [`pluginIdentifier.ts`](#pluginIdentifierts) | 124 | 9 | — |
| [`pluginInstallationHelpers.ts`](#pluginInstallationHelpersts) | 596 | 12 | Shared helper functions for plugin installation |
| [`pluginLoader.ts`](#pluginLoaderts) | 3303 | 21 | Plugin Loader Module |
| [`pluginOptionsStorage.ts`](#pluginOptionsStoragets) | 401 | 11 | Plugin option storage and substitution. |
| [`pluginPolicy.ts`](#pluginPolicyts) | 21 | 1 | Plugin policy checks backed by managed settings (policySettings). |
| [`pluginStartupCheck.ts`](#pluginStartupCheckts) | 342 | 8 | — |
| [`pluginVersioning.ts`](#pluginVersioningts) | 158 | 4 | Plugin Version Calculation Module |
| [`reconciler.ts`](#reconcilerts) | 266 | 6 | Marketplace reconciler — makes known_marketplaces.json consistent with |
| [`refresh.ts`](#refreshts) | 216 | 2 | Layer-3 refresh primitive: swap active plugin components in the running session. |
| [`schemas.ts`](#schemasts) | 1682 | 45 | — |
| [`validatePlugin.ts`](#validatePlugints) | 904 | 7 | — |
| [`walkPluginMarkdown.ts`](#walkPluginMarkdownts) | 70 | 1 | — |
| [`zipCache.ts`](#zipCachets) | 407 | 15 | Plugin Zip Cache Module |
| [`zipCacheAdapters.ts`](#zipCacheAdaptersts) | 165 | 5 | Zip Cache Adapters |

### `addDirPluginSettings.ts`

Reads plugin-related settings (enabledPlugins, extraKnownMarketplaces)
from --add-dir directories.

These have the LOWEST priority — callers must spread standard settings
on top so that user/project/local/flag/policy sources all override.

**Lines**: 72  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getAddDirEnabledPlugins` | function | — |
| `getAddDirExtraMarketplaces` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExtraKnownMarketplace` | type |

---

### `cacheUtils.ts`

**Lines**: 197  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `clearAllPluginCaches` | function | — |
| `clearAllCaches` | function | — |
| `markPluginVersionOrphaned` | function | Mark a plugin version as orphaned. |
| `cleanupOrphanedPluginVersionsInBackground` | function | — |

---

### `dependencyResolver.ts`

Plugin dependency resolution — pure functions, no I/O.

Semantics are `apt`-style: a dependency is a *presence guarantee*, not a
module graph. Plugin A depending on Plugin B means "B's namespaced
components (MCP servers, commands, agents) must be available when A runs."

Two entry points:
 - `resolveDependencyClosure` — install-time DFS walk, cycle detection
 - `verifyAndDemote` — load-time fixed-point check, demotes plugins with
   unsatisfied deps (session-local, does NOT write settings)

**Lines**: 306  ·  **Exports**: 9  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `qualifyDependency` | function | — |
| `DependencyLookupResult` | type | Minimal shape the resolver needs from a marketplace lookup. Keeping this |
| `ResolutionResult` | type | — |
| `resolveDependencyClosure` | function | — |
| `verifyAndDemote` | function | — |
| `findReverseDependents` | function | — |
| `getEnabledPluginIdsForScope` | function | — |
| `formatDependencyCountSuffix` | function | Format the "(+ N dependencies)" suffix for install success messages. |
| `formatReverseDependentsSuffix` | function | Format the "warning: required by X, Y" suffix for uninstall/disable |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DependencyLookupResult` | type |
| `ResolutionResult` | type |

---

### `fetchTelemetry.ts`

Telemetry for plugin/marketplace fetches that hit the network.

Added for inc-5046 (GitHub complained about claude-plugins-official load).
Before this, fetch operations only had logForDebugging — no way to measure
actual network volume. This surfaces what's hitting GitHub vs GCS vs
user-hosted so we can see the GCS migration take effect and catch future
hot-path regressions before GitHub emails us again.

Volume: these fire at startup (install-counts 24h-TTL)
and on explicit user action (install/update). NOT per-interaction. Similar
envelope to tengu_binary_download_*.

**Lines**: 136  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PluginFetchSource` | type | — |
| `PluginFetchOutcome` | type | — |
| `logPluginFetch` | function | — |
| `classifyFetchError` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `PluginFetchSource` | type |
| `PluginFetchOutcome` | type |

---

### `gitAvailability.ts`

Utility for checking git availability.

Git is required for installing GitHub-based marketplaces. This module
provides a memoized check to determine if git is available on the system.

**Lines**: 70  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkGitAvailable` | const | — |
| `markGitUnavailable` | function | — |
| `clearGitAvailabilityCache` | function | Clear the git availability cache. |

---

### `headlessPluginInstall.ts`

Plugin installation for headless/CCR mode.

This module provides plugin installation without AppState updates,
suitable for non-interactive environments like CCR.

When CLAUDE_CODE_PLUGIN_USE_ZIP_CACHE is enabled, plugins are stored as
ZIPs on a mounted volume. The storage layer (pluginLoader.ts) handles
ZIP creation on install and extraction on load transparently.

**Lines**: 175  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `installPluginsForHeadless` | function | — |

---

### `hintRecommendation.ts`

Plugin-hint recommendations.

Companion to lspRecommendation.ts: where LSP recommendations are triggered
by file edits, plugin hints are triggered by CLIs/SDKs emitting a
`<claude-code-hint />` tag to stderr (detected by the Bash/PowerShell tools).

State persists in GlobalConfig.claudeCodeHints — a show-once record per
plugin and a disabled flag (user picked "don't show again"). Official-
marketplace filtering is hardcoded for v1.

**Lines**: 165  ·  **Exports**: 6  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PluginHintRecommendation` | type | — |
| `maybeRecordPluginHint` | function | — |
| `_resetHintRecommendationForTesting` | function | Test-only reset. |
| `resolvePluginHint` | function | Resolve the pending hint to a renderable recommendation. Runs the async |
| `markHintPluginShown` | function | Record that a prompt for this plugin was surfaced. Called regardless of |
| `disableHintRecommendations` | function | Called when the user picks "don't show plugin installation hints again". |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `ClaudeCodeHint` | type |
| `PluginHintRecommendation` | type |

---

### `installCounts.ts`

Plugin install counts data layer

This module fetches and caches plugin install counts from the official
Claude plugins statistics repository. The cache is refreshed if older
than 24 hours.

Cache location: ~/.claude/plugins/install-counts-cache.json

**Lines**: 293  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getInstallCounts` | function | — |
| `formatInstallCount` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstallCountsCache` | type |
| `GitHubStatsResponse` | type |

---

### `installedPluginsManager.ts`

Manages plugin installation metadata stored in installed_plugins.json

This module separates plugin installation state (global) from enabled/disabled
state (per-repository). The installed_plugins.json file tracks:
- Which plugins are installed globally
- Installation metadata (version, timestamps, paths)

The enabled/disabled state remains in .claude/settings.json for per-repo control.

Rationale: Installation is global (a plugin is either on disk or not), while
enabled/disabled state is per-repository (different projects may want different
plugins active).

**Lines**: 1269  ·  **Exports**: 26  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PersistableScope` | type | — |
| `getInstalledPluginsFilePath` | function | Get the path to the installed_plugins.json file |
| `getInstalledPluginsV2FilePath` | function | Get the path to the legacy installed_plugins_v2.json file. |
| `clearInstalledPluginsCache` | function | — |
| `migrateToSinglePluginFile` | function | — |
| `resetMigrationState` | function | Reset migration state (for testing) |
| `loadInstalledPluginsV2` | function | — |
| `addPluginInstallation` | function | — |
| `removePluginInstallation` | function | — |
| `getInMemoryInstalledPlugins` | function | — |
| `loadInstalledPluginsFromDisk` | function | — |
| `updateInstallationPathOnDisk` | function | — |
| `hasPendingUpdates` | function | — |
| `getPendingUpdateCount` | function | Get the count of pending updates (installations where disk differs from memory). |
| `getPendingUpdatesDetails` | function | Get details about pending updates for display. |
| `resetInMemoryState` | function | Reset the in-memory session state. |
| `initializeVersionedPlugins` | function | — |
| `removeAllPluginsForMarketplace` | function | — |
| `isInstallationRelevantToCurrentProject` | function | — |
| `isPluginInstalled` | function | — |
| `isPluginGloballyInstalled` | function | — |
| `addInstalledPlugin` | function | — |
| `removeInstalledPlugin` | function | — |
| `deletePluginCache` | function | Export getGitCommitSha for use by pluginInstallationHelpers |
| `migrateFromEnabledPlugins` | function | — |
| `getGitCommitSha` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstalledPlugin` | type |
| `InstalledPluginsFileV1` | type |
| `InstalledPluginsFileV2` | type |
| `PluginInstallationEntry` | type |
| `PluginScope` | type |
| `InstalledPluginsMapV2` | type |
| `PersistableScope` | type |

---

### `loadPluginAgents.ts`

**Lines**: 349  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `loadPluginAgents` | const | — |
| `clearPluginAgentCache` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentMemoryScope` | type |

---

### `loadPluginCommands.ts`

**Lines**: 947  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPluginCommands` | const | — |
| `clearPluginCommandCache` | function | — |
| `getPluginSkills` | const | — |
| `clearPluginSkillsCache` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FrontmatterData` | type |
| `PluginMarkdownFile` | type |
| `LoadConfig` | type |

---

### `loadPluginHooks.ts`

**Lines**: 288  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `loadPluginHooks` | const | Load and register hooks from all enabled plugins |
| `clearPluginHookCache` | function | — |
| `pruneRemovedPluginHooks` | function | — |
| `resetHotReloadState` | function | Reset hot reload subscription state. Only for testing. |
| `getPluginAffectingSettingsSnapshot` | function | — |
| `setupPluginHookHotReload` | function | — |

---

### `loadPluginOutputStyles.ts`

**Lines**: 179  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `loadPluginOutputStyles` | const | — |
| `clearPluginOutputStyleCache` | function | — |

---

### `lspPluginIntegration.ts`

**Lines**: 388  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `loadPluginLspServers` | function | — |
| `resolvePluginLspEnvironment` | function | Resolve environment variables for plugin LSP servers. |
| `addPluginScopeToLspServers` | function | Add plugin scope to LSP server configs |
| `getPluginLspServers` | function | Get LSP servers from a specific plugin with environment variable resolution and scoping |
| `extractLspServersFromPlugins` | function | Extract all LSP servers from loaded plugins |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PluginOptionValues` | type |

---

### `lspRecommendation.ts`

LSP Plugin Recommendation Utility

Scans installed marketplaces for LSP plugins and recommends plugins
based on file extensions, but ONLY when the LSP binary is already
installed on the system.

Limitation: Can only detect LSP plugins that declare their servers
inline in the marketplace entry. Plugins with separate .lsp.json files
are not detectable until after installation.

**Lines**: 375  ·  **Exports**: 6  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LspPluginRecommendation` | type | LSP plugin recommendation returned to the caller |
| `getMatchingLspPlugins` | function | — |
| `addToNeverSuggest` | function | Add a plugin to the "never suggest" list |
| `incrementIgnoredCount` | function | Increment the ignored recommendation count. |
| `isLspRecommendationsDisabled` | function | — |
| `resetIgnoredCount` | function | Reset the ignored count (useful if user re-enables recommendations) |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PluginMarketplaceEntry` | type |
| `LspPluginRecommendation` | type |
| `LspInfo` | type |
| `LspPluginInfo` | type |

---

### `managedPlugins.ts`

**Lines**: 28  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getManagedPluginNames` | function | — |

---

### `marketplaceHelpers.ts`

**Lines**: 593  ·  **Exports**: 15  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatFailureDetails` | function | — |
| `getMarketplaceSourceDisplay` | function | Extract source display string from marketplace configuration |
| `createPluginId` | function | Create a plugin ID from plugin name and marketplace name |
| `loadMarketplacesWithGracefulDegradation` | function | Load marketplaces with graceful degradation for individual failures. |
| `formatMarketplaceLoadingErrors` | function | Format marketplace loading failures into appropriate user messages |
| `getStrictKnownMarketplaces` | function | Get the strict marketplace source allowlist from policy settings. |
| `getBlockedMarketplaces` | function | Get the marketplace source blocklist from policy settings. |
| `getPluginTrustMessage` | function | Get the custom plugin trust message from policy settings. |
| `extractHostFromSource` | function | — |
| `getHostPatternsFromAllowlist` | function | Get hosts from hostPattern entries in the allowlist. |
| `isSourceInBlocklist` | function | — |
| `isSourceAllowedByPolicy` | function | — |
| `formatSourceForDisplay` | function | Format a MarketplaceSource for display in error messages |
| `EmptyMarketplaceReason` | type | Reasons why no marketplaces are available in the Discover screen |
| `detectEmptyMarketplaceReason` | function | Detect why no marketplaces are available. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EmptyMarketplaceReason` | type |

---

### `marketplaceManager.ts`

Marketplace manager for Claude Code plugins

This module provides functionality to:
- Manage known marketplace sources (URLs, GitHub repos, npm packages, local files)
- Cache marketplace manifests locally for offline access
- Install plugins from marketplace entries
- Track and update marketplace configurations

File structure managed by this module:
~/.claude/
  └── plugins/
      ├── known_marketplaces.json    # Configuration of all known marketplaces
      └── marketplaces/              # Cache directory for marketplace data
          ├── my-marketplace.json    # Cached marketplace from URL source
          └── github-marketplace/    # Cloned repository for GitHub source
              └── .claude-plugin/
                  └── marketplace.json

**Lines**: 2644  ·  **Exports**: 25  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getMarketplacesCacheDir` | function | Get the path to the marketplaces cache directory |
| `clearMarketplacesCache` | function | Clear all cached marketplace data (for testing) |
| `KnownMarketplacesConfig` | type | Configuration for known marketplaces |
| `DeclaredMarketplace` | type | — |
| `getDeclaredMarketplaces` | function | — |
| `getMarketplaceDeclaringSource` | function | — |
| `saveMarketplaceToSettings` | function | — |
| `loadKnownMarketplacesConfig` | function | — |
| `loadKnownMarketplacesConfigSafe` | function | — |
| `saveKnownMarketplacesConfig` | function | — |
| `registerSeedMarketplaces` | function | — |
| `gitPull` | function | — |
| `gitClone` | function | — |
| `MarketplaceProgressCallback` | type | — |
| `reconcileSparseCheckout` | function | — |
| `addMarketplaceSource` | function | — |
| `removeMarketplaceSource` | function | — |
| `getMarketplaceCacheOnly` | function | Get a specific marketplace by name from cache only (no network). |
| `getMarketplace` | const | — |
| `getPluginByIdCacheOnly` | function | — |
| `getPluginById` | function | — |
| `refreshAllMarketplaces` | function | — |
| `refreshMarketplace` | function | — |
| `setMarketplaceAutoUpdate` | function | — |
| `_test` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `KnownMarketplace` | type |
| `KnownMarketplacesFile` | type |
| `MarketplaceSource` | type |
| `PluginMarketplace` | type |
| `PluginMarketplaceEntry` | type |
| `LoadedPluginMarketplace` | type |
| `KnownMarketplacesConfig` | type |
| `DeclaredMarketplace` | type |
| `MarketplaceProgressCallback` | type |

---

### `mcpbHandler.ts`

**Lines**: 969  ·  **Exports**: 12  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `UserConfigValues` | type | User configuration values for MCPB |
| `UserConfigSchema` | type | User configuration schema from DXT manifest |
| `McpbLoadResult` | type | Result of loading an MCPB file (success case) |
| `McpbNeedsConfigResult` | type | Result when MCPB needs user configuration |
| `McpbCacheMetadata` | type | Metadata stored for each cached MCPB |
| `ProgressCallback` | type | Progress callback for download and extraction operations |
| `isMcpbSource` | function | Check if a source string is an MCPB file reference |
| `loadMcpServerUserConfig` | function | — |
| `saveMcpServerUserConfig` | function | — |
| `validateUserConfig` | function | Validate user configuration values against DXT user_config schema |
| `checkMcpbChanged` | function | Check if an MCPB source has changed and needs re-extraction |
| `loadMcpbFile` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UserConfigValues` | type |
| `UserConfigSchema` | type |
| `McpbLoadResult` | type |
| `McpbNeedsConfigResult` | type |
| `McpbCacheMetadata` | type |
| `ProgressCallback` | type |

---

### `mcpPluginIntegration.ts`

**Lines**: 635  ·  **Exports**: 7  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `loadPluginMcpServers` | function | Load MCP servers from a plugin's manifest |
| `UnconfiguredChannel` | type | A channel entry from a plugin's manifest whose userConfig has not yet been |
| `getUnconfiguredChannels` | function | — |
| `addPluginScopeToServers` | function | Add plugin scope to MCP server configs |
| `extractMcpServersFromPlugins` | function | Extract all MCP servers from loaded plugins |
| `resolvePluginMcpEnvironment` | function | Resolve environment variables for plugin MCP servers |
| `getPluginMcpServers` | function | Get MCP servers from a specific plugin with environment variable resolution and scoping |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `McpServerConfig` | type |
| `ScopedMcpServerConfig` | type |
| `McpbLoadResult` | type |
| `UserConfigSchema` | type |
| `UserConfigValues` | type |
| `UnconfiguredChannel` | type |

---

### `officialMarketplace.ts`

Constants for the official Anthropic plugins marketplace.

The official marketplace is hosted on GitHub and provides first-party
plugins developed by Anthropic. This file defines the constants needed
to install and identify this marketplace.

**Lines**: 26  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OFFICIAL_MARKETPLACE_SOURCE` | const | Source configuration for the official Anthropic plugins marketplace. |
| `OFFICIAL_MARKETPLACE_NAME` | const | Display name for the official marketplace. |

---

### `officialMarketplaceGcs.ts`

inc-5046: fetch the official marketplace from a GCS mirror instead of
git-cloning GitHub on every startup.

Backend (anthropic#317037) publishes a marketplace-only zip alongside the
titanium squashfs, keyed by base repo SHA. This module fetches the `latest`
pointer, compares against a local sentinel, and downloads+extracts the zip
when there's a new SHA. Callers decide fallback behavior on failure.

**Lines**: 217  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `fetchOfficialMarketplaceFromGcs` | function | — |
| `classifyGcsError` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SafeString` | type |

---

### `officialMarketplaceStartupCheck.ts`

Auto-install logic for the official Anthropic marketplace.

This module handles automatically installing the official marketplace
on startup for new users, with appropriate checks for:
- Enterprise policy restrictions
- Git availability
- Previous installation attempts

**Lines**: 440  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OfficialMarketplaceSkipReason` | type | Reason why the official marketplace was not installed |
| `isOfficialMarketplaceAutoInstallDisabled` | function | Check if official marketplace auto-install is disabled via environment variable. |
| `RETRY_CONFIG` | const | Configuration for retry logic |
| `OfficialMarketplaceCheckResult` | type | Result of the auto-install check |
| `checkAndInstallOfficialMarketplace` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OfficialMarketplaceSkipReason` | type |
| `OfficialMarketplaceCheckResult` | type |

---

### `orphanedPluginFilter.ts`

Provides ripgrep glob exclusion patterns for orphaned plugin versions.

When plugin versions are updated, old versions are marked with a
`.orphaned_at` file but kept on disk for 7 days (since concurrent
sessions might still reference them). During this window, Grep/Glob
could return files from orphaned versions, causing Claude to use
outdated plugin code.

We find `.orphaned_at` markers via a single ripgrep call and generate
`--glob '!<dir>/**'` patterns for their parent directories. The cache
is warmed in main.tsx AFTER cleanupOrphanedPluginVersionsInBackground
settles disk state. Once populated, the exclusion list is frozen for
the session unless /reload-plugins is called; subsequent disk mutations
(autoupdate, concurrent sessions) don't affect it.

**Lines**: 115  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getGlobExclusionsForPluginCache` | function | — |
| `clearPluginCacheExclusions` | function | — |

---

### `parseMarketplaceInput.ts`

**Lines**: 163  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseMarketplaceInput` | function | — |

---

### `performStartupChecks.tsx`

**Lines**: 70  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `performStartupChecks` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetAppState` | type |

---

### `pluginAutoupdate.ts`

Background plugin autoupdate functionality

At startup, this module:
1. First updates marketplaces that have autoUpdate enabled
2. Then checks all installed plugins from those marketplaces and updates them

Updates are non-inplace (disk-only), requiring a restart to take effect.
Official Anthropic marketplaces have autoUpdate enabled by default,
but users can disable it per-marketplace.

**Lines**: 285  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PluginAutoUpdateCallback` | type | Callback type for notifying when plugins have been updated |
| `onPluginsAutoUpdated` | function | — |
| `getAutoUpdatedPluginNames` | function | Check if pending updates came from autoupdate (for notification purposes). |
| `updatePluginsForMarketplaces` | function | — |
| `autoUpdateMarketplacesAndPluginsInBackground` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PluginAutoUpdateCallback` | type |

---

### `pluginBlocklist.ts`

Plugin delisting detection.

Compares installed plugins against marketplace manifests to find plugins
that have been removed, and auto-uninstalls them.

The security.json fetch was removed (see #25447) — ~29.5M/week GitHub hits
for UI reason/text only. If re-introduced, serve from downloads.claude.ai.

**Lines**: 128  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `detectDelistedPlugins` | function | — |
| `detectAndUninstallDelistedPlugins` | function | — |

---

### `pluginDirectories.ts`

Centralized plugin directory configuration.

This module provides the single source of truth for the plugins directory path.
It supports switching between 'plugins' and 'cowork_plugins' directories via:
- CLI flag: --cowork
- Environment variable: CLAUDE_CODE_USE_COWORK_PLUGINS

The base directory can be overridden via CLAUDE_CODE_PLUGIN_CACHE_DIR.

**Lines**: 179  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPluginsDirectory` | function | — |
| `getPluginSeedDirs` | function | — |
| `pluginDataDirPath` | function | Pure path — no mkdir. For display (e.g. uninstall dialog). |
| `getPluginDataDir` | function | — |
| `getPluginDataDirSize` | function | Size of the data dir for the uninstall confirmation prompt. Returns null |
| `deletePluginDataDir` | function | — |

---

### `pluginFlagging.ts`

Flagged plugin tracking utilities

Tracks plugins that were auto-removed because they were delisted from
their marketplace. Data is stored in ~/.claude/plugins/flagged-plugins.json.
Flagged plugins appear in a "Flagged" section in /plugins until the user
dismisses them.

Uses a module-level cache so that getFlaggedPlugins() can be called
synchronously during React render. The cache is populated on the first
async call (loadFlaggedPlugins or addFlaggedPlugin) and kept in sync
with writes.

**Lines**: 209  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FlaggedPlugin` | type | — |
| `loadFlaggedPlugins` | function | Load flagged plugins from disk into the module cache. |
| `getFlaggedPlugins` | function | Get all flagged plugins from the in-memory cache. |
| `addFlaggedPlugin` | function | Add a plugin to the flagged list. |
| `markFlaggedPluginsSeen` | function | Mark flagged plugins as seen. Called when the Installed view renders |
| `removeFlaggedPlugin` | function | Remove a plugin from the flagged list. Called when the user dismisses |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FlaggedPlugin` | type |

---

### `pluginIdentifier.ts`

**Lines**: 124  ·  **Exports**: 9  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ExtendedPluginScope` | type | Extended scope type that includes 'flag' for session-only plugins. |
| `PersistablePluginScope` | type | Scopes that are persisted to installed_plugins.json. |
| `SETTING_SOURCE_TO_SCOPE` | const | Map from SettingSource to plugin scope. |
| `ParsedPluginIdentifier` | type | Parsed plugin identifier with name and optional marketplace |
| `parsePluginIdentifier` | function | — |
| `buildPluginId` | function | — |
| `isOfficialMarketplaceName` | function | — |
| `scopeToSettingSource` | function | — |
| `settingSourceToScope` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PluginScope` | type |
| `ExtendedPluginScope` | type |
| `PersistablePluginScope` | type |
| `ParsedPluginIdentifier` | type |

---

### `pluginInstallationHelpers.ts`

Shared helper functions for plugin installation

This module contains common utilities used across the plugin installation
system to reduce code duplication and improve maintainability.

**Lines**: 596  ·  **Exports**: 12  ·  **Types**: 10

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PluginInstallationInfo` | type | Plugin installation metadata for installed_plugins.json |
| `getCurrentTimestamp` | function | Get current ISO timestamp |
| `validatePathWithinBase` | function | — |
| `cacheAndRegisterPlugin` | function | — |
| `registerPluginInstallation` | function | — |
| `parsePluginId` | function | — |
| `InstallCoreResult` | type | Structured result from the install core. Wrappers format messages and |
| `formatResolutionError` | function | Format a failed ResolutionResult into a user-facing message. Unified on |
| `installResolvedPlugin` | function | — |
| `InstallPluginResult` | type | Result of a plugin installation operation |
| `InstallPluginParams` | type | Parameters for installing a plugin from marketplace |
| `installPluginFromMarketplace` | function | Install a single plugin from a marketplace with the specified scope. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `ResolutionResult` | type |
| `PluginMarketplaceEntry` | type |
| `PluginScope` | type |
| `PluginSource` | type |
| `PluginInstallationInfo` | type |
| `InstallCoreResult` | type |
| `InstallPluginResult` | type |
| `InstallPluginParams` | type |

---

### `pluginLoader.ts`

Plugin Loader Module

This module is responsible for discovering, loading, and validating Claude Code plugins
from various sources including marketplaces and git repositories.

NPM packages are also supported but must be referenced through marketplaces - the marketplace
entry contains the NPM package information.

Plugin Discovery Sources (in order of precedence):
1. Marketplace-based plugins (plugin@marketplace format in settings)
2. Session-only plugins (from --plugin-dir CLI flag or SDK plugins option)

Plugin Directory Structure:
```
my-plugin/
├── plugin.json          # Optional manifest with metadata
├── commands/            # Custom slash commands
│   ├── build.md
│   └── deploy.md
├── agents/              # Custom AI agents
│   └── test-runner.md
└── hooks/               # Hook configurations
    └── hooks.json       # Hook definitions
```

The loader handles:
- Plugin manifest validation
- Hooks configuration loading and variable resolution
- Duplicate name detection
- Enable/disable state management
- Error collection and reporting

**Lines**: 3303  ·  **Exports**: 21  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPluginCachePath` | function | Get the path where plugin cache is stored |
| `getVersionedCachePathIn` | function | — |
| `getVersionedCachePath` | function | — |
| `getVersionedZipCachePath` | function | Get versioned ZIP cache path for a plugin. |
| `probeSeedCacheAnyVersion` | function | — |
| `getLegacyCachePath` | function | — |
| `resolvePluginPath` | function | — |
| `copyDir` | function | Recursively copy a directory. |
| `copyPluginToVersionedCache` | function | — |
| `installFromNpm` | function | Install a plugin from npm using a global cache (exported for testing) |
| `gitClone` | function | — |
| `installFromGitSubdir` | function | — |
| `generateTemporaryCacheNameForPlugin` | function | Generate a temporary cache name for a plugin |
| `cachePlugin` | function | Cache a plugin from an external source |
| `loadPluginManifest` | function | — |
| `createPluginFromPath` | function | — |
| `mergePluginSources` | function | — |
| `loadAllPlugins` | const | — |
| `loadAllPluginsCacheOnly` | const | — |
| `clearPluginCache` | function | — |
| `cachePluginSettings` | function | Store merged plugin settings in the synchronous cache. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CommandMetadata` | type |
| `PluginMarketplaceEntry` | type |
| `PluginSource` | type |

---

### `pluginOptionsStorage.ts`

Plugin option storage and substitution.

Plugins declare user-configurable options in `manifest.userConfig` — a record
of field schemas matching `McpbUserConfigurationOption`. At enable time the
user is prompted for values. Storage splits by `sensitive`:
  - `sensitive: true`  → secureStorage (keychain on macOS, .credentials.json elsewhere)
  - everything else    → settings.json `pluginConfigs[pluginId].options`

`loadPluginOptions` reads and merges both. The substitution helpers are also
here (moved from mcpPluginIntegration.ts) so hooks/LSP/skills don't all
import from MCP-specific code.

**Lines**: 401  ·  **Exports**: 11  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PluginOptionValues` | type | — |
| `PluginOptionSchema` | type | — |
| `getPluginStorageId` | function | — |
| `loadPluginOptions` | const | — |
| `clearPluginOptionsCache` | function | — |
| `savePluginOptions` | function | — |
| `deletePluginOptions` | function | — |
| `getUnconfiguredOptions` | function | — |
| `substitutePluginVariables` | function | — |
| `substituteUserConfigVariables` | function | — |
| `substituteUserConfigInContent` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UserConfigSchema` | type |
| `UserConfigValues` | type |
| `PluginOptionValues` | type |
| `PluginOptionSchema` | type |
| `PluginConfigs` | type |

---

### `pluginPolicy.ts`

Plugin policy checks backed by managed settings (policySettings).

Kept as a leaf module (only imports settings) to avoid circular dependencies
— marketplaceHelpers.ts imports marketplaceManager.ts which transitively
reaches most of the plugin subsystem.

**Lines**: 21  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isPluginBlockedByPolicy` | function | — |

---

### `pluginStartupCheck.ts`

**Lines**: 342  ·  **Exports**: 8  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkEnabledPlugins` | function | — |
| `getPluginEditableScopes` | function | — |
| `isPersistableScope` | function | Check if a scope is persistable (not session-only). |
| `settingSourceToScope` | function | Convert SettingSource to plugin scope. |
| `getInstalledPlugins` | function | — |
| `findMissingPlugins` | function | Finds plugins that are enabled but not installed |
| `PluginInstallResult` | type | Result of plugin installation attempt |
| `installSelectedPlugins` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExtendedPluginScope` | type |
| `PersistablePluginScope` | type |
| `PluginInstallResult` | type |
| `InstallableScope` | type |

---

### `pluginVersioning.ts`

Plugin Version Calculation Module

Handles version calculation for plugins from various sources.
Versions are used for versioned cache paths and update detection.

Version sources (in order of preference):
1. Explicit version from plugin.json
2. Git commit SHA (for git/github sources)
3. Fallback timestamp for local sources

**Lines**: 158  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `calculatePluginVersion` | function | — |
| `getGitCommitSha` | function | — |
| `getVersionFromPath` | function | — |
| `isVersionedPath` | function | — |

---

### `reconciler.ts`

Marketplace reconciler — makes known_marketplaces.json consistent with
declared intent in settings.

Two layers:
- diffMarketplaces(): comparison (reads .git for worktree canonicalization, memoized)
- reconcileMarketplaces(): bundled diff + install (I/O, idempotent, additive)

**Lines**: 266  ·  **Exports**: 6  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MarketplaceDiff` | type | — |
| `diffMarketplaces` | function | — |
| `ReconcileOptions` | type | — |
| `ReconcileProgressEvent` | type | Skip a declared marketplace. Used by zip-cache mode for unsupported source types. |
| `ReconcileResult` | type | — |
| `reconcileMarketplaces` | function | Make known_marketplaces.json consistent with declared intent. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DeclaredMarketplace` | type |
| `KnownMarketplacesFile` | type |
| `MarketplaceSource` | type |
| `MarketplaceDiff` | type |
| `ReconcileOptions` | type |
| `ReconcileProgressEvent` | type |
| `ReconcileResult` | type |
| `WorkItem` | type |

---

### `refresh.ts`

Layer-3 refresh primitive: swap active plugin components in the running session.

Three-layer model (see reconciler.ts for Layer-2):
- Layer 1: intent (settings)
- Layer 2: materialization (~/.claude/plugins/) — reconcileMarketplaces()
- Layer 3: active components (AppState) — this file

Called from:
- /reload-plugins command (interactive, user-initiated)
- print.ts refreshPluginState() (headless, auto before first query with SYNC_PLUGIN_INSTALL)
- performBackgroundPluginInstallations() (background, auto after new marketplace install)

NOT called from:
- useManagePlugins needsRefresh effect — interactive mode shows a notification;
  user explicitly runs /reload-plugins (PR 5c)
- /plugin menu — sets needsRefresh, user runs /reload-plugins (PR 5b)

**Lines**: 216  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RefreshActivePluginsResult` | type | — |
| `refreshActivePlugins` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetAppState` | type |
| `RefreshActivePluginsResult` | type |

---

### `schemas.ts`

**Lines**: 1682  ·  **Exports**: 45  ·  **Types**: 16

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ALLOWED_OFFICIAL_MARKETPLACE_NAMES` | const | Official marketplace names that are reserved for Anthropic/Claude official use. |
| `isMarketplaceAutoUpdate` | function | — |
| `BLOCKED_OFFICIAL_NAME_PATTERN` | const | — |
| `isBlockedOfficialName` | function | — |
| `OFFICIAL_GITHUB_ORG` | const | The official GitHub organization for Anthropic marketplaces. |
| `validateOfficialNameSource` | function | — |
| `PluginAuthorSchema` | const | Schema for plugin author information |
| `PluginHooksSchema` | const | — |
| `CommandMetadataSchema` | const | — |
| `LspServerConfigSchema` | const | Schema for individual LSP server configuration. |
| `PluginManifestSchema` | const | — |
| `MarketplaceSourceSchema` | const | — |
| `gitSha` | const | — |
| `PluginSourceSchema` | const | — |
| `isLocalPluginSource` | function | — |
| `isLocalMarketplaceSource` | function | — |
| `PluginMarketplaceEntrySchema` | const | — |
| `PluginMarketplaceSchema` | const | — |
| `PluginIdSchema` | const | — |
| `DependencyRefSchema` | const | — |
| `SettingsPluginEntrySchema` | const | — |
| `InstalledPluginSchema` | const | — |
| `InstalledPluginsFileSchemaV1` | const | — |
| `PluginScopeSchema` | const | — |
| `PluginInstallationEntrySchema` | const | — |
| `InstalledPluginsFileSchemaV2` | const | — |
| `InstalledPluginsFileSchema` | const | Combined schema that accepts both V1 and V2 formats |
| `KnownMarketplaceSchema` | const | — |
| `KnownMarketplacesFileSchema` | const | — |
| `CommandMetadata` | type | — |
| `MarketplaceSource` | type | — |
| `PluginAuthor` | type | — |
| `PluginSource` | type | — |
| `PluginManifest` | type | — |
| `PluginManifestChannel` | type | — |
| `PluginMarketplace` | type | — |
| `PluginMarketplaceEntry` | type | — |
| `PluginId` | type | — |
| `InstalledPlugin` | type | — |
| `InstalledPluginsFileV1` | type | — |
| `InstalledPluginsFileV2` | type | — |
| `PluginScope` | type | — |
| `PluginInstallationEntry` | type | — |
| `KnownMarketplace` | type | — |
| `KnownMarketplacesFile` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CommandMetadata` | type |
| `MarketplaceSource` | type |
| `PluginAuthor` | type |
| `PluginSource` | type |
| `PluginManifest` | type |
| `PluginManifestChannel` | type |
| `PluginMarketplace` | type |
| `PluginMarketplaceEntry` | type |
| `PluginId` | type |
| `InstalledPlugin` | type |
| `InstalledPluginsFileV1` | type |
| `InstalledPluginsFileV2` | type |
| `PluginScope` | type |
| `PluginInstallationEntry` | type |
| `KnownMarketplace` | type |
| `KnownMarketplacesFile` | type |

---

### `validatePlugin.ts`

**Lines**: 904  ·  **Exports**: 7  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ValidationResult` | type | — |
| `ValidationError` | type | — |
| `ValidationWarning` | type | — |
| `validatePluginManifest` | function | Validate a plugin manifest file (plugin.json) |
| `validateMarketplaceManifest` | function | Validate a marketplace manifest file (marketplace.json) |
| `validatePluginContents` | function | — |
| `validateManifest` | function | Validate a manifest file or directory (auto-detects type) |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ValidationResult` | type |
| `ValidationError` | type |
| `ValidationWarning` | type |

---

### `walkPluginMarkdown.ts`

**Lines**: 70  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `walkPluginMarkdown` | function | — |

---

### `zipCache.ts`

Plugin Zip Cache Module

Manages plugins as ZIP archives in a mounted directory (e.g., Filestore).
When CLAUDE_CODE_PLUGIN_USE_ZIP_CACHE is enabled and CLAUDE_CODE_PLUGIN_CACHE_DIR
is set, plugins are stored as ZIPs in that directory and extracted to a
session-local temp directory at startup.

Limitations:
- Only headless mode is supported
- All settings sources are used (same as normal plugin flow)
- Only github, git, and url marketplace sources are supported
- Only strict:true marketplace entries are supported
- Auto-update is non-blocking (background, does not affect current session)

Directory structure of the zip cache:
/mnt/plugins-cache/
  ├── known_marketplaces.json
  ├── installed_plugins.json
  ├── marketplaces/
  │   ├── official-marketplace.json
  │   └── company-marketplace.json
  └── plugins/
      ├── official-marketplace/
      │   └── plugin-a/
      │       └── 1.0.0.zip
      └── company-marketplace/
          └── plugin-b/
              └── 2.1.3.zip

**Lines**: 407  ·  **Exports**: 15  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isPluginZipCacheEnabled` | function | Check if the plugin zip cache mode is enabled. |
| `getPluginZipCachePath` | function | Get the path to the zip cache directory. |
| `getZipCacheKnownMarketplacesPath` | function | Get the path to known_marketplaces.json in the zip cache. |
| `getZipCacheInstalledPluginsPath` | function | Get the path to installed_plugins.json in the zip cache. |
| `getZipCacheMarketplacesDir` | function | Get the marketplaces directory within the zip cache. |
| `getZipCachePluginsDir` | function | Get the plugins directory within the zip cache. |
| `getSessionPluginCachePath` | function | Get or create the session plugin cache directory. |
| `cleanupSessionPluginCache` | function | Clean up the session plugin cache directory. |
| `resetSessionPluginCache` | function | Reset the session plugin cache path (for testing). |
| `atomicWriteToZipCache` | function | Write data to a file in the zip cache atomically. |
| `createZipFromDirectory` | function | — |
| `extractZipToDirectory` | function | — |
| `convertDirectoryToZipInPlace` | function | Convert a plugin directory to a ZIP in-place: zip → atomic write → delete dir. |
| `getMarketplaceJsonRelativePath` | function | Get the relative path for a marketplace JSON file within the zip cache. |
| `isMarketplaceSourceSupportedByZipCache` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ZipEntry` | type |

---

### `zipCacheAdapters.ts`

Zip Cache Adapters

I/O helpers for the plugin zip cache. These functions handle reading/writing
zip-cache-local metadata files, extracting ZIPs to session directories,
and creating ZIPs for newly installed plugins.

The zip cache stores data on a mounted volume (e.g., Filestore) that persists
across ephemeral container lifetimes. The session cache is a local temp dir
for extracted plugins used during a single session.

**Lines**: 165  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `readZipCacheKnownMarketplaces` | function | Read known_marketplaces.json from the zip cache. |
| `writeZipCacheKnownMarketplaces` | function | Write known_marketplaces.json to the zip cache atomically. |
| `readMarketplaceJson` | function | Read a marketplace JSON file from the zip cache. |
| `saveMarketplaceJsonToZipCache` | function | Save a marketplace JSON to the zip cache from its install location. |
| `syncMarketplacesToZipCache` | function | Sync marketplace data to zip cache for offline access. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `KnownMarketplacesFile` | type |
| `PluginMarketplace` | type |

---

