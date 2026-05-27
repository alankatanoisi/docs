### `utils/claudeInChrome`

Chrome Native Host - Pure TypeScript Implementation

**Path**: `utils` › `claudeInChrome`

**Files**: 7  ·  **Exports**: 38  ·  **Lines**: 2344

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`chromeNativeHost.ts`](#chromeNativeHostts) | 528 | 2 | Chrome Native Host - Pure TypeScript Implementation |
| [`common.ts`](#commonts) | 541 | 14 | — |
| [`mcpServer.ts`](#mcpServerts) | 294 | 2 | — |
| [`prompt.ts`](#promptts) | 84 | 5 | — |
| [`setup.ts`](#setupts) | 401 | 5 | — |
| [`setupPortable.ts`](#setupPortablets) | 234 | 7 | — |
| [`toolRendering.tsx`](#toolRenderingtsx) | 262 | 3 | — |

### `chromeNativeHost.ts`

Chrome Native Host - Pure TypeScript Implementation

This module provides the Chrome native messaging host functionality,
previously implemented as a Rust NAPI binding but now in pure TypeScript.

**Lines**: 528  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `sendChromeMessage` | function | Send a message to stdout (Chrome native messaging protocol) |
| `runChromeNativeHost` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ToolRequest` | type |
| `McpClient` | type |

---

### `common.ts`

**Lines**: 541  ·  **Exports**: 14  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CLAUDE_IN_CHROME_MCP_SERVER_NAME` | const | — |
| `CHROMIUM_BROWSERS` | const | — |
| `BROWSER_DETECTION_ORDER` | const | — |
| `getAllBrowserDataPaths` | function | Get all browser data paths to check for extension installation |
| `getAllNativeMessagingHostsDirs` | function | Get native messaging host directories for all supported browsers |
| `getAllWindowsRegistryKeys` | function | Get Windows registry keys for all supported browsers |
| `detectAvailableBrowser` | function | Detect which browser to use for opening URLs |
| `isClaudeInChromeMCPServer` | function | — |
| `trackClaudeInChromeTabId` | function | — |
| `isTrackedClaudeInChromeTabId` | function | — |
| `openInChrome` | function | — |
| `getSocketDir` | function | Get the socket directory path (Unix only) |
| `getSecureSocketPath` | function | Get the socket path (Unix) or pipe name (Windows) |
| `getAllSocketPaths` | function | Get all socket paths including PID-based sockets in the directory |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BrowserConfig` | type |

---

### `mcpServer.ts`

**Lines**: 294  ·  **Exports**: 2  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createChromeContext` | function | Build the ClaudeForChromeContext used by both the subprocess MCP server |
| `runClaudeInChromeMcpServer` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ClaudeForChromeContext` | type |
| `Logger` | type |
| `PermissionMode` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `prompt.ts`

**Lines**: 84  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BASE_CHROME_PROMPT` | const | — |
| `CHROME_TOOL_SEARCH_INSTRUCTIONS` | const | Additional instructions for chrome tools when tool search is enabled. |
| `getChromeSystemPrompt` | function | Get the base chrome system prompt (without tool search instructions). |
| `CLAUDE_IN_CHROME_SKILL_HINT` | const | Minimal hint about Claude in Chrome skill availability. This is injected at startup when the extensi |
| `CLAUDE_IN_CHROME_SKILL_HINT_WITH_WEBBROWSER` | const | Variant when the built-in WebBrowser tool is also available — steer |

---

### `setup.ts`

**Lines**: 401  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `shouldEnableClaudeInChrome` | function | — |
| `shouldAutoEnableClaudeInChrome` | function | — |
| `setupClaudeInChrome` | function | Setup Claude in Chrome MCP server and tools |
| `installChromeNativeHostManifest` | function | — |
| `isChromeExtensionInstalled` | function | — |

---

### `setupPortable.ts`

**Lines**: 234  ·  **Exports**: 7  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CHROME_EXTENSION_URL` | const | — |
| `ChromiumBrowser` | type | — |
| `BrowserPath` | type | — |
| `getAllBrowserDataPathsPortable` | function | Get all browser data paths to check for extension installation. |
| `detectExtensionInstallationPortable` | function | — |
| `isChromeExtensionInstalledPortable` | function | Simple wrapper that returns just the boolean result |
| `isChromeExtensionInstalled` | function | Convenience function that gets browser paths automatically. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ChromiumBrowser` | type |
| `BrowserPath` | type |
| `Logger` | type |
| `BrowserDataConfig` | type |

---

### `toolRendering.tsx`

**Lines**: 262  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ChromeToolName` | type | All tool names from BROWSER_TOOLS in @ant/claude-for-chrome-mcp. |
| `renderChromeToolResultMessage` | function | Custom tool result message rendering for claude-in-chrome tools. |
| `getClaudeInChromeMCPToolOverrides` | function | Returns tool method overrides for Claude in Chrome MCP tools. Use this to customize |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ChromeToolName` | type |

---

