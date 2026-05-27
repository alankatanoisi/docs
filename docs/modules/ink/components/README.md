### `ink/components`

**Path**: `ink` › `components`

**Files**: 18  ·  **Exports**: 36  ·  **Lines**: 2246

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`AlternateScreen.tsx`](#AlternateScreentsx) | 80 | 1 | — |
| [`App.tsx`](#Apptsx) | 658 | 2 | — |
| [`AppContext.ts`](#AppContextts) | 22 | 2 | — |
| [`Box.tsx`](#Boxtsx) | 214 | 2 | — |
| [`Button.tsx`](#Buttontsx) | 192 | 2 | — |
| [`ClockContext.tsx`](#ClockContexttsx) | 112 | 4 | — |
| [`CursorDeclarationContext.ts`](#CursorDeclarationContextts) | 33 | 3 | — |
| [`ErrorOverview.tsx`](#ErrorOverviewtsx) | 109 | 1 | — |
| [`Link.tsx`](#Linktsx) | 42 | 2 | — |
| [`Newline.tsx`](#Newlinetsx) | 39 | 2 | — |
| [`NoSelect.tsx`](#NoSelecttsx) | 68 | 1 | — |
| [`RawAnsi.tsx`](#RawAnsitsx) | 57 | 1 | — |
| [`ScrollBox.tsx`](#ScrollBoxtsx) | 237 | 3 | — |
| [`Spacer.tsx`](#Spacertsx) | 20 | 1 | — |
| [`StdinContext.ts`](#StdinContextts) | 50 | 2 | — |
| [`TerminalFocusContext.tsx`](#TerminalFocusContexttsx) | 52 | 3 | — |
| [`TerminalSizeContext.tsx`](#TerminalSizeContexttsx) | 7 | 2 | — |
| [`Text.tsx`](#Texttsx) | 254 | 2 | — |

### `AlternateScreen.tsx`

**Lines**: 80  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AlternateScreen` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `App.tsx`

**Lines**: 658  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (App)` | class | — |
| `handleMouseEvent` | function | Exported for testing. Mutates app.props.selection and click/hover state. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `State` | type |

---

### `AppContext.ts`

**Lines**: 22  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Props` | type | — |
| `default (AppContext)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `Box.tsx`

**Lines**: 214  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Props` | type | — |
| `default (Box)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `Button.tsx`

**Lines**: 192  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Props` | type | — |
| `default (Button)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ButtonState` | type |
| `Props` | type |

---

### `ClockContext.tsx`

**Lines**: 112  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Clock` | type | — |
| `createClock` | function | — |
| `ClockContext` | const | — |
| `ClockProvider` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Clock` | type |

---

### `CursorDeclarationContext.ts`

**Lines**: 33  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CursorDeclaration` | type | — |
| `CursorDeclarationSetter` | type | — |
| `default (CursorDeclarationContext)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CursorDeclaration` | type |
| `CursorDeclarationSetter` | type |

---

### `ErrorOverview.tsx`

**Lines**: 109  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (ErrorOverview)` | function | eslint-enable custom-rules/no-process-cwd |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `Link.tsx`

**Lines**: 42  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Props` | type | — |
| `default (Link)` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `Newline.tsx`

**Lines**: 39  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Props` | type | — |
| `default (Newline)` | function | Adds one or more newline (\n) characters. Must be used within <Text> components. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `NoSelect.tsx`

**Lines**: 68  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `NoSelect` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `RawAnsi.tsx`

**Lines**: 57  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RawAnsi` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `ScrollBox.tsx`

**Lines**: 237  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ScrollBoxHandle` | type | — |
| `ScrollBoxProps` | type | — |
| `default (ScrollBox)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ScrollBoxHandle` | type |
| `ScrollBoxProps` | type |

---

### `Spacer.tsx`

**Lines**: 20  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (Spacer)` | function | A flexible space that expands along the major axis of its containing layout. |

---

### `StdinContext.ts`

**Lines**: 50  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Props` | type | — |
| `default (StdinContext)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `TerminalFocusContext.tsx`

**Lines**: 52  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TerminalFocusContextProps` | type | — |
| `TerminalFocusProvider` | function | — |
| `default (TerminalFocusContext)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TerminalFocusContextProps` | type |

---

### `TerminalSizeContext.tsx`

**Lines**: 7  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TerminalSize` | type | — |
| `TerminalSizeContext` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TerminalSize` | type |

---

### `Text.tsx`

**Lines**: 254  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Props` | type | — |
| `default (Text)` | function | This component can display text, and change its style to make it colorful, bold, underline, italic o |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BaseProps` | type |
| `WeightProps` | type |
| `Props` | type |

---

