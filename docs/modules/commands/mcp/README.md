### `commands/mcp`

`claude mcp xaa` — manage the XAA (SEP-990) IdP connection.

**Path**: `commands` › `mcp`

**Files**: 4  ·  **Exports**: 4  ·  **Lines**: 646

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`addCommand.ts`](#addCommandts) | 281 | 1 | MCP add CLI subcommand |
| [`index.ts`](#indexts) | 13 | 1 | — |
| [`mcp.tsx`](#mcptsx) | 85 | 1 | — |
| [`xaaIdpCommand.ts`](#xaaIdpCommandts) | 267 | 1 | `claude mcp xaa` — manage the XAA (SEP-990) IdP connection. |

### `addCommand.ts`

MCP add CLI subcommand

Extracted from main.tsx to enable direct testing.

**Lines**: 281  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerMcpAddCommand` | function | Registers the `mcp add` subcommand on the given Commander command. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `index.ts`

**Lines**: 13  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (mcp)` | default-export | — |

---

### `mcp.tsx`

**Lines**: 85  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `call` | function | — |

---

### `xaaIdpCommand.ts`

`claude mcp xaa` — manage the XAA (SEP-990) IdP connection.

The IdP connection is user-level: configure once, all XAA-enabled MCP
servers reuse it. Lives in settings.xaaIdp (non-secret) + a keychain slot
keyed by issuer (secret). Separate trust domain from per-server AS secrets.

**Lines**: 267  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerMcpXaaIdpCommand` | function | — |

---

