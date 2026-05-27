### `tools/shared`

Shell-agnostic git operation tracking for usage metrics.

**Path**: `tools` › `shared`

**Files**: 2  ·  **Exports**: 11  ·  **Lines**: 1372

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`gitOperationTracking.ts`](#gitOperationTrackingts) | 278 | 6 | Shell-agnostic git operation tracking for usage metrics. |
| [`spawnMultiAgent.ts`](#spawnMultiAgentts) | 1094 | 5 | Shared spawn module for teammate creation. |

### `gitOperationTracking.ts`

Shell-agnostic git operation tracking for usage metrics.

Detects `git commit`, `git push`, `gh pr create`, `glab mr create`, and
curl-based PR creation in command strings, then increments OTLP counters
and fires analytics events. The regexes operate on raw command text so they
work identically for Bash and PowerShell (both invoke git/gh/glab/curl as
external binaries with the same argv syntax).

**Lines**: 278  ·  **Exports**: 6  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CommitKind` | type | — |
| `BranchAction` | type | — |
| `PrAction` | type | — |
| `parseGitCommitId` | function | — |
| `detectGitOperation` | function | — |
| `trackGitOperations` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `CommitKind` | type |
| `BranchAction` | type |
| `PrAction` | type |

---

### `spawnMultiAgent.ts`

Shared spawn module for teammate creation.
Extracted from TeammateTool to allow reuse by AgentTool.

**Lines**: 1094  ·  **Exports**: 5  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `resolveTeammateModel` | function | — |
| `SpawnOutput` | type | — |
| `SpawnTeammateConfig` | type | — |
| `generateUniqueTeammateName` | function | Generates a unique teammate name by checking existing team members. |
| `spawnTeammate` | function | Spawns a new teammate with the given configuration. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InProcessSpawnConfig` | type |
| `SpawnOutput` | type |
| `SpawnTeammateConfig` | type |
| `SpawnInput` | type |

---

