### `native-ts/yoga-layout`

Pure-TypeScript port of yoga-layout (Meta's flexbox engine).

**Path**: `native-ts` › `yoga-layout`

**Files**: 2  ·  **Exports**: 57  ·  **Lines**: 2714

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`enums.ts`](#enumsts) | 135 | 32 | Yoga enums — ported from yoga-layout/src/generated/YGEnums.ts |
| [`index.ts`](#indexts) | 2579 | 25 | Pure-TypeScript port of yoga-layout (Meta's flexbox engine). |

### `enums.ts`

Yoga enums — ported from yoga-layout/src/generated/YGEnums.ts
Kept as `const` objects (not TS enums) per repo convention.
Values match upstream exactly so callers don't change.

**Lines**: 135  ·  **Exports**: 32  ·  **Types**: 16

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Align` | const | Yoga enums — ported from yoga-layout/src/generated/YGEnums.ts |
| `Align` | type | — |
| `BoxSizing` | const | — |
| `BoxSizing` | type | — |
| `Dimension` | const | — |
| `Dimension` | type | — |
| `Direction` | const | — |
| `Direction` | type | — |
| `Display` | const | — |
| `Display` | type | — |
| `Edge` | const | — |
| `Edge` | type | — |
| `Errata` | const | — |
| `Errata` | type | — |
| `ExperimentalFeature` | const | — |
| `ExperimentalFeature` | type | — |
| `FlexDirection` | const | — |
| `FlexDirection` | type | — |
| `Gutter` | const | — |
| `Gutter` | type | — |
| `Justify` | const | — |
| `Justify` | type | — |
| `MeasureMode` | const | — |
| `MeasureMode` | type | — |
| `Overflow` | const | — |
| `Overflow` | type | — |
| `PositionType` | const | — |
| `PositionType` | type | — |
| `Unit` | const | — |
| `Unit` | type | — |
| `Wrap` | const | — |
| `Wrap` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Align` | type |
| `BoxSizing` | type |
| `Dimension` | type |
| `Direction` | type |
| `Display` | type |
| `Edge` | type |
| `Errata` | type |
| `ExperimentalFeature` | type |
| `FlexDirection` | type |
| `Gutter` | type |
| `Justify` | type |
| `MeasureMode` | type |
| `Overflow` | type |
| `PositionType` | type |
| `Unit` | type |
| `Wrap` | type |

---

### `index.ts`

Pure-TypeScript port of yoga-layout (Meta's flexbox engine).

This matches the `yoga-layout/load` API surface used by src/ink/layout/yoga.ts.
The upstream C++ source is ~2500 lines in CalculateLayout.cpp alone; this port
is a simplified single-pass flexbox implementation that covers the subset of
features Ink actually uses:
  - flex-direction (row/column + reverse)
  - flex-grow / flex-shrink / flex-basis
  - align-items / align-self (stretch, flex-start, center, flex-end)
  - justify-content (all six values)
  - margin / padding / border / gap
  - width / height / min / max (point, percent, auto)
  - position: relative / absolute
  - display: flex / none
  - measure functions (for text nodes)

Also implemented for spec parity (not used by Ink):
  - margin: auto (main + cross axis, overrides justify/align)
  - multi-pass flex clamping when children hit min/max constraints
  - flex-grow/shrink against container min/max when size is indefinite

Also implemented for spec parity (not used by Ink):
  - flex-wrap: wrap / wrap-reverse (multi-line flex)
  - align-content (positions wrapped lines on cross axis)

Also implemented for spec parity (not used by Ink):
  - display: contents (children lifted to grandparent, box removed)

Also implemented for spec parity (not used by Ink):
  - baseline alignment (align-items/align-self: baseline)

Not implemented (not used by Ink):
  - aspect-ratio
  - box-sizing: content-box
  - RTL direction (Ink always passes Direction.LTR)

Upstream: https://github.com/facebook/yoga

**Lines**: 2579  ·  **Exports**: 25  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Value` | type | — |
| `MeasureFunction` | type | — |
| `Size` | type | — |
| `Config` | type | — |
| `Node` | class | — |
| `getYogaCounters` | function | — |
| `Yoga` | type | — |
| `loadYoga` | function | — |
| `Align` | re-export | — |
| `BoxSizing` | re-export | — |
| `Dimension` | re-export | — |
| `Direction` | re-export | — |
| `Display` | re-export | — |
| `Edge` | re-export | — |
| `Errata` | re-export | — |
| `ExperimentalFeature` | re-export | — |
| `FlexDirection` | re-export | — |
| `Gutter` | re-export | — |
| `Justify` | re-export | — |
| `MeasureMode` | re-export | — |
| `Overflow` | re-export | — |
| `PositionType` | re-export | — |
| `Unit` | re-export | — |
| `Wrap` | re-export | — |
| `default (YOGA_INSTANCE)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Value` | type |
| `Layout` | type |
| `Style` | type |
| `MeasureFunction` | type |
| `Size` | type |
| `Config` | type |
| `Yoga` | type |

---

