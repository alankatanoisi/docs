### `utils/shell`

Shared command validation maps for shell tools (BashTool, PowerShellTool, etc.).

**Path**: `utils` › `shell`

**Files**: 10  ·  **Exports**: 37  ·  **Lines**: 3079

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`bashProvider.ts`](#bashProviderts) | 256 | 1 | — |
| [`outputLimits.ts`](#outputLimitsts) | 15 | 3 | — |
| [`powershellDetection.ts`](#powershellDetectionts) | 108 | 5 | — |
| [`powershellProvider.ts`](#powershellProviderts) | 124 | 2 | — |
| [`prefix.ts`](#prefixts) | 368 | 5 | Shared command prefix extraction using Haiku LLM |
| [`readOnlyCommandValidation.ts`](#readOnlyCommandValidationts) | 1894 | 12 | Shared command validation maps for shell tools (BashTool, PowerShellTool, etc.). |
| [`resolveDefaultShell.ts`](#resolveDefaultShellts) | 15 | 1 | — |
| [`shellProvider.ts`](#shellProviderts) | 34 | 4 | — |
| [`shellToolUtils.ts`](#shellToolUtilsts) | 23 | 2 | — |
| [`specPrefix.ts`](#specPrefixts) | 242 | 2 | Fig-spec-driven command prefix extraction. |

### `bashProvider.ts`

**Lines**: 256  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createBashShellProvider` | function | — |

---

### `outputLimits.ts`

**Lines**: 15  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BASH_MAX_OUTPUT_UPPER_LIMIT` | const | — |
| `BASH_MAX_OUTPUT_DEFAULT` | const | — |
| `getMaxOutputLength` | function | — |

---

### `powershellDetection.ts`

**Lines**: 108  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `findPowerShell` | function | — |
| `getCachedPowerShellPath` | function | Gets the cached PowerShell path. Returns a memoized promise that |
| `PowerShellEdition` | type | — |
| `getPowerShellEdition` | function | — |
| `resetPowerShellCache` | function | Resets the cached PowerShell path. Only for testing. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PowerShellEdition` | type |

---

### `powershellProvider.ts`

**Lines**: 124  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildPowerShellArgs` | function | PowerShell invocation flags + command. Shared by the provider's getSpawnArgs |
| `createPowerShellProvider` | function | — |

---

### `prefix.ts`

Shared command prefix extraction using Haiku LLM

This module provides a factory for creating command prefix extractors
that can be used by different shell tools. The core logic
(Haiku query, response validation) is shared, while tool-specific
aspects (examples, pre-checks) are configurable.

**Lines**: 368  ·  **Exports**: 5  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CommandPrefixResult` | type | Result of command prefix extraction |
| `CommandSubcommandPrefixResult` | type | Result including subcommand prefixes for compound commands |
| `PrefixExtractorConfig` | type | Configuration for creating a command prefix extractor |
| `createCommandPrefixExtractor` | function | — |
| `createSubcommandPrefixExtractor` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `CommandPrefixResult` | type |
| `CommandSubcommandPrefixResult` | type |
| `PrefixExtractorConfig` | type |

---

### `readOnlyCommandValidation.ts`

Shared command validation maps for shell tools (BashTool, PowerShellTool, etc.).

Exports complete command configuration maps that any shell tool can import:
- GIT_READ_ONLY_COMMANDS: all git subcommands with safe flags and callbacks
- GH_READ_ONLY_COMMANDS: ant-only gh CLI commands (network-dependent)
- EXTERNAL_READONLY_COMMANDS: cross-shell commands that work in both bash and PowerShell
- containsVulnerableUncPath: UNC path detection for credential leak prevention
- outputLimits are in outputLimits.ts

**Lines**: 1894  ·  **Exports**: 12  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FlagArgType` | type | — |
| `ExternalCommandConfig` | type | — |
| `GIT_READ_ONLY_COMMANDS` | const | — |
| `GH_READ_ONLY_COMMANDS` | const | — |
| `DOCKER_READ_ONLY_COMMANDS` | const | — |
| `RIPGREP_READ_ONLY_COMMANDS` | const | — |
| `PYRIGHT_READ_ONLY_COMMANDS` | const | — |
| `EXTERNAL_READONLY_COMMANDS` | const | — |
| `containsVulnerableUncPath` | function | — |
| `FLAG_PATTERN` | const | — |
| `validateFlagArgument` | function | Validates flag arguments based on their expected type |
| `validateFlags` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FlagArgType` | type |
| `ExternalCommandConfig` | type |

---

### `resolveDefaultShell.ts`

**Lines**: 15  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `resolveDefaultShell` | function | — |

---

### `shellProvider.ts`

**Lines**: 34  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SHELL_TYPES` | const | — |
| `ShellType` | type | — |
| `DEFAULT_HOOK_SHELL` | const | — |
| `ShellProvider` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ShellType` | type |
| `ShellProvider` | type |

---

### `shellToolUtils.ts`

**Lines**: 23  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SHELL_TOOL_NAMES` | const | — |
| `isPowerShellToolEnabled` | function | — |

---

### `specPrefix.ts`

Fig-spec-driven command prefix extraction.

Given a command name + args array + its @withfig/autocomplete spec, walks
the spec to find how deep into the args a meaningful prefix extends.
`git -C /repo status --short` → `git status` (spec says -C takes a value,
skip it, find `status` as a known subcommand).

Pure over (string, string[], CommandSpec) — no parser dependency. Extracted
from src/utils/bash/prefix.ts so PowerShell's extractor can reuse it;
external CLIs (git, npm, kubectl) are shell-agnostic.

**Lines**: 242  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEPTH_RULES` | const | — |
| `buildPrefix` | function | — |

---

