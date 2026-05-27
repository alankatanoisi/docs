### `services/autoDream`

Background memory consolidation. Fires the /dream prompt as a forked
subagent when time-gate passes AND enough sessions have accumulated.

**Path**: `services` › `autoDream`

**Files**: 4  ·  **Exports**: 9  ·  **Lines**: 554

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`autoDream.ts`](#autoDreamts) | 325 | 2 | Background memory consolidation. Fires the /dream prompt as a forked |
| [`config.ts`](#configts) | 22 | 1 | Leaf config module — intentionally minimal imports so UI components |
| [`consolidationLock.ts`](#consolidationLockts) | 141 | 5 | Lock file whose mtime IS lastConsolidatedAt. Body is the holder's PID. |
| [`consolidationPrompt.ts`](#consolidationPromptts) | 66 | 1 | Extracted from dream.ts so auto-dream ships independently of KAIROS |

### `autoDream.ts`

Background memory consolidation. Fires the /dream prompt as a forked
subagent when time-gate passes AND enough sessions have accumulated.

Gate order (cheapest first):
1. Time: hours since lastConsolidatedAt >= minHours (one stat)
2. Sessions: transcript count with mtime > lastConsolidatedAt >= minSessions
3. Lock: no other process mid-consolidation

State is closure-scoped inside initAutoDream() rather than module-level
(tests call initAutoDream() in beforeEach for a fresh closure).

**Lines**: 325  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initAutoDream` | function | Call once at startup (from backgroundHousekeeping alongside |
| `executeAutoDream` | function | Entry point from stopHooks. No-op until initAutoDream() has been called. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AutoDreamConfig` | type |
| `AppendSystemMessageFn` | type |

---

### `config.ts`

Leaf config module — intentionally minimal imports so UI components
can read the auto-dream enabled state without dragging in the forked
agent / task registry / message builder chain that autoDream.ts pulls in.

**Lines**: 22  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isAutoDreamEnabled` | function | Whether background memory consolidation should run. User setting |

---

### `consolidationLock.ts`

Lock file whose mtime IS lastConsolidatedAt. Body is the holder's PID.

Lives inside the memory dir (getAutoMemPath) so it keys on git-root
like memory does, and so it's writable even when the memory path comes
from an env/settings override whose parent may not be.

**Lines**: 141  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `readLastConsolidatedAt` | function | mtime of the lock file = lastConsolidatedAt. 0 if absent. |
| `tryAcquireConsolidationLock` | function | — |
| `rollbackConsolidationLock` | function | Rewind mtime to pre-acquire after a failed fork. Clears the PID body — |
| `listSessionsTouchedSince` | function | — |
| `recordConsolidation` | function | Stamp from manual /dream. Optimistic — fires at prompt-build time, |

---

### `consolidationPrompt.ts`

Extracted from dream.ts so auto-dream ships independently of KAIROS
feature flags (dream.ts is behind a feature()-gated require).

**Lines**: 66  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildConsolidationPrompt` | function | — |

---

