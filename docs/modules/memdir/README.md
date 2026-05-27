## `memdir`

**Path**: `memdir`

**Files**: 8  ·  **Exports**: 48  ·  **Lines**: 1744

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`findRelevantMemories.ts`](#findRelevantMemoriests) | 142 | 2 | — |
| [`memdir.ts`](#memdirts) | 508 | 12 | — |
| [`memoryAge.ts`](#memoryAgets) | 54 | 4 | Days elapsed since mtime.  Floor-rounded — 0 for today, 1 for |
| [`memoryScan.ts`](#memoryScants) | 95 | 3 | Memory-directory scanning primitives. Split out of findRelevantMemories.ts |
| [`memoryTypes.ts`](#memoryTypests) | 272 | 10 | Memory type taxonomy. |
| [`paths.ts`](#pathsts) | 279 | 8 | — |
| [`teamMemPaths.ts`](#teamMemPathsts) | 293 | 8 | — |
| [`teamMemPrompts.ts`](#teamMemPromptsts) | 101 | 1 | — |

### `findRelevantMemories.ts`

**Lines**: 142  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RelevantMemory` | type | — |
| `findRelevantMemories` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MemoryHeader` | type |
| `RelevantMemory` | type |

---

### `memdir.ts`

**Lines**: 508  ·  **Exports**: 12  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ENTRYPOINT_NAME` | const | — |
| `MAX_ENTRYPOINT_LINES` | const | — |
| `MAX_ENTRYPOINT_BYTES` | const | — |
| `EntrypointTruncation` | type | — |
| `truncateEntrypointContent` | function | — |
| `DIR_EXISTS_GUIDANCE` | const | Shared guidance text appended to each memory directory prompt line. |
| `DIRS_EXIST_GUIDANCE` | const | — |
| `ensureMemoryDirExists` | function | — |
| `buildMemoryLines` | function | — |
| `buildMemoryPrompt` | function | Build the typed-memory prompt with MEMORY.md content included. |
| `buildSearchingPastContextSection` | function | Build the "Searching past context" section if the feature gate is enabled. |
| `loadMemoryPrompt` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `EntrypointTruncation` | type |

---

### `memoryAge.ts`

Days elapsed since mtime.  Floor-rounded — 0 for today, 1 for
yesterday, 2+ for older.  Negative inputs (future mtime, clock skew)
clamp to 0.

**Lines**: 54  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `memoryAgeDays` | function | Days elapsed since mtime.  Floor-rounded — 0 for today, 1 for |
| `memoryAge` | function | Human-readable age string.  Models are poor at date arithmetic — |
| `memoryFreshnessText` | function | — |
| `memoryFreshnessNote` | function | Per-memory staleness note wrapped in <system-reminder> tags. |

---

### `memoryScan.ts`

Memory-directory scanning primitives. Split out of findRelevantMemories.ts
so extractMemories can import the scan without pulling in sideQuery and
the API-client chain (which closed a cycle through memdir.ts — #25372).

**Lines**: 95  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MemoryHeader` | type | — |
| `scanMemoryFiles` | function | — |
| `formatMemoryManifest` | function | Format memory headers as a text manifest: one line per file with |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MemoryHeader` | type |

---

### `memoryTypes.ts`

Memory type taxonomy.

Memories are constrained to four types capturing context NOT derivable
from the current project state. Code patterns, architecture, git history,
and file structure are derivable (via grep/git/CLAUDE.md) and should NOT
be saved as memories.

The two TYPES_SECTION_* exports below are intentionally duplicated rather
than generated from a shared spec — keeping them flat makes per-mode edits
trivial without reasoning through a helper's conditional rendering.

**Lines**: 272  ·  **Exports**: 10  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MEMORY_TYPES` | const | — |
| `MemoryType` | type | — |
| `parseMemoryType` | function | Parse a raw frontmatter value into a MemoryType. |
| `TYPES_SECTION_COMBINED` | const | `## Types of memory` section for COMBINED mode (private + team directories). |
| `TYPES_SECTION_INDIVIDUAL` | const | `## Types of memory` section for INDIVIDUAL-ONLY mode (single directory). |
| `WHAT_NOT_TO_SAVE_SECTION` | const | `## What NOT to save in memory` section. Identical across both modes. |
| `MEMORY_DRIFT_CAVEAT` | const | Recall-side drift caveat. Single bullet under `## When to access memories`. |
| `WHEN_TO_ACCESS_SECTION` | const | — |
| `TRUSTING_RECALL_SECTION` | const | — |
| `MEMORY_FRONTMATTER_EXAMPLE` | const | Frontmatter format example with the `type` field. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MemoryType` | type |

---

### `paths.ts`

**Lines**: 279  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isAutoMemoryEnabled` | function | — |
| `isExtractModeActive` | function | — |
| `getMemoryBaseDir` | function | — |
| `hasAutoMemPathOverride` | function | — |
| `getAutoMemPath` | const | — |
| `getAutoMemDailyLogPath` | function | — |
| `getAutoMemEntrypoint` | function | Returns the auto-memory entrypoint (MEMORY.md inside the auto-memory dir). |
| `isAutoMemPath` | function | — |

---

### `teamMemPaths.ts`

**Lines**: 293  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PathTraversalError` | class | Error thrown when a path validation detects a traversal or injection attempt. |
| `isTeamMemoryEnabled` | function | — |
| `getTeamMemPath` | function | Returns the team memory path: <memoryBase>/projects/<sanitized-project-root>/memory/team/ |
| `getTeamMemEntrypoint` | function | Returns the team memory entrypoint: <memoryBase>/projects/<sanitized-project-root>/memory/team/MEMOR |
| `isTeamMemPath` | function | — |
| `validateTeamMemWritePath` | function | — |
| `validateTeamMemKey` | function | — |
| `isTeamMemFile` | function | Check if a file path is within the team memory directory |

---

### `teamMemPrompts.ts`

**Lines**: 101  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildCombinedMemoryPrompt` | function | Build the combined prompt when both auto memory and team memory are enabled. |

---

