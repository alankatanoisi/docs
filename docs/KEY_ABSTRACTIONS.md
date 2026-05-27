# Key Abstractions

The six core contracts that define the Claude Code system. Everything else — tools, commands, services, components — is built on these.

---

## 1. Tool (`Tool.ts`, 792 lines)

The fundamental unit of agent capability. Every action the model can take is a Tool.

```typescript
type Tool<Input, Output, P> = {
  name: string
  aliases?: string[]
  searchHint?: string
  inputSchema: Input           // Zod schema for type-safe input validation
  outputSchema?: ZodType       // Optional output validation
  isEnabled(): boolean
  isConcurrencySafe(input): boolean   // Can run in parallel with itself
  isReadOnly(input): boolean
  isDestructive?(input): boolean
  checkPermissions(input, context): Promise<PermissionResult>
  call(input, context, canUseTool, parentMessage, onProgress?): Promise<ToolResult>
  description(input, options): Promise<string>   // Rendered for model
  prompt(options): Promise<string>               // System prompt section
  // + ~20 rendering methods for UI
}
```

Built via `buildTool(def)` which fills in safe defaults. Tools have a full rendering API for the TUI:
- `renderToolUseMessage()` — how the tool invocation appears
- `renderToolResultMessage()` — how the result appears
- `renderPermissionRequest()` — how the permission dialog appears
- `renderResultForApproval()` — result preview before sending to model
- `renderPromptSuggestion()` — speculation/suggestion rendering

**Tool lifecycle**: 
1. Model emits `tool_use` block
2. `toolExecution.ts` dispatches to `Tool.checkPermissions()`
3. If allowed, `Tool.call()` executes
4. Result rendered and sent back as `tool_result`

**Key tool types** (see `tools/` directory):
- **BashTool**: Shell execution (the most complex tool, 18 files)
- **FileEditTool**: Diff-based editing
- **FileReadTool**, **FileWriteTool**: File I/O
- **GrepTool**, **GlobTool**: Search
- **AgentTool**: Sub-agent spawning (14 files)
- **MCPTool**: MCP-provided external tools
- **SkillTool**: Slash command invocation
- **WebFetchTool**, **WebSearchTool**: Web access

---

## 2. Command (`types/command.ts`, 216 lines)

Slash commands typed by the user (e.g., `/help`, `/compact`, `/model`). Three flavors:

```typescript
type Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)
```

### CommandBase (shared fields)
```typescript
type CommandBase = {
  name: string
  description: string
  aliases?: string[]
  isEnabled?: () => boolean        // Feature flags, env checks
  isHidden?: boolean
  argumentHint?: string
  whenToUse?: string               // Skill spec: usage guidance
  disableModelInvocation?: boolean // Block model from invoking
  userInvocable?: boolean          // User can type /name
  loadedFrom?: 'commands_DEPRECATED' | 'skills' | 'plugin' | 'managed' | 'bundled' | 'mcp'
  availability?: CommandAvailability[]  // Auth/provider requirements
}
```

### PromptCommand
Expands to `ContentBlockParam[]` sent to the model. Used by skills. Key fields:
- `getPromptForCommand(args, context)` — generates content blocks
- `allowedTools` — restrict tool set when activated
- `context: 'inline' | 'fork'` — inline vs sub-agent execution
- `paths` — glob patterns for file-conditional visibility

### LocalCommand
Returns text synchronously. For simple commands like `/cost`, `/doctor`.

### LocalJSXCommand
Returns `React.ReactNode` — full TUI dialogs. For complex commands like `/config`, `/mcp`.

### Command Sources
Commands are assembled from 6 sources in `commands.ts`:
1. Bundled skills
2. Builtin plugin skills
3. Skill-directory commands (`.claude/skills/`)
4. Workflows
5. Plugin commands
6. Plugins' skills
7. Built-in commands (~84 in `commands/`)

---

## 3. Task (`Task.ts`, 125 lines)

Long-running async operations tracked in AppState. Each has a unique ID, type, and output file.

```typescript
type TaskType = 'local_bash' | 'local_agent' | 'remote_agent'
              | 'in_process_teammate' | 'local_workflow'
              | 'monitor_mcp' | 'dream'

type TaskStatus = 'pending' | 'running' | 'completed' | 'failed' | 'killed'

type TaskStateBase = {
  id: string          // Prefixed by type (b=local_bash, a=local_agent, etc.)
  type: TaskType
  status: TaskStatus
  description: string
  toolUseId?: string  // The tool_use that spawned this task
  startTime: number
  endTime?: number
  totalPausedMs?: number
  outputFile: string  // Disk path for task output
  outputOffset: number
  notified: boolean
}

type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}
```

