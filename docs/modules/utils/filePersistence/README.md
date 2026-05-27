### `utils/filePersistence`

File persistence orchestrator

**Path**: `utils` › `filePersistence`

**Files**: 2  ·  **Exports**: 6  ·  **Lines**: 415

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`filePersistence.ts`](#filePersistencets) | 288 | 3 | File persistence orchestrator |
| [`outputsScanner.ts`](#outputsScannerts) | 127 | 3 | Outputs directory scanner for file persistence |

### `filePersistence.ts`

File persistence orchestrator

This module provides the main orchestration logic for persisting files
at the end of each turn:
- BYOC mode: Upload files to Files API and collect file IDs
- 1P/Cloud mode: Query Files API listDirectory for file IDs (rclone handles sync)

**Lines**: 288  ·  **Exports**: 3  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `runFilePersistence` | function | — |
| `executeFilePersistence` | function | Execute file persistence and emit result via callback. |
| `isFilePersistenceEnabled` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `FilesApiConfig` | type |
| `FailedPersistence` | type |
| `FilesPersistedEventData` | type |
| `PersistedFile` | type |
| `TurnStartTime` | type |

---

### `outputsScanner.ts`

Outputs directory scanner for file persistence

This module provides utilities to:
- Detect the session type from environment variables
- Capture turn start timestamp
- Find modified files by comparing file mtimes against turn start time

**Lines**: 127  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `logDebug` | function | Shared debug logger for file persistence modules |
| `getEnvironmentKind` | function | Get the environment kind from CLAUDE_CODE_ENVIRONMENT_KIND. |
| `findModifiedFiles` | function | — |

---

