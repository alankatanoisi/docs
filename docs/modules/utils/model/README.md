### `utils/model`

Ensure that any model codenames introduced here are also added to
scripts/excluded-strings.txt to avoid leaking them. Wrap any codename string
literals with process.env.USER_TYPE === 'ant' for Bun to remove the codenames
during dead code elimination

**Path**: `utils` › `model`

**Files**: 16  ·  **Exports**: 100  ·  **Lines**: 2726

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`agent.ts`](#agentts) | 158 | 7 | — |
| [`aliases.ts`](#aliasests) | 26 | 5 | — |
| [`antModels.ts`](#antModelsts) | 65 | 6 | — |
| [`bedrock.ts`](#bedrockts) | 266 | 9 | — |
| [`check1mAccess.ts`](#check1mAccessts) | 73 | 2 | — |
| [`configs.ts`](#configsts) | 119 | 17 | — |
| [`contextWindowUpgradeCheck.ts`](#contextWindowUpgradeCheckts) | 48 | 1 | — |
| [`deprecation.ts`](#deprecationts) | 102 | 1 | Model deprecation utilities |
| [`model.ts`](#modelts) | 619 | 30 | Ensure that any model codenames introduced here are also added to |
| [`modelAllowlist.ts`](#modelAllowlistts) | 171 | 1 | — |
| [`modelCapabilities.ts`](#modelCapabilitiests) | 119 | 3 | — |
| [`modelOptions.ts`](#modelOptionsts) | 541 | 7 | — |
| [`modelStrings.ts`](#modelStringsts) | 167 | 4 | — |
| [`modelSupportOverrides.ts`](#modelSupportOverridests) | 51 | 2 | — |
| [`providers.ts`](#providersts) | 41 | 4 | — |
| [`validateModel.ts`](#validateModelts) | 160 | 1 | — |

### `agent.ts`

**Lines**: 158  ·  **Exports**: 7  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AGENT_MODEL_OPTIONS` | const | — |
| `AgentModelAlias` | type | — |
| `AgentModelOption` | type | — |
| `getDefaultSubagentModel` | function | Get the default subagent model. Returns 'inherit' so subagents inherit |
| `getAgentModel` | function | — |
| `getAgentModelDisplay` | function | — |
| `getAgentModelOptions` | function | Get available model options for agents |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentModelAlias` | type |
| `AgentModelOption` | type |

---

### `aliases.ts`

**Lines**: 26  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MODEL_ALIASES` | const | — |
| `ModelAlias` | type | — |
| `isModelAlias` | function | — |
| `MODEL_FAMILY_ALIASES` | const | Bare model family aliases that act as wildcards in the availableModels allowlist. |
| `isModelFamilyAlias` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelAlias` | type |

---

### `antModels.ts`

**Lines**: 65  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AntModel` | type | — |
| `AntModelSwitchCalloutConfig` | type | Model defaults to adaptive thinking and rejects `thinking: { type: 'disabled' }`. |
| `AntModelOverrideConfig` | type | — |
| `getAntModelOverrideConfig` | function | — |
| `getAntModels` | function | — |
| `resolveAntModel` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AntModel` | type |
| `AntModelSwitchCalloutConfig` | type |
| `AntModelOverrideConfig` | type |

---

### `bedrock.ts`

**Lines**: 266  ·  **Exports**: 9  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getBedrockInferenceProfiles` | const | — |
| `findFirstMatch` | function | — |
| `createBedrockRuntimeClient` | function | — |
| `getInferenceProfileBackingModel` | const | — |
| `isFoundationModel` | function | Check if a model ID is a foundation model (e.g., "anthropic.claude-sonnet-4-5-20250929-v1:0") |
| `extractModelIdFromArn` | function | — |
| `BedrockRegionPrefix` | type | — |
| `getBedrockRegionPrefix` | function | — |
| `applyBedrockRegionPrefix` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BedrockRegionPrefix` | type |

---

### `check1mAccess.ts`

**Lines**: 73  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkOpus1mAccess` | function | — |
| `checkSonnet1mAccess` | function | — |

---

### `configs.ts`

**Lines**: 119  ·  **Exports**: 17  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelConfig` | type | — |
| `CLAUDE_3_7_SONNET_CONFIG` | const | — |
| `CLAUDE_3_5_V2_SONNET_CONFIG` | const | — |
| `CLAUDE_3_5_HAIKU_CONFIG` | const | — |
| `CLAUDE_HAIKU_4_5_CONFIG` | const | — |
| `CLAUDE_SONNET_4_CONFIG` | const | — |
| `CLAUDE_SONNET_4_5_CONFIG` | const | — |
| `CLAUDE_OPUS_4_CONFIG` | const | — |
| `CLAUDE_OPUS_4_1_CONFIG` | const | — |
| `CLAUDE_OPUS_4_5_CONFIG` | const | — |
| `CLAUDE_OPUS_4_6_CONFIG` | const | — |
| `CLAUDE_SONNET_4_6_CONFIG` | const | — |
| `ALL_MODEL_CONFIGS` | const | — |
| `ModelKey` | type | — |
| `CanonicalModelId` | type | Union of all canonical first-party model IDs, e.g. 'claude-opus-4-6' \| 'claude-sonnet-4-5-20250929'  |
| `CANONICAL_MODEL_IDS` | const | Runtime list of canonical model IDs — used by comprehensiveness tests. |
| `CANONICAL_ID_TO_KEY` | const | Map canonical ID → internal short key. Used to apply settings-based modelOverrides. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelConfig` | type |
| `ModelKey` | type |
| `CanonicalModelId` | type |

---

### `contextWindowUpgradeCheck.ts`

**Lines**: 48  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getUpgradeMessage` | function | Get upgrade message for different contexts |

---

### `deprecation.ts`

Model deprecation utilities

Contains information about deprecated models and their retirement dates.

**Lines**: 102  ·  **Exports**: 1  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getModelDeprecationWarning` | function | Get a deprecation warning message for a model, or null if not deprecated |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DeprecatedModelInfo` | type |
| `NotDeprecatedInfo` | type |
| `DeprecationInfo` | type |
| `DeprecationEntry` | type |

---

### `model.ts`

Ensure that any model codenames introduced here are also added to
scripts/excluded-strings.txt to avoid leaking them. Wrap any codename string
literals with process.env.USER_TYPE === 'ant' for Bun to remove the codenames
during dead code elimination

**Lines**: 619  ·  **Exports**: 30  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelShortName` | type | — |
| `ModelName` | type | — |
| `ModelSetting` | type | — |
| `getSmallFastModel` | function | — |
| `isNonCustomOpusModel` | function | — |
| `getUserSpecifiedModelSetting` | function | — |
| `getMainLoopModel` | function | — |
| `getBestModel` | function | — |
| `getDefaultOpusModel` | function | — |
| `getDefaultSonnetModel` | function | — |
| `getDefaultHaikuModel` | function | — |
| `getRuntimeMainLoopModel` | function | Get the model to use for runtime, depending on the runtime context. |
| `getDefaultMainLoopModelSetting` | function | — |
| `getDefaultMainLoopModel` | function | Synchronous operation to get the default main loop model to use |
| `firstPartyNameToCanonical` | function | — |
| `getCanonicalName` | function | — |
| `getClaudeAiUserDefaultModelDescription` | function | — |
| `renderDefaultModelSetting` | function | — |
| `getOpus46PricingSuffix` | function | — |
| `isOpus1mMergeEnabled` | function | — |
| `renderModelSetting` | function | — |
| `getPublicModelDisplayName` | function | Returns a human-readable display name for known public models, or null |
| `renderModelName` | function | — |
| `getPublicModelName` | function | — |
| `parseUserSpecifiedModel` | function | — |
| `resolveSkillModelOverride` | function | — |
| `isLegacyModelRemapEnabled` | function | Opt-out for the legacy Opus 4.0/4.1 → current Opus remap. |
| `modelDisplayString` | function | — |
| `getMarketingNameForModel` | function | — |
| `normalizeModelStringForAPI` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelShortName` | type |
| `ModelName` | type |
| `ModelSetting` | type |

---

### `modelAllowlist.ts`

**Lines**: 171  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isModelAllowed` | function | — |

---

### `modelCapabilities.ts`

**Lines**: 119  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelCapability` | type | — |
| `getModelCapability` | function | — |
| `refreshModelCapabilities` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelCapability` | type |

---

### `modelOptions.ts`

**Lines**: 541  ·  **Exports**: 7  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelOption` | type | — |
| `getDefaultOptionForUser` | function | — |
| `getSonnet46_1MOption` | function | — |
| `getOpus46_1MOption` | function | — |
| `getMaxSonnet46_1MOption` | function | — |
| `getMaxOpus46_1MOption` | function | — |
| `getModelOptions` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelSetting` | type |
| `ModelOption` | type |

---

### `modelStrings.ts`

**Lines**: 167  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelStrings` | type | Maps each model version to its provider-specific model ID string. |
| `resolveOverriddenModel` | function | — |
| `getModelStrings` | function | — |
| `ensureModelStringsInitialized` | function | Ensure model strings are fully initialized. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CanonicalModelId` | type |
| `ModelKey` | type |
| `ModelStrings` | type |

---

### `modelSupportOverrides.ts`

**Lines**: 51  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelCapabilityOverride` | type | — |
| `get3PModelCapabilityOverride` | const | Check whether a 3p model capability override is set for a model that matches one of |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelCapabilityOverride` | type |

---

### `providers.ts`

**Lines**: 41  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `APIProvider` | type | — |
| `getAPIProvider` | function | — |
| `getAPIProviderForStatsig` | function | — |
| `isFirstPartyAnthropicBaseUrl` | function | Check if ANTHROPIC_BASE_URL is a first-party Anthropic API URL. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `APIProvider` | type |

---

### `validateModel.ts`

**Lines**: 160  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `validateModel` | function | Validates a model by attempting an actual API call. |

---

