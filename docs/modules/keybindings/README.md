## `keybindings`

User keybinding configuration loader with hot-reload support.

**Path**: `keybindings`

**Files**: 14  ·  **Exports**: 59  ·  **Lines**: 3173

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`defaultBindings.ts`](#defaultBindingsts) | 341 | 1 | — |
| [`KeybindingContext.tsx`](#KeybindingContexttsx) | 243 | 4 | — |
| [`KeybindingProviderSetup.tsx`](#KeybindingProviderSetuptsx) | 308 | 1 | — |
| [`loadUserBindings.ts`](#loadUserBindingsts) | 473 | 11 | User keybinding configuration loader with hot-reload support. |
| [`match.ts`](#matchts) | 121 | 3 | — |
| [`parser.ts`](#parserts) | 204 | 7 | — |
| [`reservedShortcuts.ts`](#reservedShortcutsts) | 128 | 6 | — |
| [`resolver.ts`](#resolverts) | 245 | 6 | — |
| [`schema.ts`](#schemats) | 237 | 6 | Zod schema for keybindings.json configuration. |
| [`shortcutFormat.ts`](#shortcutFormatts) | 64 | 1 | — |
| [`template.ts`](#templatets) | 53 | 1 | Keybindings template generator. |
| [`useKeybinding.ts`](#useKeybindingts) | 197 | 2 | — |
| [`useShortcutDisplay.ts`](#useShortcutDisplayts) | 60 | 1 | — |
| [`validate.ts`](#validatets) | 499 | 9 | — |

### `defaultBindings.ts`

**Lines**: 341  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEFAULT_BINDINGS` | const | — |

---

### `KeybindingContext.tsx`

**Lines**: 243  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `KeybindingProvider` | function | Ref to handler registry (used by ChordInterceptor) |
| `useKeybindingContext` | function | — |
| `useOptionalKeybindingContext` | function | Optional hook that returns undefined outside of KeybindingProvider. |
| `useRegisterKeybindingContext` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HandlerRegistration` | type |
| `KeybindingContextValue` | type |
| `ProviderProps` | type |

---

### `KeybindingProviderSetup.tsx`

**Lines**: 308  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `KeybindingSetup` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `HandlerRegistration` | type |

---

### `loadUserBindings.ts`

User keybinding configuration loader with hot-reload support.

Loads keybindings from ~/.claude/keybindings.json and watches
for changes to reload them automatically.

NOTE: User keybinding customization is currently only available for
Anthropic employees (USER_TYPE === 'ant'). External users always
use the default bindings.

**Lines**: 473  ·  **Exports**: 11  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isKeybindingCustomizationEnabled` | function | — |
| `KeybindingsLoadResult` | type | Result of loading keybindings, including any validation warnings. |
| `getKeybindingsPath` | function | Get the path to the user keybindings file. |
| `loadKeybindings` | function | — |
| `loadKeybindingsSync` | function | Load keybindings synchronously (for initial render). |
| `loadKeybindingsSyncWithWarnings` | function | — |
| `initializeKeybindingWatcher` | function | — |
| `disposeKeybindingWatcher` | function | Clean up the file watcher. |
| `subscribeToKeybindingChanges` | const | Subscribe to keybinding changes. |
| `getCachedKeybindingWarnings` | function | Get the cached keybinding warnings. |
| `resetKeybindingLoaderForTesting` | function | Reset internal state for testing. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `KeybindingWarning` | type |
| `KeybindingsLoadResult` | type |

---

### `match.ts`

**Lines**: 121  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getKeyName` | function | Extract the normalized key name from Ink's Key + input. |
| `matchesKeystroke` | function | Check if a ParsedKeystroke matches the given Ink input + Key. |
| `matchesBinding` | function | Check if Ink's Key + input matches a parsed binding's first keystroke. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InkModifiers` | type |

---

### `parser.ts`

**Lines**: 204  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseKeystroke` | function | Parse a keystroke string like "ctrl+shift+k" into a ParsedKeystroke. |
| `parseChord` | function | Parse a chord string like "ctrl+k ctrl+s" into an array of ParsedKeystrokes. |
| `keystrokeToString` | function | Convert a ParsedKeystroke to its canonical string representation for display. |
| `chordToString` | function | Convert a Chord to its canonical string representation for display. |
| `keystrokeToDisplayString` | function | Convert a ParsedKeystroke to a platform-appropriate display string. |
| `chordToDisplayString` | function | Convert a Chord to a platform-appropriate display string. |
| `parseBindings` | function | Parse keybinding blocks (from JSON config) into a flat list of ParsedBindings. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DisplayPlatform` | type |

---

### `reservedShortcuts.ts`

**Lines**: 128  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ReservedShortcut` | type | Shortcuts that are typically intercepted by the OS, terminal, or shell |
| `NON_REBINDABLE` | const | Shortcuts that cannot be rebound - they are hardcoded in Claude Code. |
| `TERMINAL_RESERVED` | const | — |
| `MACOS_RESERVED` | const | macOS-specific shortcuts that the OS intercepts. |
| `getReservedShortcuts` | function | Get all reserved shortcuts for the current platform. |
| `normalizeKeyForComparison` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ReservedShortcut` | type |

---

### `resolver.ts`

**Lines**: 245  ·  **Exports**: 6  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ResolveResult` | type | — |
| `ChordResolveResult` | type | — |
| `resolveKey` | function | — |
| `getBindingDisplayText` | function | Get display text for an action from bindings (e.g., "ctrl+t" for "app:toggleTodos"). |
| `keystrokesEqual` | function | — |
| `resolveKeyWithChordState` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ResolveResult` | type |
| `ChordResolveResult` | type |

---

### `schema.ts`

Zod schema for keybindings.json configuration.
Used for validation and JSON schema generation.

**Lines**: 237  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `KEYBINDING_CONTEXTS` | const | Valid context names where keybindings can be applied. |
| `KEYBINDING_CONTEXT_DESCRIPTIONS` | const | Human-readable descriptions for each keybinding context. |
| `KEYBINDING_ACTIONS` | const | All valid keybinding action identifiers. |
| `KeybindingBlockSchema` | const | Schema for a single keybinding block. |
| `KeybindingsSchema` | const | Schema for the entire keybindings.json file. |
| `KeybindingsSchemaType` | type | TypeScript types derived from the schema. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `KeybindingsSchemaType` | type |

---

### `shortcutFormat.ts`

**Lines**: 64  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getShortcutDisplay` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `template.ts`

Keybindings template generator.
Generates a well-documented template file for ~/.claude/keybindings.json

**Lines**: 53  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateKeybindingsTemplate` | function | Generate a template keybindings.json file content. |

---

### `useKeybinding.ts`

**Lines**: 197  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useKeybinding` | function | — |
| `useKeybindings` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Options` | type |

---

### `useShortcutDisplay.ts`

**Lines**: 60  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useShortcutDisplay` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `validate.ts`

**Lines**: 499  ·  **Exports**: 9  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `KeybindingWarningType` | type | Types of validation issues that can occur with keybindings. |
| `KeybindingWarning` | type | A warning or error about a keybinding configuration issue. |
| `checkDuplicateKeysInJson` | function | — |
| `validateUserConfig` | function | Validate user keybinding config and return all warnings. |
| `checkDuplicates` | function | Check for duplicate bindings within the same context. |
| `checkReservedShortcuts` | function | Check for reserved shortcuts that may not work. |
| `validateBindings` | function | Run all validations and return combined warnings. |
| `formatWarning` | function | Format a warning for display to the user. |
| `formatWarnings` | function | Format multiple warnings for display. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `KeybindingWarningType` | type |
| `KeybindingWarning` | type |

---

