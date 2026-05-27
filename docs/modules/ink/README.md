## `ink`

Query the terminal and await responses without timeouts.

**Path**: `ink`

**Files**: 43  ·  **Exports**: 211  ·  **Lines**: 13349

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`Ansi.tsx`](#Ansitsx) | 292 | 1 | — |
| [`bidi.ts`](#bidits) | 140 | 1 | Bidirectional text reordering for terminal rendering. |
| [`clearTerminal.ts`](#clearTerminalts) | 75 | 2 | Cross-platform terminal clearing with scrollback support. |
| [`colorize.ts`](#colorizets) | 232 | 6 | — |
| [`constants.ts`](#constantsts) | 3 | 1 | Shared frame interval for render throttling and animations (~60fps) |
| [`dom.ts`](#domts) | 485 | 20 | — |
| [`focus.ts`](#focusts) | 182 | 3 | — |
| [`frame.ts`](#framets) | 125 | 7 | — |
| [`get-max-width.ts`](#get-max-widthts) | 28 | 1 | — |
| [`hit-test.ts`](#hit-testts) | 131 | 3 | — |
| [`ink.tsx`](#inktsx) | 1723 | 3 | — |
| [`instances.ts`](#instancests) | 11 | 1 | Store all instances of Ink (instance.js) to ensure that consecutive render() calls |
| [`line-width-cache.ts`](#line-width-cachets) | 25 | 1 | — |
| [`log-update.ts`](#log-updatets) | 774 | 1 | — |
| [`measure-element.ts`](#measure-elementts) | 24 | 1 | — |
| [`measure-text.ts`](#measure-textts) | 48 | 1 | — |
| [`node-cache.ts`](#node-cachets) | 55 | 5 | — |
| [`optimizer.ts`](#optimizerts) | 94 | 1 | — |
| [`output.ts`](#outputts) | 798 | 3 | — |
| [`parse-keypress.ts`](#parse-keypressts) | 802 | 10 | Keyboard input parser - converts terminal input to key events |
| [`reconciler.ts`](#reconcilerts) | 513 | 9 | — |
| [`render-border.ts`](#render-borderts) | 232 | 4 | — |
| [`render-node-to-output.ts`](#render-node-to-outputts) | 1463 | 12 | — |
| [`render-to-screen.ts`](#render-to-screents) | 232 | 4 | — |
| [`renderer.ts`](#rendererts) | 179 | 3 | — |
| [`root.ts`](#rootts) | 185 | 6 | — |
| [`screen.ts`](#screents) | 1487 | 27 | — |
| [`searchHighlight.ts`](#searchHighlightts) | 94 | 1 | — |
| [`selection.ts`](#selectionts) | 918 | 21 | Text selection state for fullscreen mode. |
| [`squash-text-nodes.ts`](#squash-text-nodests) | 93 | 3 | — |
| [`stringWidth.ts`](#stringWidthts) | 223 | 1 | — |
| [`styles.ts`](#stylests) | 772 | 8 | — |
| [`supports-hyperlinks.ts`](#supports-hyperlinksts) | 58 | 2 | — |
| [`tabstops.ts`](#tabstopsts) | 47 | 1 | Tab expansion, inspired by Ghostty's Tabstops.zig |
| [`terminal-focus-state.ts`](#terminal-focus-statets) | 48 | 6 | Terminal focus state signal — non-React access to DECSET 1004 focus events. |
| [`terminal-querier.ts`](#terminal-querierts) | 213 | 9 | Query the terminal and await responses without timeouts. |
| [`terminal.ts`](#terminalts) | 249 | 10 | — |
| [`termio.ts`](#termiots) | 43 | 4 | ANSI Parser Module |
| [`useTerminalNotification.ts`](#useTerminalNotificationts) | 127 | 4 | — |
| [`warn.ts`](#warnts) | 10 | 1 | — |
| [`widest-line.ts`](#widest-linets) | 20 | 1 | — |
| [`wrap-text.ts`](#wrap-textts) | 75 | 1 | — |
| [`wrapAnsi.ts`](#wrapAnsits) | 21 | 1 | — |

### Subdirectories

- [`components/`](components/README.md) — 18 files
- [`events/`](events/README.md) — 10 files
- [`hooks/`](hooks/README.md) — 12 files
- [`layout/`](layout/README.md) — 4 files
- [`termio/`](termio/README.md) — 9 files

### `Ansi.tsx`

**Lines**: 292  ·  **Exports**: 1  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Ansi` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `SpanProps` | type |
| `Span` | type |
| `BaseTextStyleProps` | type |

---

### `bidi.ts`

Bidirectional text reordering for terminal rendering.

Terminals on Windows do not implement the Unicode Bidi Algorithm,
so RTL text (Hebrew, Arabic, etc.) appears reversed. This module
applies the bidi algorithm to reorder ClusteredChar arrays from
logical order to visual order before Ink's LTR cell placement loop.

On macOS terminals (Terminal.app, iTerm2) bidi works natively.
Windows Terminal (including WSL) does not implement bidi
(https://github.com/microsoft/terminal/issues/538).

Detection: Windows Terminal sets WT_SESSION; native Windows cmd/conhost
also lacks bidi. We enable bidi reordering when running on Windows or
inside Windows Terminal (covers WSL).

**Lines**: 140  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `reorderBidi` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ClusteredChar` | type |

---

### `clearTerminal.ts`

Cross-platform terminal clearing with scrollback support.
Detects modern terminals that support ESC[3J for clearing scrollback.

**Lines**: 75  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getClearTerminalSequence` | function | Returns the ANSI escape sequence to clear the terminal including scrollback. |
| `clearTerminal` | const | Clears the terminal screen. On supported terminals, also clears scrollback. |

---

### `colorize.ts`

**Lines**: 232  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CHALK_BOOSTED_FOR_XTERMJS` | const | — |
| `CHALK_CLAMPED_FOR_TMUX` | const | — |
| `ColorType` | type | — |
| `colorize` | const | — |
| `applyTextStyles` | function | Apply TextStyles to a string using chalk. |
| `applyColor` | function | Apply a raw color value to text. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ColorType` | type |

---

### `constants.ts`

Shared frame interval for render throttling and animations (~60fps)

**Lines**: 3  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FRAME_INTERVAL_MS` | const | — |

---

### `dom.ts`

**Lines**: 485  ·  **Exports**: 20  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TextName` | type | — |
| `ElementNames` | type | — |
| `NodeNames` | type | — |
| `DOMElement` | type | — |
| `TextNode` | type | — |
| `DOMNode` | type | — |
| `DOMNodeAttribute` | type | — |
| `createNode` | const | — |
| `appendChildNode` | const | — |
| `insertBeforeNode` | const | — |
| `removeChildNode` | const | — |
| `setAttribute` | const | — |
| `setStyle` | const | — |
| `setTextStyles` | const | — |
| `createTextNode` | const | — |
| `markDirty` | const | Mark a node and all its ancestors as dirty for re-rendering. |
| `scheduleRenderFrom` | const | — |
| `setTextNodeValue` | const | — |
| `clearYogaNodeReferences` | const | — |
| `findOwnerChainAtRow` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InkNode` | type |
| `TextName` | type |
| `ElementNames` | type |
| `NodeNames` | type |
| `DOMElement` | type |
| `TextNode` | type |
| `DOMNode` | type |
| `DOMNodeAttribute` | type |

---

### `focus.ts`

**Lines**: 182  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FocusManager` | class | — |
| `getRootNode` | function | Walk up to root and return it. The root is the node that holds |
| `getFocusManager` | function | Walk up to root and return its FocusManager. |

---

### `frame.ts`

**Lines**: 125  ·  **Exports**: 7  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Frame` | type | — |
| `emptyFrame` | function | A ScrollBox has remaining pendingScrollDelta — schedule another frame. |
| `FlickerReason` | type | — |
| `FrameEvent` | type | — |
| `Patch` | type | — |
| `Diff` | type | — |
| `shouldClearScreen` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CharPool` | type |
| `HyperlinkPool` | type |
| `Screen` | type |
| `StylePool` | type |
| `Frame` | type |
| `FlickerReason` | type |
| `FrameEvent` | type |
| `Patch` | type |
| `Diff` | type |

---

### `get-max-width.ts`

**Lines**: 28  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (getMaxWidth)` | default-export | — |

---

### `hit-test.ts`

**Lines**: 131  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `hitTest` | function | — |
| `dispatchClick` | function | — |
| `dispatchHover` | function | — |

---

### `ink.tsx`

**Lines**: 1723  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Options` | type | — |
| `default (Ink)` | class | — |
| `drainStdin` | function | eslint-disable custom-rules/no-sync-fs -- must be sync; called from signal handler / unmount |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Options` | type |

---

### `instances.ts`

Store all instances of Ink (instance.js) to ensure that consecutive render() calls
use the same instance of Ink and don't create a new one

This map has to be stored in a separate file, because render.js creates instances,
but instance.js should delete itself from the map on unmount

**Lines**: 11  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (instances)` | default-export | — |

---

### `line-width-cache.ts`

**Lines**: 25  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `lineWidth` | function | — |

---

### `log-update.ts`

**Lines**: 774  ·  **Exports**: 1  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LogUpdate` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnsiCode` | type |
| `Cell` | type |
| `Hyperlink` | type |
| `Screen` | type |
| `StylePool` | type |
| `State` | type |
| `Options` | type |
| `Delta` | type |

---

### `measure-element.ts`

**Lines**: 24  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (measureElement)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Output` | type |

---

### `measure-text.ts`

**Lines**: 48  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (measureText)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Output` | type |

---

### `node-cache.ts`

**Lines**: 55  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CachedLayout` | type | — |
| `nodeCache` | const | — |
| `pendingClears` | const | Rects of removed children that need clearing on next render |
| `addPendingClear` | function | — |
| `consumeAbsoluteRemovedFlag` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CachedLayout` | type |

---

### `optimizer.ts`

**Lines**: 94  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `optimize` | function | — |

---

### `output.ts`

**Lines**: 798  ·  **Exports**: 3  ·  **Types**: 15

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Operation` | type | — |
| `Clip` | type | — |
| `default (Output)` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnsiCode` | type |
| `StyledChar` | type |
| `Screen` | type |
| `StylePool` | type |
| `ClusteredChar` | type |
| `Options` | type |
| `Operation` | type |
| `WriteOperation` | type |
| `ClipOperation` | type |
| `Clip` | type |
| `UnclipOperation` | type |
| `BlitOperation` | type |
| `ShiftOperation` | type |
| `ClearOperation` | type |
| `NoSelectOperation` | type |

---

### `parse-keypress.ts`

Keyboard input parser - converts terminal input to key events

Uses the termio tokenizer for escape sequence boundary detection,
then interprets sequences as keypresses.

**Lines**: 802  ·  **Exports**: 10  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DECRPM_STATUS` | const | DECRPM status values (response to DECRQM) |
| `TerminalResponse` | type | A response sequence received from the terminal (not a keypress). |
| `KeyParseState` | type | — |
| `INITIAL_STATE` | const | — |
| `parseMultipleKeypresses` | function | — |
| `nonAlphanumericKeys` | const | misc. |
| `ParsedKey` | type | — |
| `ParsedResponse` | type | A terminal response sequence (DECRPM, DA1, OSC reply, etc.) parsed |
| `ParsedMouse` | type | SGR mouse event with coordinates. Emitted for clicks, drags, and |
| `ParsedInput` | type | Everything that can come out of the input parser: a user keypress/paste, |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TerminalResponse` | type |
| `KeyParseState` | type |
| `ParsedKey` | type |
| `ParsedResponse` | type |
| `ParsedMouse` | type |
| `ParsedInput` | type |

---

### `reconciler.ts`

**Lines**: 513  ·  **Exports**: 9  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getOwnerChain` | function | — |
| `isDebugRepaintsEnabled` | function | — |
| `dispatcher` | const | — |
| `recordYogaMs` | function | — |
| `getLastYogaMs` | function | — |
| `markCommitStart` | function | — |
| `getLastCommitMs` | function | — |
| `resetProfileCounters` | function | — |
| `default (reconciler)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DOMElement` | type |
| `DOMNodeAttribute` | type |
| `ElementNames` | type |
| `TextNode` | type |
| `AnyObject` | type |
| `Props` | type |
| `HostContext` | type |
| `FiberLike` | type |

---

### `render-border.ts`

**Lines**: 232  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BorderTextOptions` | type | — |
| `CUSTOM_BORDER_STYLES` | const | — |
| `BorderStyle` | type | — |
| `default (renderBorder)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BorderTextOptions` | type |
| `BorderStyle` | type |

---

### `render-node-to-output.ts`

**Lines**: 1463  ·  **Exports**: 12  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `resetLayoutShifted` | function | — |
| `didLayoutShift` | function | — |
| `ScrollHint` | type | — |
| `resetScrollHint` | function | — |
| `getScrollHint` | function | — |
| `resetScrollDrainNode` | function | — |
| `getScrollDrainNode` | function | — |
| `FollowScroll` | type | — |
| `consumeFollowScroll` | function | — |
| `buildCharToSegmentMap` | re-export | — |
| `applyStylesToWrappedText` | re-export | — |
| `default (renderNodeToOutput)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `StyledSegment` | type |
| `ScrollHint` | type |
| `FollowScroll` | type |

---

### `render-to-screen.ts`

**Lines**: 232  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MatchPosition` | type | Position of a match within a rendered message, relative to the message's |
| `renderToScreen` | function | — |
| `scanPositions` | function | — |
| `applyPositionedHighlight` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Screen` | type |
| `MatchPosition` | type |

---

### `renderer.ts`

**Lines**: 179  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RenderOptions` | type | — |
| `Renderer` | type | — |
| `default (createRenderer)` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RenderOptions` | type |
| `Renderer` | type |

---

### `root.ts`

**Lines**: 185  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RenderOptions` | type | — |
| `Instance` | type | Called after each frame render with timing and flicker information. |
| `Root` | type | A managed Ink root, similar to react-dom's createRoot API. |
| `renderSync` | const | Mount a component and render the output. |
| `createRoot` | function | Create an Ink root without rendering anything yet. |
| `default (wrappedRender)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RenderOptions` | type |
| `Instance` | type |
| `Root` | type |

---

### `screen.ts`

**Lines**: 1487  ·  **Exports**: 27  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CharPool` | class | — |
| `HyperlinkPool` | class | — |
| `StylePool` | class | — |
| `enum` | const | — |
| `Hyperlink` | type | — |
| `Cell` | type | Cell is a view type returned by cellAt(). Cells are stored as packed typed |
| `Screen` | type | — |
| `isEmptyCellAt` | function | — |
| `isCellEmpty` | function | Check if a Cell (view object) represents an empty cell. |
| `createScreen` | function | — |
| `resetScreen` | function | — |
| `migrateScreenPools` | function | — |
| `cellAt` | function | Get a Cell view at the given position. Returns a new object each call - |
| `cellAtIndex` | function | Get a Cell view by pre-computed array index. Skips bounds checks and |
| `visibleCellAtIndex` | function | — |
| `charInCellAt` | function | — |
| `setCellAt` | function | — |
| `setCellStyleId` | function | Replace the styleId of a cell in-place without disturbing char, width, |
| `blitRegion` | function | — |
| `clearRegion` | function | Bulk-clear a rectangular region of the screen. |
| `shiftRows` | function | — |
| `OSC8_PREFIX` | const | — |
| `extractHyperlinkFromStyles` | function | — |
| `filterOutHyperlinkStyles` | function | — |
| `diff` | function | Returns an array of all changes between two screens. Used by tests. |
| `diffEach` | function | — |
| `markNoSelectRegion` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnsiCode` | type |
| `Point` | type |
| `Rectangle` | type |
| `Size` | type |
| `Hyperlink` | type |
| `Cell` | type |
| `Screen` | type |
| `DiffCallback` | type |

---

### `searchHighlight.ts`

**Lines**: 94  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `applySearchHighlight` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Screen` | type |
| `StylePool` | type |

---

### `selection.ts`

Text selection state for fullscreen mode.

Tracks a linear selection in screen-buffer coordinates (0-indexed col/row).
Selection is line-based: cells from (startCol, startRow) through
(endCol, endRow) inclusive, wrapping across line boundaries. This matches
terminal-native selection behavior (not rectangular/block).

The selection is stored as ANCHOR (where the drag started) + FOCUS (where
the cursor is now). The rendered highlight normalizes to start ≤ end.

**Lines**: 918  ·  **Exports**: 21  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SelectionState` | type | — |
| `createSelectionState` | function | — |
| `startSelection` | function | — |
| `updateSelection` | function | — |
| `finishSelection` | function | — |
| `clearSelection` | function | — |
| `selectWordAt` | function | — |
| `findPlainTextUrlAt` | function | — |
| `selectLineAt` | function | — |
| `extendSelection` | function | — |
| `FocusMove` | type | Semantic keyboard focus moves. See moveSelectionFocus in ink.tsx for |
| `moveFocus` | function | — |
| `shiftSelection` | function | — |
| `shiftAnchor` | function | — |
| `shiftSelectionForFollow` | function | — |
| `hasSelection` | function | — |
| `selectionBounds` | function | Normalized selection bounds: start is always before end in reading order. |
| `isCellSelected` | function | Check if a cell at (col, row) is within the current selection range. |
| `getSelectedText` | function | — |
| `captureScrolledRows` | function | — |
| `applySelectionOverlay` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Point` | type |
| `SelectionState` | type |
| `FocusMove` | type |

---

### `squash-text-nodes.ts`

**Lines**: 93  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `StyledSegment` | type | A segment of text with its associated styles. |
| `squashTextNodesToSegments` | function | Squash text nodes into styled segments, propagating styles down through the tree. |
| `default (squashTextNodes)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `StyledSegment` | type |

---

### `stringWidth.ts`

**Lines**: 223  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `stringWidth` | const | — |

---

### `styles.ts`

**Lines**: 772  ·  **Exports**: 8  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RGBColor` | type | — |
| `HexColor` | type | — |
| `Ansi256Color` | type | — |
| `AnsiColor` | type | — |
| `Color` | type | Raw color value - not a theme key |
| `TextStyles` | type | Structured text styling properties. |
| `Styles` | type | — |
| `default (styles)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LayoutNode` | type |
| `RGBColor` | type |
| `HexColor` | type |
| `Ansi256Color` | type |
| `AnsiColor` | type |
| `Color` | type |
| `TextStyles` | type |
| `Styles` | type |

---

### `supports-hyperlinks.ts`

**Lines**: 58  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ADDITIONAL_HYPERLINK_TERMINALS` | const | — |
| `supportsHyperlinks` | function | Returns whether stdout supports OSC 8 hyperlinks. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvLike` | type |
| `SupportsHyperlinksOptions` | type |

---

### `tabstops.ts`

Tab expansion, inspired by Ghostty's Tabstops.zig
Uses 8-column intervals (POSIX default, hardcoded in terminals like Ghostty)

**Lines**: 47  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `expandTabs` | function | — |

---

### `terminal-focus-state.ts`

Terminal focus state signal — non-React access to DECSET 1004 focus events.
'unknown' is the default for terminals that don't support focus reporting;
consumers treat 'unknown' identically to 'focused' (no throttling).
Subscribers are notified synchronously when focus changes, used by
TerminalFocusProvider to avoid polling.

**Lines**: 48  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TerminalFocusState` | type | — |
| `setTerminalFocused` | function | — |
| `getTerminalFocused` | function | — |
| `getTerminalFocusState` | function | — |
| `subscribeTerminalFocus` | function | — |
| `resetTerminalFocusState` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TerminalFocusState` | type |

---

### `terminal-querier.ts`

Query the terminal and await responses without timeouts.

Terminal queries (DECRQM, DA1, OSC 11, etc.) share the stdin stream
with keyboard input. Response sequences are syntactically
distinguishable from key events, so the input parser recognizes them
and dispatches them here.

To avoid timeouts, each query batch is terminated by a DA1 sentinel
(CSI c) — every terminal since VT100 responds to DA1, and terminals
answer queries in order. So: if your query's response arrives before
DA1's, the terminal supports it; if DA1 arrives first, it doesn't.

Usage:
  const [sync, grapheme] = await Promise.all([
    querier.send(decrqm(2026)),
    querier.send(decrqm(2027)),
    querier.flush(),
  ])
  // sync and grapheme are DECRPM responses or undefined if unsupported

**Lines**: 213  ·  **Exports**: 9  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TerminalQuery` | type | A terminal query: an outbound request sequence paired with a matcher |
| `decrqm` | function | DECRQM: request DEC private mode status (CSI ? mode $ p). |
| `da1` | function | Primary Device Attributes query (CSI c). Every terminal answers this — |
| `da2` | function | Secondary Device Attributes query (CSI > c). Returns terminal version. |
| `kittyKeyboard` | function | Query current Kitty keyboard protocol flags (CSI ? u). |
| `cursorPosition` | function | DECXCPR: request cursor position with DEC-private marker (CSI ? 6 n). |
| `oscColor` | function | OSC dynamic color query (e.g. OSC 11 for bg color, OSC 10 for fg). |
| `xtversion` | function | XTVERSION: request terminal name/version (CSI > 0 q). |
| `TerminalQuerier` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TerminalQuery` | type |
| `DecrpmResponse` | type |
| `Da1Response` | type |
| `Da2Response` | type |
| `KittyResponse` | type |
| `CursorPosResponse` | type |
| `OscResponse` | type |
| `XtversionResponse` | type |
| `Pending` | type |

---

### `terminal.ts`

**Lines**: 249  ·  **Exports**: 10  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Progress` | type | — |
| `isProgressReportingAvailable` | function | — |
| `isSynchronizedOutputSupported` | function | Checks if the terminal supports DEC mode 2026 (synchronized output). |
| `setXtversionName` | function | Record the XTVERSION response. Called once from App.tsx when the reply |
| `isXtermJs` | function | True if running in an xterm.js-based terminal (VS Code, Cursor, Windsurf |
| `supportsExtendedKeys` | function | True if this terminal correctly handles extended key reporting |
| `hasCursorUpViewportYankBug` | function | — |
| `SYNC_OUTPUT_SUPPORTED` | const | — |
| `Terminal` | type | — |
| `writeDiffToTerminal` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Progress` | type |
| `Terminal` | type |

---

### `termio.ts`

ANSI Parser Module

A semantic ANSI escape sequence parser inspired by ghostty, tmux, and iTerm2.

Key features:
- Semantic output: produces structured actions, not string tokens
- Streaming: can parse input incrementally via Parser class
- Style tracking: maintains text style state across parse calls
- Comprehensive: supports SGR, CSI, OSC, ESC sequences

Usage:

```typescript
import { Parser } from './termio.js'

const parser = new Parser()
const actions = parser.feed('\x1b[31mred\x1b[0m')
// => [{ type: 'text', graphemes: [...], style: { fg: { type: 'named', name: 'red' }, ... } }]
```
Parser

**Lines**: 43  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Parser` | re-export | — |
| `colorsEqual` | re-export | — |
| `defaultStyle` | re-export | — |
| `stylesEqual` | re-export | — |

---

### `useTerminalNotification.ts`

**Lines**: 127  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TerminalWriteContext` | const | — |
| `TerminalWriteProvider` | const | — |
| `TerminalNotification` | type | — |
| `useTerminalNotification` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WriteRaw` | type |
| `TerminalNotification` | type |

---

### `warn.ts`

**Lines**: 10  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ifNotInteger` | function | — |

---

### `widest-line.ts`

**Lines**: 20  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `widestLine` | function | — |

---

### `wrap-text.ts`

**Lines**: 75  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (wrapText)` | function | — |

---

### `wrapAnsi.ts`

**Lines**: 21  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `wrapAnsi` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WrapAnsiOptions` | type |

---

