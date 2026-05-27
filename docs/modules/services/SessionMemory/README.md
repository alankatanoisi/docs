### `services/SessionMemory`

Session Memory automatically maintains a markdown file with notes about the current conversation.
It runs periodically in the background using a forked subagent to extract key information
without interrupting the main conversation flow.

**Path**: `services` › `SessionMemory`

**Files**: 3  ·  **Exports**: 29  ·  **Lines**: 1029

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`prompts.ts`](#promptsts) | 325 | 6 | — |
| [`sessionMemory.ts`](#sessionMemoryts) | 496 | 6 | Session Memory automatically maintains a markdown file with notes about the current conversation. |
| [`sessionMemoryUtils.ts`](#sessionMemoryUtilsts) | 208 | 17 | Session Memory utility functions that can be imported without circular dependencies. |

### `prompts.ts`

**Lines**: 325  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEFAULT_SESSION_MEMORY_TEMPLATE` | const | — |
| `loadSessionMemoryTemplate` | function | Load custom session memory template from file if it exists |
| `loadSessionMemoryPrompt` | function | Load custom session memory prompt from file if it exists |
| `isSessionMemoryEmpty` | function | Check if the session memory content is essentially empty (matches the template). |
| `buildSessionMemoryUpdatePrompt` | function | — |
| `truncateSessionMemoryForCompact` | function | — |

---

### `sessionMemory.ts`

Session Memory automatically maintains a markdown file with notes about the current conversation.
It runs periodically in the background using a forked subagent to extract key information
without interrupting the main conversation flow.

**Lines**: 496  ·  **Exports**: 6  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `resetLastMemoryMessageUuid` | function | Reset the last memory message UUID (for testing) |
| `shouldExtractMemory` | function | — |
| `initSessionMemory` | function | Initialize session memory by registering the post-sampling hook. |
| `ManualExtractionResult` | type | — |
| `manuallyExtractSessionMemory` | function | Manually trigger session memory extraction, bypassing threshold checks. |
| `createMemoryFileCanUseTool` | function | Creates a canUseTool function that only allows Edit for the exact memory file. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Output` | type |
| `REPLHookContext` | type |
| `SessionMemoryConfig` | type |
| `ManualExtractionResult` | type |

---

### `sessionMemoryUtils.ts`

Session Memory utility functions that can be imported without circular dependencies.
These are separate from the main sessionMemory.ts to avoid importing runAgent.

**Lines**: 208  ·  **Exports**: 17  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SessionMemoryConfig` | type | Configuration for session memory extraction thresholds |
| `DEFAULT_SESSION_MEMORY_CONFIG` | const | Number of tool calls between session memory updates |
| `getLastSummarizedMessageId` | function | Get the message ID up to which the session memory is current |
| `setLastSummarizedMessageId` | function | Set the last summarized message ID (called from sessionMemory.ts) |
| `markExtractionStarted` | function | Mark extraction as started (called from sessionMemory.ts) |
| `markExtractionCompleted` | function | Mark extraction as completed (called from sessionMemory.ts) |
| `waitForSessionMemoryExtraction` | function | Wait for any in-progress session memory extraction to complete (with 15s timeout) |
| `getSessionMemoryContent` | function | Get the current session memory content |
| `setSessionMemoryConfig` | function | Set the session memory configuration |
| `getSessionMemoryConfig` | function | Get the current session memory configuration |
| `recordExtractionTokenCount` | function | Record the context size at the time of extraction. |
| `isSessionMemoryInitialized` | function | Check if session memory has been initialized (met minimumTokensToInit threshold) |
| `markSessionMemoryInitialized` | function | Mark session memory as initialized |
| `hasMetInitializationThreshold` | function | Check if we've met the threshold to initialize session memory. |
| `hasMetUpdateThreshold` | function | Check if we've met the threshold for the next update. |
| `getToolCallsBetweenUpdates` | function | Get the configured number of tool calls between updates |
| `resetSessionMemoryState` | function | Reset session memory state (useful for testing) |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionMemoryConfig` | type |

---

