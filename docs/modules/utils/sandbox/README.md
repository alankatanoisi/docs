### `utils/sandbox`

Adapter layer that wraps @anthropic-ai/sandbox-runtime with Claude CLI-specific integrations.
This file provides the bridge between the external sandbox-runtime package and Claude CLI's
settings system, tool integration, and additional features.

**Path**: `utils` › `sandbox`

**Files**: 2  ·  **Exports**: 10  ·  **Lines**: 999

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`sandbox-adapter.ts`](#sandbox-adapterts) | 986 | 9 | Adapter layer that wraps @anthropic-ai/sandbox-runtime with Claude CLI-specific integrations. |
| [`sandbox-ui-utils.ts`](#sandbox-ui-utilsts) | 13 | 1 | UI utilities for sandbox violations |

### `sandbox-adapter.ts`

Adapter layer that wraps @anthropic-ai/sandbox-runtime with Claude CLI-specific integrations.
This file provides the bridge between the external sandbox-runtime package and Claude CLI's
settings system, tool integration, and additional features.

**Lines**: 986  ·  **Exports**: 9  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `resolvePathPatternForSandbox` | function | — |
| `resolveSandboxFilesystemPath` | function | — |
| `shouldAllowManagedSandboxDomainsOnly` | function | Check if only managed sandbox domains should be used. |
| `convertToSandboxRuntimeConfig` | function | — |
| `addToExcludedCommands` | function | Add a command to the excluded commands list (commands that should not be sandboxed) |
| `ISandboxManager` | interface | — |
| `SandboxManager` | const | Claude CLI sandbox manager - wraps sandbox-runtime with Claude-specific features |
| `SandboxViolationStore` | re-export | — |
| `SandboxRuntimeConfigSchema` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ISandboxManager` | interface |

---

### `sandbox-ui-utils.ts`

UI utilities for sandbox violations
These utilities are used for displaying sandbox-related information in the UI
Remove <sandbox_violations> tags from text
Used to clean up error messages for display purposes

**Lines**: 13  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `removeSandboxViolationTags` | function | Remove <sandbox_violations> tags from text |

---

