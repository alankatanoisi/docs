### `tools/BriefTool`

Upload BriefTool attachments to private_api so web viewers can preview them.

**Path**: `tools` › `BriefTool`

**Files**: 5  ·  **Exports**: 17  ·  **Lines**: 615

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`attachments.ts`](#attachmentsts) | 111 | 3 | Shared attachment validation + resolution for SendUserMessage and |
| [`BriefTool.ts`](#BriefToolts) | 205 | 4 | — |
| [`prompt.ts`](#promptts) | 23 | 5 | — |
| [`UI.tsx`](#UItsx) | 101 | 3 | — |
| [`upload.ts`](#uploadts) | 175 | 2 | Upload BriefTool attachments to private_api so web viewers can preview them. |

### `attachments.ts`

Shared attachment validation + resolution for SendUserMessage and
SendUserFile. Lives in BriefTool/ so the dynamic `./upload.js` import
inside the feature('BRIDGE_MODE') guard stays relative and upload.ts
(axios, crypto, auth utils) remains tree-shakeable from non-bridge builds.

**Lines**: 111  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ResolvedAttachment` | type | — |
| `validateAttachmentPaths` | function | — |
| `resolveAttachments` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ResolvedAttachment` | type |

---

### `BriefTool.ts`

**Lines**: 205  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Output` | type | — |
| `isBriefEntitled` | function | — |
| `isBriefEnabled` | function | — |
| `BriefTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InputSchema` | type |
| `OutputSchema` | type |
| `Output` | type |

---

### `prompt.ts`

**Lines**: 23  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BRIEF_TOOL_NAME` | const | — |
| `LEGACY_BRIEF_TOOL_NAME` | const | — |
| `DESCRIPTION` | const | — |
| `BRIEF_TOOL_PROMPT` | const | — |
| `BRIEF_PROACTIVE_SECTION` | const | — |

---

### `UI.tsx`

**Lines**: 101  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolUseMessage` | function | — |
| `renderToolResultMessage` | function | — |
| `AttachmentList` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AttachmentListProps` | type |

---

### `upload.ts`

Upload BriefTool attachments to private_api so web viewers can preview them.

When the repl bridge is active, attachment paths are meaningless to a web
viewer (they're on Claude's machine). We upload to /api/oauth/file_upload —
the same store MessageComposer/SpaceMessage render from — and stash the
returned file_uuid alongside the path. Web resolves file_uuid → preview;
desktop/local try path first.

Best-effort: any failure (no token, bridge off, network error, 4xx) logs
debug and returns undefined. The attachment still carries {path, size,
isImage}, so local-terminal and same-machine-desktop render unaffected.

**Lines**: 175  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BriefUploadContext` | type | — |
| `uploadBriefAttachment` | function | Upload a single attachment. Returns file_uuid on success, undefined otherwise. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BriefUploadContext` | type |

---

