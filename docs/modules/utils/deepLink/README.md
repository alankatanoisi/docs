### `utils/deepLink`

**Path**: `utils` › `deepLink`

**Files**: 6  ·  **Exports**: 17  ·  **Lines**: 1394

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`banner.ts`](#bannerts) | 124 | 3 | Deep Link Origin Banner |
| [`parseDeepLink.ts`](#parseDeepLinkts) | 171 | 4 | Deep Link URI Parser |
| [`protocolHandler.ts`](#protocolHandlerts) | 137 | 2 | Protocol Handler |
| [`registerProtocol.ts`](#registerProtocolts) | 349 | 4 | Protocol Handler Registration |
| [`terminalLauncher.ts`](#terminalLauncherts) | 558 | 3 | Terminal Launcher |
| [`terminalPreference.ts`](#terminalPreferencets) | 55 | 1 | Terminal preference capture for deep link handling. |

### `banner.ts`

Deep Link Origin Banner

Builds the warning text shown when a session was opened by an external
claude-cli:// deep link. Linux xdg-open and browsers with "always allow"
set dispatch the link with no OS-level confirmation, so the application
provides its own provenance signal — mirroring claude.ai's security
interstitial for external-source prefills.

The user must press Enter to submit; this banner primes them to read the
prompt (which may use homoglyphs or padding to hide instructions) and
notice which directory — and therefore which CLAUDE.md — was loaded.

**Lines**: 124  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DeepLinkBannerInfo` | type | — |
| `buildDeepLinkBanner` | function | — |
| `readLastFetchTime` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DeepLinkBannerInfo` | type |

---

### `parseDeepLink.ts`

Deep Link URI Parser

Parses `claude-cli://open` URIs. All parameters are optional:
  q    — pre-fill the prompt input (not submitted)
  cwd  — working directory (absolute path)
  repo — owner/name slug, resolved against githubRepoPaths config

Examples:
  claude-cli://open
  claude-cli://open?q=hello+world
  claude-cli://open?q=fix+tests&repo=owner/repo
  claude-cli://open?cwd=/path/to/project

Security: values are URL-decoded, Unicode-sanitized, and rejected if they
contain ASCII control characters (newlines etc. can act as command
separators). All values are single-quote shell-escaped at the point of
use (terminalLauncher.ts) — that escaping is the injection boundary.

**Lines**: 171  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DEEP_LINK_PROTOCOL` | const | — |
| `DeepLinkAction` | type | — |
| `parseDeepLink` | function | Parse a claude-cli:// URI into a structured action. |
| `buildDeepLink` | function | Build a claude-cli:// deep link URL. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DeepLinkAction` | type |

---

### `protocolHandler.ts`

Protocol Handler

Entry point for `claude --handle-uri <url>`. When the OS invokes claude
with a `claude-cli://` URL, this module:
  1. Parses the URI into a structured action
  2. Detects the user's terminal emulator
  3. Opens a new terminal window running claude with the appropriate args

This runs in a headless context (no TTY) because the OS launches the binary
directly — there is no terminal attached.

**Lines**: 137  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `handleDeepLinkUri` | function | — |
| `handleUrlSchemeLaunch` | function | — |

---

### `registerProtocol.ts`

Protocol Handler Registration

Registers the `claude-cli://` custom URI scheme with the OS,
so that clicking a `claude-cli://` link in a browser (or any app) will
invoke `claude --handle-uri <url>`.

Platform details:
  macOS  — Creates a minimal .app trampoline in ~/Applications with
           CFBundleURLTypes in its Info.plist
  Linux  — Creates a .desktop file in $XDG_DATA_HOME/applications
           (default ~/.local/share/applications) and registers it with xdg-mime
  Windows — Writes registry keys under HKEY_CURRENT_USER\Software\Classes

**Lines**: 349  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MACOS_BUNDLE_ID` | const | — |
| `registerProtocolHandler` | function | Register the `claude-cli://` protocol handler with the operating system. |
| `isProtocolHandlerCurrent` | function | — |
| `ensureDeepLinkProtocolRegistered` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `terminalLauncher.ts`

Terminal Launcher

Detects the user's preferred terminal emulator and launches Claude Code
inside it. Used by the deep link protocol handler when invoked by the OS
(i.e., not already running inside a terminal).

Platform support:
  macOS  — Terminal.app, iTerm2, Ghostty, Kitty, Alacritty, WezTerm
  Linux  — $TERMINAL, x-terminal-emulator, gnome-terminal, konsole, etc.
  Windows — Windows Terminal (wt.exe), PowerShell, cmd.exe

**Lines**: 558  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TerminalInfo` | type | — |
| `detectTerminal` | function | Detect the user's preferred terminal emulator. |
| `launchInTerminal` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TerminalInfo` | type |

---

### `terminalPreference.ts`

Terminal preference capture for deep link handling.

Separate from terminalLauncher.ts so interactiveHelpers.tsx can import
this without pulling the full launcher module into the startup path
(which would defeat LODESTONE tree-shaking).

**Lines**: 55  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `updateDeepLinkTerminalPreference` | function | — |

---

