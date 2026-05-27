### `utils/powershell`

PowerShell static command prefix extraction.

**Path**: `utils` › `powershell`

**Files**: 3  ·  **Exports**: 45  ·  **Lines**: 2308

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`dangerousCmdlets.ts`](#dangerousCmdletsts) | 186 | 8 | Shared constants for PowerShell cmdlets that execute arbitrary code. |
| [`parser.ts`](#parserts) | 1805 | 35 | — |
| [`staticPrefix.ts`](#staticPrefixts) | 317 | 2 | PowerShell static command prefix extraction. |

### `dangerousCmdlets.ts`

Shared constants for PowerShell cmdlets that execute arbitrary code.

These lists are consumed by both the permission-engine validators
(powershellSecurity.ts) and the UI suggestion gate (staticPrefix.ts).
Keeping them here avoids duplicating the lists and prevents sync drift
— add a cmdlet once, both consumers pick it up.

**Lines**: 186  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FILEPATH_EXECUTION_CMDLETS` | const | Cmdlets that accept a -FilePath (or positional path) and execute the |
| `DANGEROUS_SCRIPT_BLOCK_CMDLETS` | const | Cmdlets where a scriptblock argument executes arbitrary code (not just |
| `MODULE_LOADING_CMDLETS` | const | Cmdlets that load and execute module/script code. `.psm1` files run |
| `NETWORK_CMDLETS` | const | Network cmdlets — wildcard rules for these enable exfil/download without |
| `ALIAS_HIJACK_CMDLETS` | const | Alias/variable mutation cmdlets — Set-Alias rebinds command resolution, |
| `WMI_CIM_CMDLETS` | const | — |
| `ARG_GATED_CMDLETS` | const | — |
| `NEVER_SUGGEST` | const | — |

---

### `parser.ts`

**Lines**: 1805  ·  **Exports**: 35  ·  **Types**: 16

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CommandElementChild` | type | — |
| `ParsedCommandElement` | type | A command invocation within a pipeline segment. |
| `ParsedPowerShellCommand` | type | The complete parsed result from the PowerShell AST parser. |
| `RawCommandElement` | type | — |
| `RawRedirection` | type | — |
| `RawPipelineElement` | type | — |
| `RawStatement` | type | — |
| `PARSE_SCRIPT_BODY` | const | — |
| `WINDOWS_MAX_COMMAND_LENGTH` | const | — |
| `MAX_COMMAND_LENGTH` | const | — |
| `mapStatementType` | function | Map raw .NET AST type name to our StatementType union |
| `mapElementType` | function | Map raw .NET AST type name to our CommandElementType union |
| `classifyCommandName` | function | Classify command name as cmdlet, application, or unknown |
| `stripModulePrefix` | function | Strip module prefix from command name (e.g. "Microsoft.PowerShell.Utility\\Invoke-Expression" -> "In |
| `transformCommandAst` | function | Transform a raw CommandAst pipeline element into ParsedCommandElement |
| `transformExpressionElement` | function | Transform a non-CommandAst pipeline element into ParsedCommandElement |
| `transformRedirection` | function | Map raw redirection to ParsedRedirection |
| `transformStatement` | function | Transform a raw statement into ParsedStatement |
| `COMMON_ALIASES` | const | — |
| `getAllCommandNames` | function | Get all command names across all statements, pipeline segments, and nested commands. |
| `getAllCommands` | function | Get all pipeline segments as flat list of commands. |
| `getAllRedirections` | function | Get all redirections across all statements. |
| `getVariablesByScope` | function | Get all variables, optionally filtered by scope (e.g., 'env'). |
| `hasCommandNamed` | function | Check if any command in the parsed result matches a given name (case-insensitive). |
| `hasDirectoryChange` | function | Check if the command contains any directory-changing commands. |
| `isSingleCommand` | function | Check if the command is a single simple command (no pipes, no semicolons, no operators). |
| `commandHasArg` | function | Check if a specific command has a given argument/flag (case-insensitive). |
| `PS_TOKENIZER_DASH_CHARS` | const | — |
| `isPowerShellParameter` | function | — |
| `commandHasArgAbbreviation` | function | — |
| `getPipelineSegments` | function | Split a parsed command into its pipeline segments for per-segment permission checking. |
| `isNullRedirectionTarget` | function | — |
| `getFileRedirections` | function | Get output redirections (file redirections, not merging redirections). |
| `deriveSecurityFlags` | function | — |
| `parsePowerShellCommandCached (as parsePowerShellCommand)` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PipelineElementType` | type |
| `CommandElementType` | type |
| `CommandElementChild` | type |
| `StatementType` | type |
| `ParsedCommandElement` | type |
| `ParsedRedirection` | type |
| `ParsedStatement` | type |
| `ParsedVariable` | type |
| `ParseError` | type |
| `ParsedPowerShellCommand` | type |
| `RawCommandElement` | type |
| `RawRedirection` | type |
| `RawPipelineElement` | type |
| `RawStatement` | type |
| `RawParsedOutput` | type |
| `SecurityFlags` | type |

---

### `staticPrefix.ts`

PowerShell static command prefix extraction.

Mirrors bash's getCommandPrefixStatic / getCompoundCommandPrefixesStatic
(src/utils/bash/prefix.ts) but uses the PowerShell AST parser instead of
tree-sitter. The AST gives us cmd.name and cmd.args already split; for
external commands we feed those into the same fig-spec walker bash uses
(src/utils/shell/specPrefix.ts) — git/npm/kubectl CLIs are shell-agnostic.

Feeds the "Yes, and don't ask again for: ___" editable input in the
permission dialog — static extractor provides a best-guess prefix, user
edits it down if needed.

**Lines**: 317  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getCommandPrefixStatic` | function | — |
| `getCompoundCommandPrefixesStatic` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParsedCommandElement` | type |

---

