### `ink/events`

**Path**: `ink` › `events`

**Files**: 10  ·  **Exports**: 15  ·  **Lines**: 807

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`click-event.ts`](#click-eventts) | 39 | 1 | — |
| [`dispatcher.ts`](#dispatcherts) | 234 | 1 | — |
| [`emitter.ts`](#emitterts) | 40 | 1 | — |
| [`event-handlers.ts`](#event-handlersts) | 74 | 3 | — |
| [`event.ts`](#eventts) | 12 | 1 | — |
| [`focus-event.ts`](#focus-eventts) | 22 | 1 | — |
| [`input-event.ts`](#input-eventts) | 206 | 2 | — |
| [`keyboard-event.ts`](#keyboard-eventts) | 52 | 1 | — |
| [`terminal-event.ts`](#terminal-eventts) | 108 | 2 | — |
| [`terminal-focus-event.ts`](#terminal-focus-eventts) | 20 | 2 | — |

### `click-event.ts`

**Lines**: 39  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ClickEvent` | class | — |

---

### `dispatcher.ts`

**Lines**: 234  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Dispatcher` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DispatchListener` | type |
| `DiscreteUpdates` | type |

---

### `emitter.ts`

**Lines**: 40  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EventEmitter` | class | — |

---

### `event-handlers.ts`

**Lines**: 74  ·  **Exports**: 3  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EventHandlerProps` | type | — |
| `HANDLER_FOR_EVENT` | const | Reverse lookup: event type string → handler prop names. |
| `EVENT_HANDLER_PROPS` | const | Set of all event handler prop names, for the reconciler to detect |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `KeyboardEventHandler` | type |
| `FocusEventHandler` | type |
| `PasteEventHandler` | type |
| `ResizeEventHandler` | type |
| `ClickEventHandler` | type |
| `HoverEventHandler` | type |
| `EventHandlerProps` | type |

---

### `event.ts`

**Lines**: 12  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Event` | class | — |

---

### `focus-event.ts`

**Lines**: 22  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FocusEvent` | class | — |

---

### `input-event.ts`

**Lines**: 206  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Key` | type | — |
| `InputEvent` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Key` | type |

---

### `keyboard-event.ts`

**Lines**: 52  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `KeyboardEvent` | class | — |

---

### `terminal-event.ts`

**Lines**: 108  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TerminalEvent` | class | — |
| `EventTarget` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EventPhase` | type |
| `TerminalEventInit` | type |
| `EventTarget` | type |

---

### `terminal-focus-event.ts`

**Lines**: 20  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TerminalFocusEventType` | type | — |
| `TerminalFocusEvent` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TerminalFocusEventType` | type |

---

