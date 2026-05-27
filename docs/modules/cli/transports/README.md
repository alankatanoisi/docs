### `cli/transports`

**Path**: `cli` › `transports`

**Files**: 7  ·  **Exports**: 18  ·  **Lines**: 3249

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`ccrClient.ts`](#ccrClientts) | 999 | 8 | — |
| [`HybridTransport.ts`](#HybridTransportts) | 283 | 1 | — |
| [`SerialBatchEventUploader.ts`](#SerialBatchEventUploaderts) | 276 | 2 | — |
| [`SSETransport.ts`](#SSETransportts) | 712 | 3 | — |
| [`transportUtils.ts`](#transportUtilsts) | 46 | 1 | — |
| [`WebSocketTransport.ts`](#WebSocketTransportts) | 801 | 2 | — |
| [`WorkerStateUploader.ts`](#WorkerStateUploaderts) | 132 | 1 | — |

### `ccrClient.ts`

**Lines**: 999  ·  **Exports**: 8  ·  **Types**: 10

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CCRInitFailReason` | type | Hoisted axios validateStatus callback to avoid per-request closure allocation. |
| `CCRInitError` | class | Thrown by initialize(); carries a typed reason for the diag classifier. |
| `StreamAccumulatorState` | type | — |
| `createStreamAccumulator` | function | — |
| `accumulateStreamEvents` | function | — |
| `clearStreamAccumulatorForMessage` | function | Clear accumulator entries for a completed assistant message. Called from |
| `InternalEvent` | type | — |
| `CCRClient` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CCRInitFailReason` | type |
| `EventPayload` | type |
| `ClientEvent` | type |
| `CoalescedStreamEvent` | type |
| `StreamAccumulatorState` | type |
| `RequestResult` | type |
| `WorkerEvent` | type |
| `InternalEvent` | type |
| `ListInternalEventsResponse` | type |
| `WorkerStateResponse` | type |

---

### `HybridTransport.ts`

**Lines**: 283  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HybridTransport` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WebSocketTransportOptions` | type |

---

### `SerialBatchEventUploader.ts`

**Lines**: 276  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RetryableError` | class | — |
| `SerialBatchEventUploader` | class | Called when a batch is dropped for hitting maxConsecutiveFailures. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SerialBatchEventUploaderConfig` | type |

---

### `SSETransport.ts`

**Lines**: 712  ·  **Exports**: 3  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseSSEFrames` | function | — |
| `StreamClientEvent` | type | — |
| `SSETransport` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SSEFrame` | type |
| `SSETransportState` | type |
| `StreamClientEvent` | type |

---

### `transportUtils.ts`

**Lines**: 46  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getTransportForUrl` | function | — |

---

### `WebSocketTransport.ts`

**Lines**: 801  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `WebSocketTransportOptions` | type | — |
| `WebSocketTransport` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WebSocketTransportOptions` | type |
| `WebSocketTransportState` | type |
| `WebSocketLike` | type |

---

### `WorkerStateUploader.ts`

**Lines**: 132  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `WorkerStateUploader` | class | Random jitter range added to retry delay (ms) |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WorkerStateUploaderConfig` | type |

---

