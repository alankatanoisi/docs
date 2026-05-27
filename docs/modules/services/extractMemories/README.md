### `services/extractMemories`

Extracts durable memories from the current session transcript
and writes them to the auto-memory directory (~/.claude/projects/<path>/memory/).

**Path**: `services` › `extractMemories`

**Files**: 2  ·  **Exports**: 6  ·  **Lines**: 771

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`extractMemories.ts`](#extractMemoriests) | 616 | 4 | Extracts durable memories from the current session transcript |
| [`prompts.ts`](#promptsts) | 155 | 2 | Prompt templates for the background memory extraction agent. |

### `extractMemories.ts`

Extracts durable memories from the current session transcript
and writes them to the auto-memory directory (~/.claude/projects/<path>/memory/).

It runs once at the end of each complete query loop (when the model produces
a final response with no tool calls) via handleStopHooks in stopHooks.ts.

Uses the forked agent pattern (runForkedAgent) — a perfect fork of the main
conversation that shares the parent's prompt cache.

State is closure-scoped inside initExtractMemories() rather than module-level,
following the same pattern as confidenceRating.ts. Tests call
initExtractMemories() in beforeEach to get a fresh closure.

**Lines**: 616  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createAutoMemCanUseTool` | function | Creates a canUseTool function that allows Read/Grep/Glob (unrestricted), |
| `initExtractMemories` | function | — |
| `executeExtractMemories` | function | Run memory extraction at the end of a query loop. |
| `drainPendingExtraction` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AppendSystemMessageFn` | type |

---

### `prompts.ts`

Prompt templates for the background memory extraction agent.

The extraction agent runs as a perfect fork of the main conversation — same
system prompt, same message prefix. The main agent's system prompt always
has full save instructions; when the main agent writes memories itself,
extractMemories.ts skips that turn (hasMemoryWritesSince). This prompt
fires only when the main agent didn't write, so the save-criteria here
overlap the system prompt's harmlessly.

**Lines**: 155  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildExtractAutoOnlyPrompt` | function | Build the extraction prompt for auto-only memory (no team memory). |
| `buildExtractCombinedPrompt` | function | Build the extraction prompt for combined auto + team memory. |

---

