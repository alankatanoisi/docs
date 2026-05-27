## `remote`

**Path**: `remote`

**Files**: 4  ·  **Exports**: 14  ·  **Lines**: 1131

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`remotePermissionBridge.ts`](#remotePermissionBridgets) | 79 | 2 | — |
| [`RemoteSessionManager.ts`](#RemoteSessionManagerts) | 344 | 5 | — |
| [`sdkMessageAdapter.ts`](#sdkMessageAdapterts) | 303 | 5 | — |
| [`SessionsWebSocket.ts`](#SessionsWebSocketts) | 405 | 2 | — |

### `remotePermissionBridge.ts`

**Lines**: 79  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createSyntheticAssistantMessage` | function | Create a synthetic AssistantMessage for remote permission requests. |
| `createToolStub` | function | Create a minimal Tool stub for tools that aren't loaded locally. |

---

### `RemoteSessionManager.ts`

**Lines**: 344  ·  **Exports**: 5  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RemotePermissionResponse` | type | Simple permission response for remote sessions. |
| `RemoteSessionConfig` | type | — |
| `RemoteSessionCallbacks` | type | — |
| `RemoteSessionManager` | class | — |
| `createRemoteSessionConfig` | function | Create a remote session config from OAuth tokens |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RemoteMessageContent` | type |
| `SessionsWebSocketCallbacks` | type |
| `RemotePermissionResponse` | type |
| `RemoteSessionConfig` | type |
| `RemoteSessionCallbacks` | type |

---

### `sdkMessageAdapter.ts`

**Lines**: 303  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ConvertedMessage` | type | Result of converting an SDKMessage |
| `convertSDKMessage` | function | Convert an SDKMessage to REPL message format |
| `isSessionEndMessage` | function | Check if an SDKMessage indicates the session has ended |
| `isSuccessResult` | function | Check if an SDKResultMessage indicates success |
| `getResultText` | function | Extract the result text from a successful SDKResultMessage |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ConvertedMessage` | type |
| `ConvertOptions` | type |

---

### `SessionsWebSocket.ts`

**Lines**: 405  ·  **Exports**: 2  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SessionsWebSocketCallbacks` | type | — |
| `SessionsWebSocket` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WebSocketState` | type |
| `SessionsMessage` | type |
| `SessionsWebSocketCallbacks` | type |
| `WebSocketLike` | type |

---

