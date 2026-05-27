### `services/PromptSuggestion`

**Path**: `services` › `PromptSuggestion`

**Files**: 2  ·  **Exports**: 19  ·  **Lines**: 1516

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`promptSuggestion.ts`](#promptSuggestionts) | 524 | 12 | — |
| [`speculation.ts`](#speculationts) | 992 | 7 | — |

### `promptSuggestion.ts`

**Lines**: 524  ·  **Exports**: 12  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PromptVariant` | type | — |
| `getPromptVariant` | function | — |
| `shouldEnablePromptSuggestion` | function | — |
| `abortPromptSuggestion` | function | — |
| `getSuggestionSuppressReason` | function | Returns a suppression reason if suggestions should not be generated, |
| `tryGenerateSuggestion` | function | Shared guard + generation logic used by both CLI TUI and SDK push paths. |
| `executePromptSuggestion` | function | — |
| `getParentCacheSuppressReason` | function | — |
| `generateSuggestion` | function | — |
| `shouldFilterSuggestion` | function | — |
| `logSuggestionOutcome` | function | Log acceptance/ignoring of a prompt suggestion. Used by the SDK push path |
| `logSuggestionSuppressed` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CacheSafeParams` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `PromptVariant` | type |

---

### `speculation.ts`

**Lines**: 992  ·  **Exports**: 7  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ActiveSpeculationState` | type | — |
| `prepareMessagesForInjection` | function | — |
| `isSpeculationEnabled` | function | — |
| `startSpeculation` | function | — |
| `acceptSpeculation` | function | — |
| `abortSpeculation` | function | — |
| `handleSpeculationAccept` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AppState` | type |
| `SpeculationResult` | type |
| `SpeculationState` | type |
| `FileStateCache` | type |
| `CacheSafeParams` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ActiveSpeculationState` | type |
| `ToolResult` | type |

---

