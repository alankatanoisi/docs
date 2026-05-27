### `ink/termio`

ANSI Parser - Semantic Action Generator

**Path**: `ink` › `termio`

**Files**: 9  ·  **Exports**: 111  ·  **Lines**: 2280

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`ansi.ts`](#ansits) | 76 | 7 | ANSI Control Characters and Escape Sequence Introducers |
| [`csi.ts`](#csits) | 320 | 44 | CSI (Control Sequence Introducer) Types |
| [`dec.ts`](#dects) | 61 | 15 | DEC (Digital Equipment Corporation) Private Mode Sequences |
| [`esc.ts`](#escts) | 68 | 1 | ESC Sequence Parser |
| [`osc.ts`](#oscts) | 494 | 21 | OSC (Operating System Command) Types and Parser |
| [`parser.ts`](#parserts) | 395 | 1 | ANSI Parser - Semantic Action Generator |
| [`sgr.ts`](#sgrts) | 309 | 1 | SGR (Select Graphic Rendition) Parser |
| [`tokenize.ts`](#tokenizets) | 320 | 3 | Input Tokenizer - Escape sequence boundary detection |
| [`types.ts`](#typests) | 237 | 18 | ANSI Parser - Semantic Types |

### `ansi.ts`

ANSI Control Characters and Escape Sequence Introducers

Based on ECMA-48 / ANSI X3.64 standards.
C0 (7-bit) control characters

**Lines**: 76  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `C0` | const | C0 (7-bit) control characters |
| `ESC` | const | — |
| `BEL` | const | — |
| `SEP` | const | — |
| `ESC_TYPE` | const | Escape sequence type introducers (byte after ESC) |
| `isC0` | function | Check if a byte is a C0 control character |
| `isEscFinal` | function | Check if a byte is an ESC sequence final byte (0-9, :, ;, <, =, >, ?, @ through ~) |

---

### `csi.ts`

CSI (Control Sequence Introducer) Types

Enums and types for CSI command parameters.

**Lines**: 320  ·  **Exports**: 44  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CSI_PREFIX` | const | — |
| `CSI_RANGE` | const | CSI parameter byte ranges |
| `isCSIParam` | function | Check if a byte is a CSI parameter byte |
| `isCSIIntermediate` | function | Check if a byte is a CSI intermediate byte |
| `isCSIFinal` | function | Check if a byte is a CSI final byte (@ through ~) |
| `csi` | function | Generate a CSI sequence: ESC [ p1;p2;...;pN final |
| `CSI` | const | CSI final bytes - the command identifier |
| `ERASE_DISPLAY` | const | Erase in Display regions (ED command parameter) |
| `ERASE_LINE_REGION` | const | Erase in Line regions (EL command parameter) |
| `CursorStyle` | type | Cursor styles (DECSCUSR) |
| `CURSOR_STYLES` | const | Cursor styles (DECSCUSR) |
| `cursorUp` | function | Move cursor up n lines (CSI n A) |
| `cursorDown` | function | Move cursor down n lines (CSI n B) |
| `cursorForward` | function | Move cursor forward n columns (CSI n C) |
| `cursorBack` | function | Move cursor back n columns (CSI n D) |
| `cursorTo` | function | Move cursor to column n (1-indexed) (CSI n G) |
| `CURSOR_LEFT` | const | Move cursor to column 1 (CSI G) |
| `cursorPosition` | function | Move cursor to row, col (1-indexed) (CSI row ; col H) |
| `CURSOR_HOME` | const | Move cursor to home position (CSI H) |
| `cursorMove` | function | Move cursor relative to current position |
| `CURSOR_SAVE` | const | Save cursor position (CSI s) |
| `CURSOR_RESTORE` | const | Restore cursor position (CSI u) |
| `eraseToEndOfLine` | function | Erase from cursor to end of line (CSI K) |
| `eraseToStartOfLine` | function | Erase from cursor to start of line (CSI 1 K) |
| `eraseLine` | function | Erase entire line (CSI 2 K) |
| `ERASE_LINE` | const | Erase entire line - constant form |
| `eraseToEndOfScreen` | function | Erase from cursor to end of screen (CSI J) |
| `eraseToStartOfScreen` | function | Erase from cursor to start of screen (CSI 1 J) |
| `eraseScreen` | function | Erase entire screen (CSI 2 J) |
| `ERASE_SCREEN` | const | Erase entire screen - constant form |
| `ERASE_SCROLLBACK` | const | Erase scrollback buffer (CSI 3 J) |
| `eraseLines` | function | Erase n lines starting from cursor line, moving cursor up |
| `scrollUp` | function | Scroll up n lines (CSI n S) |
| `scrollDown` | function | Scroll down n lines (CSI n T) |
| `setScrollRegion` | function | Set scroll region (DECSTBM, CSI top;bottom r). 1-indexed, inclusive. |
| `RESET_SCROLL_REGION` | const | Reset scroll region to full screen (DECSTBM, CSI r). Homes the cursor. |
| `PASTE_START` | const | Sent by terminal before pasted content (CSI 200 ~) |
| `PASTE_END` | const | Sent by terminal after pasted content (CSI 201 ~) |
| `FOCUS_IN` | const | Sent by terminal when it gains focus (CSI I) |
| `FOCUS_OUT` | const | Sent by terminal when it loses focus (CSI O) |
| `ENABLE_KITTY_KEYBOARD` | const | Enable Kitty keyboard protocol with basic modifier reporting |
| `DISABLE_KITTY_KEYBOARD` | const | Disable Kitty keyboard protocol |
| `ENABLE_MODIFY_OTHER_KEYS` | const | Enable xterm modifyOtherKeys level 2. |
| `DISABLE_MODIFY_OTHER_KEYS` | const | Disable xterm modifyOtherKeys (reset to default). |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CursorStyle` | type |

---

### `dec.ts`

DEC (Digital Equipment Corporation) Private Mode Sequences

DEC private modes use CSI ? N h (set) and CSI ? N l (reset) format.
These are terminal-specific extensions to the ANSI standard.

**Lines**: 61  ·  **Exports**: 15  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEC` | const | DEC private mode numbers |
| `decset` | function | Generate CSI ? N h sequence (set mode) |
| `decreset` | function | Generate CSI ? N l sequence (reset mode) |
| `BSU` | const | — |
| `ESU` | const | — |
| `EBP` | const | — |
| `DBP` | const | — |
| `EFE` | const | — |
| `DFE` | const | — |
| `SHOW_CURSOR` | const | — |
| `HIDE_CURSOR` | const | — |
| `ENTER_ALT_SCREEN` | const | — |
| `EXIT_ALT_SCREEN` | const | — |
| `ENABLE_MOUSE_TRACKING` | const | — |
| `DISABLE_MOUSE_TRACKING` | const | — |

---

### `esc.ts`

ESC Sequence Parser

Handles simple escape sequences: ESC + one or two characters

**Lines**: 68  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseEsc` | function | Parse a simple ESC sequence |

---

### `osc.ts`

OSC (Operating System Command) Types and Parser

**Lines**: 494  ·  **Exports**: 21  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OSC_PREFIX` | const | — |
| `ST` | const | String Terminator (ESC \) - alternative to BEL for terminating OSC |
| `osc` | function | Generate an OSC sequence: ESC ] p1;p2;...;pN <terminator> |
| `wrapForMultiplexer` | function | — |
| `ClipboardPath` | type | — |
| `getClipboardPath` | function | — |
| `tmuxLoadBuffer` | function | — |
| `setClipboard` | function | — |
| `_resetLinuxCopyCache` | function | @internal test-only |
| `OSC` | const | OSC command numbers |
| `parseOSC` | function | Parse an OSC sequence into an action |
| `parseOscColor` | function | Parse an XParseColor-style color spec into an RGB Color. |
| `link` | function | Start a hyperlink (OSC 8). Auto-assigns an id= param derived from the URL |
| `LINK_END` | const | End a hyperlink (OSC 8) |
| `ITERM2` | const | iTerm2 OSC 9 subcommand numbers |
| `PROGRESS` | const | Progress operation codes (for use with ITERM2.PROGRESS) |
| `CLEAR_ITERM2_PROGRESS` | const | Clear iTerm2 progress bar sequence (OSC 9;4;0;BEL) |
| `CLEAR_TERMINAL_TITLE` | const | Clear terminal title sequence (OSC 0 with empty string + BEL). |
| `CLEAR_TAB_STATUS` | const | Clear all three OSC 21337 tab-status fields. Used on exit. |
| `supportsTabStatus` | function | — |
| `tabStatus` | function | Emit an OSC 21337 tab-status sequence. Omitted fields are left unchanged |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ClipboardPath` | type |

---

### `parser.ts`

ANSI Parser - Semantic Action Generator

A streaming parser for ANSI escape sequences that produces semantic actions.
Uses the tokenizer for escape sequence boundary detection, then interprets
each sequence to produce structured actions.

Key design decisions:
- Streaming: can process input incrementally
- Semantic output: produces structured actions, not string tokens
- Style tracking: maintains current text style state

**Lines**: 395  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Parser` | class | — |

---

### `sgr.ts`

SGR (Select Graphic Rendition) Parser

Parses SGR parameters and applies them to a TextStyle.
Handles both semicolon (;) and colon (:) separated parameters.

**Lines**: 309  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `applySGR` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Param` | type |

---

### `tokenize.ts`

Input Tokenizer - Escape sequence boundary detection

Splits terminal input into tokens: text chunks and raw escape sequences.
Unlike the Parser which interprets sequences semantically, this just
identifies boundaries for use by keyboard input parsing.

**Lines**: 320  ·  **Exports**: 3  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Token` | type | — |
| `Tokenizer` | type | — |
| `createTokenizer` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Token` | type |
| `State` | type |
| `Tokenizer` | type |
| `TokenizerOptions` | type |
| `InternalState` | type |

---

### `types.ts`

ANSI Parser - Semantic Types

These types represent the semantic meaning of ANSI escape sequences,
not their string representation. Inspired by ghostty's action-based design.
=============================================================================
Colors
=============================================================================
Named colors from the 16-color palette

**Lines**: 237  ·  **Exports**: 18  ·  **Types**: 15

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `NamedColor` | type | Named colors from the 16-color palette |
| `Color` | type | Color specification - can be named, indexed (256), or RGB |
| `UnderlineStyle` | type | Underline style variants |
| `TextStyle` | type | Text style attributes - represents current styling state |
| `defaultStyle` | function | Create a default (reset) text style |
| `stylesEqual` | function | Check if two styles are equal |
| `colorsEqual` | function | Check if two colors are equal |
| `CursorDirection` | type | — |
| `CursorAction` | type | — |
| `EraseAction` | type | — |
| `ScrollAction` | type | — |
| `ModeAction` | type | — |
| `LinkAction` | type | — |
| `TitleAction` | type | — |
| `TabStatusAction` | type | — |
| `TextSegment` | type | A segment of styled text |
| `Grapheme` | type | A grapheme (visual character unit) with width info |
| `Action` | type | All possible parsed actions |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `NamedColor` | type |
| `Color` | type |
| `UnderlineStyle` | type |
| `TextStyle` | type |
| `CursorDirection` | type |
| `CursorAction` | type |
| `EraseAction` | type |
| `ScrollAction` | type |
| `ModeAction` | type |
| `LinkAction` | type |
| `TitleAction` | type |
| `TabStatusAction` | type |
| `TextSegment` | type |
| `Grapheme` | type |
| `Action` | type |

---