Tasks can be in a **terminal state** (`completed`, `failed`, `killed`), after which they will not transition further.

**Implementation directories** (`tasks/`):
- `DreamTask/` — Speculative/background agent execution
- `InProcessTeammateTask/` — In-process swarm agents
- `LocalAgentTask/` — Local sub-agent processes
- `LocalShellTask/` — Shell command tasks
- `RemoteAgentTask/` — Remote agent execution

---

## 4. Agent

Sub-agents spawned by `AgentTool` for parallel work. Defined in `tools/AgentTool/loadAgentsDir.ts`.

```typescript
type AgentDefinition = {
  name: string
  description: string
  prompt: string           // System prompt for this agent
  tools?: string[]         // Allowed tool list (if restricted)
  model?: string           // Override model
  color?: AgentColorName   // UI color for output
}

type AgentDefinitionsResult = {
  definitions: AgentDefinition[]
  errors?: string[]
}
```

Agents are loaded from:
- `.claude/agents/` directory (user-defined)
- Plugin agents
- CLI `--agents` flag
- Built-in agents (in `tools/AgentTool/built-in/`)

---

## 5. Message (`types/message.ts`)

A discriminated union of ~20 message types that flow through the system:

```
Message = UserMessage        // User input
        | AssistantMessage   // Model response (text + tool_use blocks)
        | SystemMessage      // System prompt / context injection
        | ProgressMessage    // Tool execution progress
        | AttachmentMessage  // File attachments
        | SystemAPIErrorMessage  // API errors
        | HookResultMessage  // Hook execution results
        | SystemLocalCommandMessage  // Slash command output
        | ...
```

Messages flow through:
1. `utils/messages.js` — factory functions (`createUserMessage`, `createSystemMessage`)
2. `utils/messages/` — message processing utilities
3. `components/messages/` — TUI rendering components
4. `services/api/claude.ts` — Serialized for Anthropic API

---

## 6. AppState (`state/AppStateStore.ts`, 569 lines)

The single source of truth — a deeply immutable state object passed through the entire application. Updated via `store.setState(updater)` which triggers re-renders through Ink's reconciler.

Major sections of AppState (~450 fields):

| Section | Purpose |
|---------|---------|
| `tools` | Merged tool list (base + MCP + plugins) |
| `commands` | Merged command list |
| `mcp.clients` | Connected MCP server connections |
| `mcp.resources` | MCP resource cache |
| `plugins` | Loaded plugins and errors |
| `agents` | Agent definitions |
| `tasks` | Active task states |
| `notifications` | UI notification queue |
| `messages` | Conversation messages |
| `settings` | User settings (model, theme, permissions, etc.) |
| `bridge` | Remote bridge connection state |
| `teamContext` | Multi-agent swarm context |
| `permissionMode` | Current permission mode |
| `thinking` | Thinking/fast mode flags |
| `speculation` | Speculation/prediction state |
| `overlays` | Active UI overlays |
| `computerUseState` | Computer use session state |
| `swarm` | Swarm/team state |
| `hooks` | Session hooks state |

The store pattern:
```typescript
type Store<T> = {
  getState(): T
  setState(updater: (prev: T) => T): void
  subscribe(listener: (state: T) => void): () => void
}
```

---

## Cross-Cutting Contracts

### Permission System (`types/permissions.ts`)
```typescript
type PermissionMode = 'default' | 'acceptEdits' | 'plan' | 'bypass'
type PermissionResult = { behavior: 'allow' | 'deny' | 'ask'; ... }
type PermissionRule = { toolName: string; behavior: PermissionBehavior; ... }
```

### Hook System (`types/hooks.ts`)
```typescript
type HookEvent = 'PreToolUse' | 'PostToolUse' | 'Notification' | ...
type HookCallback = (input: HookInput) => Promise<HookJSONOutput>
type HookResult = { continue?: boolean; suppressOutput?: boolean; ... }
```

### Plugin System (`types/plugin.ts`)
```typescript
type BuiltinPluginDefinition = { name: string; hooks?: HookCallback[]; ... }
type LoadedPlugin = { manifest: PluginManifest; hooks: HookCallback[]; ... }
type PluginError = { type: 'not_found' | 'parse_error' | ...; message: string }
```

### MCP Integration (`services/mcp/types.ts`)
```typescript
type McpServerConfig = { command: string; args: string[]; env?: Record<string, string> }
type MCPServerConnection = { serverName: string; client: Client; status: ConnectionStatus }
type ServerResource = { uri: string; name: string; mimeType?: string }
```
