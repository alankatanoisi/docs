## `bridge`

Env-less Remote Control bridge core.

**Path**: `bridge`

**Files**: 31  ·  **Exports**: 162  ·  **Lines**: 12644

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`bridgeApi.ts`](#bridgeApits) | 540 | 5 | — |
| [`bridgeConfig.ts`](#bridgeConfigts) | 49 | 4 | Shared bridge auth/URL resolution. Consolidates the ant-only |
| [`bridgeDebug.ts`](#bridgeDebugts) | 136 | 6 | — |
| [`bridgeEnabled.ts`](#bridgeEnabledts) | 203 | 8 | — |
| [`bridgeMain.ts`](#bridgeMaints) | 3000 | 10 | — |
| [`bridgeMessaging.ts`](#bridgeMessagingts) | 462 | 10 | Shared transport-layer helpers for bridge message handling. |
| [`bridgePermissionCallbacks.ts`](#bridgePermissionCallbacksts) | 44 | 1 | — |
| [`bridgePointer.ts`](#bridgePointerts) | 211 | 7 | — |
| [`bridgeStatusUtil.ts`](#bridgeStatusUtilts) | 164 | 17 | — |
| [`bridgeUI.ts`](#bridgeUIts) | 531 | 1 | — |
| [`capacityWake.ts`](#capacityWakets) | 57 | 3 | Shared capacity-wake primitive for bridge poll loops. |
| [`codeSessionApi.ts`](#codeSessionApits) | 169 | 3 | Thin HTTP wrappers for the CCR v2 code-session API. |
| [`createSession.ts`](#createSessionts) | 385 | 4 | — |
| [`debugUtils.ts`](#debugUtilsts) | 142 | 7 | — |
| [`envLessBridgeConfig.ts`](#envLessBridgeConfigts) | 166 | 5 | — |
| [`flushGate.ts`](#flushGatets) | 72 | 1 | State machine for gating message writes during an initial flush. |
| [`inboundAttachments.ts`](#inboundAttachmentsts) | 176 | 5 | Resolve file_uuid attachments on inbound bridge user messages. |
| [`inboundMessages.ts`](#inboundMessagests) | 81 | 2 | — |
| [`initReplBridge.ts`](#initReplBridgets) | 570 | 2 | REPL-specific wrapper around initBridgeCore. Owns the parts that read |
| [`jwtUtils.ts`](#jwtUtilsts) | 257 | 3 | — |
| [`pollConfig.ts`](#pollConfigts) | 111 | 1 | — |
| [`pollConfigDefaults.ts`](#pollConfigDefaultsts) | 83 | 2 | Bridge poll interval defaults. Extracted from pollConfig.ts so callers |
| [`remoteBridgeCore.ts`](#remoteBridgeCorets) | 1009 | 5 | Env-less Remote Control bridge core. |
| [`replBridge.ts`](#replBridgets) | 2407 | 9 | — |
| [`replBridgeHandle.ts`](#replBridgeHandlets) | 37 | 3 | — |
| [`replBridgeTransport.ts`](#replBridgeTransportts) | 371 | 3 | — |
| [`sessionIdCompat.ts`](#sessionIdCompatts) | 58 | 3 | Session ID tag translation helpers for the CCR v2 compat layer. |
| [`sessionRunner.ts`](#sessionRunnerts) | 551 | 4 | — |
| [`trustedDevice.ts`](#trustedDevicets) | 211 | 4 | — |
| [`types.ts`](#typests) | 263 | 19 | Default per-session timeout (24 hours). |
| [`workSecret.ts`](#workSecretts) | 128 | 5 | — |

### `bridgeApi.ts`

**Lines**: 540  ·  **Exports**: 5  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `validateBridgeId` | function | Validate that a server-provided ID is safe to interpolate into a URL path. |
| `BridgeFatalError` | class | Fatal bridge errors that should not be retried (e.g. auth failures). |
| `createBridgeApiClient` | function | — |
| `isExpiredErrorType` | function | Check whether an error type string indicates a session/environment expiry. |
| `isSuppressible403` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BridgeApiClient` | type |
| `BridgeConfig` | type |
| `PermissionResponseEvent` | type |
| `WorkResponse` | type |
| `BridgeApiDeps` | type |

---

### `bridgeConfig.ts`

Shared bridge auth/URL resolution. Consolidates the ant-only
CLAUDE_BRIDGE_* dev overrides that were previously copy-pasted across
a dozen files — inboundAttachments, BriefTool/upload, bridgeMain,
initReplBridge, remoteBridgeCore, daemon workers, /rename,
/remote-control.

Two layers: *Override() returns the ant-only env var (or undefined);
the non-Override versions fall through to the real OAuth store/config.
Callers that compose with a different auth source (e.g. daemon workers
using IPC auth) use the Override getters directly.

**Lines**: 49  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getBridgeTokenOverride` | function | Ant-only dev override: CLAUDE_BRIDGE_OAUTH_TOKEN, else undefined. |
| `getBridgeBaseUrlOverride` | function | Ant-only dev override: CLAUDE_BRIDGE_BASE_URL, else undefined. |
| `getBridgeAccessToken` | function | Access token for bridge API calls: dev override first, then the OAuth |
| `getBridgeBaseUrl` | function | Base URL for bridge API calls: dev override first, then the production |

---

### `bridgeDebug.ts`

**Lines**: 136  ·  **Exports**: 6  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BridgeDebugHandle` | type | Remaining injections. Decremented on consume; removed at 0. |
| `registerBridgeDebugHandle` | function | — |
| `clearBridgeDebugHandle` | function | — |
| `getBridgeDebugHandle` | function | — |
| `injectBridgeFault` | function | — |
| `wrapApiForFaultInjection` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BridgeFault` | type |
| `BridgeDebugHandle` | type |

---

### `bridgeEnabled.ts`

**Lines**: 203  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isBridgeEnabled` | function | — |
| `isBridgeEnabledBlocking` | function | — |
| `getBridgeDisabledReason` | function | — |
| `isEnvLessBridgeEnabled` | function | — |
| `isCseShimEnabled` | function | — |
| `checkBridgeMinVersion` | function | — |
| `getCcrAutoConnectDefault` | function | — |
| `isCcrMirrorEnabled` | function | — |

---

### `bridgeMain.ts`

**Lines**: 3000  ·  **Exports**: 10  ·  **Types**: 13

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BackoffConfig` | type | — |
| `runBridgeLoop` | function | — |
| `isConnectionError` | function | — |
| `isServerError` | function | Detect HTTP 5xx errors from axios (code: 'ERR_BAD_RESPONSE'). |
| `ParsedArgs` | type | — |
| `parseArgs` | function | — |
| `bridgeMain` | function | — |
| `BridgeHeadlessPermanentError` | class | — |
| `HeadlessBridgeOpts` | type | — |
| `runBridgeHeadless` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `BridgeApiClient` | type |
| `BridgeConfig` | type |
| `BridgeLogger` | type |
| `SessionDoneStatus` | type |
| `SessionHandle` | type |
| `SessionSpawner` | type |
| `SessionSpawnOpts` | type |
| `SpawnMode` | type |
| `BackoffConfig` | type |
| `ParsedArgs` | type |
| `SpawnModeSource` | type |
| `HeadlessBridgeOpts` | type |

---

### `bridgeMessaging.ts`

Shared transport-layer helpers for bridge message handling.

Extracted from replBridge.ts so both the env-based core (initBridgeCore)
and the env-less core (initEnvLessBridgeCore) can use the same ingress
parsing, control-request handling, and echo-dedup machinery.

Everything here is pure — no closure over bridge-specific state. All
collaborators (transport, sessionId, UUID sets, callbacks) are passed
as params.

**Lines**: 462  ·  **Exports**: 10  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isSDKMessage` | function | Type predicate for parsed WebSocket messages. SDKMessage is a |
| `isSDKControlResponse` | function | Type predicate for control_response messages from the server. |
| `isSDKControlRequest` | function | Type predicate for control_request messages from the server. |
| `isEligibleBridgeMessage` | function | True for message types that should be forwarded to the bridge transport. |
| `extractTitleText` | function | — |
| `handleIngressMessage` | function | — |
| `ServerControlRequestHandlers` | type | — |
| `handleServerControlRequest` | function | — |
| `makeResultMessage` | function | Build a minimal `SDKResultSuccess` message for session archival. |
| `BoundedUUIDSet` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ServerControlRequestHandlers` | type |

---

### `bridgePermissionCallbacks.ts`

**Lines**: 44  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isBridgePermissionResponse` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BridgePermissionResponse` | type |
| `BridgePermissionCallbacks` | type |

---

### `bridgePointer.ts`

**Lines**: 211  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BRIDGE_POINTER_TTL_MS` | const | — |
| `BridgePointer` | type | — |
| `getBridgePointerPath` | function | — |
| `writeBridgePointer` | function | — |
| `readBridgePointer` | function | — |
| `readBridgePointerAcrossWorktrees` | function | — |
| `clearBridgePointer` | function | Delete the pointer. Idempotent — ENOENT is expected when the process |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BridgePointer` | type |

---

### `bridgeStatusUtil.ts`

**Lines**: 164  ·  **Exports**: 17  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `StatusState` | type | Bridge status state machine states. |
| `TOOL_DISPLAY_EXPIRY_MS` | const | How long a tool activity line stays visible after last tool_start (ms). |
| `SHIMMER_INTERVAL_MS` | const | Interval for the shimmer animation tick (ms). |
| `timestamp` | function | Interval for the shimmer animation tick (ms). |
| `abbreviateActivity` | function | Abbreviate a tool activity summary for the trail display. |
| `buildBridgeConnectUrl` | function | Build the connect URL shown when the bridge is idle. |
| `buildBridgeSessionUrl` | function | Build the session URL shown when a session is attached. Delegates to |
| `computeGlimmerIndex` | function | Compute the glimmer index for a reverse-sweep shimmer animation. |
| `computeShimmerSegments` | function | — |
| `BridgeStatusInfo` | type | Computed bridge status label and color from connection state. |
| `getBridgeStatus` | function | Derive a status label and color from the bridge connection state. |
| `buildIdleFooterText` | function | Footer text shown when bridge is idle (Ready state). |
| `buildActiveFooterText` | function | Footer text shown when a session is active (Connected state). |
| `FAILED_FOOTER_TEXT` | const | Footer text shown when the bridge has failed. |
| `wrapWithOsc8Link` | function | Wrap text in an OSC 8 terminal hyperlink. Zero visual width for layout purposes. |
| `formatDuration` | re-export | — |
| `truncateToWidth (as truncatePrompt)` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `StatusState` | type |
| `BridgeStatusInfo` | type |

---

### `bridgeUI.ts`

**Lines**: 531  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createBridgeLogger` | function | Generate a QR code and return its lines. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `StatusState` | type |

---

### `capacityWake.ts`

Shared capacity-wake primitive for bridge poll loops.

Both replBridge.ts and bridgeMain.ts need to sleep while "at capacity"
but wake early when either (a) the outer loop signal aborts (shutdown),
or (b) capacity frees up (session done / transport lost). This module
encapsulates the mutable wake-controller + two-signal merger that both
poll loops previously duplicated byte-for-byte.

**Lines**: 57  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CapacitySignal` | type | — |
| `CapacityWake` | type | — |
| `createCapacityWake` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CapacitySignal` | type |
| `CapacityWake` | type |

---

### `codeSessionApi.ts`

Thin HTTP wrappers for the CCR v2 code-session API.

Separate file from remoteBridgeCore.ts so the SDK /bridge subpath can
export createCodeSession + fetchRemoteCredentials without bundling the
heavy CLI tree (analytics, transport, etc.). Callers supply explicit
accessToken + baseUrl — no implicit auth or config reads.

**Lines**: 169  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createCodeSession` | function | — |
| `RemoteCredentials` | type | Credentials from POST /bridge. JWT is opaque — do not decode. |
| `fetchRemoteCredentials` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RemoteCredentials` | type |

---

### `createSession.ts`

**Lines**: 385  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createBridgeSession` | function | — |
| `getBridgeSession` | function | — |
| `archiveBridgeSession` | function | — |
| `updateBridgeSessionTitle` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `GitSource` | type |
| `GitOutcome` | type |
| `SessionEvent` | type |

---

### `debugUtils.ts`

**Lines**: 142  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `redactSecrets` | function | — |
| `debugTruncate` | function | Truncate a string for debug logging, collapsing newlines. |
| `debugBody` | function | Truncate a JSON-serializable value for debug logging. |
| `describeAxiosError` | function | Extract a descriptive error message from an axios error (or any error). |
| `extractHttpStatus` | function | Extract the HTTP status code from an axios error, if present. |
| `extractErrorDetail` | function | Pull a human-readable message out of an API error response body. |
| `logBridgeSkip` | function | Log a bridge init skip — debug message + `tengu_bridge_repl_skipped` |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `envLessBridgeConfig.ts`

**Lines**: 166  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EnvLessBridgeConfig` | type | — |
| `DEFAULT_ENV_LESS_BRIDGE_CONFIG` | const | — |
| `getEnvLessBridgeConfig` | function | — |
| `checkEnvLessBridgeMinVersion` | function | — |
| `shouldShowAppUpgradeMessage` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvLessBridgeConfig` | type |

---

### `flushGate.ts`

State machine for gating message writes during an initial flush.

When a bridge session starts, historical messages are flushed to the
server via a single HTTP POST. During that flush, new messages must
be queued to prevent them from arriving at the server interleaved
with the historical messages.

Lifecycle:
  start() → enqueue() returns true, items are queued
  end()   → returns queued items for draining, enqueue() returns false
  drop()  → discards queued items (permanent transport close)
  deactivate() → clears active flag without dropping items
                  (transport replacement — new transport will drain)

**Lines**: 72  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FlushGate` | class | — |

---

### `inboundAttachments.ts`

Resolve file_uuid attachments on inbound bridge user messages.

Web composer uploads via cookie-authed /api/{org}/upload, sends file_uuid
alongside the message. Here we fetch each via GET /api/oauth/files/{uuid}/content
(oauth-authed, same store), write to ~/.claude/uploads/{sessionId}/, and
return @path refs to prepend. Claude's Read tool takes it from there.

Best-effort: any failure (no token, network, non-2xx, disk) logs debug and
skips that attachment. The message still reaches Claude, just without @path.

**Lines**: 176  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InboundAttachment` | type | — |
| `extractInboundAttachments` | function | Pull file_attachments off a loosely-typed inbound message. |
| `resolveInboundAttachments` | function | Resolve all attachments on an inbound message to a prefix string of |
| `prependPathRefs` | function | — |
| `resolveAndPrepend` | function | Convenience: extract + resolve + prepend. No-op when the message has no |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InboundAttachment` | type |

---

### `inboundMessages.ts`

**Lines**: 81  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `extractInboundMessageFields` | function | — |
| `normalizeImageBlocks` | function | — |

---

### `initReplBridge.ts`

REPL-specific wrapper around initBridgeCore. Owns the parts that read
bootstrap state — gates, cwd, session ID, git context, OAuth, title
derivation — then delegates to the bootstrap-free core.

Split out of replBridge.ts because the sessionStorage import
(getCurrentSessionTitle) transitively pulls in src/commands.ts → the
entire slash command + React component tree (~1300 modules). Keeping
initBridgeCore in a file that doesn't touch sessionStorage lets
daemonBridge.ts import the core without bloating the Agent SDK bundle.

Called via dynamic import by useReplBridge (auto-start) and print.ts
(SDK -p mode via query.enableRemoteControl).

**Lines**: 570  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InitBridgeOptions` | type | — |
| `initReplBridge` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InitBridgeOptions` | type |

---

### `jwtUtils.ts`

**Lines**: 257  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `decodeJwtPayload` | function | — |
| `decodeJwtExpiry` | function | Decode the `exp` (expiry) claim from a JWT without verifying the signature. |
| `createTokenRefreshScheduler` | function | — |

---

### `pollConfig.ts`

**Lines**: 111  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPollIntervalConfig` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PollIntervalConfig` | type |

---

### `pollConfigDefaults.ts`

Bridge poll interval defaults. Extracted from pollConfig.ts so callers
that don't need live GrowthBook tuning (daemon via Agent SDK) can avoid
the growthbook.ts → config.ts → file.ts → sessionStorage.ts → commands.ts
transitive dependency chain.
Poll interval when actively seeking work (no transport / below maxSessions).
Governs user-visible "connecting…" latency on initial work pickup and
recovery speed after the server re-dispatches a work item.

**Lines**: 83  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PollIntervalConfig` | type | — |
| `DEFAULT_POLL_CONFIG` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PollIntervalConfig` | type |

---

### `remoteBridgeCore.ts`

Env-less Remote Control bridge core.

"Env-less" = no Environments API layer. Distinct from "CCR v2" (the
/worker/* transport protocol) — the env-based path (replBridge.ts) can also
use CCR v2 transport via CLAUDE_CODE_USE_CCR_V2. This file is about removing
the poll/dispatch layer, not about which transport protocol is underneath.

Unlike initBridgeCore (env-based, ~2400 lines), this connects directly
to the session-ingress layer without the Environments API work-dispatch
layer:

  1. POST /v1/code/sessions              (OAuth, no env_id)  → session.id
  2. POST /v1/code/sessions/{id}/bridge  (OAuth)             → {worker_jwt, expires_in, api_base_url, worker_epoch}
     Each /bridge call bumps epoch — it IS the register. No separate /worker/register.
  3. createV2ReplTransport(worker_jwt, worker_epoch)         → SSE + CCRClient
  4. createTokenRefreshScheduler                             → proactive /bridge re-call (new JWT + new epoch)
  5. 401 on SSE → rebuild transport with fresh /bridge credentials (same seq-num)

No register/poll/ack/stop/heartbeat/deregister environment lifecycle.
The Environments API historically existed because CCR's /worker/*
endpoints required a session_id+role=worker JWT that only the work-dispatch
layer could mint. Server PR #292605 (renamed in #293280) adds the /bridge endpoint as a direct
OAuth→worker_jwt exchange, making the env layer optional for REPL sessions.

Gated by `tengu_bridge_repl_v2` GrowthBook flag in initReplBridge.ts.
REPL-only — daemon/print stay on env-based.

**Lines**: 1009  ·  **Exports**: 5  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EnvLessBridgeParams` | type | — |
| `initEnvLessBridgeCore` | function | — |
| `fetchRemoteCredentials` | function | — |
| `createCodeSession` | re-export | — |
| `type RemoteCredentials` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ReplBridgeTransport` | type |
| `EnvLessBridgeConfig` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ConnectCause` | type |
| `EnvLessBridgeParams` | type |
| `RemoteCredentials` | type |
| `RemoteCredentials` | type |
| `ArchiveStatus` | type |
| `ArchiveTelemetryStatus` | type |

---

### `replBridge.ts`

**Lines**: 2407  ·  **Exports**: 9  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ReplBridgeHandle` | type | — |
| `BridgeState` | type | — |
| `BridgeCoreParams` | type | — |
| `BridgeCoreHandle` | type | Superset of ReplBridgeHandle. Adds getSSESequenceNum for daemon callers |
| `initBridgeCore` | function | — |
| `startWorkPollLoop (as _startWorkPollLoopForTesting)` | re-export | — |
| `POLL_ERROR_INITIAL_DELAY_MS (as _POLL_ERROR_INITIAL_DELAY_MS_ForTesting)` | re-export | — |
| `POLL_ERROR_MAX_DELAY_MS (as _POLL_ERROR_MAX_DELAY_MS_ForTesting)` | re-export | — |
| `POLL_ERROR_GIVE_UP_MS (as _POLL_ERROR_GIVE_UP_MS_ForTesting)` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ReplBridgeTransport` | type |
| `PollIntervalConfig` | type |
| `ReplBridgeHandle` | type |
| `BridgeState` | type |
| `BridgeCoreParams` | type |
| `BridgeCoreHandle` | type |

---

### `replBridgeHandle.ts`

**Lines**: 37  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setReplBridgeHandle` | function | — |
| `getReplBridgeHandle` | function | — |
| `getSelfBridgeCompatId` | function | Our own bridge session ID in the session_* compat format the API returns |

---

### `replBridgeTransport.ts`

**Lines**: 371  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ReplBridgeTransport` | type | — |
| `createV1ReplTransport` | function | — |
| `createV2ReplTransport` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ReplBridgeTransport` | type |

---

### `sessionIdCompat.ts`

Session ID tag translation helpers for the CCR v2 compat layer.

Lives in its own file (rather than workSecret.ts) so that sessionHandle.ts
and replBridgeTransport.ts (bridge.mjs entry points) can import from
workSecret.ts without pulling in these retag functions.

The isCseShimEnabled kill switch is injected via setCseShimGate() to avoid
a static import of bridgeEnabled.ts → growthbook.ts → config.ts — all
banned from the sdk.mjs bundle (scripts/build-agent-sdk.sh). Callers that
already import bridgeEnabled.ts register the gate; the SDK path never does,
so the shim defaults to active (matching isCseShimEnabled()'s own default).

**Lines**: 58  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setCseShimGate` | function | Register the GrowthBook gate for the cse_ shim. Called from bridge |
| `toCompatSessionId` | function | — |
| `toInfraSessionId` | function | — |

---

### `sessionRunner.ts`

**Lines**: 551  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `safeFilenameId` | function | Sanitize a session ID for use in file names. |
| `PermissionRequest` | type | A control_request emitted by the child CLI when it needs permission to |
| `createSessionSpawner` | function | — |
| `extractActivities (as _extractActivitiesForTesting)` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionRequest` | type |
| `SessionSpawnerDeps` | type |

---

### `trustedDevice.ts`

**Lines**: 211  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getTrustedDeviceToken` | function | — |
| `clearTrustedDeviceTokenCache` | function | — |
| `clearTrustedDeviceToken` | function | — |
| `enrollTrustedDevice` | function | — |

---

### `types.ts`

Default per-session timeout (24 hours).

**Lines**: 263  ·  **Exports**: 19  ·  **Types**: 15

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEFAULT_SESSION_TIMEOUT_MS` | const | Default per-session timeout (24 hours). |
| `BRIDGE_LOGIN_INSTRUCTION` | const | Reusable login guidance appended to bridge auth errors. |
| `BRIDGE_LOGIN_ERROR` | const | Full error printed when `claude remote-control` is run without auth. |
| `REMOTE_CONTROL_DISCONNECTED_MSG` | const | Shown when the user disconnects Remote Control (via /remote-control or ultraplan launch). |
| `WorkData` | type | Shown when the user disconnects Remote Control (via /remote-control or ultraplan launch). |
| `WorkResponse` | type | — |
| `WorkSecret` | type | — |
| `SessionDoneStatus` | type | — |
| `SessionActivityType` | type | — |
| `SessionActivity` | type | — |
| `SpawnMode` | type | — |
| `BridgeWorkerType` | type | — |
| `BridgeConfig` | type | — |
| `PermissionResponseEvent` | type | A control_response event sent back to a session (e.g. a permission decision). |
| `BridgeApiClient` | type | — |
| `SessionHandle` | type | — |
| `SessionSpawnOpts` | type | Update the access token for a running session (e.g. after token refresh). |
| `SessionSpawner` | type | — |
| `BridgeLogger` | type | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WorkData` | type |
| `WorkResponse` | type |
| `WorkSecret` | type |
| `SessionDoneStatus` | type |
| `SessionActivityType` | type |
| `SessionActivity` | type |
| `SpawnMode` | type |
| `BridgeWorkerType` | type |
| `BridgeConfig` | type |
| `PermissionResponseEvent` | type |
| `BridgeApiClient` | type |
| `SessionHandle` | type |
| `SessionSpawnOpts` | type |
| `SessionSpawner` | type |
| `BridgeLogger` | type |

---

### `workSecret.ts`

**Lines**: 128  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `decodeWorkSecret` | function | Decode a base64url-encoded work secret and validate its version. |
| `buildSdkUrl` | function | — |
| `sameSessionId` | function | — |
| `buildCCRv2SdkUrl` | function | — |
| `registerWorker` | function | — |

---

