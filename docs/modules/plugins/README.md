## `plugins`

**Path**: `plugins`

**Files**: 1  ·  **Exports**: 7  ·  **Lines**: 160

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`builtinPlugins.ts`](#builtinPluginsts) | 160 | 7 | Built-in Plugin Registry |

### Subdirectories

- [`bundled/`](bundled/README.md) — 1 files

### `builtinPlugins.ts`

Built-in Plugin Registry

Manages built-in plugins that ship with the CLI and can be enabled/disabled
by users via the /plugin UI.

Built-in plugins differ from bundled skills (src/skills/bundled/) in that:
- They appear in the /plugin UI under a "Built-in" section
- Users can enable/disable them (persisted to user settings)
- They can provide multiple components (skills, hooks, MCP servers)

Plugin IDs use the format `{name}@builtin` to distinguish them from
marketplace plugins (`{name}@{marketplace}`).

**Lines**: 160  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BUILTIN_MARKETPLACE_NAME` | const | — |
| `registerBuiltinPlugin` | function | Register a built-in plugin. Call this from initBuiltinPlugins() at startup. |
| `isBuiltinPluginId` | function | Check if a plugin ID represents a built-in plugin (ends with @builtin). |
| `getBuiltinPluginDefinition` | function | Get a specific built-in plugin definition by name. |
| `getBuiltinPlugins` | function | Get all registered built-in plugins as LoadedPlugin objects, split into |
| `getBuiltinPluginSkillCommands` | function | Get skills from enabled built-in plugins as Command objects. |
| `clearBuiltinPlugins` | function | Clear built-in plugins registry (for testing). |

---

