## `upstreamproxy`

CCR upstreamproxy — container-side wiring.

**Path**: `upstreamproxy`

**Files**: 2  ·  **Exports**: 9  ·  **Lines**: 742

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`relay.ts`](#relayts) | 456 | 5 | CONNECT-over-WebSocket relay for CCR upstreamproxy. |
| [`upstreamproxy.ts`](#upstreamproxyts) | 286 | 4 | CCR upstreamproxy — container-side wiring. |

### `relay.ts`

CONNECT-over-WebSocket relay for CCR upstreamproxy.

Listens on localhost TCP, accepts HTTP CONNECT from curl/gh/kubectl/etc,
and tunnels bytes over WebSocket to the CCR upstreamproxy endpoint.
The CCR server-side terminates the tunnel, MITMs TLS, injects org-configured
credentials (e.g. DD-API-KEY), and forwards to the real upstream.

WHY WebSocket and not raw CONNECT: CCR ingress is GKE L7 with path-prefix
routing; there's no connect_matcher in cdk-constructs. The session-ingress
tunnel (sessions/tunnel/v1alpha/tunnel.proto) already uses this pattern.

Protocol: bytes are wrapped in UpstreamProxyChunk protobuf messages
(`message UpstreamProxyChunk { bytes data = 1; }`) for compatibility with
gateway.NewWebSocketStreamAdapter on the server side.

**Lines**: 456  ·  **Exports**: 5  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `encodeChunk` | function | — |
| `decodeChunk` | function | Decode an UpstreamProxyChunk. Returns the data field, or null if malformed. |
| `UpstreamProxyRelay` | type | — |
| `startUpstreamProxyRelay` | function | Start the relay. Returns the ephemeral port it bound and a stop function. |
| `startNodeRelay` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WSCtor` | type |
| `WebSocketLike` | type |
| `UpstreamProxyRelay` | type |
| `ConnState` | type |
| `ClientSocket` | type |
| `BunState` | type |

---

### `upstreamproxy.ts`

CCR upstreamproxy — container-side wiring.

When running inside a CCR session container with upstreamproxy configured,
this module:
  1. Reads the session token from /run/ccr/session_token
  2. Sets prctl(PR_SET_DUMPABLE, 0) to block same-UID ptrace of the heap
  3. Downloads the upstreamproxy CA cert and concatenates it with the
     system bundle so curl/gh/python trust the MITM proxy
  4. Starts a local CONNECT→WebSocket relay (see relay.ts)
  5. Unlinks the token file (token stays heap-only; file is gone before
     the agent loop can see it, but only after the relay is confirmed up
     so a supervisor restart can retry)
  6. Exposes HTTPS_PROXY / SSL_CERT_FILE env vars for all agent subprocesses

Every step fails open: any error logs a warning and disables the proxy.
A broken proxy setup must never break an otherwise-working session.

Design doc: api-go/ccr/docs/plans/CCR_AUTH_DESIGN.md § "Week-1 pilot scope".

**Lines**: 286  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SESSION_TOKEN_PATH` | const | — |
| `initUpstreamProxy` | function | — |
| `getUpstreamProxyEnv` | function | Env vars to merge into every agent subprocess. Empty when the proxy is |
| `resetUpstreamProxyForTests` | function | Test-only: reset module state between test cases. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UpstreamProxyState` | type |

---

