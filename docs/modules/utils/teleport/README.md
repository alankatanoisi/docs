### `utils/teleport`

Git bundle creation + upload for CCR seed-bundle seeding.

**Path**: `utils` › `teleport`

**Files**: 4  ·  **Exports**: 33  ·  **Lines**: 959

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`api.ts`](#apits) | 467 | 23 | — |
| [`environments.ts`](#environmentsts) | 121 | 6 | — |
| [`environmentSelection.ts`](#environmentSelectionts) | 78 | 2 | — |
| [`gitBundle.ts`](#gitBundlets) | 293 | 2 | Git bundle creation + upload for CCR seed-bundle seeding. |

### `api.ts`

**Lines**: 467  ·  **Exports**: 23  ·  **Types**: 12

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CCR_BYOC_BETA` | const | — |
| `isTransientNetworkError` | function | Checks if an axios error is a transient network error that should be retried |
| `axiosGetWithRetry` | function | Makes an axios GET request with automatic retry for transient network errors |
| `SessionStatus` | type | — |
| `GitSource` | type | — |
| `KnowledgeBaseSource` | type | — |
| `SessionContextSource` | type | — |
| `OutcomeGitInfo` | type | — |
| `GitRepositoryOutcome` | type | — |
| `Outcome` | type | — |
| `SessionContext` | type | — |
| `SessionResource` | type | — |
| `ListSessionsResponse` | type | — |
| `CodeSessionSchema` | const | — |
| `CodeSession` | type | — |
| `prepareApiRequest` | function | Validates and prepares for API requests |
| `fetchCodeSessionsFromSessionsAPI` | function | Fetches code sessions from the new Sessions API (/v1/sessions) |
| `getOAuthHeaders` | function | Creates OAuth headers for API requests |
| `fetchSession` | function | Fetches a single session by ID from the Sessions API |
| `getBranchFromSession` | function | Extracts the first branch name from a session's git repository outcomes |
| `RemoteMessageContent` | type | Content for a remote session message. |
| `sendEventToRemoteSession` | function | — |
| `updateSessionTitle` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionStatus` | type |
| `GitSource` | type |
| `KnowledgeBaseSource` | type |
| `SessionContextSource` | type |
| `OutcomeGitInfo` | type |
| `GitRepositoryOutcome` | type |
| `Outcome` | type |
| `SessionContext` | type |
| `SessionResource` | type |
| `ListSessionsResponse` | type |
| `CodeSession` | type |
| `RemoteMessageContent` | type |

---

### `environments.ts`

**Lines**: 121  ·  **Exports**: 6  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EnvironmentKind` | type | — |
| `EnvironmentState` | type | — |
| `EnvironmentResource` | type | — |
| `EnvironmentListResponse` | type | — |
| `fetchEnvironments` | function | Fetches the list of available environments from the Environment API |
| `createDefaultCloudEnvironment` | function | Creates a default anthropic_cloud environment for users who have none. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvironmentKind` | type |
| `EnvironmentState` | type |
| `EnvironmentResource` | type |
| `EnvironmentListResponse` | type |

---

### `environmentSelection.ts`

**Lines**: 78  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EnvironmentSelectionInfo` | type | — |
| `getEnvironmentSelectionInfo` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvironmentSelectionInfo` | type |

---

### `gitBundle.ts`

Git bundle creation + upload for CCR seed-bundle seeding.

Flow:
  1. git stash create → update-ref refs/seed/stash (makes it reachable)
  2. git bundle create --all (packs refs/seed/stash + its objects)
  3. Upload to /v1/files
  4. Cleanup refs/seed/stash (don't pollute user's repo)
  5. Caller sets seed_bundle_file_id on SessionContext

**Lines**: 293  ·  **Exports**: 2  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BundleUploadResult` | type | — |
| `createAndUploadGitBundle` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `BundleScope` | type |
| `BundleUploadResult` | type |
| `BundleFailReason` | type |
| `BundleCreateResult` | type |

---

