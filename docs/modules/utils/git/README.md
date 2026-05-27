### `utils/git`

Filesystem-based git state reading — avoids spawning git subprocesses.

**Path**: `utils` › `git`

**Files**: 3  ·  **Exports**: 23  ·  **Lines**: 1078

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`gitConfigParser.ts`](#gitConfigParserts) | 278 | 2 | Lightweight parser for .git/config files. |
| [`gitFilesystem.ts`](#gitFilesystemts) | 700 | 18 | Filesystem-based git state reading — avoids spawning git subprocesses. |
| [`gitignore.ts`](#gitignorets) | 100 | 3 | — |

### `gitConfigParser.ts`

Lightweight parser for .git/config files.

Verified against git's config.c:
  - Section names: case-insensitive, alphanumeric + hyphen
  - Subsection names (quoted): case-sensitive, backslash escapes (\\ and \")
  - Key names: case-insensitive, alphanumeric + hyphen
  - Values: optional quoting, inline comments (# or ;), backslash escapes

**Lines**: 278  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseGitConfigValue` | function | Parse a single value from .git/config. |
| `parseConfigString` | function | Parse a config value from an in-memory config string. |

---

### `gitFilesystem.ts`

Filesystem-based git state reading — avoids spawning git subprocesses.

Covers: resolving .git directories (including worktrees/submodules),
parsing HEAD, resolving refs via loose files and packed-refs,
and the GitHeadWatcher that caches branch/SHA with fs.watchFile.

Correctness notes (verified against git source):
  - HEAD: `ref: refs/heads/<branch>\n` or raw SHA (refs/files-backend.c)
  - Packed-refs: `<sha> <refname>\n`, skip `#` and `^` lines (packed-backend.c)
  - .git file (worktree): `gitdir: <path>\n` with optional relative path (setup.c)
  - Shallow: mere existence of `<commonDir>/shallow` means shallow (shallow.c)

**Lines**: 700  ·  **Exports**: 18  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `clearResolveGitDirCache` | function | Clear cached git dir resolutions. Exported for testing only. |
| `resolveGitDir` | function | Resolve the actual .git directory for a repo. |
| `isSafeRefName` | function | — |
| `isValidGitSha` | function | — |
| `readGitHead` | function | — |
| `resolveRef` | function | — |
| `getCommonDir` | function | Read the `commondir` file to find the shared git directory. |
| `readRawSymref` | function | Read a raw symref file and extract the branch name after a known prefix. |
| `getCachedBranch` | function | — |
| `getCachedHead` | function | — |
| `getCachedRemoteUrl` | function | — |
| `getCachedDefaultBranch` | function | — |
| `resetGitFileWatcher` | function | Reset the git file watcher state. For testing only. |
| `getHeadForDir` | function | Read the HEAD SHA for an arbitrary directory (not using the watcher). |
| `readWorktreeHeadSha` | function | — |
| `getRemoteUrlForDir` | function | Read the remote origin URL for an arbitrary directory via .git/config. |
| `isShallowClone` | function | Check if we're in a shallow clone by looking for <commonDir>/shallow. |
| `getWorktreeCountFromFs` | function | Count worktrees by reading <commonDir>/worktrees/ directory. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CacheEntry` | type |

---

### `gitignore.ts`

**Lines**: 100  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isPathGitignored` | function | — |
| `getGlobalGitignorePath` | function | Gets the path to the global gitignore file (.config/git/ignore) |
| `addFileGlobRuleToGitignore` | function | — |

---

