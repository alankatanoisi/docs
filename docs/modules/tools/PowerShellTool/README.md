### `tools/PowerShellTool`

Command semantics configuration for interpreting exit codes in PowerShell.

**Path**: `tools` › `PowerShellTool`

**Files**: 14  ·  **Exports**: 44  ·  **Lines**: 8973

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`clmTypes.ts`](#clmTypests) | 212 | 3 | PowerShell Constrained Language Mode allowed types. |
| [`commandSemantics.ts`](#commandSemanticsts) | 143 | 2 | Command semantics configuration for interpreting exit codes in PowerShell. |
| [`commonParameters.ts`](#commonParametersts) | 31 | 3 | PowerShell Common Parameters (available on all cmdlets via [CmdletBinding()]). |
| [`destructiveCommandWarning.ts`](#destructiveCommandWarningts) | 110 | 1 | Detects potentially destructive PowerShell commands and returns a warning |
| [`gitSafety.ts`](#gitSafetyts) | 177 | 2 | Git can be weaponized for sandbox escape via two vectors: |
| [`modeValidation.ts`](#modeValidationts) | 405 | 2 | PowerShell permission mode validation. |
| [`pathValidation.ts`](#pathValidationts) | 2050 | 3 | PowerShell-specific path validation for command arguments. |
| [`powershellPermissions.ts`](#powershellPermissionsts) | 1649 | 4 | PowerShell-specific permission checking, adapted from bashPermissions.ts |
| [`powershellSecurity.ts`](#powershellSecurityts) | 1091 | 1 | PowerShell-specific security analysis for command validation. |
| [`PowerShellTool.tsx`](#PowerShellTooltsx) | 1001 | 4 | — |
| [`prompt.ts`](#promptts) | 146 | 3 | — |
| [`readOnlyValidation.ts`](#readOnlyValidationts) | 1824 | 10 | PowerShell read-only command validation. |
| [`toolName.ts`](#toolNamets) | 3 | 1 | Here to break circular dependency from prompt.ts |
| [`UI.tsx`](#UItsx) | 131 | 5 | — |

### `clmTypes.ts`

PowerShell Constrained Language Mode allowed types.

Microsoft's CLM restricts .NET type usage to this allowlist when PS runs
under AppLocker/WDAC system lockdown. Any type NOT in this set is considered
unsafe for untrusted code execution.

We invert this: type literals not in this set → ask. One canonical check
replaces enumerating individual dangerous types (named pipes, reflection,
process spawning, P/Invoke marshaling, etc.). Microsoft maintains the list.

Source: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_language_modes

Normalization: entries stored lowercase, short AND full names where both
exist (PS resolves type accelerators like [int] → System.Int32 at runtime;
we match against what the AST emits, which is the literal text).

**Lines**: 212  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CLM_ALLOWED_TYPES` | const | — |
| `normalizeTypeName` | function | Normalize a type name from AST TypeName.FullName or TypeName.Name. |
| `isClmAllowedType` | function | True if typeName (from AST) is in Microsoft's CLM allowlist. |

---

### `commandSemantics.ts`

Command semantics configuration for interpreting exit codes in PowerShell.

PowerShell-native cmdlets do NOT need exit-code semantics:
  - Select-String (grep equivalent) exits 0 on no-match (returns $null)
  - Compare-Object (diff equivalent) exits 0 regardless
  - Test-Path exits 0 regardless (returns bool via pipeline)
Native cmdlets signal failure via terminating errors ($?), not exit codes.

However, EXTERNAL executables invoked from PowerShell DO set $LASTEXITCODE,
and many use non-zero codes to convey information rather than failure:
  - grep.exe / rg.exe (Git for Windows, scoop, etc.): 1 = no match
  - findstr.exe (Windows native): 1 = no match
  - robocopy.exe (Windows native): 0-7 = success, 8+ = error (notorious!)

Without this module, PowerShellTool throws ShellError on any non-zero exit,
so `robocopy` reporting "files copied successfully" (exit 1) shows as an error.

**Lines**: 143  ·  **Exports**: 2  ·  **Types**: 1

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

### `commonParameters.ts`

PowerShell Common Parameters (available on all cmdlets via [CmdletBinding()]).
Source: about_CommonParameters (PowerShell docs) + Get-Command output.

Shared between pathValidation.ts (merges into per-cmdlet known-param sets)
and readOnlyValidation.ts (merges into safeFlags check). Split out to break
what would otherwise be an import cycle between those two files.

Stored lowercase with leading dash — callers `.toLowerCase()` their input.

**Lines**: 31  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `COMMON_SWITCHES` | const | — |
| `COMMON_VALUE_PARAMS` | const | — |
| `COMMON_PARAMETERS` | const | — |

---

### `destructiveCommandWarning.ts`

Detects potentially destructive PowerShell commands and returns a warning
string for display in the permission dialog. This is purely informational
-- it doesn't affect permission logic or auto-approval.

**Lines**: 110  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getDestructiveCommandWarning` | function | Checks if a PowerShell command matches known destructive patterns. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DestructivePattern` | type |

---

### `gitSafety.ts`

Git can be weaponized for sandbox escape via two vectors:
1. Bare-repo attack: if cwd contains HEAD + objects/ + refs/ but no valid
   .git/HEAD, Git treats cwd as a bare repository and runs hooks from cwd.
2. Git-internal write + git: a compound command creates HEAD/objects/refs/
   hooks/ then runs git — the git subcommand executes the freshly-created
   malicious hooks.

**Lines**: 177  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isGitInternalPathPS` | function | True if arg (raw PS arg text) resolves to a git-internal path in cwd. |
| `isDotGitPathPS` | function | True if arg resolves to a path inside .git/ (standard-repo metadata dir). |

---

### `modeValidation.ts`

PowerShell permission mode validation.

Checks if commands should be auto-allowed based on the current permission mode.
In acceptEdits mode, filesystem-modifying PowerShell cmdlets are auto-allowed.
Follows the same patterns as BashTool/modeValidation.ts.

**Lines**: 405  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isSymlinkCreatingCommand` | function | — |
| `checkPermissionMode` | function | — |

---

### `pathValidation.ts`

PowerShell-specific path validation for command arguments.

Extracts file paths from PowerShell commands using the AST parser
and validates they stay within allowed project directories.
Follows the same patterns as BashTool/pathValidation.ts.

**Lines**: 2050  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isDangerousRemovalRawPath` | function | — |
| `dangerousRemovalDeny` | function | — |
| `checkPathConstraints` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileOperationType` | type |
| `PathCheckResult` | type |
| `ResolvedPathCheckResult` | type |
| `CmdletPathConfig` | type |

---

### `powershellPermissions.ts`

PowerShell-specific permission checking, adapted from bashPermissions.ts
for case-insensitive cmdlet matching.

**Lines**: 1649  ·  **Exports**: 4  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `powershellPermissionRule` | function | Parse a permission rule string into a structured rule object. |
| `powershellToolCheckExactMatchPermission` | function | Check if the command is an exact match for a permission rule. |
| `powershellToolCheckPermission` | function | Check permission for a PowerShell command including prefix matches. |
| `powershellToolHasPermission` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ShellPermissionRule` | type |
| `ParsedCommandElement` | type |
| `ParsedPowerShellCommand` | type |
| `PowerShellInput` | type |
| `SubCommandInfo` | type |

---

### `powershellSecurity.ts`

PowerShell-specific security analysis for command validation.

Detects dangerous patterns: code injection, download cradles, privilege
escalation, dynamic command names, COM objects, etc.

All checks are AST-based. If parsing failed (valid=false), none of the
individual checks match and powershellCommandIsSafe returns 'ask'.

**Lines**: 1091  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `powershellCommandIsSafe` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PowerShellSecurityResult` | type |

---

### `PowerShellTool.tsx`

**Lines**: 1001  ·  **Exports**: 4  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `detectBlockedSleepPattern` | function | — |
| `PowerShellToolInput` | type | — |
| `Out` | type | — |
| `PowerShellTool` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InputSchema` | type |
| `PowerShellToolInput` | type |
| `OutputSchema` | type |
| `Out` | type |

---

### `prompt.ts`

**Lines**: 146  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getDefaultTimeoutMs` | function | — |
| `getMaxTimeoutMs` | function | — |
| `getPrompt` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PowerShellEdition` | type |

---

### `readOnlyValidation.ts`

PowerShell read-only command validation.

Cmdlets are case-insensitive; all matching is done in lowercase.

**Lines**: 1824  ·  **Exports**: 10  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `argLeaksValue` | function | — |
| `CMDLET_ALLOWLIST` | const | — |
| `resolveToCanonical` | function | — |
| `isCwdChangingCmdlet` | function | — |
| `isSafeOutputCommand` | function | Checks if a command name (after alias resolution) is a safe output cmdlet. |
| `isAllowlistedPipelineTail` | function | — |
| `isProvablySafeStatement` | function | — |
| `hasSyncSecurityConcerns` | function | — |
| `isReadOnlyCommand` | function | — |
| `isAllowlistedCommand` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParsedStatement` | type |
| `CommandConfig` | type |

---

### `toolName.ts`

Here to break circular dependency from prompt.ts

**Lines**: 3  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `POWERSHELL_TOOL_NAME` | const | — |

---

### `UI.tsx`

**Lines**: 131  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToolUseMessage` | function | — |
| `renderToolUseProgressMessage` | function | — |
| `renderToolUseQueuedMessage` | function | — |
| `renderToolResultMessage` | function | — |
| `renderToolUseErrorMessage` | function | — |

---

