## `vim`

**Path**: `vim`

**Files**: 5  ·  **Exports**: 39  ·  **Lines**: 1518

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`motions.ts`](#motionsts) | 83 | 3 | Vim Motion Functions |
| [`operators.ts`](#operatorsts) | 557 | 14 | Vim Operator Functions |
| [`textObjects.ts`](#textObjectsts) | 187 | 2 | Vim Text Object Finding |
| [`transitions.ts`](#transitionsts) | 491 | 3 | Vim State Transition Table |
| [`types.ts`](#typests) | 200 | 17 | Vim Mode State Machine Types |

### `motions.ts`

Vim Motion Functions

Pure functions for resolving vim motions to cursor positions.

**Lines**: 83  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `resolveMotion` | function | Resolve a motion to a target cursor position. |
| `isInclusiveMotion` | function | Check if a motion is inclusive (includes character at destination). |
| `isLinewiseMotion` | function | Check if a motion is linewise (operates on full lines when used with operators). |

---

### `operators.ts`

Vim Operator Functions

Pure functions for executing vim operators (delete, change, yank, etc.)

**Lines**: 557  ·  **Exports**: 14  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OperatorContext` | type | Context for operator execution. |
| `executeOperatorMotion` | function | Execute an operator with a simple motion. |
| `executeOperatorFind` | function | Execute an operator with a find motion. |
| `executeOperatorTextObj` | function | Execute an operator with a text object. |
| `executeLineOp` | function | Execute a line operation (dd, cc, yy). |
| `executeX` | function | Execute delete character (x command). |
| `executeReplace` | function | Execute replace character (r command). |
| `executeToggleCase` | function | Execute toggle case (~ command). |
| `executeJoin` | function | Execute join lines (J command). |
| `executePaste` | function | Execute paste (p/P command). |
| `executeIndent` | function | Execute indent (>> command). |
| `executeOpenLine` | function | Execute open line (o/O command). |
| `executeOperatorG` | function | — |
| `executeOperatorGg` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OperatorContext` | type |

---

### `textObjects.ts`

Vim Text Object Finding

Functions for finding text object boundaries (iw, aw, i", a(, etc.)

**Lines**: 187  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TextObjectRange` | type | — |
| `findTextObject` | function | Find a text object at the given position. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TextObjectRange` | type |

---

### `transitions.ts`

Vim State Transition Table

This is the scannable source of truth for state transitions.
To understand what happens in any state, look up that state's transition function.

**Lines**: 491  ·  **Exports**: 3  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TransitionContext` | type | Context passed to transition functions. |
| `TransitionResult` | type | Result of a transition. |
| `transition` | function | Main transition function. Dispatches based on current state type. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OperatorContext` | type |
| `CommandState` | type |
| `FindType` | type |
| `Operator` | type |
| `TextObjScope` | type |
| `TransitionContext` | type |
| `TransitionResult` | type |

---

### `types.ts`

Vim Mode State Machine Types

This file defines the complete state machine for vim input handling.
The types ARE the documentation - reading them tells you how the system works.

State Diagram:
```
                             VimState
  ┌──────────────────────────────┬──────────────────────────────────────┐
  │  INSERT                      │  NORMAL                              │
  │  (tracks insertedText)       │  (CommandState machine)              │
  │                              │                                      │
  │                              │  idle ──┬─[d/c/y]──► operator        │
  │                              │         ├─[1-9]────► count           │
  │                              │         ├─[fFtT]───► find            │
  │                              │         ├─[g]──────► g               │
  │                              │         ├─[r]──────► replace         │
  │                              │         └─[><]─────► indent          │
  │                              │                                      │
  │                              │  operator ─┬─[motion]──► execute     │
  │                              │            ├─[0-9]────► operatorCount│
  │                              │            ├─[ia]─────► operatorTextObj
  │                              │            └─[fFtT]───► operatorFind │
  └──────────────────────────────┴──────────────────────────────────────┘
```
============================================================================
Core Types
============================================================================

**Lines**: 200  ·  **Exports**: 17  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Operator` | type | — |
| `FindType` | type | — |
| `TextObjScope` | type | — |
| `VimState` | type | — |
| `CommandState` | type | — |
| `PersistentState` | type | Persistent state that survives across commands. |
| `RecordedChange` | type | Recorded change for dot-repeat. |
| `OPERATORS` | const | — |
| `isOperatorKey` | function | — |
| `SIMPLE_MOTIONS` | const | — |
| `FIND_KEYS` | const | — |
| `TEXT_OBJ_SCOPES` | const | — |
| `isTextObjScopeKey` | function | — |
| `TEXT_OBJ_TYPES` | const | — |
| `MAX_VIM_COUNT` | const | — |
| `createInitialVimState` | function | — |
| `createInitialPersistentState` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Operator` | type |
| `FindType` | type |
| `TextObjScope` | type |
| `VimState` | type |
| `CommandState` | type |
| `PersistentState` | type |
| `RecordedChange` | type |

---

