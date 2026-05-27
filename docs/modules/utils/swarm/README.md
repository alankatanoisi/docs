### `utils/swarm`

Synchronized Permission Prompts for Agent Swarms

**Path**: `utils` › `swarm`

**Files**: 13  ·  **Exports**: 93  ·  **Lines**: 4499

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`constants.ts`](#constantsts) | 34 | 9 | — |
| [`inProcessRunner.ts`](#inProcessRunnerts) | 1553 | 4 | In-process teammate runner |
| [`It2SetupPrompt.tsx`](#It2SetupPrompttsx) | 380 | 1 | — |
| [`leaderPermissionBridge.ts`](#leaderPermissionBridgets) | 55 | 8 | Leader Permission Bridge |
| [`permissionSync.ts`](#permissionSyncts) | 929 | 24 | Synchronized Permission Prompts for Agent Swarms |
| [`reconnection.ts`](#reconnectionts) | 120 | 2 | Swarm Reconnection Module |
| [`spawnInProcess.ts`](#spawnInProcessts) | 329 | 5 | In-process teammate spawning |
| [`spawnUtils.ts`](#spawnUtilsts) | 147 | 3 | Shared utilities for spawning teammates across different backends. |
| [`teamHelpers.ts`](#teamHelpersts) | 684 | 27 | — |
| [`teammateInit.ts`](#teammateInitts) | 130 | 1 | Teammate Initialization Module |
| [`teammateLayoutManager.ts`](#teammateLayoutManagerts) | 108 | 7 | — |
| [`teammateModel.ts`](#teammateModelts) | 11 | 1 | — |
| [`teammatePromptAddendum.ts`](#teammatePromptAddendumts) | 19 | 1 | Teammate-specific system prompt addendum. |

### Subdirectories

- [`backends/`](backends/README.md) — 9 files

### `constants.ts`

**Lines**: 34  ·  **Exports**: 9  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TEAM_LEAD_NAME` | const | — |
| `SWARM_SESSION_NAME` | const | — |
| `SWARM_VIEW_WINDOW_NAME` | const | — |
| `TMUX_COMMAND` | const | — |
| `HIDDEN_SESSION_NAME` | const | — |
| `getSwarmSocketName` | function | Gets the socket name for external swarm sessions (when user is not in tmux). |
| `TEAMMATE_COMMAND_ENV_VAR` | const | Environment variable to override the command used to spawn teammate instances. |
| `TEAMMATE_COLOR_ENV_VAR` | const | Environment variable set on spawned teammates to indicate their assigned color. |
| `PLAN_MODE_REQUIRED_ENV_VAR` | const | Environment variable set on spawned teammates to require plan mode before implementation. |

---

### `inProcessRunner.ts`

In-process teammate runner

Wraps runAgent() for in-process teammates, providing:
- AsyncLocalStorage-based context isolation via runWithTeammateContext()
- Progress tracking and AppState updates
- Idle notification to leader when complete
- Plan mode approval flow support
- Cleanup on completion or abort

**Lines**: 1553  ·  **Exports**: 4  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InProcessRunnerConfig` | type | Configuration for running an in-process teammate. |
| `InProcessRunnerResult` | type | Result from running an in-process teammate. |
| `runInProcessTeammate` | function | — |
| `startInProcessTeammate` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `SetAppStateFn` | type |
| `InProcessRunnerConfig` | type |
| `InProcessRunnerResult` | type |
| `WaitResult` | type |

---

### `It2SetupPrompt.tsx`

**Lines**: 380  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `It2SetupPrompt` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetupStep` | type |
| `Props` | type |

---

### `leaderPermissionBridge.ts`

Leader Permission Bridge

Module-level bridge that allows the REPL to register its setToolUseConfirmQueue
and setToolPermissionContext functions for in-process teammates to use.

When an in-process teammate requests permissions, it uses the standard
ToolUseConfirm dialog rather than the worker permission badge. This bridge
makes the REPL's queue setter and permission context setter accessible
from non-React code in the in-process runner.

**Lines**: 55  ·  **Exports**: 8  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SetToolUseConfirmQueueFn` | type | — |
| `SetToolPermissionContextFn` | type | — |
| `registerLeaderToolUseConfirmQueue` | function | — |
| `getLeaderToolUseConfirmQueue` | function | — |
| `unregisterLeaderToolUseConfirmQueue` | function | — |
| `registerLeaderSetToolPermissionContext` | function | — |
| `getLeaderSetToolPermissionContext` | function | — |
| `unregisterLeaderSetToolPermissionContext` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetToolUseConfirmQueueFn` | type |
| `SetToolPermissionContextFn` | type |

---

### `permissionSync.ts`

Synchronized Permission Prompts for Agent Swarms

This module provides infrastructure for coordinating permission prompts across
multiple agents in a swarm. When a worker agent needs permission for a tool use,
it can forward the request to the team leader, who can then approve or deny it.

The system uses the teammate mailbox for message passing:
- Workers send permission requests to the leader's mailbox
- Leaders send permission responses to the worker's mailbox

Flow:
1. Worker agent encounters a permission prompt
2. Worker sends a permission_request message to the leader's mailbox
3. Leader polls for mailbox messages and detects permission requests
4. User approves/denies via the leader's UI
5. Leader sends a permission_response message to the worker's mailbox
6. Worker polls mailbox for responses and continues execution

**Lines**: 929  ·  **Exports**: 24  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SwarmPermissionRequestSchema` | const | Full request schema for a permission request from a worker to the leader |
| `SwarmPermissionRequest` | type | Timestamp when request was created |
| `PermissionResolution` | type | Resolution data returned when leader/worker resolves a request |
| `getPermissionDir` | function | Get the base directory for a team's permission requests |
| `generateRequestId` | function | Generate a unique request ID |
| `createPermissionRequest` | function | Create a new SwarmPermissionRequest object |
| `writePermissionRequest` | function | — |
| `readPendingPermissions` | function | Read all pending permission requests for a team |
| `readResolvedPermission` | function | — |
| `resolvePermission` | function | — |
| `cleanupOldResolutions` | function | — |
| `PermissionResponse` | type | Legacy response type for worker polling |
| `pollForResponse` | function | — |
| `removeWorkerResponse` | function | Remove a worker's response after processing |
| `isTeamLeader` | function | Check if the current agent is a team leader |
| `isSwarmWorker` | function | Check if the current agent is a worker in a swarm |
| `deleteResolvedPermission` | function | Delete a resolved permission file |
| `submitPermissionRequest` | const | Submit a permission request (alias for writePermissionRequest) |
| `getLeaderName` | function | Get the leader's name from the team file |
| `sendPermissionRequestViaMailbox` | function | — |
| `sendPermissionResponseViaMailbox` | function | — |
| `generateSandboxRequestId` | function | Generate a unique sandbox permission request ID |
| `sendSandboxPermissionRequestViaMailbox` | function | — |
| `sendSandboxPermissionResponseViaMailbox` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SwarmPermissionRequest` | type |
| `PermissionResolution` | type |
| `PermissionResponse` | type |

---

### `reconnection.ts`

Swarm Reconnection Module

Handles initialization of swarm context for teammates.
- Fresh spawns: Initialize from CLI args (set in main.tsx via dynamicTeamContext)
- Resumed sessions: Initialize from teamName/agentName stored in the transcript

**Lines**: 120  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `computeInitialTeamContext` | function | — |
| `initializeTeammateContextFromSession` | function | — |

---

### `spawnInProcess.ts`

In-process teammate spawning

Creates and registers an in-process teammate task. Unlike process-based
teammates (tmux/iTerm2), in-process teammates run in the same Node.js
process using AsyncLocalStorage for context isolation.

The actual agent execution loop is handled by InProcessTeammateTask
component (Task #14). This module handles:
1. Creating TeammateContext
2. Creating linked AbortController
3. Registering InProcessTeammateTaskState in AppState
4. Returning spawn result for backend

**Lines**: 329  ·  **Exports**: 5  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SpawnContext` | type | Minimal context required for spawning an in-process teammate. |
| `InProcessSpawnConfig` | type | Configuration for spawning an in-process teammate. |
| `InProcessSpawnOutput` | type | Result from spawning an in-process teammate. |
| `spawnInProcessTeammate` | function | — |
| `killInProcessTeammate` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetAppStateFn` | type |
| `SpawnContext` | type |
| `InProcessSpawnConfig` | type |
| `InProcessSpawnOutput` | type |

---

### `spawnUtils.ts`

Shared utilities for spawning teammates across different backends.

**Lines**: 147  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getTeammateCommand` | function | Gets the command to use for spawning teammate processes. |
| `buildInheritedCliFlags` | function | — |
| `buildInheritedEnvVars` | function | Builds the `env KEY=VALUE ...` string for teammate spawn commands. |

---

### `teamHelpers.ts`

**Lines**: 684  ·  **Exports**: 27  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `inputSchema` | const | — |
| `SpawnTeamOutput` | type | — |
| `CleanupOutput` | type | — |
| `TeamAllowedPath` | type | — |
| `TeamFile` | type | — |
| `Input` | type | — |
| `Output` | type | — |
| `sanitizeName` | function | Sanitizes a name for use in tmux window names, worktree paths, and file paths. |
| `sanitizeAgentName` | function | Sanitizes an agent name for use in deterministic agent IDs. |
| `getTeamDir` | function | Gets the path to a team's directory |
| `getTeamFilePath` | function | Gets the path to a team's config.json file |
| `readTeamFile` | function | Reads a team file by name (sync — for sync contexts like React render paths) |
| `readTeamFileAsync` | function | Reads a team file by name (async — for tool handlers and other async contexts) |
| `writeTeamFileAsync` | function | Writes a team file (async — for tool handlers) |
| `removeTeammateFromTeamFile` | function | Removes a teammate from the team file by agent ID or name. |
| `addHiddenPaneId` | function | — |
| `removeHiddenPaneId` | function | — |
| `removeMemberFromTeam` | function | — |
| `removeMemberByAgentId` | function | — |
| `setMemberMode` | function | — |
| `syncTeammateMode` | function | — |
| `setMultipleMemberModes` | function | — |
| `setMemberActive` | function | — |
| `registerTeamForSessionCleanup` | function | — |
| `unregisterTeamForSessionCleanup` | function | Remove a team from session cleanup tracking (e.g., after explicit |
| `cleanupSessionTeams` | function | Clean up all teams created this session that weren't explicitly deleted. |
| `cleanupTeamDirectories` | function | Cleans up team and task directories for a given team name. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SpawnTeamOutput` | type |
| `CleanupOutput` | type |
| `TeamAllowedPath` | type |
| `TeamFile` | type |
| `Input` | type |
| `Output` | type |

---

### `teammateInit.ts`

Teammate Initialization Module

Handles initialization for Claude Code instances running as teammates in a swarm.
Registers a Stop hook to notify the team leader when the teammate becomes idle.

**Lines**: 130  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initializeTeammateHooks` | function | — |

---

### `teammateLayoutManager.ts`

**Lines**: 108  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `assignTeammateColor` | function | Assigns a unique color to a teammate from the available palette. |
| `getTeammateColor` | function | Gets the assigned color for a teammate, if any. |
| `clearTeammateColors` | function | Clears all teammate color assignments. |
| `isInsideTmux` | function | Checks if we're currently running inside a tmux session. |
| `createTeammatePaneInSwarmView` | function | — |
| `enablePaneBorderStatus` | function | Enables pane border status for a window (shows pane titles). |
| `sendCommandToPane` | function | Sends a command to a specific pane. |

---

### `teammateModel.ts`

**Lines**: 11  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getHardcodedTeammateModelFallback` | function | — |

---

### `teammatePromptAddendum.ts`

Teammate-specific system prompt addendum.

This is appended to the full main agent system prompt for teammates.
It explains visibility constraints and communication requirements.

**Lines**: 19  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TEAMMATE_SYSTEM_PROMPT_ADDENDUM` | const | — |

---

