### `ink/hooks`

**Path**: `ink` › `hooks`

**Files**: 12  ·  **Exports**: 15  ·  **Lines**: 689

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`use-animation-frame.ts`](#use-animation-framets) | 58 | 1 | — |
| [`use-app.ts`](#use-appts) | 9 | 1 | — |
| [`use-declared-cursor.ts`](#use-declared-cursorts) | 74 | 1 | — |
| [`use-input.ts`](#use-inputts) | 93 | 1 | — |
| [`use-interval.ts`](#use-intervalts) | 68 | 2 | — |
| [`use-search-highlight.ts`](#use-search-highlightts) | 54 | 1 | — |
| [`use-selection.ts`](#use-selectionts) | 105 | 2 | — |
| [`use-stdin.ts`](#use-stdints) | 9 | 1 | — |
| [`use-tab-status.ts`](#use-tab-statusts) | 73 | 2 | — |
| [`use-terminal-focus.ts`](#use-terminal-focusts) | 17 | 1 | — |
| [`use-terminal-title.ts`](#use-terminal-titlets) | 32 | 1 | — |
| [`use-terminal-viewport.ts`](#use-terminal-viewportts) | 97 | 1 | — |

### `use-animation-frame.ts`

**Lines**: 58  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useAnimationFrame` | function | — |

---

### `use-app.ts`

**Lines**: 9  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (useApp)` | default-export | `useApp` is a React hook, which exposes a method to manually exit the app (unmount). |

---

### `use-declared-cursor.ts`

**Lines**: 74  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useDeclaredCursor` | function | — |

---

### `use-input.ts`

**Lines**: 93  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (useInput)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Handler` | type |
| `Options` | type |

---

### `use-interval.ts`

**Lines**: 68  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useAnimationTimer` | function | — |
| `useInterval` | function | — |

---

### `use-search-highlight.ts`

**Lines**: 54  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSearchHighlight` | function | — |

---

### `use-selection.ts`

**Lines**: 105  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSelection` | function | Access to text selection operations on the Ink instance (fullscreen only). |
| `useHasSelection` | function | Reactive selection-exists state. Re-renders the caller when a text |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FocusMove` | type |
| `SelectionState` | type |

---

### `use-stdin.ts`

**Lines**: 9  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (useStdin)` | default-export | `useStdin` is a React hook, which exposes stdin stream. |

---

### `use-tab-status.ts`

**Lines**: 73  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TabStatusKind` | type | — |
| `useTabStatus` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TabStatusKind` | type |

---

### `use-terminal-focus.ts`

**Lines**: 17  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useTerminalFocus` | function | — |

---

### `use-terminal-title.ts`

**Lines**: 32  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useTerminalTitle` | function | — |

---

### `use-terminal-viewport.ts`

**Lines**: 97  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useTerminalViewport` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ViewportEntry` | type |

---

