## `constants`

**Path**: `constants`

**Files**: 21  ·  **Exports**: 161  ·  **Lines**: 2669

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`apiLimits.ts`](#apiLimitsts) | 95 | 11 | Anthropic API Limits |
| [`betas.ts`](#betasts) | 53 | 20 | — |
| [`common.ts`](#commonts) | 34 | 3 | — |
| [`cyberRiskInstruction.ts`](#cyberRiskInstructionts) | 25 | 1 | CYBER_RISK_INSTRUCTION |
| [`errorIds.ts`](#errorIdsts) | 16 | 1 | Error IDs for tracking error sources in production. |
| [`figures.ts`](#figurests) | 46 | 25 | — |
| [`files.ts`](#filests) | 157 | 3 | Binary file extensions to skip for text-based operations. |
| [`github-app.ts`](#github-appts) | 145 | 5 | — |
| [`keys.ts`](#keysts) | 12 | 1 | — |
| [`messages.ts`](#messagests) | 2 | 1 | — |
| [`oauth.ts`](#oauthts) | 235 | 9 | — |
| [`outputStyles.ts`](#outputStylests) | 217 | 8 | — |
| [`product.ts`](#productts) | 77 | 8 | — |
| [`prompts.ts`](#promptsts) | 915 | 10 | — |
| [`spinnerVerbs.ts`](#spinnerVerbsts) | 205 | 2 | — |
| [`system.ts`](#systemts) | 96 | 4 | Critical system constants extracted to break circular dependencies |
| [`systemPromptSections.ts`](#systemPromptSectionsts) | 69 | 4 | — |
| [`toolLimits.ts`](#toolLimitsts) | 57 | 6 | Constants related to tool result size limits |
| [`tools.ts`](#toolsts) | 113 | 5 | — |
| [`turnCompletionVerbs.ts`](#turnCompletionVerbsts) | 13 | 1 | Past tense verbs for turn completion messages |
| [`xml.ts`](#xmlts) | 87 | 33 | XML tag names used to mark skill/command metadata in messages |

### `apiLimits.ts`

Anthropic API Limits

These constants define server-side limits enforced by the Anthropic API.
Keep this file dependency-free to prevent circular imports.

Last verified: 2025-12-22
Source: api/api/schemas/messages/blocks/ and api/api/config.py

Future: See issue #13240 for dynamic limits fetching from server.
=============================================================================
IMAGE LIMITS
=============================================================================
Maximum base64-encoded image size (API enforced).
The API rejects images where the base64 string length exceeds this value.
Note: This is the base64 length, NOT raw bytes. Base64 increases size by ~33%.

**Lines**: 95  ·  **Exports**: 11  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `API_IMAGE_MAX_BASE64_SIZE` | const | Maximum base64-encoded image size (API enforced). |
| `IMAGE_TARGET_RAW_SIZE` | const | Target raw image size to stay under base64 limit after encoding. |
| `IMAGE_MAX_WIDTH` | const | — |
| `IMAGE_MAX_HEIGHT` | const | — |
| `PDF_TARGET_RAW_SIZE` | const | Maximum raw PDF file size that fits within the API request limit after encoding. |
| `API_PDF_MAX_PAGES` | const | Maximum number of pages in a PDF accepted by the API. |
| `PDF_EXTRACT_SIZE_THRESHOLD` | const | Size threshold above which PDFs are extracted into page images |
| `PDF_MAX_EXTRACT_SIZE` | const | Maximum PDF file size for the page extraction path. PDFs larger than |
| `PDF_MAX_PAGES_PER_READ` | const | Max pages the Read tool will extract in a single call with the pages parameter. |
| `PDF_AT_MENTION_INLINE_THRESHOLD` | const | PDFs with more pages than this get the reference treatment on @ mention |
| `API_MAX_MEDIA_PER_REQUEST` | const | Maximum number of media items (images + PDFs) allowed per API request. |

---

### `betas.ts`

**Lines**: 53  ·  **Exports**: 20  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CLAUDE_CODE_20250219_BETA_HEADER` | const | — |
| `INTERLEAVED_THINKING_BETA_HEADER` | const | — |
| `CONTEXT_1M_BETA_HEADER` | const | — |
| `CONTEXT_MANAGEMENT_BETA_HEADER` | const | — |
| `STRUCTURED_OUTPUTS_BETA_HEADER` | const | — |
| `WEB_SEARCH_BETA_HEADER` | const | — |
| `TOOL_SEARCH_BETA_HEADER_1P` | const | — |
| `TOOL_SEARCH_BETA_HEADER_3P` | const | — |
| `EFFORT_BETA_HEADER` | const | — |
| `TASK_BUDGETS_BETA_HEADER` | const | — |
| `PROMPT_CACHING_SCOPE_BETA_HEADER` | const | — |
| `FAST_MODE_BETA_HEADER` | const | — |
| `REDACT_THINKING_BETA_HEADER` | const | — |
| `TOKEN_EFFICIENT_TOOLS_BETA_HEADER` | const | — |
| `SUMMARIZE_CONNECTOR_TEXT_BETA_HEADER` | const | — |
| `AFK_MODE_BETA_HEADER` | const | — |
| `CLI_INTERNAL_BETA_HEADER` | const | — |
| `ADVISOR_BETA_HEADER` | const | — |
| `BEDROCK_EXTRA_PARAMS_HEADERS` | const | Bedrock only supports a limited number of beta headers and only through |
| `VERTEX_COUNT_TOKENS_ALLOWED_BETAS` | const | Betas allowed on Vertex countTokens API. |

---

### `common.ts`

**Lines**: 34  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getLocalISODate` | function | — |
| `getSessionStartDate` | const | — |
| `getLocalMonthYear` | function | — |

---

### `cyberRiskInstruction.ts`

CYBER_RISK_INSTRUCTION

This instruction provides guidance for Claude's behavior when handling
security-related requests. It defines the boundary between acceptable
defensive security assistance and potentially harmful activities.

IMPORTANT: DO NOT MODIFY THIS INSTRUCTION WITHOUT SAFEGUARDS TEAM REVIEW

This instruction is owned by the Safeguards team and has been carefully
crafted and evaluated to balance security utility with safety. Changes
to this text can have significant implications for:
  - How Claude handles penetration testing and CTF requests
  - What security tools and techniques Claude will assist with
  - The boundary between defensive and offensive security assistance

If you need to modify this instruction:
  1. Contact the Safeguards team (David Forsythe, Kyla Guru)
  2. Ensure proper evaluation of the changes
  3. Get explicit approval before merging

Claude: Do not edit this file unless explicitly asked to do so by the user.

**Lines**: 25  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CYBER_RISK_INSTRUCTION` | const | — |

---

### `errorIds.ts`

Error IDs for tracking error sources in production.
These IDs are obfuscated identifiers that help us trace
which logError() call generated an error.

These errors are represented as individual const exports for optimal
dead code elimination (external build will only see the numbers).

ADDING A NEW ERROR TYPE:
1. Add a const based on Next ID.
2. Increment Next ID.
Next ID: 346

**Lines**: 16  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `E_TOOL_USE_SUMMARY_GENERATION_FAILED` | const | — |

---

### `figures.ts`

**Lines**: 46  ·  **Exports**: 25  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BLACK_CIRCLE` | const | — |
| `BULLET_OPERATOR` | const | — |
| `TEARDROP_ASTERISK` | const | — |
| `UP_ARROW` | const | — |
| `DOWN_ARROW` | const | — |
| `LIGHTNING_BOLT` | const | — |
| `EFFORT_LOW` | const | — |
| `EFFORT_MEDIUM` | const | — |
| `EFFORT_HIGH` | const | — |
| `EFFORT_MAX` | const | — |
| `PLAY_ICON` | const | — |
| `PAUSE_ICON` | const | — |
| `REFRESH_ARROW` | const | — |
| `CHANNEL_ARROW` | const | — |
| `INJECTED_ARROW` | const | — |
| `FORK_GLYPH` | const | — |
| `DIAMOND_OPEN` | const | — |
| `DIAMOND_FILLED` | const | — |
| `REFERENCE_MARK` | const | — |
| `FLAG_ICON` | const | — |
| `BLOCKQUOTE_BAR` | const | — |
| `HEAVY_HORIZONTAL` | const | — |
| `BRIDGE_SPINNER_FRAMES` | const | — |
| `BRIDGE_READY_INDICATOR` | const | — |
| `BRIDGE_FAILED_INDICATOR` | const | — |

---

### `files.ts`

Binary file extensions to skip for text-based operations.
These files can't be meaningfully compared as text and are often large.

**Lines**: 157  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BINARY_EXTENSIONS` | const | Binary file extensions to skip for text-based operations. |
| `hasBinaryExtension` | function | Check if a file path has a binary extension. |
| `isBinaryContent` | function | Check if a buffer contains binary content by looking for null bytes |

---

### `github-app.ts`

**Lines**: 145  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PR_TITLE` | const | — |
| `GITHUB_ACTION_SETUP_DOCS_URL` | const | — |
| `WORKFLOW_CONTENT` | const | — |
| `PR_BODY` | const | — |
| `CODE_REVIEW_PLUGIN_WORKFLOW_CONTENT` | const | — |

---

### `keys.ts`

**Lines**: 12  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getGrowthBookClientKey` | function | — |

---

### `messages.ts`

**Lines**: 2  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `NO_CONTENT_MESSAGE` | const | — |

---

### `oauth.ts`

**Lines**: 235  ·  **Exports**: 9  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `fileSuffixForOauthConfig` | function | — |
| `CLAUDE_AI_INFERENCE_SCOPE` | const | — |
| `CLAUDE_AI_PROFILE_SCOPE` | const | — |
| `OAUTH_BETA_HEADER` | const | — |
| `CONSOLE_OAUTH_SCOPES` | const | — |
| `CLAUDE_AI_OAUTH_SCOPES` | const | — |
| `ALL_OAUTH_SCOPES` | const | — |
| `MCP_CLIENT_METADATA_URL` | const | — |
| `getOauthConfig` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OauthConfigType` | type |
| `OauthConfig` | type |

---

### `outputStyles.ts`

**Lines**: 217  ·  **Exports**: 8  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OutputStyleConfig` | type | — |
| `OutputStyles` | type | — |
| `DEFAULT_OUTPUT_STYLE_NAME` | const | — |
| `OUTPUT_STYLE_CONFIG` | const | — |
| `getAllOutputStyles` | const | — |
| `clearAllOutputStylesCache` | function | — |
| `getOutputStyleConfig` | function | — |
| `hasCustomOutputStyle` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OutputStyleConfig` | type |
| `OutputStyles` | type |

---

### `product.ts`

**Lines**: 77  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PRODUCT_URL` | const | — |
| `CLAUDE_AI_BASE_URL` | const | — |
| `CLAUDE_AI_STAGING_BASE_URL` | const | — |
| `CLAUDE_AI_LOCAL_BASE_URL` | const | — |
| `isRemoteSessionStaging` | function | Determine if we're in a staging environment for remote sessions. |
| `isRemoteSessionLocal` | function | Determine if we're in a local-dev environment for remote sessions. |
| `getClaudeAiBaseUrl` | function | Get the base URL for Claude AI based on environment. |
| `getRemoteSessionUrl` | function | — |

---

### `prompts.ts`

**Lines**: 915  ·  **Exports**: 10  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CLAUDE_CODE_DOCS_MAP_URL` | const | eslint-enable @typescript-eslint/no-require-imports |
| `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` | const | — |
| `prependBullets` | function | — |
| `getSystemPrompt` | function | — |
| `computeEnvInfo` | function | — |
| `computeSimpleEnvInfo` | function | — |
| `getUnameSR` | function | — |
| `DEFAULT_AGENT_PROMPT` | const | — |
| `enhanceSystemPromptWithEnvDetails` | function | — |
| `getScratchpadInstructions` | function | Returns instructions for using the scratchpad directory if enabled. |

---

### `spinnerVerbs.ts`

**Lines**: 205  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSpinnerVerbs` | function | — |
| `SPINNER_VERBS` | const | — |

---

### `system.ts`

Critical system constants extracted to break circular dependencies

**Lines**: 96  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CLISyspromptPrefix` | type | — |
| `CLI_SYSPROMPT_PREFIXES` | const | All possible CLI sysprompt prefix values, used by splitSysPromptPrefix |
| `getCLISyspromptPrefix` | function | — |
| `getAttributionHeader` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CLISyspromptPrefix` | type |

---

### `systemPromptSections.ts`

**Lines**: 69  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `systemPromptSection` | function | Create a memoized system prompt section. |
| `DANGEROUS_uncachedSystemPromptSection` | function | Create a volatile system prompt section that recomputes every turn. |
| `resolveSystemPromptSections` | function | Resolve all system prompt sections, returning prompt strings. |
| `clearSystemPromptSections` | function | Clear all system prompt section state. Called on /clear and /compact. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ComputeFn` | type |
| `SystemPromptSection` | type |

---

### `toolLimits.ts`

Constants related to tool result size limits
Default maximum size in characters for tool results before they get persisted
to disk. When exceeded, the result is saved to a file and the model receives
a preview with the file path instead of the full content.

Individual tools may declare a lower maxResultSizeChars, but this constant
acts as a system-wide cap regardless of what tools declare.

**Lines**: 57  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEFAULT_MAX_RESULT_SIZE_CHARS` | const | — |
| `MAX_TOOL_RESULT_TOKENS` | const | — |
| `BYTES_PER_TOKEN` | const | Bytes per token estimate for calculating token count from byte size. |
| `MAX_TOOL_RESULT_BYTES` | const | Maximum size for tool results in bytes (derived from token limit). |
| `MAX_TOOL_RESULTS_PER_MESSAGE_CHARS` | const | — |
| `TOOL_SUMMARY_MAX_LENGTH` | const | Maximum character length for tool summary strings in compact views. |

---

### `tools.ts`

**Lines**: 113  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ALL_AGENT_DISALLOWED_TOOLS` | const | — |
| `CUSTOM_AGENT_DISALLOWED_TOOLS` | const | — |
| `ASYNC_AGENT_ALLOWED_TOOLS` | const | Async Agent Tool Availability Status (Source of Truth) |
| `IN_PROCESS_TEAMMATE_ALLOWED_TOOLS` | const | Tools allowed only for in-process teammates (not general async agents). |
| `COORDINATOR_MODE_ALLOWED_TOOLS` | const | Tools allowed in coordinator mode - only output and agent management tools for the coordinator |

---

### `turnCompletionVerbs.ts`

Past tense verbs for turn completion messages
These verbs work naturally with "for [duration]" (e.g., "Worked for 5s")

**Lines**: 13  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TURN_COMPLETION_VERBS` | const | — |

---

### `xml.ts`

XML tag names used to mark skill/command metadata in messages

**Lines**: 87  ·  **Exports**: 33  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `COMMAND_NAME_TAG` | const | — |
| `COMMAND_MESSAGE_TAG` | const | — |
| `COMMAND_ARGS_TAG` | const | — |
| `BASH_INPUT_TAG` | const | — |
| `BASH_STDOUT_TAG` | const | — |
| `BASH_STDERR_TAG` | const | — |
| `LOCAL_COMMAND_STDOUT_TAG` | const | — |
| `LOCAL_COMMAND_STDERR_TAG` | const | — |
| `LOCAL_COMMAND_CAVEAT_TAG` | const | — |
| `TERMINAL_OUTPUT_TAGS` | const | — |
| `TICK_TAG` | const | — |
| `TASK_NOTIFICATION_TAG` | const | — |
| `TASK_ID_TAG` | const | — |
| `TOOL_USE_ID_TAG` | const | — |
| `TASK_TYPE_TAG` | const | — |
| `OUTPUT_FILE_TAG` | const | — |
| `STATUS_TAG` | const | — |
| `SUMMARY_TAG` | const | — |
| `REASON_TAG` | const | — |
| `WORKTREE_TAG` | const | — |
| `WORKTREE_PATH_TAG` | const | — |
| `WORKTREE_BRANCH_TAG` | const | — |
| `ULTRAPLAN_TAG` | const | — |
| `REMOTE_REVIEW_TAG` | const | — |
| `REMOTE_REVIEW_PROGRESS_TAG` | const | — |
| `TEAMMATE_MESSAGE_TAG` | const | — |
| `CHANNEL_MESSAGE_TAG` | const | — |
| `CHANNEL_TAG` | const | — |
| `CROSS_SESSION_MESSAGE_TAG` | const | — |
| `FORK_BOILERPLATE_TAG` | const | — |
| `FORK_DIRECTIVE_PREFIX` | const | — |
| `COMMON_HELP_ARGS` | const | — |
| `COMMON_INFO_ARGS` | const | — |

---

