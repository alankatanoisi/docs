### `utils/suggestions`

**Path**: `utils` › `suggestions`

**Files**: 5  ·  **Exports**: 33  ·  **Lines**: 1218

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`commandSuggestions.ts`](#commandSuggestionsts) | 568 | 9 | — |
| [`directoryCompletion.ts`](#directoryCompletionts) | 264 | 12 | — |
| [`shellHistoryCompletion.ts`](#shellHistoryCompletionts) | 120 | 4 | — |
| [`skillUsageTracking.ts`](#skillUsageTrackingts) | 56 | 2 | — |
| [`slackChannelSuggestions.ts`](#slackChannelSuggestionsts) | 210 | 6 | — |

### `commandSuggestions.ts`

**Lines**: 568  ·  **Exports**: 9  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MidInputSlashCommand` | type | Represents a slash command found mid-input (not at the start) |
| `findMidInputSlashCommand` | function | — |
| `getBestCommandMatch` | function | — |
| `isCommandInput` | function | Checks if input is a command (starts with slash) |
| `hasCommandArgs` | function | Checks if a command input has arguments |
| `formatCommand` | function | Formats a command with proper notation |
| `generateCommandSuggestions` | function | Generate command suggestions based on input |
| `applyCommandSuggestion` | function | Apply selected command to input |
| `findSlashCommandPositions` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Command` | type |
| `CommandSearchItem` | type |
| `MidInputSlashCommand` | type |

---

### `directoryCompletion.ts`

**Lines**: 264  ·  **Exports**: 12  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DirectoryEntry` | type | — |
| `PathEntry` | type | — |
| `CompletionOptions` | type | — |
| `PathCompletionOptions` | type | — |
| `parsePartialPath` | function | Parses a partial path into directory and prefix components |
| `scanDirectory` | function | Scans a directory and returns subdirectories |
| `getDirectoryCompletions` | function | Main function to get directory completion suggestions |
| `clearDirectoryCache` | function | Clears the directory cache |
| `isPathLikeToken` | function | Checks if a string looks like a path (starts with path-like prefixes) |
| `scanDirectoryForPaths` | function | Scans a directory and returns both files and subdirectories |
| `getPathCompletions` | function | Get path completion suggestions for files and directories |
| `clearPathCache` | function | Clears both directory and path caches |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DirectoryEntry` | type |
| `PathEntry` | type |
| `CompletionOptions` | type |
| `PathCompletionOptions` | type |
| `ParsedPath` | type |

---

### `shellHistoryCompletion.ts`

**Lines**: 120  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ShellHistoryMatch` | type | Result of shell history completion lookup |
| `clearShellHistoryCache` | function | Clear the shell history cache (useful when history is updated) |
| `prependToShellHistoryCache` | function | — |
| `getShellHistoryCompletion` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ShellHistoryMatch` | type |

---

### `skillUsageTracking.ts`

**Lines**: 56  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `recordSkillUsage` | function | Records a skill usage for ranking purposes. |
| `getSkillUsageScore` | function | — |

---

### `slackChannelSuggestions.ts`

**Lines**: 210  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `subscribeKnownChannels` | const | — |
| `hasSlackMcpServer` | function | — |
| `getKnownChannelsVersion` | function | — |
| `findSlackChannelPositions` | function | — |
| `getSlackChannelSuggestions` | function | — |
| `clearSlackChannelCache` | function | — |

---

