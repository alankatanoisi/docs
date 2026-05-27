### `utils/messages`

**Path**: `utils` › `messages`

**Files**: 2  ·  **Exports**: 9  ·  **Lines**: 388

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`mappers.ts`](#mappersts) | 291 | 6 | — |
| [`systemInit.ts`](#systemInitts) | 97 | 3 | — |

### `mappers.ts`

**Lines**: 291  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `toInternalMessages` | function | — |
| `toSDKCompactMetadata` | function | — |
| `fromSDKCompactMetadata` | function | Shared SDK→internal compact_metadata converter. |
| `toSDKMessages` | function | — |
| `localCommandOutputToSDKAssistantMessage` | function | — |
| `toSDKRateLimitInfo` | function | Maps internal ClaudeAILimits to the SDK-facing SDKRateLimitInfo type, |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SDKCompactMetadata` | type |

---

### `systemInit.ts`

**Lines**: 97  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `sdkCompatToolName` | function | — |
| `SystemInitInputs` | type | — |
| `buildSystemInitMessage` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CommandLike` | type |
| `SystemInitInputs` | type |

---

