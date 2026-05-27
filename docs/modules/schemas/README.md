## `schemas`

Hook Zod schemas extracted to break import cycles.

**Path**: `schemas`

**Files**: 1  ·  **Exports**: 10  ·  **Lines**: 223

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`hooks.ts`](#hooksts) | 223 | 10 | Hook Zod schemas extracted to break import cycles. |

### `hooks.ts`

Hook Zod schemas extracted to break import cycles.

This file contains hook-related schema definitions that were originally
in src/utils/settings/types.ts. By extracting them here, we break the
circular dependency between settings/types.ts and plugins/schemas.ts.

Both files now import from this shared location instead of each other.

**Lines**: 223  ·  **Exports**: 10  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HookCommandSchema` | const | Schema for hook command (excludes function hooks - they can't be persisted) |
| `HookMatcherSchema` | const | Schema for matcher configuration with multiple hooks |
| `HooksSchema` | const | Schema for hooks configuration |
| `HookCommand` | type | — |
| `BashCommandHook` | type | — |
| `PromptHook` | type | — |
| `AgentHook` | type | — |
| `HttpHook` | type | — |
| `HookMatcher` | type | — |
| `HooksSettings` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HookCommand` | type |
| `BashCommandHook` | type |
| `PromptHook` | type |
| `AgentHook` | type |
| `HttpHook` | type |
| `HookMatcher` | type |
| `HooksSettings` | type |

---

