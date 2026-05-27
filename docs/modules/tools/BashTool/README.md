### `tools/BashTool`

If the first line of a bash command is a `# comment` (not a `#!` shebang),
return the comment text stripped of the `#` prefix. Otherwise undefined.

**Path**: `tools` › `BashTool`

**Files**: 18  ·  **Exports**: 80  ·  **Lines**: 12429

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`bashCommandHelpers.ts`](#bashCommandHelpersts) | 266 | 2 | — |
| [`bashPermissions.ts`](#bashPermissionsts) | 2622 | 24 | — |
| [`bashSecurity.ts`](#bashSecurityts) | 2593 | 4 | — |
| [`BashTool.tsx`](#BashTooltsx) | 1144 | 5 | — |
| [`BashToolResultMessage.tsx`](#BashToolResultMessagetsx) | 191 | 1 | — |
| [`commandSemantics.ts`](#commandSemanticsts) | 141 | 2 | Command semantics configuration for interpreting exit codes in different contexts. |
| [`commentLabel.ts`](#commentLabelts) | 14 | 1 | If the first line of a bash command is a `# comment` (not a `#!` shebang), |
| [`destructiveCommandWarning.ts`](#destructiveCommandWarningts) | 103 | 1 | Detects potentially destructive bash commands and returns a warning string |
| [`modeValidation.ts`](#modeValidationts) | 116 | 2 | — |
| [`pathValidation.ts`](#pathValidationts) | 1304 | 6 | — |
| [`prompt.ts`](#promptts) | 370 | 3 | — |
| [`readOnlyValidation.ts`](#readOnlyValidationts) | 1991 | 2 | — |
| [`sedEditParser.ts`](#sedEditParserts) | 323 | 4 | Parser for sed edit commands (-i flag substitutions) |
| [`sedValidation.ts`](#sedValidationts) | 685 | 6 | — |
| [`shouldUseSandbox.ts`](#shouldUseSandboxts) | 154 | 1 | — |
| [`toolName.ts`](#toolNamets) | 3 | 1 | Here to break circular dependency from prompt.ts |
| [`UI.tsx`](#UItsx) | 185 | 6 | — |
| [`utils.ts`](#utilsts) | 224 | 9 | — |

### `bashCommandHelpers.ts`

**Lines**: 266  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CommandIdentityCheckers` | type | — |
| `checkCommandOperatorPermissions` | function | Wrapper that resolves an IParsedCommand (from a pre-parsed AST root if |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `IParsedCommand` | type |
| `CommandIdentityCheckers` | type |

---

### `bashPermissions.ts`

**Lines**: 2622  ·  **Exports**: 24  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK` | const | — |
| `MAX_SUGGESTED_RULES_FOR_COMPOUND` | const | — |
| `getSimpleCommandPrefix` | function | — |
| `getFirstWordPrefix` | function | — |
| `permissionRuleExtractPrefix` | const | Extract prefix from legacy :* syntax (e.g., "npm:*" -> "npm") |
| `matchWildcardPattern` | function | Match a command against a wildcard pattern (case-sensitive for Bash). |
| `bashPermissionRule` | const | Parse a permission rule into a structured rule object. |
| `stripSafeWrappers` | function | — |
| `stripWrappersFromArgv` | function | — |
| `BINARY_HIJACK_VARS` | const | Env vars that make a *different binary* run (injection or resolution hijack). |
| `stripAllLeadingEnvVars` | function | — |
| `bashToolCheckExactMatchPermission` | const | Checks if the subcommand is an exact match for a permission rule |
| `bashToolCheckPermission` | const | — |
| `checkCommandAndSuggestRules` | function | Processes an individual subcommand and applies prefix checks & suggestions |
| `peekSpeculativeClassifierCheck` | function | — |
| `startSpeculativeClassifierCheck` | function | — |
| `consumeSpeculativeClassifierCheck` | function | Consume a speculative classifier check result for the given command. |
| `clearSpeculativeChecks` | function | — |
| `awaitClassifierAutoApproval` | function | — |
| `executeAsyncClassifierCheck` | function | — |
| `bashToolHasPermission` | function | The main implementation to check if we need to ask for user permission to call BashTool with a given |
| `isNormalizedGitCommand` | function | — |
| `isNormalizedCdCommand` | function | — |
| `commandHasAnyCd` | function | Checks if a compound command contains any cd command, |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ParseForSecurityResult` | type |
| `Redirect` | type |
| `SimpleCommand` | type |
| `CommandPrefixResult` | type |
| `ShellPermissionRule` | type |
| `AsyncClassifierCheckCallbacks` | type |

---

### `bashSecurity.ts`

**Lines**: 2593  ·  **Exports**: 4  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `stripSafeHeredocSubstitutions` | function | Detects well-formed $(cat <<'DELIM'...DELIM) heredoc substitution patterns. |
| `hasSafeHeredocSubstitution` | function | Detection-only check: does the command contain a safe heredoc substitution? |
| `bashCommandIsSafe_DEPRECATED` | function | @deprecated Legacy regex/shell-quote path. Only used when tree-sitter is |
| `bashCommandIsSafeAsync_DEPRECATED` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ValidationContext` | type |
| `QuoteExtraction` | type |
| `HeredocMatch` | type |
| `VerifiedHeredoc` | type |

---

### `BashTool.tsx`

**Lines**: 1144  ·  **Exports**: 5  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isSearchOrReadBashCommand` | function | — |
| `BashToolInput` | type | — |
| `Out` | type | — |
| `detectBlockedSleepPattern` | function | Detect standalone or leading `sleep N` patterns that should use Monitor |
| `BashTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InputSchema` | type |
| `BashToolInput` | type |
| `OutputSchema` | type |
| `Out` | type |
| `SimulatedSedEditResult` | type |
| `SimulatedSedEditContext` | type |

---

### `BashToolResultMessage.tsx`

**Lines**: 191  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (BashToolResultMessage)` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `commandSemantics.ts`

Command semantics configuration for interpreting exit codes in different contexts.

Many commands use exit codes to convey information other than just success/failure.
For example, grep returns 1 when no matches are found, which is not an error condition.

**Lines**: 141  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CommandSemantic` | type | — |
| `interpretCommandResult` | function | Interpret command result based on semantic rules |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CommandSemantic` | type |

---

### `commentLabel.ts`

If the first line of a bash command is a `# comment` (not a `#!` shebang),
return the comment text stripped of the `#` prefix. Otherwise undefined.

Under fullscreen mode this is the non-verbose tool-use label AND the
collapse-group ⎿ hint — it's what Claude wrote for the human to read.

**Lines**: 14  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `extractBashCommentLabel` | function | — |

---

### `destructiveCommandWarning.ts`

Detects potentially destructive bash commands and returns a warning string
for display in the permission dialog. This is purely informational — it
doesn't affect permission logic or auto-approval.

**Lines**: 103  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getDestructiveCommandWarning` | function | Checks if a bash command matches known destructive patterns. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DestructivePattern` | type |

---

### `modeValidation.ts`

**Lines**: 116  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkPermissionMode` | function | — |
| `getAutoAllowedCommands` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FilesystemCommand` | type |

---

### `pathValidation.ts`

**Lines**: 1304  ·  **Exports**: 6  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PathCommand` | type | — |
| `PATH_EXTRACTORS` | const | Extracts paths from command arguments for different path commands. |
| `COMMAND_OPERATION_TYPE` | const | — |
| `createPathChecker` | function | — |
| `checkPathConstraints` | function | — |
| `stripWrappersFromArgv` | function | Argv-level counterpart to stripSafeWrappers (bashPermissions.ts). Strips |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileOperationType` | type |
| `PathCommand` | type |

---

### `prompt.ts`

**Lines**: 370  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getDefaultTimeoutMs` | function | — |
| `getMaxTimeoutMs` | function | — |
| `getSimplePrompt` | function | — |

---

### `readOnlyValidation.ts`

**Lines**: 1991  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isCommandSafeViaFlagParsing` | function | Unified command validation function that replaces individual validator functions. |
| `checkReadOnlyConstraints` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FlagArgType` | type |
| `PathCommand` | type |
| `CommandConfig` | type |

---

### `sedEditParser.ts`

Parser for sed edit commands (-i flag substitutions)
Extracts file paths and substitution patterns to enable file-edit-style rendering

**Lines**: 323  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SedEditInfo` | type | — |
| `isSedInPlaceEdit` | function | Check if a command is a sed in-place edit command |
| `parseSedEditCommand` | function | Parse a sed edit command and extract the edit information |
| `applySedSubstitution` | function | Apply a sed substitution to file content |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SedEditInfo` | type |

---

### `sedValidation.ts`

**Lines**: 685  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isLinePrintingCommand` | function | — |
| `isPrintCommand` | function | — |
| `sedCommandIsAllowedByAllowlist` | function | — |
| `hasFileArgs` | function | Check if a sed command has file arguments (not just stdin) |
| `extractSedExpressions` | function | — |
| `checkSedConstraints` | function | — |

---

### `shouldUseSandbox.ts`

**Lines**: 154  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `shouldUseSandbox` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SandboxInput` | type |

---

### `toolName.ts`

Here to break circular dependency from prompt.ts

**Lines**: 3  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BASH_TOOL_NAME` | const | — |

---

### `UI.tsx`

**Lines**: 185  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BackgroundHint` | function | — |
| `renderToolUseMessage` | function | — |
| `renderToolUseProgressMessage` | function | — |
| `renderToolUseQueuedMessage` | function | — |
| `renderToolResultMessage` | function | — |
| `renderToolUseErrorMessage` | function | — |

---

### `utils.ts`

**Lines**: 224  ·  **Exports**: 9  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `stripEmptyLines` | function | Strips leading and trailing lines that contain only whitespace/newlines. |
| `isImageOutput` | function | Check if content is a base64 encoded image data URL |
| `parseDataUri` | function | Parse a data-URI string into its media type and base64 payload. |
| `buildImageToolResult` | function | Build an image tool_result block from shell stdout containing a data URI. |
| `resizeShellImageOutput` | function | — |
| `formatOutput` | function | — |
| `stdErrAppendShellResetMessage` | const | — |
| `resetCwdIfOutsideProject` | function | — |
| `createContentSummary` | function | Creates a human-readable summary of structured content blocks. |

---

