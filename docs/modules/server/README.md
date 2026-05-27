## `server`

**Path**: `server`

**Files**: 3  ·  **Exports**: 11  ·  **Lines**: 361

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`createDirectConnectSession.ts`](#createDirectConnectSessionts) | 89 | 2 | — |
| [`directConnectManager.ts`](#directConnectManagerts) | 214 | 3 | — |
| [`types.ts`](#typests) | 58 | 6 | — |

### `createDirectConnectSession.ts`

**Lines**: 89  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DirectConnectError` | class | Errors thrown by createDirectConnectSession when the connection fails. |
| `createDirectConnectSession` | function | — |

---

### `directConnectManager.ts`

**Lines**: 214  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DirectConnectConfig` | type | — |
| `DirectConnectCallbacks` | type | — |
| `DirectConnectSessionManager` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DirectConnectConfig` | type |
| `DirectConnectCallbacks` | type |

---

### `types.ts`

**Lines**: 58  ·  **Exports**: 6  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `connectResponseSchema` | const | — |
| `ServerConfig` | type | — |
| `SessionState` | type | Default workspace directory for sessions that don't specify cwd. |
| `SessionInfo` | type | — |
| `SessionIndexEntry` | type | Stable session key → session metadata. Persisted to ~/.claude/server-sessions.json |
| `SessionIndex` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ServerConfig` | type |
| `SessionState` | type |
| `SessionInfo` | type |
| `SessionIndexEntry` | type |
| `SessionIndex` | type |

---

