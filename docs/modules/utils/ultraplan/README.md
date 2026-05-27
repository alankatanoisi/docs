### `utils/ultraplan`

CCR session polling for /ultraplan. Waits for an approved ExitPlanMode
tool_result, then extracts the plan text. Uses pollRemoteSessionEvents
(shared with RemoteAgentTask) for pagination + typed SDKMessage[].
Plan mode is set via set_permission_mode control_request in
teleportToRemote's CreateSession events array.

**Path**: `utils` › `ultraplan`

**Files**: 2  ·  **Exports**: 13  ·  **Lines**: 478

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`ccrSession.ts`](#ccrSessionts) | 350 | 8 | CCR session polling for /ultraplan. Waits for an approved ExitPlanMode |
| [`keyword.ts`](#keywordts) | 128 | 5 | — |

### `ccrSession.ts`

CCR session polling for /ultraplan. Waits for an approved ExitPlanMode
tool_result, then extracts the plan text. Uses pollRemoteSessionEvents
(shared with RemoteAgentTask) for pagination + typed SDKMessage[].
Plan mode is set via set_permission_mode control_request in
teleportToRemote's CreateSession events array.

**Lines**: 350  ·  **Exports**: 8  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PollFailReason` | type | — |
| `UltraplanPollError` | class | — |
| `ULTRAPLAN_TELEPORT_SENTINEL` | const | — |
| `ScanResult` | type | — |
| `UltraplanPhase` | type | — |
| `ExitPlanModeScanner` | class | — |
| `PollResult` | type | — |
| `pollForApprovedExitPlanMode` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PollRemoteSessionResponse` | type |
| `PollFailReason` | type |
| `ScanResult` | type |
| `UltraplanPhase` | type |
| `PollResult` | type |

---

### `keyword.ts`

**Lines**: 128  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `findUltraplanTriggerPositions` | function | — |
| `findUltrareviewTriggerPositions` | function | — |
| `hasUltraplanKeyword` | function | — |
| `hasUltrareviewKeyword` | function | — |
| `replaceUltraplanKeyword` | function | Replace the first triggerable "ultraplan" with "plan" so the forwarded |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TriggerPosition` | type |

---

