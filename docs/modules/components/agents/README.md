### `components/agents`

**Path**: `components` › `agents`

**Files**: 13  ·  **Exports**: 24  ·  **Lines**: 3034

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`AgentDetail.tsx`](#AgentDetailtsx) | 220 | 1 | — |
| [`AgentEditor.tsx`](#AgentEditortsx) | 178 | 1 | — |
| [`agentFileUtils.ts`](#agentFileUtilsts) | 273 | 8 | — |
| [`AgentNavigationFooter.tsx`](#AgentNavigationFootertsx) | 26 | 1 | — |
| [`AgentsList.tsx`](#AgentsListtsx) | 440 | 1 | — |
| [`AgentsMenu.tsx`](#AgentsMenutsx) | 800 | 1 | — |
| [`ColorPicker.tsx`](#ColorPickertsx) | 112 | 1 | — |
| [`generateAgent.ts`](#generateAgentts) | 198 | 1 | — |
| [`ModelSelector.tsx`](#ModelSelectortsx) | 68 | 1 | — |
| [`ToolSelector.tsx`](#ToolSelectortsx) | 562 | 1 | — |
| [`types.ts`](#typests) | 28 | 3 | — |
| [`utils.ts`](#utilsts) | 19 | 1 | — |
| [`validateAgent.ts`](#validateAgentts) | 110 | 3 | — |

### Subdirectories

- [`new-agent-creation/`](new-agent-creation/README.md) — 1 files

### `AgentDetail.tsx`

**Lines**: 220  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentDetail` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `AgentEditor.tsx`

**Lines**: 178  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentEditor` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `EditMode` | type |
| `SaveChanges` | type |

---

### `agentFileUtils.ts`

**Lines**: 273  ·  **Exports**: 8  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatAgentAsMarkdown` | function | Formats agent data as markdown file content |
| `getNewAgentFilePath` | function | Gets the file path for a new agent based on its name |
| `getActualAgentFilePath` | function | Gets the actual file path for an agent (handles filename vs agentType mismatch) |
| `getNewRelativeAgentFilePath` | function | Gets the relative file path for a new agent based on its name |
| `getActualRelativeAgentFilePath` | function | Gets the actual relative file path for an agent (handles filename vs agentType mismatch) |
| `saveAgentToFile` | function | Saves an agent to the filesystem |
| `updateAgentFile` | function | Updates an existing agent file |
| `deleteAgentFromFile` | function | Deletes an agent file |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentDefinition` | type |

---

### `AgentNavigationFooter.tsx`

**Lines**: 26  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentNavigationFooter` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `AgentsList.tsx`

**Lines**: 440  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentsList` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `AgentsMenu.tsx`

**Lines**: 800  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentsMenu` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `ColorPicker.tsx`

**Lines**: 112  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ColorPicker` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ColorOption` | type |
| `Props` | type |

---

### `generateAgent.ts`

**Lines**: 198  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateAgent` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `GeneratedAgent` | type |

---

### `ModelSelector.tsx`

**Lines**: 68  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelSelector` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelSelectorProps` | interface |

---

### `ToolSelector.tsx`

**Lines**: 562  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ToolSelector` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `ToolBucket` | type |
| `ToolBuckets` | type |

---

### `types.ts`

**Lines**: 28  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AGENT_PATHS` | const | — |
| `ModeState` | type | — |
| `AgentValidationResult` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WithPreviousMode` | type |
| `WithAgent` | type |
| `ModeState` | type |
| `AgentValidationResult` | type |

---

### `utils.ts`

**Lines**: 19  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getAgentSourceDisplayName` | function | — |

---

### `validateAgent.ts`

**Lines**: 110  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AgentValidationResult` | type | — |
| `validateAgentType` | function | — |
| `validateAgent` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentValidationResult` | type |

---

