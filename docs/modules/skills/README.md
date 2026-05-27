## `skills`

**Path**: `skills`

**Files**: 3  ·  **Exports**: 25  ·  **Lines**: 1353

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`bundledSkills.ts`](#bundledSkillsts) | 221 | 5 | — |
| [`loadSkillsDir.ts`](#loadSkillsDirts) | 1087 | 17 | — |
| [`mcpSkillBuilders.ts`](#mcpSkillBuildersts) | 45 | 3 | — |

### Subdirectories

- [`bundled/`](bundled/README.md) — 17 files

### `bundledSkills.ts`

**Lines**: 221  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BundledSkillDefinition` | type | Definition for a bundled skill that ships with the CLI. |
| `registerBundledSkill` | function | — |
| `getBundledSkills` | function | Get all registered bundled skills. |
| `clearBundledSkills` | function | Clear bundled skills registry (for testing). |
| `getBundledSkillExtractDir` | function | Deterministic extraction directory for a bundled skill's reference files. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BundledSkillDefinition` | type |

---

### `loadSkillsDir.ts`

**Lines**: 1087  ·  **Exports**: 17  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LoadedFrom` | type | — |
| `getSkillsPath` | function | Returns a claude config directory path for a given source. |
| `estimateSkillFrontmatterTokens` | function | Estimates token count for a skill based on frontmatter only |
| `parseSkillFrontmatterFields` | function | — |
| `createSkillCommand` | function | Creates a skill command from parsed data |
| `getSkillDirCommands` | const | — |
| `clearSkillCaches` | function | — |
| `onDynamicSkillsLoaded` | function | Register a callback to be invoked when dynamic skills are loaded. |
| `discoverSkillDirsForPaths` | function | — |
| `addSkillDirectories` | function | — |
| `getDynamicSkills` | function | Gets all dynamically discovered skills. |
| `activateConditionalSkillsForPaths` | function | — |
| `getConditionalSkillCount` | function | Gets the number of pending conditional skills (for testing/debugging). |
| `clearDynamicSkills` | function | Clears dynamic skill state (for testing). |
| `getSkillDirCommands (as getCommandDirCommands)` | re-export | — |
| `clearSkillCaches (as clearCommandCaches)` | re-export | — |
| `transformSkillFiles` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `EffortValue` | type |
| `FrontmatterData` | type |
| `FrontmatterShell` | type |
| `MarkdownFile` | type |
| `LoadedFrom` | type |
| `SkillWithPath` | type |

---

### `mcpSkillBuilders.ts`

**Lines**: 45  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MCPSkillBuilders` | type | — |
| `registerMCPSkillBuilders` | function | — |
| `getMCPSkillBuilders` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MCPSkillBuilders` | type |

---

