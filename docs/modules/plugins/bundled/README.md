### `plugins/bundled`

Built-in Plugin Initialization

**Path**: `plugins` › `bundled`

**Files**: 1  ·  **Exports**: 1  ·  **Lines**: 24

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`index.ts`](#indexts) | 24 | 1 | Built-in Plugin Initialization |

### `index.ts`

Built-in Plugin Initialization

Initializes built-in plugins that ship with the CLI and appear in the
/plugin UI for users to enable/disable.

Not all bundled features should be built-in plugins — use this for
features that users should be able to explicitly enable/disable. For
features with complex setup or automatic-enabling logic (e.g.
claude-in-chrome), use src/skills/bundled/ instead.

To add a new built-in plugin:
1. Import registerBuiltinPlugin from '../builtinPlugins.js'
2. Call registerBuiltinPlugin() with the plugin definition here
Initialize built-in plugins. Called during CLI startup.

**Lines**: 24  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initBuiltinPlugins` | function | Initialize built-in plugins. Called during CLI startup. |

---

