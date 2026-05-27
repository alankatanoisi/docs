### `tasks/DreamTask`

Background task entry for auto-dream (memory consolidation subagent).
Makes the otherwise-invisible forked agent visible in the footer pill and
Shift+Down dialog. The dream agent itself is unchanged — this is pure UI
surfacing via the existing task registry.

**Path**: `tasks` › `DreamTask`

**Files**: 1  ·  **Exports**: 9  ·  **Lines**: 158

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`DreamTask.ts`](#DreamTaskts) | 158 | 9 | Background task entry for auto-dream (memory consolidation subagent). |

### `DreamTask.ts`

Background task entry for auto-dream (memory consolidation subagent).
Makes the otherwise-invisible forked agent visible in the footer pill and
Shift+Down dialog. The dream agent itself is unchanged — this is pure UI
surfacing via the existing task registry.

**Lines**: 158  ·  **Exports**: 9  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DreamTurn` | type | — |
| `DreamPhase` | type | — |
| `DreamTaskState` | type | — |
| `isDreamTask` | function | Stashed so kill can rewind the lock mtime (same path as fork-failure). |
| `registerDreamTask` | function | — |
| `addDreamTurn` | function | — |
| `completeDreamTask` | function | — |
| `failDreamTask` | function | — |
| `DreamTask` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DreamTurn` | type |
| `DreamPhase` | type |
| `DreamTaskState` | type |

---

