### `components/PromptInput`

**Path**: `components` › `PromptInput`

**Files**: 21  ·  **Exports**: 33  ·  **Lines**: 5182

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`HistorySearchInput.tsx`](#HistorySearchInputtsx) | 51 | 1 | — |
| [`inputModes.ts`](#inputModests) | 34 | 4 | — |
| [`inputPaste.ts`](#inputPastets) | 91 | 2 | — |
| [`IssueFlagBanner.tsx`](#IssueFlagBannertsx) | 12 | 1 | — |
| [`Notifications.tsx`](#Notificationstsx) | 332 | 2 | — |
| [`PromptInput.tsx`](#PromptInputtsx) | 2339 | 1 | — |
| [`PromptInputFooter.tsx`](#PromptInputFootertsx) | 191 | 1 | — |
| [`PromptInputFooterLeftSide.tsx`](#PromptInputFooterLeftSidetsx) | 517 | 1 | — |
| [`PromptInputFooterSuggestions.tsx`](#PromptInputFooterSuggestionstsx) | 293 | 5 | — |
| [`PromptInputHelpMenu.tsx`](#PromptInputHelpMenutsx) | 358 | 1 | — |
| [`PromptInputModeIndicator.tsx`](#PromptInputModeIndicatortsx) | 93 | 1 | — |
| [`PromptInputQueuedCommands.tsx`](#PromptInputQueuedCommandstsx) | 117 | 1 | — |
| [`PromptInputStashNotice.tsx`](#PromptInputStashNoticetsx) | 25 | 1 | — |
| [`SandboxPromptFooterHint.tsx`](#SandboxPromptFooterHinttsx) | 64 | 1 | — |
| [`ShimmeredInput.tsx`](#ShimmeredInputtsx) | 143 | 1 | — |
| [`useMaybeTruncateInput.ts`](#useMaybeTruncateInputts) | 59 | 1 | — |
| [`usePromptInputPlaceholder.ts`](#usePromptInputPlaceholderts) | 77 | 1 | — |
| [`useShowFastIconHint.ts`](#useShowFastIconHintts) | 32 | 1 | — |
| [`useSwarmBanner.ts`](#useSwarmBannerts) | 156 | 1 | — |
| [`utils.ts`](#utilsts) | 61 | 3 | — |
| [`VoiceIndicator.tsx`](#VoiceIndicatortsx) | 137 | 2 | — |

### `HistorySearchInput.tsx`

**Lines**: 51  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (HistorySearchInput)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `inputModes.ts`

**Lines**: 34  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `prependModeCharacterToInput` | function | — |
| `getModeFromInput` | function | — |
| `getValueFromInput` | function | — |
| `isInputModeCharacter` | function | — |

---

### `inputPaste.ts`

**Lines**: 91  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `maybeTruncateMessageForInput` | function | — |
| `maybeTruncateInput` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TruncatedMessage` | type |

---

### `IssueFlagBanner.tsx`

**Lines**: 12  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `IssueFlagBanner` | function | ANT-ONLY: Banner shown in the transcript that prompts users to report |

---

### `Notifications.tsx`

**Lines**: 332  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FOOTER_TEMPORARY_STATUS_TIMEOUT` | const | eslint-enable @typescript-eslint/no-require-imports |
| `Notifications` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `PromptInput.tsx`

**Lines**: 2339  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (React)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `PromptInputFooter.tsx`

**Lines**: 191  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (memo)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `BridgeStatusProps` | type |

---

### `PromptInputFooterLeftSide.tsx`

**Lines**: 517  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PromptInputFooterLeftSide` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `ModeIndicatorProps` | type |

---

### `PromptInputFooterSuggestions.tsx`

**Lines**: 293  ·  **Exports**: 5  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SuggestionItem` | type | — |
| `SuggestionType` | type | — |
| `OVERLAY_MAX_ITEMS` | const | — |
| `PromptInputFooterSuggestions` | function | — |
| `default (memo)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SuggestionItem` | type |
| `SuggestionType` | type |
| `Props` | type |

---

### `PromptInputHelpMenu.tsx`

**Lines**: 358  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PromptInputHelpMenu` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `PromptInputModeIndicator.tsx`

**Lines**: 93  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PromptInputModeIndicator` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `PromptCharProps` | type |

---

### `PromptInputQueuedCommands.tsx`

**Lines**: 117  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PromptInputQueuedCommands` | const | — |

---

### `PromptInputStashNotice.tsx`

**Lines**: 25  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PromptInputStashNotice` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `SandboxPromptFooterHint.tsx`

**Lines**: 64  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SandboxPromptFooterHint` | function | — |

---

### `ShimmeredInput.tsx`

**Lines**: 143  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HighlightedInput` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `LinePart` | type |

---

### `useMaybeTruncateInput.ts`

**Lines**: 59  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useMaybeTruncateInput` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `usePromptInputPlaceholder.ts`

**Lines**: 77  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `usePromptInputPlaceholder` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `useShowFastIconHint.ts`

**Lines**: 32  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useShowFastIconHint` | function | Hook to manage the /fast hint display next to the fast icon. |

---

### `useSwarmBanner.ts`

**Lines**: 156  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useSwarmBanner` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentColorName` | type |
| `SwarmBannerInfo` | type |

---

### `utils.ts`

**Lines**: 61  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isVimModeEnabled` | function | Helper function to check if vim mode is currently enabled |
| `getNewlineInstructions` | function | — |
| `isNonSpacePrintable` | function | True when the keystroke is a printable character that does not begin |

---

### `VoiceIndicator.tsx`

**Lines**: 137  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `VoiceIndicator` | function | — |
| `VoiceWarmupHint` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

