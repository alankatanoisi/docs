#### `utils/background/remote`

**Path**: `utils` › `background` › `remote`

**Files**: 2  ·  **Exports**: 11  ·  **Lines**: 335

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`preconditions.ts`](#preconditionsts) | 236 | 8 | — |
| [`remoteSession.ts`](#remoteSessionts) | 99 | 3 | — |

### `preconditions.ts`

**Lines**: 236  ·  **Exports**: 8  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkNeedsClaudeAiLogin` | function | Checks if user needs to log in with Claude.ai |
| `checkIsGitClean` | function | — |
| `checkHasRemoteEnvironment` | function | Checks if user has access to at least one remote environment |
| `checkIsInGitRepo` | function | Checks if current directory is inside a git repository (has .git/). |
| `checkHasGitRemote` | function | Checks if current repository has a GitHub remote configured. |
| `checkGithubAppInstalled` | function | — |
| `checkGithubTokenSynced` | function | Checks if the user has synced their GitHub credentials via /web-setup |
| `checkRepoForRemoteAccess` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RepoAccessMethod` | type |

---

### `remoteSession.ts`

**Lines**: 99  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BackgroundRemoteSession` | type | Background remote session type for managing teleport sessions |
| `BackgroundRemoteSessionPrecondition` | type | Precondition failures for background remote sessions |
| `checkBackgroundRemoteSessionEligibility` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BackgroundRemoteSession` | type |
| `BackgroundRemoteSessionPrecondition` | type |

---

