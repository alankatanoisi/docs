### `services/AgentSummary`

Periodic background summarization for coordinator mode sub-agents.

**Path**: `services` › `AgentSummary`

**Files**: 1  ·  **Exports**: 1  ·  **Lines**: 180

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`agentSummary.ts`](#agentSummaryts) | 180 | 1 | Periodic background summarization for coordinator mode sub-agents. |

### `agentSummary.ts`

Periodic background summarization for coordinator mode sub-agents.

Forks the sub-agent's conversation every ~30s using runForkedAgent()
to generate a 1-2 sentence progress summary. The summary is stored
on AgentProgress for UI display.

Cache sharing: uses the same CacheSafeParams as the parent agent
to share the prompt cache. Tools are kept in the request for cache
key matching but denied via canUseTool callback.

**Lines**: 180  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startAgentSummarization` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CacheSafeParams` | type |

---

