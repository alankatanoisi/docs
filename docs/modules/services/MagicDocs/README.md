### `services/MagicDocs`

Magic Docs automatically maintains markdown documentation files marked with special headers.
When a file with "# MAGIC DOC: [title]" is read, it runs periodically in the background
using a forked subagent to update the document with new learnings from the conversation.

**Path**: `services` › `MagicDocs`

**Files**: 2  ·  **Exports**: 5  ·  **Lines**: 383

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`magicDocs.ts`](#magicDocsts) | 255 | 4 | Magic Docs automatically maintains markdown documentation files marked with special headers. |
| [`prompts.ts`](#promptsts) | 128 | 1 | — |

### `magicDocs.ts`

Magic Docs automatically maintains markdown documentation files marked with special headers.
When a file with "# MAGIC DOC: [title]" is read, it runs periodically in the background
using a forked subagent to update the document with new learnings from the conversation.

See docs/magic-docs.md for more information.

**Lines**: 255  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `clearTrackedMagicDocs` | function | — |
| `detectMagicDocHeader` | function | Detect if a file content contains a Magic Doc header |
| `registerMagicDoc` | function | Register a file as a Magic Doc when it's read |
| `initMagicDocs` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Output` | type |
| `REPLHookContext` | type |
| `MagicDocInfo` | type |

---

### `prompts.ts`

**Lines**: 128  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildMagicDocsUpdatePrompt` | function | Build the Magic Docs update prompt with variable substitution |

---

