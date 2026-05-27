#### `utils/swarm/backends`

Teammate mode snapshot module.

**Path**: `utils` › `swarm` › `backends`

**Files**: 9  ·  **Exports**: 56  ·  **Lines**: 3071

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`detection.ts`](#detectionts) | 129 | 8 | — |
| [`InProcessBackend.ts`](#InProcessBackendts) | 340 | 2 | — |
| [`it2Setup.ts`](#it2Setupts) | 246 | 11 | — |
| [`ITermBackend.ts`](#ITermBackendts) | 371 | 1 | — |
| [`PaneBackendExecutor.ts`](#PaneBackendExecutorts) | 355 | 2 | — |
| [`registry.ts`](#registryts) | 465 | 13 | — |
| [`teammateModeSnapshot.ts`](#teammateModeSnapshotts) | 88 | 6 | Teammate mode snapshot module. |
| [`TmuxBackend.ts`](#TmuxBackendts) | 765 | 1 | — |
| [`types.ts`](#typests) | 312 | 12 | — |

### `detection.ts`

**Lines**: 129  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isInsideTmuxSync` | function | — |
| `isInsideTmux` | function | — |
| `getLeaderPaneId` | function | Gets the leader's tmux pane ID captured at module load. |
| `isTmuxAvailable` | function | Checks if tmux is available on the system (installed and in PATH). |
| `isInITerm2` | function | — |
| `IT2_COMMAND` | const | The it2 CLI command name. |
| `isIt2CliAvailable` | function | — |
| `resetDetectionCache` | function | Resets all cached detection results. Used for testing. |

---

### `InProcessBackend.ts`

**Lines**: 340  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InProcessBackend` | class | — |
| `createInProcessBackend` | function | Factory function to create an InProcessBackend instance. |

---

### `it2Setup.ts`

**Lines**: 246  ·  **Exports**: 11  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PythonPackageManager` | type | Package manager types for installing it2. |
| `It2InstallResult` | type | Result of attempting to install it2. |
| `It2VerifyResult` | type | Result of verifying it2 setup. |
| `detectPythonPackageManager` | function | — |
| `isIt2CliAvailable` | function | Checks if the it2 CLI tool is installed and accessible. |
| `installIt2` | function | — |
| `verifyIt2Setup` | function | — |
| `getPythonApiInstructions` | function | Returns instructions for enabling the Python API in iTerm2. |
| `markIt2SetupComplete` | function | Marks that it2 setup has been completed successfully. |
| `setPreferTmuxOverIterm2` | function | Marks that the user prefers to use tmux over iTerm2 split panes. |
| `getPreferTmuxOverIterm2` | function | Checks if the user prefers tmux over iTerm2 split panes. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PythonPackageManager` | type |
| `It2InstallResult` | type |
| `It2VerifyResult` | type |

---

### `ITermBackend.ts`

**Lines**: 371  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ITermBackend` | class | ITermBackend implements pane management using iTerm2's native split panes |

---

### `PaneBackendExecutor.ts`

**Lines**: 355  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PaneBackendExecutor` | class | — |
| `createPaneBackendExecutor` | function | Creates a PaneBackendExecutor wrapping the given PaneBackend. |

---

### `registry.ts`

**Lines**: 465  ·  **Exports**: 13  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ensureBackendsRegistered` | function | — |
| `registerTmuxBackend` | function | Registers the TmuxBackend class with the registry. |
| `registerITermBackend` | function | Registers the ITermBackend class with the registry. |
| `detectAndGetBackend` | function | — |
| `getBackendByType` | function | — |
| `getCachedBackend` | function | Gets the currently cached backend, if any. |
| `getCachedDetectionResult` | function | Gets the cached backend detection result, if any. |
| `markInProcessFallback` | function | Records that spawn fell back to in-process mode because no pane backend |
| `isInProcessEnabled` | function | — |
| `getResolvedTeammateMode` | function | Returns the resolved teammate executor mode for this session. |
| `getInProcessBackend` | function | Gets the InProcessBackend instance. |
| `getTeammateExecutor` | function | — |
| `resetBackendDetection` | function | Resets the backend detection cache. |

---

### `teammateModeSnapshot.ts`

Teammate mode snapshot module.

Captures the teammate mode at session startup, following the same pattern
as hooksConfigSnapshot.ts. This ensures that runtime config changes don't
affect the teammate mode for the current session.

**Lines**: 88  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeammateMode` | type | — |
| `setCliTeammateModeOverride` | function | Set the CLI override for teammate mode. |
| `getCliTeammateModeOverride` | function | Get the current CLI override, if any. |
| `clearCliTeammateModeOverride` | function | — |
| `captureTeammateModeSnapshot` | function | Capture the teammate mode at session startup. |
| `getTeammateModeFromSnapshot` | function | Get the teammate mode for this session. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeammateMode` | type |

---

### `TmuxBackend.ts`

**Lines**: 765  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TmuxBackend` | class | — |

---

### `types.ts`

**Lines**: 312  ·  **Exports**: 12  ·  **Types**: 11

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BackendType` | type | — |
| `PaneBackendType` | type | Subset of BackendType for pane-based backends only. |
| `PaneId` | type | Opaque identifier for a pane managed by a backend. |
| `CreatePaneResult` | type | Result of creating a new teammate pane. |
| `PaneBackend` | type | Interface for pane management backends. |
| `BackendDetectionResult` | type | Result from backend detection. |
| `TeammateIdentity` | type | Identity fields for a teammate. |
| `TeammateSpawnConfig` | type | Configuration for spawning a teammate (any execution mode). |
| `TeammateSpawnResult` | type | Result from spawning a teammate. |
| `TeammateMessage` | type | Message to send to a teammate. |
| `TeammateExecutor` | type | — |
| `isPaneBackend` | function | Type guard to check if a backend type uses terminal panes. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BackendType` | type |
| `PaneBackendType` | type |
| `PaneId` | type |
| `CreatePaneResult` | type |
| `PaneBackend` | type |
| `BackendDetectionResult` | type |
| `TeammateIdentity` | type |
| `TeammateSpawnConfig` | type |
| `TeammateSpawnResult` | type |
| `TeammateMessage` | type |
| `TeammateExecutor` | type |

---

