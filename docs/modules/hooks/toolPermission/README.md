### `hooks/toolPermission`

Centralized analytics/telemetry logging for tool permission decisions.
All permission approve/reject events flow through logPermissionDecision(),
which fans out to Statsig analytics, OTel telemetry, and code-edit metrics.

**Path**: `hooks` › `toolPermission`

**Files**: 2  ·  **Exports**: 6  ·  **Lines**: 628

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`PermissionContext.ts`](#PermissionContextts) | 389 | 3 | — |
| [`permissionLogging.ts`](#permissionLoggingts) | 239 | 3 | Centralized analytics/telemetry logging for tool permission decisions. |

### Subdirectories

- [`handlers/`](handlers/README.md) — 3 files

### `PermissionContext.ts`

**Lines**: 389  ·  **Exports**: 3  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createPermissionContext` | re-export | — |
| `createPermissionQueueOps` | re-export | — |
| `createResolveOnce` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `PermissionDecisionArgs` | type |
| `PermissionApprovalSource` | type |
| `PermissionRejectionSource` | type |
| `PermissionQueueOps` | type |
| `ResolveOnce` | type |
| `PermissionContext` | type |

---

### `permissionLogging.ts`

Centralized analytics/telemetry logging for tool permission decisions.
All permission approve/reject events flow through logPermissionDecision(),
which fans out to Statsig analytics, OTel telemetry, and code-edit metrics.

**Lines**: 239  ·  **Exports**: 3  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isCodeEditingTool` | re-export | — |
| `buildCodeEditToolAttributes` | re-export | — |
| `logPermissionDecision` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `PermissionLogContext` | type |
| `PermissionDecisionArgs` | type |

---

