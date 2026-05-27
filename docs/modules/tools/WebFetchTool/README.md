### `tools/WebFetchTool`

For legal and security concerns, we typically only allow Web Fetch to access
domains that the user has provided in some form. However, we make an
exception for a list of preapproved domains that are code-related.

**Path**: `tools` › `WebFetchTool`

**Files**: 5  ·  **Exports**: 21  ·  **Lines**: 1136

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`preapproved.ts`](#preapprovedts) | 167 | 2 | For legal and security concerns, we typically only allow Web Fetch to access |
| [`prompt.ts`](#promptts) | 47 | 3 | — |
| [`UI.tsx`](#UItsx) | 72 | 4 | — |
| [`utils.ts`](#utilsts) | 531 | 10 | — |
| [`WebFetchTool.ts`](#WebFetchToolts) | 319 | 2 | — |

### `preapproved.ts`

For legal and security concerns, we typically only allow Web Fetch to access
domains that the user has provided in some form. However, we make an
exception for a list of preapproved domains that are code-related.

SECURITY WARNING: These preapproved domains are ONLY for WebFetch (GET requests only).
The sandbox system deliberately does NOT inherit this list for network restrictions,
as arbitrary network access (POST, uploads, etc.) to these domains could enable
data exfiltration. Some domains like huggingface.co, kaggle.com, and nuget.org
allow file uploads and would be dangerous for unrestricted network access.

See test/utils/sandbox/webfetch-preapproved-separation.test.ts for verification
that sandbox network restrictions require explicit user permission rules.

**Lines**: 167  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PREAPPROVED_HOSTS` | const | — |
| `isPreapprovedHost` | function | — |

---

### `prompt.ts`

**Lines**: 47  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `WEB_FETCH_TOOL_NAME` | const | — |
| `DESCRIPTION` | const | — |
| `makeSecondaryModelPrompt` | function | — |

---

### `UI.tsx`

**Lines**: 72  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolUseMessage` | function | — |
| `renderToolUseProgressMessage` | function | — |
| `renderToolResultMessage` | function | — |
| `getToolUseSummary` | function | — |

---

### `utils.ts`

**Lines**: 531  ·  **Exports**: 10  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `clearWebFetchCache` | function | — |
| `MAX_MARKDOWN_LENGTH` | const | — |
| `isPreapprovedUrl` | function | — |
| `validateURL` | function | — |
| `checkDomainBlocklist` | function | — |
| `isPermittedRedirect` | function | — |
| `getWithPermittedRedirects` | function | — |
| `FetchedContent` | type | — |
| `getURLMarkdownContent` | function | — |
| `applyPromptToMarkdown` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `CacheEntry` | type |
| `TurndownCtor` | type |
| `DomainCheckResult` | type |
| `RedirectInfo` | type |
| `FetchedContent` | type |

---

### `WebFetchTool.ts`

**Lines**: 319  ·  **Exports**: 2  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Output` | type | — |
| `WebFetchTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FetchedContent` | type |
| `InputSchema` | type |
| `OutputSchema` | type |
| `Output` | type |

---

