### `native-ts/color-diff`

Pure TypeScript port of vendor/color-diff-src.

**Path**: `native-ts` › `color-diff`

**Files**: 1  ·  **Exports**: 8  ·  **Lines**: 1000

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`index.ts`](#indexts) | 1000 | 8 | Pure TypeScript port of vendor/color-diff-src. |

### `index.ts`

Pure TypeScript port of vendor/color-diff-src.

The Rust version uses syntect+bat for syntax highlighting and the similar
crate for word diffing. This port uses highlight.js (already a dep via
cli-highlight) and the diff npm package's diffArrays.

API matches vendor/color-diff-src/index.d.ts exactly so callers don't change.

Key semantic differences from the native module:
- Syntax highlighting uses highlight.js. Scope colors were measured from
  syntect's output so most tokens match, but hljs's grammar has gaps:
  plain identifiers and operators like `=` `:` aren't scoped, so they
  render in default fg instead of white/pink. Output structure (line
  numbers, markers, backgrounds, word-diff) is identical.
- BAT_THEME env support is a stub: highlight.js has no bat theme set, so
  getSyntaxTheme always returns the default for the given Claude theme.

**Lines**: 1000  ·  **Exports**: 8  ·  **Types**: 14

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Hunk` | type | — |
| `SyntaxTheme` | type | — |
| `NativeModule` | type | — |
| `ColorDiff` | class | — |
| `ColorFile` | class | — |
| `getSyntaxTheme` | function | — |
| `getNativeModule` | function | — |
| `__test` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HLJSApi` | type |
| `Hunk` | type |
| `SyntaxTheme` | type |
| `NativeModule` | type |
| `Color` | type |
| `Style` | type |
| `Block` | type |
| `ColorMode` | type |
| `Marker` | type |
| `Theme` | type |
| `HljsNode` | type |
| `Range` | type |
| `Highlight` | type |
| `Entry` | type |

---

