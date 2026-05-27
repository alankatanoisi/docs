### `skills/bundled`

Content for the claude-api bundled skill.
Each .md file is inlined as a string at build time via Bun's text loader.

**Path**: `skills` › `bundled`

**Files**: 17  ·  **Exports**: 20  ·  **Lines**: 2733

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`batch.ts`](#batchts) | 125 | 1 | — |
| [`claudeApi.ts`](#claudeApits) | 197 | 1 | — |
| [`claudeApiContent.ts`](#claudeApiContentts) | 76 | 3 | Content for the claude-api bundled skill. |
| [`claudeInChrome.ts`](#claudeInChromets) | 35 | 1 | — |
| [`debug.ts`](#debugts) | 104 | 1 | — |
| [`index.ts`](#indexts) | 80 | 1 | — |
| [`keybindings.ts`](#keybindingsts) | 340 | 1 | — |
| [`loop.ts`](#loopts) | 93 | 1 | — |
| [`loremIpsum.ts`](#loremIpsumts) | 283 | 1 | — |
| [`remember.ts`](#rememberts) | 83 | 1 | — |
| [`scheduleRemoteAgents.ts`](#scheduleRemoteAgentsts) | 448 | 1 | — |
| [`simplify.ts`](#simplifyts) | 70 | 1 | — |
| [`skillify.ts`](#skillifyts) | 198 | 1 | — |
| [`stuck.ts`](#stuckts) | 80 | 1 | — |
| [`updateConfig.ts`](#updateConfigts) | 476 | 1 | — |
| [`verify.ts`](#verifyts) | 31 | 1 | — |
| [`verifyContent.ts`](#verifyContentts) | 14 | 2 | Content for the verify bundled skill. |

### `batch.ts`

**Lines**: 125  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerBatchSkill` | function | — |

---

### `claudeApi.ts`

**Lines**: 197  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerClaudeApiSkill` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SkillContent` | type |
| `DetectedLanguage` | type |

---

### `claudeApiContent.ts`

Content for the claude-api bundled skill.
Each .md file is inlined as a string at build time via Bun's text loader.

**Lines**: 76  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SKILL_MODEL_VARS` | const | — |
| `SKILL_PROMPT` | const | — |
| `SKILL_FILES` | const | — |

---

### `claudeInChrome.ts`

**Lines**: 35  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerClaudeInChromeSkill` | function | — |

---

### `debug.ts`

**Lines**: 104  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerDebugSkill` | function | — |

---

### `index.ts`

**Lines**: 80  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initBundledSkills` | function | — |

---

### `keybindings.ts`

**Lines**: 340  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerKeybindingsSkill` | function | — |

---

### `loop.ts`

**Lines**: 93  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerLoopSkill` | function | — |

---

### `loremIpsum.ts`

**Lines**: 283  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerLoremIpsumSkill` | function | — |

---

### `remember.ts`

**Lines**: 83  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerRememberSkill` | function | — |

---

### `scheduleRemoteAgents.ts`

**Lines**: 448  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerScheduleRemoteAgentsSkill` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvironmentResource` | type |
| `ConnectorInfo` | type |

---

### `simplify.ts`

**Lines**: 70  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerSimplifySkill` | function | — |

---

### `skillify.ts`

**Lines**: 198  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerSkillifySkill` | function | — |

---

### `stuck.ts`

**Lines**: 80  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerStuckSkill` | function | — |

---

### `updateConfig.ts`

**Lines**: 476  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerUpdateConfigSkill` | function | — |

---

### `verify.ts`

**Lines**: 31  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerVerifySkill` | function | — |

---

### `verifyContent.ts`

Content for the verify bundled skill.
Each .md file is inlined as a string at build time via Bun's text loader.

**Lines**: 14  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SKILL_MD` | const | — |
| `SKILL_FILES` | const | — |

---

