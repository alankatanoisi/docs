### `services/teamMemorySync`

**Path**: `services` › `teamMemorySync`

**Files**: 5  ·  **Exports**: 28  ·  **Lines**: 2172

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`index.ts`](#indexts) | 1257 | 8 | Team Memory Sync Service |
| [`secretScanner.ts`](#secretScannerts) | 325 | 4 | Client-side secret scanner for team memory (PSR M22174). |
| [`teamMemSecretGuard.ts`](#teamMemSecretGuardts) | 45 | 1 | — |
| [`types.ts`](#typests) | 157 | 9 | Team Memory Sync Types |
| [`watcher.ts`](#watcherts) | 388 | 6 | Team Memory File Watcher |

### `index.ts`

Team Memory Sync Service

Syncs team memory files between the local filesystem and the server API.
Team memory is scoped per-repo (identified by git remote hash) and shared
across all authenticated org members.

API contract (anthropic/anthropic#250711 + #283027):
  GET  /api/claude_code/team_memory?repo={owner/repo}            → TeamMemoryData (includes entryChecksums)
  GET  /api/claude_code/team_memory?repo={owner/repo}&view=hashes → metadata + entryChecksums only (no entry bodies)
  PUT  /api/claude_code/team_memory?repo={owner/repo}            → upload entries (upsert semantics)
  404 = no data exists yet

Sync semantics:
  - Pull overwrites local files with server content (server wins per-key).
  - Push uploads only keys whose content hash differs from serverChecksums
    (delta upload). Server uses upsert: keys not in the PUT are preserved.
  - File deletions do NOT propagate: deleting a local file won't remove it
    from the server, and the next pull will restore it locally.

State management:
  All mutable state (ETag tracking, watcher suppression) lives in a
  SyncState object created by the caller and threaded through every call.
  This avoids module-level mutable state and gives tests natural isolation.

**Lines**: 1257  ·  **Exports**: 8  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SyncState` | type | Mutable state for the team memory sync service. |
| `createSyncState` | function | — |
| `hashContent` | function | Compute `sha256:<hex>` over the UTF-8 bytes of the given content. |
| `batchDeltaByBytes` | function | — |
| `isTeamMemorySyncAvailable` | function | Check if team memory sync is available (requires first-party OAuth). |
| `pullTeamMemory` | function | Pull team memory from the server and write to local directory. |
| `pushTeamMemory` | function | — |
| `syncTeamMemory` | function | Bidirectional sync: pull from server, merge with local, push back. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SkippedSecretFile` | type |
| `TeamMemoryHashesResult` | type |
| `TeamMemorySyncFetchResult` | type |
| `TeamMemorySyncPushResult` | type |
| `TeamMemorySyncUploadResult` | type |
| `SyncState` | type |

---

### `secretScanner.ts`

Client-side secret scanner for team memory (PSR M22174).

Scans content for credentials before upload so secrets never leave the
user's machine. Uses a curated subset of high-confidence rules from
gitleaks (https://github.com/gitleaks/gitleaks, MIT license) — only
rules with distinctive prefixes that have near-zero false-positive
rates are included. Generic keyword-context rules are omitted.

Rule IDs and regexes sourced directly from the public gitleaks config:
https://github.com/gitleaks/gitleaks/blob/master/config/gitleaks.toml

JS regex notes:
  - gitleaks uses Go regex; inline (?i) and mode groups (?-i:...) are
    not portable to JS. Affected rules are rewritten with explicit
    character classes ([a-zA-Z0-9] instead of (?i)[a-z0-9]).
  - Trailing boundary alternations like (?:[\x60'"\s;]|\\[nr]|$) from
    Go regex are kept (JS $ matches end-of-string in default mode).

**Lines**: 325  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SecretMatch` | type | Optional JS regex flags (most rules are case-sensitive by default) |
| `scanForSecrets` | function | — |
| `getSecretLabel` | function | Get a human-readable label for a gitleaks rule ID. |
| `redactSecrets` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SecretRule` | type |
| `SecretMatch` | type |

---

### `teamMemSecretGuard.ts`

**Lines**: 45  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkTeamMemSecrets` | function | — |

---

### `types.ts`

Team Memory Sync Types

Zod schemas and types for the repo-scoped team memory sync API.
Based on the backend API contract from anthropic/anthropic#250711.

**Lines**: 157  ·  **Exports**: 9  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeamMemoryContentSchema` | const | Content portion of team memory data - flat key-value storage. |
| `TeamMemoryDataSchema` | const | Full response from GET /api/claude_code/team_memory |
| `TeamMemoryTooManyEntriesSchema` | const | — |
| `TeamMemoryData` | type | — |
| `SkippedSecretFile` | type | A file skipped during push because it contains a detected secret. |
| `TeamMemorySyncFetchResult` | type | Result from fetching team memory |
| `TeamMemoryHashesResult` | type | Lightweight metadata-only probe result (GET ?view=hashes). |
| `TeamMemorySyncPushResult` | type | Result from uploading team memory with conflict info |
| `TeamMemorySyncUploadResult` | type | Result from uploading team memory |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeamMemoryData` | type |
| `SkippedSecretFile` | type |
| `TeamMemorySyncFetchResult` | type |
| `TeamMemoryHashesResult` | type |
| `TeamMemorySyncPushResult` | type |
| `TeamMemorySyncUploadResult` | type |

---

### `watcher.ts`

Team Memory File Watcher

Watches the team memory directory for changes and triggers
a debounced push to the server when files are modified.
Performs an initial pull on startup, then starts a directory-level
fs.watch so first-time writes to a fresh repo get picked up.

**Lines**: 388  ·  **Exports**: 6  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isPermanentFailure` | function | — |
| `startTeamMemoryWatcher` | function | — |
| `notifyTeamMemoryWrite` | function | — |
| `stopTeamMemoryWatcher` | function | — |
| `_resetWatcherStateForTesting` | function | — |
| `_startFileWatcherForTesting` | function | Test-only: start the real fs.watch on a specified directory. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `SyncState` | type |

---

