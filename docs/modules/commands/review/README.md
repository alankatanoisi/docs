### `commands/review`

Teleported /ultrareview execution. Creates a CCR session with the current repo,
sends the review prompt as the initial message, and registers a
RemoteAgentTask so the polling loop pipes results back into the local
session via task-notification. Mirrors the /ultraplan → CCR flow.

**Path**: `commands` › `review`

**Files**: 4  ·  **Exports**: 7  ·  **Lines**: 486

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`reviewRemote.ts`](#reviewRemotets) | 317 | 4 | Teleported /ultrareview execution. Creates a CCR session with the current repo, |
| [`ultrareviewCommand.tsx`](#ultrareviewCommandtsx) | 58 | 1 | — |
| [`ultrareviewEnabled.ts`](#ultrareviewEnabledts) | 15 | 1 | — |
| [`UltrareviewOverageDialog.tsx`](#UltrareviewOverageDialogtsx) | 96 | 1 | — |

### `reviewRemote.ts`

Teleported /ultrareview execution. Creates a CCR session with the current repo,
sends the review prompt as the initial message, and registers a
RemoteAgentTask so the polling loop pipes results back into the local
session via task-notification. Mirrors the /ultraplan → CCR flow.

TODO(#22051): pass useBundleMode once landed so local-only / uncommitted
repo state is captured. The GitHub-clone path (current) only works for
pushed branches on repos with the Claude GitHub app installed.

**Lines**: 317  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `confirmOverage` | function | — |
| `OverageGate` | type | — |
| `checkOverageGate` | function | Determine whether the user can launch an ultrareview and under what |
| `launchRemoteReview` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `OverageGate` | type |

---

### `ultrareviewCommand.tsx`

**Lines**: 58  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `call` | const | — |

---

### `ultrareviewEnabled.ts`

**Lines**: 15  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isUltrareviewEnabled` | function | Runtime gate for /ultrareview. GB config's `enabled` field controls |

---

### `UltrareviewOverageDialog.tsx`

**Lines**: 96  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `UltrareviewOverageDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

