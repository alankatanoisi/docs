### `utils/secureStorage`

Minimal module for firing macOS keychain reads in parallel with main.tsx
module evaluation, same pattern as startMdmRawRead() in settings/mdm/rawRead.ts.

**Path**: `utils` › `secureStorage`

**Files**: 6  ·  **Exports**: 16  ·  **Lines**: 635

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`fallbackStorage.ts`](#fallbackStoragets) | 71 | 1 | — |
| [`index.ts`](#indexts) | 18 | 1 | — |
| [`keychainPrefetch.ts`](#keychainPrefetchts) | 117 | 4 | Minimal module for firing macOS keychain reads in parallel with main.tsx |
| [`macOsKeychainHelpers.ts`](#macOsKeychainHelpersts) | 112 | 7 | Lightweight helpers shared between keychainPrefetch.ts and |
| [`macOsKeychainStorage.ts`](#macOsKeychainStoragets) | 232 | 2 | — |
| [`plainTextStorage.ts`](#plainTextStoragets) | 85 | 1 | — |

### `fallbackStorage.ts`

**Lines**: 71  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createFallbackStorage` | function | Creates a fallback storage that tries to use the primary storage first, |

---

### `index.ts`

**Lines**: 18  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSecureStorage` | function | Get the appropriate secure storage implementation for the current platform |

---

### `keychainPrefetch.ts`

Minimal module for firing macOS keychain reads in parallel with main.tsx
module evaluation, same pattern as startMdmRawRead() in settings/mdm/rawRead.ts.

isRemoteManagedSettingsEligible() reads two separate keychain entries
SEQUENTIALLY via sync execSync during applySafeConfigEnvironmentVariables():
  1. "Claude Code-credentials" (OAuth tokens)  — ~32ms
  2. "Claude Code" (legacy API key)            — ~33ms
Sequential cost: ~65ms on every macOS startup.

Firing both here lets the subprocesses run in parallel with the ~65ms of
main.tsx imports. ensureKeychainPrefetchCompleted() is awaited alongside
ensureMdmSettingsLoaded() in main.tsx preAction — nearly free since the
subprocesses finish during import evaluation. Sync read() and
getApiKeyFromConfigOrMacOSKeychain() then hit their caches.

Imports stay minimal: child_process + macOsKeychainHelpers.ts (NOT
macOsKeychainStorage.ts — that pulls in execa → human-signals →
cross-spawn, ~58ms of synchronous module init). The helpers file's own
import chain (envUtils, oauth constants, crypto) is already evaluated by
startupProfiler.ts at main.tsx:5, so no new module-init cost lands here.

**Lines**: 117  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startKeychainPrefetch` | function | Fire both keychain reads in parallel. Called at main.tsx top-level |
| `ensureKeychainPrefetchCompleted` | function | Await prefetch completion. Called in main.tsx preAction alongside |
| `getLegacyApiKeyPrefetchResult` | function | Consumed by getApiKeyFromConfigOrMacOSKeychain() in auth.ts before it |
| `clearLegacyApiKeyPrefetch` | function | Clear prefetch result. Called alongside getApiKeyFromConfigOrMacOSKeychain |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SpawnResult` | type |

---

### `macOsKeychainHelpers.ts`

Lightweight helpers shared between keychainPrefetch.ts and
macOsKeychainStorage.ts.

This module MUST NOT import execa, execFileNoThrow, or
execFileNoThrowPortable. keychainPrefetch.ts fires at the very top of
main.tsx (before the ~65ms of module evaluation it parallelizes), and Bun's
__esm wrapper evaluates the ENTIRE module when any symbol is accessed —
so a heavy transitive import here defeats the prefetch. The execa →
human-signals → cross-spawn chain alone is ~58ms of synchronous init.

The imports below (envUtils, oauth constants, crypto, os) are already
evaluated by startupProfiler.ts at main.tsx:5, so they add no module-init
cost when keychainPrefetch.ts pulls this file in.

**Lines**: 112  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CREDENTIALS_SERVICE_SUFFIX` | const | — |
| `getMacOsKeychainStorageServiceName` | function | — |
| `getUsername` | function | — |
| `KEYCHAIN_CACHE_TTL_MS` | const | — |
| `keychainCacheState` | const | — |
| `clearKeychainCache` | function | — |
| `primeKeychainCacheFromPrefetch` | function | Prime the keychain cache from a prefetch result (keychainPrefetch.ts). |

---

### `macOsKeychainStorage.ts`

**Lines**: 232  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `macOsKeychainStorage` | const | — |
| `isMacOsKeychainLocked` | function | — |

---

### `plainTextStorage.ts`

**Lines**: 85  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `plainTextStorage` | const | — |

---

