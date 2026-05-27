### `commands/clear`

Clear command - minimal metadata only.
Implementation is lazy-loaded from clear.ts to reduce startup time.
Utility functions:
- clearSessionCaches: import from './clear/caches.js'
- clearConversation: import from './clear/conversation.js'

**Path**: `commands` › `clear`

**Files**: 4  ·  **Exports**: 4  ·  **Lines**: 425

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`caches.ts`](#cachests) | 145 | 1 | Session cache clearing utilities. |
| [`clear.ts`](#clearts) | 8 | 1 | — |
| [`conversation.ts`](#conversationts) | 252 | 1 | Conversation clearing utility. |
| [`index.ts`](#indexts) | 20 | 1 | Clear command - minimal metadata only. |

### `caches.ts`

Session cache clearing utilities.
This module is imported at startup by main.tsx, so keep imports minimal.

**Lines**: 145  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `clearSessionCaches` | function | — |

---

### `clear.ts`

**Lines**: 8  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `call` | const | — |

---

### `conversation.ts`

Conversation clearing utility.
This module has heavier dependencies and should be lazy-loaded when possible.

**Lines**: 252  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `clearConversation` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `LocalAgentTaskState` | type |

---

### `index.ts`

Clear command - minimal metadata only.
Implementation is lazy-loaded from clear.ts to reduce startup time.
Utility functions:
- clearSessionCaches: import from './clear/caches.js'
- clearConversation: import from './clear/conversation.js'

**Lines**: 20  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (clear)` | default-export | — |

---

