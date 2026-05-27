### `ink/layout`

--
Adapter interface for the layout engine (Yoga)

**Path**: `ink` › `layout`

**Files**: 4  ·  **Exports**: 40  ·  **Lines**: 567

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`engine.ts`](#enginets) | 7 | 1 | — |
| [`geometry.ts`](#geometryts) | 98 | 15 | — |
| [`node.ts`](#nodets) | 153 | 22 | -- |
| [`yoga.ts`](#yogats) | 309 | 2 | — |

### `engine.ts`

**Lines**: 7  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createLayoutNode` | function | — |

---

### `geometry.ts`

**Lines**: 98  ·  **Exports**: 15  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Point` | type | — |
| `Size` | type | — |
| `Rectangle` | type | — |
| `Edges` | type | Edge insets (padding, margin, border) |
| `edges` | function | Create uniform edges |
| `edges` | function | Create uniform edges |
| `edges` | function | Create uniform edges |
| `edges` | function | — |
| `addEdges` | function | Add two edge values |
| `ZERO_EDGES` | const | Zero edges constant |
| `resolveEdges` | function | Convert partial edges to full edges with defaults |
| `unionRect` | function | — |
| `clampRect` | function | — |
| `withinBounds` | function | — |
| `clamp` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Point` | type |
| `Size` | type |
| `Rectangle` | type |
| `Edges` | type |

---

### `node.ts`

--
Adapter interface for the layout engine (Yoga)

**Lines**: 153  ·  **Exports**: 22  ·  **Types**: 12

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LayoutEdge` | const | — |
| `LayoutEdge` | type | — |
| `LayoutGutter` | const | — |
| `LayoutGutter` | type | — |
| `LayoutDisplay` | const | — |
| `LayoutDisplay` | type | — |
| `LayoutFlexDirection` | const | — |
| `LayoutFlexDirection` | type | — |
| `LayoutAlign` | const | — |
| `LayoutAlign` | type | — |
| `LayoutJustify` | const | — |
| `LayoutJustify` | type | — |
| `LayoutWrap` | const | — |
| `LayoutWrap` | type | — |
| `LayoutPositionType` | const | — |
| `LayoutPositionType` | type | — |
| `LayoutOverflow` | const | — |
| `LayoutOverflow` | type | — |
| `LayoutMeasureFunc` | type | — |
| `LayoutMeasureMode` | const | — |
| `LayoutMeasureMode` | type | — |
| `LayoutNode` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LayoutEdge` | type |
| `LayoutGutter` | type |
| `LayoutDisplay` | type |
| `LayoutFlexDirection` | type |
| `LayoutAlign` | type |
| `LayoutJustify` | type |
| `LayoutWrap` | type |
| `LayoutPositionType` | type |
| `LayoutOverflow` | type |
| `LayoutMeasureFunc` | type |
| `LayoutMeasureMode` | type |
| `LayoutNode` | type |

---

### `yoga.ts`

**Lines**: 309  ·  **Exports**: 2  ·  **Types**: 11

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `YogaLayoutNode` | class | — |
| `createYogaLayoutNode` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Node` | type |
| `LayoutAlign` | type |
| `LayoutEdge` | type |
| `LayoutFlexDirection` | type |
| `LayoutGutter` | type |
| `LayoutJustify` | type |
| `LayoutMeasureFunc` | type |
| `LayoutNode` | type |
| `LayoutOverflow` | type |
| `LayoutPositionType` | type |
| `LayoutWrap` | type |

---

