### `services/policyLimits`

**Path**: `services` › `policyLimits`

**Files**: 2  ·  **Exports**: 13  ·  **Lines**: 692

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`index.ts`](#indexts) | 664 | 10 | Policy Limits Service |
| [`types.ts`](#typests) | 28 | 3 | — |

### `index.ts`

Policy Limits Service

Fetches organization-level policy restrictions from the API and uses them
to disable CLI features. Follows the same patterns as remote managed settings
(fail open, ETag caching, background polling, retry logic).

Eligibility:
- Console users (API key): All eligible
- OAuth users (Claude.ai): Only Team and Enterprise/C4E subscribers are eligible
- API fails open (non-blocking) - if fetch fails, continues without restrictions
- API returns empty restrictions for users without policy limits

**Lines**: 664  ·  **Exports**: 10  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `_resetPolicyLimitsForTesting` | function | Test-only sync reset. clearPolicyLimitsCache() does file I/O and is too |
| `initializePolicyLimitsLoadingPromise` | function | — |
| `isPolicyLimitsEligible` | function | — |
| `waitForPolicyLimitsToLoad` | function | Wait for the initial policy limits loading to complete |
| `isPolicyAllowed` | function | — |
| `loadPolicyLimits` | function | Load policy limits during CLI initialization |
| `refreshPolicyLimits` | function | Refresh policy limits asynchronously (for auth state changes) |
| `clearPolicyLimitsCache` | function | Clear all policy limits (session, persistent, and stop polling) |
| `startBackgroundPolling` | function | Start background polling for policy limits |
| `stopBackgroundPolling` | function | Stop background polling for policy limits |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PolicyLimitsFetchResult` | type |
| `PolicyLimitsResponse` | type |

---

### `types.ts`

**Lines**: 28  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PolicyLimitsResponseSchema` | const | Schema for the policy limits API response |
| `PolicyLimitsResponse` | type | — |
| `PolicyLimitsFetchResult` | type | Result of fetching policy limits |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PolicyLimitsResponse` | type |
| `PolicyLimitsFetchResult` | type |

---

