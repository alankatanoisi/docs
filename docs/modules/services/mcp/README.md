### `services/mcp`

**Path**: `services` › `mcp`

**Files**: 23  ·  **Exports**: 200  ·  **Lines**: 12333

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`auth.ts`](#authts) | 2466 | 13 | — |
| [`channelAllowlist.ts`](#channelAllowlistts) | 77 | 4 | Approved channel plugins allowlist. --channels plugin:name@marketplace |
| [`channelNotification.ts`](#channelNotificationts) | 317 | 10 | Channel notifications — lets an MCP server push user messages into the |
| [`channelPermissions.ts`](#channelPermissionsts) | 241 | 8 | Permission prompts over channels (Telegram, iMessage, Discord). |
| [`claudeai.ts`](#claudeaits) | 165 | 4 | — |
| [`client.ts`](#clientts) | 3349 | 28 | — |
| [`config.ts`](#configts) | 1579 | 20 | — |
| [`elicitationHandler.ts`](#elicitationHandlerts) | 314 | 5 | — |
| [`envExpansion.ts`](#envExpansionts) | 39 | 1 | Shared utilities for expanding environment variables in MCP server configurations |
| [`headersHelper.ts`](#headersHelperts) | 139 | 2 | — |
| [`InProcessTransport.ts`](#InProcessTransportts) | 64 | 1 | — |
| [`MCPConnectionManager.tsx`](#MCPConnectionManagertsx) | 73 | 3 | — |
| [`mcpStringUtils.ts`](#mcpStringUtilsts) | 107 | 6 | Pure string utility functions for MCP tool/server name parsing. |
| [`normalization.ts`](#normalizationts) | 24 | 1 | Pure utility functions for MCP name normalization. |
| [`oauthPort.ts`](#oauthPortts) | 79 | 2 | OAuth redirect port helpers — extracted from auth.ts to break the |
| [`officialRegistry.ts`](#officialRegistryts) | 73 | 3 | — |
| [`SdkControlTransport.ts`](#SdkControlTransportts) | 137 | 3 | SDK MCP Transport Bridge |
| [`types.ts`](#typests) | 259 | 35 | — |
| [`useManageMCPConnections.ts`](#useManageMCPConnectionsts) | 1142 | 1 | — |
| [`utils.ts`](#utilsts) | 576 | 22 | — |
| [`vscodeSdkMcp.ts`](#vscodeSdkMcpts) | 113 | 3 | — |
| [`xaa.ts`](#xaats) | 512 | 12 | Cross-App Access (XAA) / Enterprise Managed Authorization (SEP-990) |
| [`xaaIdpLogin.ts`](#xaaIdpLogints) | 488 | 13 | XAA IdP Login — acquires an OIDC id_token from an enterprise IdP via the |

### `auth.ts`

**Lines**: 2466  ·  **Exports**: 13  ·  **Types**: 11

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `normalizeOAuthErrorBody` | function | eslint-disable eslint-plugin-n/no-unsupported-features/node-builtins -- |
| `AuthenticationCancelledError` | class | — |
| `getServerKey` | function | Generates a unique key for server credentials based on both name and config hash |
| `hasMcpDiscoveryButNoToken` | function | — |
| `revokeServerTokens` | function | — |
| `clearServerTokensFromLocalStorage` | function | — |
| `performMCPOAuthFlow` | function | — |
| `wrapFetchWithStepUpDetection` | function | — |
| `ClaudeAuthProvider` | class | — |
| `readClientSecret` | function | — |
| `saveMcpClientSecret` | function | — |
| `clearMcpClientConfig` | function | — |
| `getMcpClientConfig` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OAuthClientProvider` | type |
| `OAuthDiscoveryState` | type |
| `AuthorizationServerMetadata` | type |
| `OAuthClientInformation` | type |
| `OAuthClientInformationFull` | type |
| `OAuthClientMetadata` | type |
| `OAuthTokens` | type |
| `MCPRefreshFailureReason` | type |
| `MCPOAuthFlowErrorReason` | type |
| `WWWAuthenticateParams` | type |
| `XaaFailureStage` | type |

---

### `channelAllowlist.ts`

Approved channel plugins allowlist. --channels plugin:name@marketplace
entries only register if {marketplace, plugin} is on this list. server:
entries always fail (schema is plugin-only). The
--dangerously-load-development-channels flag bypasses for both kinds.
Lives in GrowthBook so it can be updated without a release.

Plugin-level granularity: if a plugin is approved, all its channel
servers are. Per-server gating was overengineering — a plugin that
sprouts a malicious second server is already compromised, and per-server
entries would break on harmless plugin refactors.

The allowlist check is a pure {marketplace, plugin} comparison against
the user's typed tag. The gate's separate 'marketplace' step verifies
the tag matches what's actually installed before this check runs.

**Lines**: 77  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ChannelAllowlistEntry` | type | — |
| `getChannelAllowlist` | function | — |
| `isChannelsEnabled` | function | Overall channels on/off. Checked before any per-server gating — |
| `isChannelAllowlisted` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ChannelAllowlistEntry` | type |

---

### `channelNotification.ts`

Channel notifications — lets an MCP server push user messages into the
conversation. A "channel" (Discord, Slack, SMS, etc.) is just an MCP server
that:
  - exposes tools for outbound messages (e.g. `send_message`) — standard MCP
  - sends `notifications/claude/channel` notifications for inbound — this file

The notification handler wraps the content in a <channel> tag and
enqueues it. SleepTool polls hasCommandsInQueue() and wakes within 1s.
The model sees where the message came from and decides which tool to reply
with (the channel's MCP tool, SendUserMessage, or both).

feature('KAIROS') || feature('KAIROS_CHANNELS'). Runtime gate tengu_harbor.
Requires claude.ai OAuth auth — API key users are blocked until
console gets a channelsEnabled admin surface. Teams/Enterprise orgs
must explicitly opt in via channelsEnabled: true in managed settings.

**Lines**: 317  ·  **Exports**: 10  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ChannelMessageNotificationSchema` | const | — |
| `CHANNEL_PERMISSION_METHOD` | const | — |
| `ChannelPermissionNotificationSchema` | const | — |
| `CHANNEL_PERMISSION_REQUEST_METHOD` | const | — |
| `ChannelPermissionRequestParams` | type | — |
| `wrapChannelMessage` | function | — |
| `getEffectiveChannelAllowlist` | function | — |
| `ChannelGateResult` | type | — |
| `findChannelEntry` | function | — |
| `gateChannelServer` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ChannelAllowlistEntry` | type |
| `ChannelPermissionRequestParams` | type |
| `ChannelGateResult` | type |

---

### `channelPermissions.ts`

Permission prompts over channels (Telegram, iMessage, Discord).

Mirrors `BridgePermissionCallbacks` — when CC hits a permission dialog,
it ALSO sends the prompt via active channels and races the reply against
local UI / bridge / hooks / classifier. First resolver wins via claim().

Inbound is a structured event: the server parses the user's "yes tbxkq"
reply and emits notifications/claude/channel/permission with
{request_id, behavior}. CC never sees the reply as text — approval
requires the server to deliberately emit that specific event, not just
relay content. Servers opt in by declaring
capabilities.experimental['claude/channel/permission'].

Kenneth's "would this let Claude self-approve?": the approving party is
the human via the channel, not Claude. But the trust boundary isn't the
terminal — it's the allowlist (tengu_harbor_ledger). A compromised
channel server CAN fabricate "yes <id>" without the human seeing the
prompt. Accepted risk: a compromised channel already has unlimited
conversation-injection turns (social-engineer over time, wait for
acceptEdits, etc.); inject-then-self-approve is faster, not more
capable. The dialog slows a compromised channel; it doesn't stop one.
See PR discussion 2956440848.

**Lines**: 241  ·  **Exports**: 8  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isChannelPermissionRelayEnabled` | function | — |
| `ChannelPermissionResponse` | type | — |
| `ChannelPermissionCallbacks` | type | Which channel server the reply came from (e.g., "plugin:telegram:tg"). |
| `PERMISSION_REPLY_RE` | const | — |
| `shortRequestId` | function | — |
| `truncateForPreview` | function | — |
| `filterPermissionRelayClients` | function | — |
| `createChannelPermissionCallbacks` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ChannelPermissionResponse` | type |
| `ChannelPermissionCallbacks` | type |

---

### `claudeai.ts`

**Lines**: 165  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `fetchClaudeAIMcpConfigsIfEligible` | const | — |
| `clearClaudeAIMcpConfigsCache` | function | Clears the memoized cache for fetchClaudeAIMcpConfigsIfEligible. |
| `markClaudeAiMcpConnected` | function | — |
| `hasClaudeAiMcpEverConnected` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ClaudeAIMcpServer` | type |
| `ClaudeAIMcpServersResponse` | type |

---

### `client.ts`

**Lines**: 3349  ·  **Exports**: 28  ·  **Types**: 21

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `McpAuthError` | class | — |
| `McpToolCallError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | class | Thrown when an MCP tool returns `isError: true`. Carries the result's `_meta` |
| `isMcpSessionExpiredError` | function | Detects whether an error is an MCP "Session not found" error (HTTP 404 + JSON-RPC code -32001). |
| `clearMcpAuthCache` | function | — |
| `createClaudeAiProxyFetch` | function | — |
| `wrapFetchWithTimeout` | function | — |
| `getMcpServerConnectionBatchSize` | function | — |
| `getServerCacheKey` | function | — |
| `connectToServer` | const | — |
| `clearServerCache` | function | Clears the memoize cache for a specific server |
| `ensureConnectedClient` | function | — |
| `areMcpConfigsEqual` | function | Compares two MCP server configurations to determine if they are equivalent. |
| `mcpToolInputToAutoClassifierInput` | function | Encode MCP tool input for the auto-mode security classifier. |
| `fetchToolsForClient` | const | — |
| `fetchResourcesForClient` | const | — |
| `fetchCommandsForClient` | const | — |
| `callIdeRpc` | function | — |
| `reconnectMcpServerImpl` | function | — |
| `getMcpToolsCommandsAndResources` | function | — |
| `prefetchAllMcpResources` | function | — |
| `transformResultContent` | function | Transform result content from an MCP tool or MCP prompt into message blocks |
| `MCPResultType` | type | Processes MCP tool result into a normalized format. |
| `TransformedMCPResult` | type | Processes MCP tool result into a normalized format. |
| `inferCompactSchema` | function | Generates a compact, jq-friendly type signature for a value. |
| `transformMCPResult` | function | — |
| `processMCPResult` | function | — |
| `callMCPToolWithUrlElicitationRetry` | function | @internal Exported for testing. |
| `setupSdkMcpClients` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SSEClientTransportOptions` | type |
| `StreamableHTTPClientTransportOptions` | type |
| `FetchLike` | type |
| `Transport` | type |
| `ElicitRequestURLParams` | type |
| `ElicitResult` | type |
| `JSONRPCMessage` | type |
| `ListPromptsResult` | type |
| `ListToolsResult` | type |
| `PromptMessage` | type |
| `ResourceLink` | type |
| `Tool` | type |
| `ToolCallProgress` | type |
| `MCPToolResult` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ElicitationWaitingState` | type |
| `McpAuthCacheData` | type |
| `WsClientLike` | type |
| `MCPResultType` | type |
| `TransformedMCPResult` | type |
| `MCPToolCallResult` | type |

---

### `config.ts`

**Lines**: 1579  ·  **Exports**: 20  ·  **Types**: 10

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getEnterpriseMcpFilePath` | function | Get the path to the managed MCP configuration file |
| `unwrapCcrProxyUrl` | function | — |
| `getMcpServerSignature` | function | — |
| `dedupPluginMcpServers` | function | — |
| `dedupClaudeAiMcpServers` | function | — |
| `filterMcpServersByPolicy` | function | — |
| `addMcpConfig` | function | — |
| `removeMcpConfig` | function | — |
| `getProjectMcpConfigsFromCwd` | function | — |
| `getMcpConfigsByScope` | function | Get all MCP configurations from a specific scope |
| `getMcpConfigByName` | function | Get an MCP server configuration by name |
| `getClaudeCodeMcpConfigs` | function | — |
| `getAllMcpConfigs` | function | Get all MCP configurations across all scopes, including claude.ai servers. |
| `parseMcpConfig` | function | Parse and validate an MCP configuration object |
| `parseMcpConfigFromFilePath` | function | Parse and validate an MCP configuration from a file path |
| `doesEnterpriseMcpConfigExist` | const | — |
| `shouldAllowManagedMcpServersOnly` | function | — |
| `areMcpConfigsAllowedWithEnterpriseMcpConfig` | function | Check if all MCP servers in a config are allowed with enterprise MCP config. |
| `isMcpServerDisabled` | function | Check if an MCP server is disabled |
| `setMcpServerEnabled` | function | Enable or disable an MCP server |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SettingsJson` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ConfigScope` | type |
| `McpHTTPServerConfig` | type |
| `McpJsonConfig` | type |
| `McpServerConfig` | type |
| `McpSSEServerConfig` | type |
| `McpStdioServerConfig` | type |
| `McpWebSocketServerConfig` | type |
| `ScopedMcpServerConfig` | type |

---

### `elicitationHandler.ts`

**Lines**: 314  ·  **Exports**: 5  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ElicitationWaitingState` | type | Configuration for the waiting state shown after the user opens a URL. |
| `ElicitationRequestEvent` | type | Whether to show a visible Cancel button (e.g. for error-based retry flow) |
| `registerElicitationHandler` | function | — |
| `runElicitationHooks` | function | — |
| `runElicitationResultHooks` | function | Run ElicitationResult hooks after the user has responded, then fire a |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ElicitRequestParams` | type |
| `ElicitResult` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ElicitationWaitingState` | type |
| `ElicitationRequestEvent` | type |

---

### `envExpansion.ts`

Shared utilities for expanding environment variables in MCP server configurations
Expand environment variables in a string value
Handles ${VAR} and ${VAR:-default} syntax
@returns Object with expanded string and list of missing variables

**Lines**: 39  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `expandEnvVarsInString` | function | Expand environment variables in a string value |

---

### `headersHelper.ts`

**Lines**: 139  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getMcpHeadersFromHelper` | function | — |
| `getMcpServerHeaders` | function | — |

---

### `InProcessTransport.ts`

**Lines**: 64  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createLinkedTransportPair` | function | — |

---

### `MCPConnectionManager.tsx`

**Lines**: 73  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useMcpReconnect` | function | — |
| `useMcpToggleEnabled` | function | — |
| `MCPConnectionManager` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MCPConnectionContextValue` | interface |
| `MCPConnectionManagerProps` | interface |

---

### `mcpStringUtils.ts`

Pure string utility functions for MCP tool/server name parsing.
This file has no heavy dependencies to keep it lightweight for
consumers that only need string parsing (e.g., permissionValidation).

**Lines**: 107  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `mcpInfoFromString` | function | — |
| `getMcpPrefix` | function | Generates the MCP tool/command name prefix for a given server |
| `buildMcpToolName` | function | — |
| `getToolNameForPermissionCheck` | function | — |
| `getMcpDisplayName` | function | — |
| `extractMcpToolDisplayName` | function | Extracts just the tool/command display name from a userFacingName |

---

### `normalization.ts`

Pure utility functions for MCP name normalization.
This file has no dependencies to avoid circular imports.
Claude.ai server names are prefixed with this string

**Lines**: 24  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `normalizeNameForMCP` | function | — |

---

### `oauthPort.ts`

OAuth redirect port helpers — extracted from auth.ts to break the
auth.ts ↔ xaaIdpLogin.ts circular dependency.

**Lines**: 79  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildRedirectUri` | function | — |
| `findAvailablePort` | function | Finds an available port in the specified range for OAuth redirect |

---

### `officialRegistry.ts`

**Lines**: 73  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `prefetchOfficialMcpUrls` | function | Fire-and-forget fetch of the official MCP registry. |
| `isOfficialMcpUrl` | function | Returns true iff the given (already-normalized via getLoggingSafeMcpBaseUrl) |
| `resetOfficialMcpUrlsForTesting` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RegistryServer` | type |
| `RegistryResponse` | type |

---

### `SdkControlTransport.ts`

SDK MCP Transport Bridge

This file implements a transport bridge that allows MCP servers running in the SDK process
to communicate with the Claude Code CLI process through control messages.

## Architecture Overview

Unlike regular MCP servers that run as separate processes, SDK MCP servers run in-process
within the SDK. This requires a special transport mechanism to bridge communication between:
- The CLI process (where the MCP client runs)
- The SDK process (where the SDK MCP server runs)

## Message Flow

### CLI → SDK (via SdkControlClientTransport)
1. CLI's MCP Client calls a tool → sends JSONRPC request to SdkControlClientTransport
2. Transport wraps the message in a control request with server_name and request_id
3. Control request is sent via stdout to the SDK process
4. SDK's StructuredIO receives the control response and routes it back to the transport
5. Transport unwraps the response and returns it to the MCP Client

### SDK → CLI (via SdkControlServerTransport)
1. Query receives control request with MCP message and calls transport.onmessage
2. MCP server processes the message and calls transport.send() with response
3. Transport calls sendMcpMessage callback with the response
4. Query's callback resolves the pending promise with the response
5. Query returns the response to complete the control request

## Key Design Points

- SdkControlClientTransport: StructuredIO tracks pending requests
- SdkControlServerTransport: Query tracks pending requests
- The control request wrapper includes server_name to route to the correct SDK server
- The system supports multiple SDK MCP servers running simultaneously
- Message IDs are preserved through the entire flow for proper correlation

**Lines**: 137  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SendMcpMessageCallback` | type | Callback function to send an MCP message and get the response |
| `SdkControlClientTransport` | class | — |
| `SdkControlServerTransport` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SendMcpMessageCallback` | type |

---

### `types.ts`

**Lines**: 259  ·  **Exports**: 35  ·  **Types**: 23

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ConfigScopeSchema` | const | — |
| `ConfigScope` | type | — |
| `TransportSchema` | const | — |
| `Transport` | type | — |
| `McpStdioServerConfigSchema` | const | — |
| `McpSSEServerConfigSchema` | const | — |
| `McpSSEIDEServerConfigSchema` | const | — |
| `McpWebSocketIDEServerConfigSchema` | const | — |
| `McpHTTPServerConfigSchema` | const | — |
| `McpWebSocketServerConfigSchema` | const | — |
| `McpSdkServerConfigSchema` | const | — |
| `McpClaudeAIProxyServerConfigSchema` | const | — |
| `McpServerConfigSchema` | const | — |
| `McpStdioServerConfig` | type | — |
| `McpSSEServerConfig` | type | — |
| `McpSSEIDEServerConfig` | type | — |
| `McpWebSocketIDEServerConfig` | type | — |
| `McpHTTPServerConfig` | type | — |
| `McpWebSocketServerConfig` | type | — |
| `McpSdkServerConfig` | type | — |
| `McpClaudeAIProxyServerConfig` | type | — |
| `McpServerConfig` | type | — |
| `ScopedMcpServerConfig` | type | — |
| `McpJsonConfigSchema` | const | — |
| `McpJsonConfig` | type | — |
| `ConnectedMCPServer` | type | — |
| `FailedMCPServer` | type | — |
| `NeedsAuthMCPServer` | type | — |
| `PendingMCPServer` | type | — |
| `DisabledMCPServer` | type | — |
| `MCPServerConnection` | type | — |
| `ServerResource` | type | — |
| `SerializedTool` | interface | — |
| `SerializedClient` | interface | — |
| `MCPCliState` | interface | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ConfigScope` | type |
| `Transport` | type |
| `McpStdioServerConfig` | type |
| `McpSSEServerConfig` | type |
| `McpSSEIDEServerConfig` | type |
| `McpWebSocketIDEServerConfig` | type |
| `McpHTTPServerConfig` | type |
| `McpWebSocketServerConfig` | type |
| `McpSdkServerConfig` | type |
| `McpClaudeAIProxyServerConfig` | type |
| `McpServerConfig` | type |
| `ScopedMcpServerConfig` | type |
| `McpJsonConfig` | type |
| `ConnectedMCPServer` | type |
| `FailedMCPServer` | type |
| `NeedsAuthMCPServer` | type |
| `PendingMCPServer` | type |
| `DisabledMCPServer` | type |
| `MCPServerConnection` | type |
| `ServerResource` | type |
| `SerializedTool` | interface |
| `SerializedClient` | interface |
| `MCPCliState` | interface |

---

### `useManageMCPConnections.ts`

**Lines**: 1142  ·  **Exports**: 1  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useManageMCPConnections` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ChannelPermissionCallbacks` | type |
| `PendingUpdate` | type |

---

### `utils.ts`

**Lines**: 576  ·  **Exports**: 22  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `filterToolsByServer` | function | — |
| `commandBelongsToServer` | function | — |
| `filterCommandsByServer` | function | — |
| `filterMcpPromptsByServer` | function | — |
| `filterResourcesByServer` | function | — |
| `excludeToolsByServer` | function | — |
| `excludeCommandsByServer` | function | — |
| `excludeResourcesByServer` | function | — |
| `hashMcpConfig` | function | — |
| `excludeStalePluginClients` | function | — |
| `isToolFromMcpServer` | function | — |
| `isMcpTool` | function | Checks if a tool belongs to any MCP server |
| `isMcpCommand` | function | Checks if a command belongs to any MCP server |
| `describeMcpConfigFilePath` | function | Describe the file path for a given MCP config scope. |
| `getScopeLabel` | function | — |
| `ensureConfigScope` | function | — |
| `ensureTransport` | function | — |
| `parseHeaders` | function | — |
| `getProjectMcpServerStatus` | function | — |
| `getMcpServerScopeFromToolName` | function | Get the scope/settings source for an MCP server from a tool name |
| `extractAgentMcpServers` | function | — |
| `getLoggingSafeMcpBaseUrl` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ConfigScope` | type |
| `MCPServerConnection` | type |
| `McpHTTPServerConfig` | type |
| `McpServerConfig` | type |
| `McpSSEServerConfig` | type |
| `McpStdioServerConfig` | type |
| `McpWebSocketServerConfig` | type |
| `ScopedMcpServerConfig` | type |
| `ServerResource` | type |

---

### `vscodeSdkMcp.ts`

**Lines**: 113  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LogEventNotificationSchema` | const | — |
| `notifyVscodeFileUpdated` | function | Sends a file_updated notification to the VSCode MCP server. This is used to |
| `setupVscodeSdkMcp` | function | Sets up the speicial internal VSCode MCP for bidirectional communication using notifications. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AutoModeEnabledState` | type |

---

### `xaa.ts`

Cross-App Access (XAA) / Enterprise Managed Authorization (SEP-990)

Obtains an MCP access token WITHOUT a browser consent screen by chaining:
  1. RFC 8693 Token Exchange at the IdP: id_token → ID-JAG
  2. RFC 7523 JWT Bearer Grant at the AS: ID-JAG → access_token

Spec refs:
  - ID-JAG (IETF draft): https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/
  - MCP ext-auth (SEP-990): https://github.com/modelcontextprotocol/ext-auth
  - RFC 8693 (Token Exchange), RFC 7523 (JWT Bearer), RFC 9728 (PRM)

Reference impl: ~/code/mcp/conformance/examples/clients/typescript/everything-client.ts:375-522

Structure: four Layer-2 ops (aligned with TS SDK PR #1593's Layer-2 shapes so
a future SDK swap is mechanical) + one Layer-3 orchestrator that composes them.

**Lines**: 512  ·  **Exports**: 12  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `XaaTokenExchangeError` | class | — |
| `ProtectedResourceMetadata` | type | — |
| `discoverProtectedResource` | function | RFC 9728 PRM discovery via SDK, plus RFC 9728 §3.3 resource-mismatch |
| `AuthorizationServerMetadata` | type | — |
| `discoverAuthorizationServer` | function | AS metadata discovery via SDK (RFC 8414 + OIDC fallback), plus RFC 8414 |
| `JwtAuthGrantResult` | type | — |
| `requestJwtAuthorizationGrant` | function | — |
| `XaaTokenResult` | type | — |
| `XaaResult` | type | — |
| `exchangeJwtAuthGrant` | function | — |
| `XaaConfig` | type | Config needed to run the full XAA orchestrator. |
| `performCrossAppAccess` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ProtectedResourceMetadata` | type |
| `AuthorizationServerMetadata` | type |
| `JwtAuthGrantResult` | type |
| `XaaTokenResult` | type |
| `XaaResult` | type |
| `XaaConfig` | type |

---

### `xaaIdpLogin.ts`

XAA IdP Login — acquires an OIDC id_token from an enterprise IdP via the
standard authorization_code + PKCE flow, then caches it by IdP issuer.

This is the "one browser pop" in the XAA value prop: one IdP login → N silent
MCP server auths. The id_token is cached in the keychain and reused until expiry.

**Lines**: 488  ·  **Exports**: 13  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isXaaEnabled` | function | — |
| `XaaIdpSettings` | type | — |
| `getXaaIdpSettings` | function | Typed accessor for settings.xaaIdp. The field is env-gated in SettingsSchema |
| `IdpLoginOptions` | type | — |
| `issuerKey` | function | — |
| `getCachedIdpIdToken` | function | Read a cached id_token for the given IdP issuer from secure storage. |
| `saveIdpIdTokenFromJwt` | function | — |
| `clearIdpIdToken` | function | — |
| `saveIdpClientSecret` | function | — |
| `getIdpClientSecret` | function | Read the IdP client secret for the given issuer from secure storage. |
| `clearIdpClientSecret` | function | Remove the IdP client secret for the given issuer from secure storage. |
| `discoverOidc` | function | — |
| `acquireIdpIdToken` | function | Acquire an id_token from the IdP: return cached if valid, otherwise run |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OAuthClientInformation` | type |
| `OpenIdProviderDiscoveryMetadata` | type |
| `XaaIdpSettings` | type |
| `IdpLoginOptions` | type |

---

