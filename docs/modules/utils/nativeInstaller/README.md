### `utils/nativeInstaller`

**Path**: `utils` › `nativeInstaller`

**Files**: 5  ·  **Exports**: 53  ·  **Lines**: 3023

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`download.ts`](#downloadts) | 524 | 11 | Download functionality for native installer |
| [`index.ts`](#indexts) | 19 | 8 | Native Installer - Public API |
| [`installer.ts`](#installerts) | 1709 | 12 | Native Installer Implementation |
| [`packageManagers.ts`](#packageManagersts) | 337 | 11 | Package manager detection for Claude CLI |
| [`pidLock.ts`](#pidLockts) | 434 | 11 | PID-Based Version Locking |

### `download.ts`

Download functionality for native installer

Handles downloading Claude binaries from various sources:
- Artifactory NPM packages
- GCS bucket

**Lines**: 524  ·  **Exports**: 11  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ARTIFACTORY_REGISTRY_URL` | const | — |
| `getLatestVersionFromArtifactory` | function | — |
| `getLatestVersionFromBinaryRepo` | function | — |
| `getLatestVersion` | function | — |
| `downloadVersionFromArtifactory` | function | — |
| `downloadVersionFromBinaryRepo` | function | — |
| `downloadVersion` | function | — |
| `STALL_TIMEOUT_MS` | const | — |
| `_downloadAndVerifyBinaryForTesting` | const | — |
| `StallTimeoutError` | re-export | — |
| `MAX_DOWNLOAD_RETRIES` | re-export | — |

---

### `index.ts`

Native Installer - Public API

This is the barrel file that exports only the functions actually used by external modules.
External modules should only import from this file.
Re-export only the functions that are actually used

**Lines**: 19  ·  **Exports**: 8  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkInstall` | re-export | — |
| `cleanupNpmInstallations` | re-export | — |
| `cleanupOldVersions` | re-export | — |
| `cleanupShellAliases` | re-export | — |
| `installLatest` | re-export | — |
| `lockCurrentVersion` | re-export | — |
| `removeInstalledSymlink` | re-export | — |
| `type SetupMessage` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetupMessage` | type |

---

### `installer.ts`

Native Installer Implementation

This module implements the file-based native installer system described in
docs/native-installer.md. It provides:
- Directory structure management with symlinks
- Version installation and activation
- Multi-process safety with locking
- Simple fallback mechanism using modification time
- Support for both JS and native builds

**Lines**: 1709  ·  **Exports**: 12  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `VERSION_RETENTION_COUNT` | const | — |
| `SetupMessage` | type | — |
| `getPlatform` | function | — |
| `getBinaryName` | function | — |
| `removeDirectoryIfEmpty` | function | — |
| `checkInstall` | function | — |
| `installLatest` | function | — |
| `lockCurrentVersion` | function | — |
| `cleanupOldVersions` | function | — |
| `removeInstalledSymlink` | function | Remove the claude symlink from the executable directory |
| `cleanupShellAliases` | function | Clean up old claude aliases from shell configuration files |
| `cleanupNpmInstallations` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `SetupMessage` | type |
| `InstallLatestResult` | type |
| `VersionInfo` | type |

---

### `packageManagers.ts`

Package manager detection for Claude CLI

**Lines**: 337  ·  **Exports**: 11  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PackageManager` | type | — |
| `getOsRelease` | const | — |
| `detectMise` | function | — |
| `detectAsdf` | function | — |
| `detectHomebrew` | function | — |
| `detectWinget` | function | — |
| `detectPacman` | const | — |
| `detectDeb` | const | — |
| `detectRpm` | const | — |
| `detectApk` | const | — |
| `getPackageManager` | const | Memoized function to detect which package manager installed Claude |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PackageManager` | type |

---

### `pidLock.ts`

PID-Based Version Locking

This module provides PID-based locking for running Claude Code versions.
Unlike mtime-based locking (which can hold locks for 30 days after a crash),
PID-based locking can immediately detect when a process is no longer running.

Lock files contain JSON with the PID and metadata, and staleness is determined
by checking if the process is still alive.

**Lines**: 434  ·  **Exports**: 11  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isPidBasedLockingEnabled` | function | — |
| `VersionLockContent` | type | Content stored in a version lock file |
| `LockInfo` | type | Information about a lock for diagnostic purposes |
| `isProcessRunning` | function | Check if a process with the given PID is currently running |
| `readLockContent` | function | Read and parse a lock file's content |
| `isLockActive` | function | Check if a lock file represents an active lock (process still running) |
| `tryAcquireLock` | function | Try to acquire a lock on a version file |
| `acquireProcessLifetimeLock` | function | Acquire a lock and hold it for the lifetime of the process |
| `withLock` | function | Execute a callback while holding a lock |
| `getAllLockInfo` | function | Get information about all version locks for diagnostics |
| `cleanupStaleLocks` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `VersionLockContent` | type |
| `LockInfo` | type |

---

