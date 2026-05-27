## `state`

Selectors for deriving computed state from AppState.
Keep selectors pure and simple - just data extraction, no side effects.

**Path**: `state`

**Files**: 6  ·  **Exports**: 31  ·  **Lines**: 1196

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`AppState.tsx`](#AppStatetsx) | 200 | 13 | — |
| [`AppStateStore.ts`](#AppStateStorets) | 570 | 8 | — |
| [`onChangeAppState.ts`](#onChangeAppStatets) | 172 | 2 | — |
| [`selectors.ts`](#selectorsts) | 77 | 3 | Selectors for deriving computed state from AppState. |
| [`store.ts`](#storets) | 35 | 2 | — |
| [`teammateViewHelpers.ts`](#teammateViewHelpersts) | 142 | 3 | — |

### `AppState.tsx`

**Lines**: 200  ·  **Exports**: 13  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AppStoreContext` | const | — |
| `AppStateProvider` | function | — |
| `useAppState` | function | — |
| `useSetAppState` | function | Get the setAppState updater without subscribing to any state. |
| `useAppStateStore` | function | Get the store directly (for passing getState/setState to non-React code). |
| `useAppStateMaybeOutsideOfProvider` | function | Safe version of useAppState that returns undefined if called outside of AppStateProvider. |
| `type AppState` | re-export | — |
| `type AppStateStore` | re-export | — |
| `type CompletionBoundary` | re-export | — |
| `getDefaultAppState` | re-export | — |
| `IDLE_SPECULATION_STATE` | re-export | — |
| `type SpeculationResult` | re-export | — |
| `type SpeculationState` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `AppStateStore.ts`

**Lines**: 570  ·  **Exports**: 8  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CompletionBoundary` | type | — |
| `SpeculationResult` | type | — |
| `SpeculationState` | type | — |
| `IDLE_SPECULATION_STATE` | const | — |
| `FooterItem` | type | — |
| `AppState` | type | — |
| `AppStateStore` | type | — |
| `getDefaultAppState` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Tool` | type |
| `ToolPermissionContext` | type |
| `AttributionState` | type |
| `CompletionBoundary` | type |
| `SpeculationResult` | type |
| `SpeculationState` | type |
| `FooterItem` | type |
| `AppState` | type |
| `AppStateStore` | type |

---

### `onChangeAppState.ts`

**Lines**: 172  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `externalMetadataToAppState` | function | — |
| `onChangeAppState` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionExternalMetadata` | type |

---

### `selectors.ts`

Selectors for deriving computed state from AppState.
Keep selectors pure and simple - just data extraction, no side effects.

**Lines**: 77  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getViewedTeammateTask` | function | — |
| `ActiveAgentForInput` | type | Return type for getActiveAgentForInput selector. |
| `getActiveAgentForInput` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ActiveAgentForInput` | type |

---

### `store.ts`

**Lines**: 35  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Store` | type | — |
| `createStore` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Listener` | type |
| `OnChange` | type |
| `Store` | type |

---

### `teammateViewHelpers.ts`

**Lines**: 142  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `enterTeammateView` | function | — |
| `exitTeammateView` | function | Exit teammate transcript view and return to leader's view. |
| `stopOrDismissAgent` | function | Context-sensitive x: running → abort, terminal → dismiss. |

---

