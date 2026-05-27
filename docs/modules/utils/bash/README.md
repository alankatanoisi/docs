### `utils/bash`

Heredoc extraction and restoration utilities.

**Path**: `utils` › `bash`

**Files**: 15  ·  **Exports**: 71  ·  **Lines**: 12108

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`ast.ts`](#astts) | 2680 | 8 | AST-based bash command analysis using tree-sitter. |
| [`bashParser.ts`](#bashParserts) | 4437 | 4 | Pure-TypeScript bash parser producing tree-sitter-bash-compatible ASTs. |
| [`bashPipeCommand.ts`](#bashPipeCommandts) | 295 | 1 | — |
| [`commands.ts`](#commandsts) | 1340 | 8 | — |
| [`heredoc.ts`](#heredocts) | 734 | 5 | Heredoc extraction and restoration utilities. |
| [`ParsedCommand.ts`](#ParsedCommandts) | 319 | 5 | — |
| [`parser.ts`](#parserts) | 231 | 7 | — |
| [`prefix.ts`](#prefixts) | 205 | 2 | — |
| [`registry.ts`](#registryts) | 54 | 5 | — |
| [`shellCompletion.ts`](#shellCompletionts) | 260 | 2 | — |
| [`shellPrefix.ts`](#shellPrefixts) | 29 | 1 | — |
| [`shellQuote.ts`](#shellQuotets) | 305 | 7 | Safe wrappers for shell-quote library functions that handle errors gracefully |
| [`shellQuoting.ts`](#shellQuotingts) | 129 | 4 | — |
| [`ShellSnapshot.ts`](#ShellSnapshotts) | 583 | 3 | — |
| [`treeSitterAnalysis.ts`](#treeSitterAnalysists) | 507 | 9 | Tree-sitter AST analysis utilities for bash command security validation. |

### Subdirectories

- [`specs/`](specs/README.md) — 8 files

### `ast.ts`

AST-based bash command analysis using tree-sitter.

This module replaces the shell-quote + hand-rolled char-walker approach in
bashSecurity.ts / commands.ts. Instead of detecting parser differentials
one-by-one, we parse with tree-sitter-bash and walk the tree with an
EXPLICIT allowlist of node types. Any node type not in the allowlist causes
the entire command to be classified as 'too-complex', which means it goes
through the normal permission prompt flow.

The key design property is FAIL-CLOSED: we never interpret structure we
don't understand. If tree-sitter produces a node we haven't explicitly
allowlisted, we refuse to extract argv and the caller must ask the user.

This is NOT a sandbox. It does not prevent dangerous commands from running.
It answers exactly one question: "Can we produce a trustworthy argv[] for
each simple command in this string?" If yes, downstream code can match
argv[0] against permission rules and flag allowlists. If no, ask the user.

**Lines**: 2680  ·  **Exports**: 8  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Redirect` | type | — |
| `SimpleCommand` | type | — |
| `ParseForSecurityResult` | type | Original source span for this command (for UI display) |
| `nodeTypeId` | function | — |
| `parseForSecurity` | function | — |
| `parseForSecurityFromAst` | function | — |
| `SemanticCheckResult` | type | — |
| `checkSemantics` | function | Post-argv semantic checks. Run after parseForSecurity returns 'simple' to |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Redirect` | type |
| `SimpleCommand` | type |
| `ParseForSecurityResult` | type |
| `SemanticCheckResult` | type |

---

### `bashParser.ts`

Pure-TypeScript bash parser producing tree-sitter-bash-compatible ASTs.

Downstream code in parser.ts, ast.ts, prefix.ts, ParsedCommand.ts walks this
by field name. startIndex/endIndex are UTF-8 BYTE offsets (not JS string
indices).

Grammar reference: tree-sitter-bash. Validated against a 3449-input golden
corpus generated from the WASM parser.

**Lines**: 4437  ·  **Exports**: 4  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TsNode` | type | — |
| `ensureParserInitialized` | function | No-op: pure-TS parser needs no async init. Kept for API compatibility. |
| `getParserModule` | function | Always succeeds — pure-TS needs no init. |
| `SHELL_KEYWORDS` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TsNode` | type |
| `ParserModule` | type |
| `TokenType` | type |
| `Token` | type |
| `Lexer` | type |
| `HeredocPending` | type |
| `ParseState` | type |
| `LexSave` | type |
| `ArithMode` | type |

---

### `bashPipeCommand.ts`

**Lines**: 295  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `rearrangePipeCommand` | function | Rearranges a command with pipes to place stdin redirect after the first command. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParseEntry` | type |

---

### `commands.ts`

**Lines**: 1340  ·  **Exports**: 8  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `splitCommandWithOperators` | function | — |
| `filterControlOperators` | function | — |
| `splitCommand_DEPRECATED` | function | — |
| `isHelpCommand` | function | — |
| `getCommandSubcommandPrefix` | const | — |
| `clearCommandPrefixCaches` | function | Clear both command prefix caches. Called on /clear to release memory. |
| `isUnsafeCompoundCommand_DEPRECATED` | function | @deprecated Legacy regex/shell-quote path. Only used when tree-sitter is |
| `extractOutputRedirections` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CommandPrefixResult` | type |
| `CommandSubcommandPrefixResult` | type |

---

### `heredoc.ts`

Heredoc extraction and restoration utilities.

The shell-quote library parses `<<` as two separate `<` redirect operators,
which breaks command splitting for heredoc syntax. This module provides
utilities to extract heredocs before parsing and restore them after.

Supported heredoc variations:
- <<WORD      - basic heredoc
- <<'WORD'    - single-quoted delimiter (no variable expansion in content)
- <<"WORD"    - double-quoted delimiter (with variable expansion)
- <<-WORD     - dash prefix (strips leading tabs from content)
- <<-'WORD'   - combined dash and quoted delimiter

Known limitations:
- Heredocs inside backtick command substitution may not be extracted
- Very complex multi-heredoc scenarios may not be extracted

When extraction fails, the command passes through unchanged. This is safe
because the unextracted heredoc will either cause shell-quote parsing to fail
(falling back to treating the whole command as one unit) or require manual
approval for each apparent subcommand.

@module

**Lines**: 734  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HeredocInfo` | type | — |
| `HeredocExtractionResult` | type | End position of heredoc content including closing delimiter (exclusive) |
| `extractHeredocs` | function | — |
| `restoreHeredocs` | function | — |
| `containsHeredoc` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HeredocInfo` | type |
| `HeredocExtractionResult` | type |

---

### `ParsedCommand.ts`

**Lines**: 319  ·  **Exports**: 5  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OutputRedirection` | type | — |
| `IParsedCommand` | interface | Interface for parsed command implementations. |
| `RegexParsedCommand_DEPRECATED` | class | — |
| `buildParsedCommandFromRoot` | function | Build a TreeSitterParsedCommand from a pre-parsed AST root. Lets callers |
| `ParsedCommand` | const | ParsedCommand provides methods for working with shell commands. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TreeSitterAnalysis` | type |
| `OutputRedirection` | type |
| `IParsedCommand` | interface |
| `RedirectionNode` | type |

---

### `parser.ts`

**Lines**: 231  ·  **Exports**: 7  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Node` | type | — |
| `ParsedCommandData` | interface | — |
| `ensureInitialized` | function | Awaits WASM init (Parser.init + Language.load). Must be called before |
| `parseCommand` | function | — |
| `PARSE_ABORTED` | const | — |
| `parseCommandRaw` | function | — |
| `extractCommandArguments` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TsNode` | type |
| `Node` | type |
| `ParsedCommandData` | interface |

---

### `prefix.ts`

**Lines**: 205  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getCommandPrefixStatic` | function | — |
| `getCompoundCommandPrefixesStatic` | function | — |

---

### `registry.ts`

**Lines**: 54  ·  **Exports**: 5  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CommandSpec` | type | — |
| `Argument` | type | — |
| `Option` | type | — |
| `loadFigSpec` | function | — |
| `getCommandSpec` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CommandSpec` | type |
| `Argument` | type |
| `Option` | type |

---

### `shellCompletion.ts`

**Lines**: 260  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ShellCompletionType` | type | — |
| `getShellCompletions` | function | Get shell completions for the given input |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParseEntry` | type |
| `ShellCompletionType` | type |
| `InputContext` | type |

---

### `shellPrefix.ts`

**Lines**: 29  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatShellPrefixCommand` | function | — |

---

### `shellQuote.ts`

Safe wrappers for shell-quote library functions that handle errors gracefully
These are drop-in replacements for the original functions

**Lines**: 305  ·  **Exports**: 7  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ShellParseResult` | type | — |
| `ShellQuoteResult` | type | — |
| `tryParseShellCommand` | function | — |
| `tryQuoteShellArgs` | function | — |
| `hasMalformedTokens` | function | — |
| `hasShellQuoteSingleQuoteBug` | function | — |
| `quote` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParseEntry` | type |
| `ShellParseResult` | type |
| `ShellQuoteResult` | type |

---

### `shellQuoting.ts`

**Lines**: 129  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `quoteShellCommand` | function | — |
| `hasStdinRedirect` | function | Detects if a command already has a stdin redirect |
| `shouldAddStdinRedirect` | function | Checks if stdin redirect should be added to a command |
| `rewriteWindowsNullRedirect` | function | — |

---

### `ShellSnapshot.ts`

**Lines**: 583  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createRipgrepShellIntegration` | function | Creates ripgrep shell integration (alias or function) |
| `createFindGrepShellIntegration` | function | — |
| `createAndSaveSnapshot` | const | — |

---

### `treeSitterAnalysis.ts`

Tree-sitter AST analysis utilities for bash command security validation.

These functions extract security-relevant information from tree-sitter
parse trees, providing more accurate analysis than regex/shell-quote
parsing. Each function takes a root node and command string, and returns
structured data that can be used by security validators.

The native NAPI parser returns plain JS objects — no cleanup needed.

**Lines**: 507  ·  **Exports**: 9  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `QuoteContext` | type | — |
| `CompoundStructure` | type | Like fullyUnquoted but preserves quote characters (', ") |
| `DangerousPatterns` | type | Individual command segments split by compound operators |
| `TreeSitterAnalysis` | type | Has comment |
| `extractQuoteContext` | function | — |
| `extractCompoundStructure` | function | Extract compound command structure from the AST. |
| `hasActualOperatorNodes` | function | — |
| `extractDangerousPatterns` | function | Extract dangerous pattern information from the AST. |
| `analyzeCommand` | function | Perform complete tree-sitter analysis of a command. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TreeSitterNode` | type |
| `QuoteContext` | type |
| `CompoundStructure` | type |
| `DangerousPatterns` | type |
| `TreeSitterAnalysis` | type |
| `QuoteSpans` | type |

---

