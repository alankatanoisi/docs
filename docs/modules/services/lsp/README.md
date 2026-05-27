### `services/lsp`

**Path**: `services` › `lsp`

**Files**: 7  ·  **Exports**: 25  ·  **Lines**: 2467

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`config.ts`](#configts) | 80 | 1 | — |
| [`LSPClient.ts`](#LSPClientts) | 448 | 2 | — |
| [`LSPDiagnosticRegistry.ts`](#LSPDiagnosticRegistryts) | 387 | 7 | — |
| [`LSPServerInstance.ts`](#LSPServerInstancets) | 512 | 2 | — |
| [`LSPServerManager.ts`](#LSPServerManagerts) | 421 | 2 | — |
| [`manager.ts`](#managerts) | 290 | 8 | — |
| [`passiveFeedback.ts`](#passiveFeedbackts) | 329 | 3 | — |

### `config.ts`

**Lines**: 80  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getAllLspServers` | function | — |

---

### `LSPClient.ts`

**Lines**: 448  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LSPClient` | type | LSP client interface. |
| `createLSPClient` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MessageConnection` | type |
| `LSPClient` | type |

---

### `LSPDiagnosticRegistry.ts`

**Lines**: 387  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PendingLSPDiagnostic` | type | Pending LSP diagnostic notification |
| `registerPendingLSPDiagnostic` | function | — |
| `checkForLSPDiagnostics` | function | — |
| `clearAllLSPDiagnostics` | function | — |
| `resetAllLSPDiagnosticState` | function | Reset all diagnostic state including cross-turn tracking. |
| `clearDeliveredDiagnosticsForFile` | function | — |
| `getPendingLSPDiagnosticCount` | function | Get count of pending diagnostics (for monitoring) |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PendingLSPDiagnostic` | type |

---

### `LSPServerInstance.ts`

**Lines**: 512  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LSPServerInstance` | type | LSP server instance interface returned by createLSPServerInstance. |
| `createLSPServerInstance` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LSPServerInstance` | type |

---

### `LSPServerManager.ts`

**Lines**: 421  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LSPServerManager` | type | LSP Server Manager interface returned by createLSPServerManager. |
| `createLSPServerManager` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LSPServerInstance` | type |
| `LSPServerManager` | type |

---

### `manager.ts`

**Lines**: 290  ·  **Exports**: 8  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `_resetLspManagerForTesting` | function | — |
| `getLspServerManager` | function | — |
| `getInitializationStatus` | function | Get the current initialization status of the LSP server manager. |
| `isLspConnected` | function | Check whether at least one language server is connected and healthy. |
| `waitForInitialization` | function | — |
| `initializeLspServerManager` | function | — |
| `reinitializeLspServerManager` | function | — |
| `shutdownLspServerManager` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LSPServerManager` | type |
| `InitializationState` | type |

---

### `passiveFeedback.ts`

**Lines**: 329  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatDiagnosticsForAttachment` | function | — |
| `HandlerRegistrationResult` | type | Handler registration result with tracking data |
| `registerLSPNotificationHandlers` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HandlerRegistrationResult` | type |

---

