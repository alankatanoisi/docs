### `services/remoteManagedSettings`

Leaf state module for the remote-managed-settings sync cache.

**Path**: `services` › `remoteManagedSettings`

**Files**: 5  ·  **Exports**: 22  ·  **Lines**: 955

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`index.ts`](#indexts) | 639 | 9 | Remote Managed Settings Service |
| [`securityCheck.tsx`](#securityChecktsx) | 74 | 3 | — |
| [`syncCache.ts`](#syncCachets) | 113 | 2 | Eligibility check for remote managed settings. |
| [`syncCacheState.ts`](#syncCacheStatets) | 97 | 5 | Leaf state module for the remote-managed-settings sync cache. |
| [`types.ts`](#typests) | 32 | 3 | — |

### `index.ts`

Remote Managed Settings Service

Manages fetching, caching, and validation of remote-managed settings
for enterprise customers. Uses checksum-based validation to minimize
network traffic and provides graceful degradation on failures.

Eligibility:
- Console users (API key): All eligible
- OAuth users (Claude.ai): Only Enterprise/C4E and Team subscribers are eligible
- API fails open (non-blocking) - if fetch fails, continues without remote settings
- API returns empty settings for users without managed settings

**Lines**: 639  ·  **Exports**: 9  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initializeRemoteManagedSettingsLoadingPromise` | function | — |
| `computeChecksumFromSettings` | function | Compute checksum from settings content for HTTP caching |
| `isEligibleForRemoteManagedSettings` | function | Check if the current user is eligible for remote managed settings |
| `waitForRemoteManagedSettingsToLoad` | function | — |
| `clearRemoteManagedSettingsCache` | function | Clear all remote settings (session, persistent, and stop polling) |
| `loadRemoteManagedSettings` | function | — |
| `refreshRemoteManagedSettings` | function | Refresh remote settings asynchronously (for auth state changes) |
| `startBackgroundPolling` | function | Start background polling for remote settings |
| `stopBackgroundPolling` | function | Stop background polling for remote settings |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SettingsJson` | type |
| `RemoteManagedSettingsFetchResult` | type |

---

### `securityCheck.tsx`

**Lines**: 74  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SecurityCheckResult` | type | — |
| `checkManagedSettingsSecurity` | function | — |
| `handleSecurityCheckResult` | function | Handle the security check result by exiting if rejected |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SecurityCheckResult` | type |

---

### `syncCache.ts`

Eligibility check for remote managed settings.

The cache state itself lives in syncCacheState.ts (a leaf, no auth import).
This file keeps isRemoteManagedSettingsEligible — the one function that
needs auth.ts — plus resetSyncCache wrapped to clear the local eligibility
mirror alongside the leaf's state.

**Lines**: 113  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `resetSyncCache` | function | — |
| `isRemoteManagedSettingsEligible` | function | — |

---

### `syncCacheState.ts`

Leaf state module for the remote-managed-settings sync cache.

Split from syncCache.ts to break the settings.ts → syncCache.ts → auth.ts →
settings.ts cycle. auth.ts sits inside the large settings SCC; importing it
from settings.ts's own dependency chain pulls hundreds of modules into the
eagerly-evaluated SCC at startup.

This module imports only leaves (path, envUtils, file, json, types,
settings/settingsCache — also a leaf, only type-imports validation). settings.ts
reads the cache from here. syncCache.ts keeps isRemoteManagedSettingsEligible
(the auth-touching part) and re-exports everything from here for callers that
don't care about the cycle.

Eligibility is a tri-state here: undefined (not yet determined — return
null), false (ineligible — return null), true (proceed). managedEnv.ts
calls isRemoteManagedSettingsEligible() just before the policySettings
read — after userSettings/flagSettings env vars are applied, so the check
sees config-provided CLAUDE_CODE_USE_BEDROCK/ANTHROPIC_BASE_URL. That call
computes once and mirrors the result here via setEligibility(). Every
subsequent read hits the cached bool instead of re-running the auth chain.

**Lines**: 97  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setSessionCache` | function | — |
| `resetSyncCache` | function | — |
| `setEligibility` | function | — |
| `getSettingsPath` | function | — |
| `getRemoteManagedSettingsSyncFromCache` | function | — |

---

### `types.ts`

**Lines**: 32  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RemoteManagedSettingsResponseSchema` | const | Schema for the remotely managed settings response. |
| `RemoteManagedSettingsResponse` | type | — |
| `RemoteManagedSettingsFetchResult` | type | Result of fetching remotely managed settings |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RemoteManagedSettingsResponse` | type |
| `RemoteManagedSettingsFetchResult` | type |

---

