#### `utils/settings/mdm`

MDM (Mobile Device Management) profile enforcement for Claude Code managed settings.

**Path**: `utils` › `settings` › `mdm`

**Files**: 3  ·  **Exports**: 21  ·  **Lines**: 530

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`constants.ts`](#constantsts) | 82 | 8 | Shared constants and path builders for MDM settings modules. |
| [`rawRead.ts`](#rawReadts) | 131 | 4 | Minimal module for firing MDM subprocess reads without blocking the event loop. |
| [`settings.ts`](#settingsts) | 317 | 9 | MDM (Mobile Device Management) profile enforcement for Claude Code managed settings. |

### `constants.ts`

Shared constants and path builders for MDM settings modules.

This module has ZERO heavy imports (only `os`) — safe to use from mdmRawRead.ts.
Both mdmRawRead.ts and mdmSettings.ts import from here to avoid duplication.

**Lines**: 82  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MACOS_PREFERENCE_DOMAIN` | const | macOS preference domain for Claude Code MDM profiles. |
| `WINDOWS_REGISTRY_KEY_PATH_HKLM` | const | — |
| `WINDOWS_REGISTRY_KEY_PATH_HKCU` | const | — |
| `WINDOWS_REGISTRY_VALUE_NAME` | const | Windows registry value name containing the JSON settings blob. |
| `PLUTIL_PATH` | const | Path to macOS plutil binary. |
| `PLUTIL_ARGS_PREFIX` | const | Arguments for plutil to convert plist to JSON on stdout (append plist path). |
| `MDM_SUBPROCESS_TIMEOUT_MS` | const | Subprocess timeout in milliseconds. |
| `getMacOSPlistPaths` | function | Build the list of macOS plist paths in priority order (highest first). |

---

### `rawRead.ts`

Minimal module for firing MDM subprocess reads without blocking the event loop.
Has minimal imports — only child_process, fs, and mdmConstants (which only imports os).

Two usage patterns:
1. Startup: startMdmRawRead() fires at main.tsx module evaluation, results consumed later via getMdmRawReadPromise()
2. Poll/fallback: fireRawRead() creates a fresh read on demand (used by changeDetector and SDK entrypoint)

Raw stdout is consumed by mdmSettings.ts via consumeRawReadResult().

**Lines**: 131  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RawReadResult` | type | — |
| `fireRawRead` | function | — |
| `startMdmRawRead` | function | Fire raw subprocess reads once for startup. Called at main.tsx module evaluation. |
| `getMdmRawReadPromise` | function | Get the startup promise. Returns null if startMdmRawRead() wasn't called. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RawReadResult` | type |

---

### `settings.ts`

MDM (Mobile Device Management) profile enforcement for Claude Code managed settings.

Reads enterprise settings from OS-level MDM configuration:
- macOS: `com.anthropic.claudecode` preference domain
  (MDM profiles at /Library/Managed Preferences/ only — not user-writable ~/Library/Preferences/)
- Windows: `HKLM\SOFTWARE\Policies\ClaudeCode` (admin-only)
  and `HKCU\SOFTWARE\Policies\ClaudeCode` (user-writable, lowest priority)
- Linux: No MDM equivalent (uses /etc/claude-code/managed-settings.json instead)

Policy settings use "first source wins" — the highest-priority source that exists
provides all policy settings. Priority (highest to lowest):
  remote → HKLM/plist → managed-settings.json → HKCU

Architecture:
  constants.ts — shared constants and plist path builder (zero heavy imports)
  rawRead.ts   — subprocess I/O only (zero heavy imports, fires at main.tsx evaluation)
  settings.ts  — parsing, caching, first-source-wins logic (this file)

**Lines**: 317  ·  **Exports**: 9  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startMdmSettingsLoad` | function | Kick off async MDM/HKCU reads. Call this as early as possible in |
| `ensureMdmSettingsLoaded` | function | Await the in-flight MDM load. Call this before the first settings read. |
| `getMdmSettings` | function | — |
| `getHkcuSettings` | function | Read HKCU registry settings (user-writable, lowest policy priority). |
| `clearMdmSettingsCache` | function | Clear the MDM and HKCU settings caches, forcing a fresh read on next load. |
| `setMdmSettingsCache` | function | Update the session caches directly. Used by the change detector poll. |
| `refreshMdmSettings` | function | Fire a fresh MDM subprocess read and parse the results. |
| `parseCommandOutputAsSettings` | function | Parse JSON command output (plutil stdout or registry JSON value) into SettingsJson. |
| `parseRegQueryStdout` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ValidationError` | type |
| `RawReadResult` | type |
| `MdmResult` | type |

---

