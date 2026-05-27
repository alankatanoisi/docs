# Module Index

Comprehensive directory-by-directory catalog of the Claude Code source.

> See also: [ARCHITECTURE.md](ARCHITECTURE.md) — system overview and data flows
> [KEY_ABSTRACTIONS.md](KEY_ABSTRACTIONS.md) — core contracts (Tool, Task, Command, etc.)
> [BOOTSTRAP.md](BOOTSTRAP.md) — startup process from init to REPL

**Generated**: 2026-05-27

---

## `assistant/`

**Directories**: 1  ·  **Files**: 1

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`assistant`](modules/assistant/README.md) | 1 | 88 | — |

## `bootstrap/`

**Directories**: 1  ·  **Files**: 1

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`bootstrap`](modules/bootstrap/README.md) | 1 | 1759 | — |

## `bridge/`

**Directories**: 1  ·  **Files**: 31

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`bridge`](modules/bridge/README.md) | 31 | 12644 | Env-less Remote Control bridge core. |

## `buddy/`

**Directories**: 1  ·  **Files**: 6

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`buddy`](modules/buddy/README.md) | 6 | 1304 | — |

## `cli/`

**Directories**: 3  ·  **Files**: 19

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`cli`](modules/cli/README.md) | 6 | 7199 | CLI exit helpers for subcommand handlers. |
| [`cli/handlers`](modules/cli/handlers/README.md) | 6 | 1924 | Plugin and marketplace subcommand handlers — extracted from main.tsx for lazy loading. |
| [`cli/transports`](modules/cli/transports/README.md) | 7 | 3249 | — |

## `commands/`

**Directories**: 69  ·  **Files**: 189

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`commands`](modules/commands/README.md) | 15 | 5601 | — |
| [`commands/add-dir`](modules/commands/add-dir/README.md) | 3 | 249 | — |
| [`commands/agents`](modules/commands/agents/README.md) | 2 | 23 | — |
| [`commands/branch`](modules/commands/branch/README.md) | 2 | 312 | — |
| [`commands/bridge`](modules/commands/bridge/README.md) | 2 | 536 | — |
| [`commands/btw`](modules/commands/btw/README.md) | 2 | 257 | — |
| [`commands/chrome`](modules/commands/chrome/README.md) | 2 | 299 | — |
| [`commands/clear`](modules/commands/clear/README.md) | 4 | 425 | Clear command - minimal metadata only. |
| [`commands/color`](modules/commands/color/README.md) | 2 | 111 | Color command - minimal metadata only. |
| [`commands/compact`](modules/commands/compact/README.md) | 2 | 304 | — |
| [`commands/config`](modules/commands/config/README.md) | 2 | 19 | — |
| [`commands/context`](modules/commands/context/README.md) | 3 | 415 | — |
| [`commands/copy`](modules/commands/copy/README.md) | 2 | 387 | Copy command - minimal metadata only. |
| [`commands/cost`](modules/commands/cost/README.md) | 2 | 49 | Cost command - minimal metadata only. |
| [`commands/desktop`](modules/commands/desktop/README.md) | 2 | 36 | — |
| [`commands/diff`](modules/commands/diff/README.md) | 2 | 18 | — |
| [`commands/doctor`](modules/commands/doctor/README.md) | 2 | 20 | — |
| [`commands/effort`](modules/commands/effort/README.md) | 2 | 197 | — |
| [`commands/exit`](modules/commands/exit/README.md) | 2 | 46 | — |
| [`commands/export`](modules/commands/export/README.md) | 2 | 103 | — |
| [`commands/extra-usage`](modules/commands/extra-usage/README.md) | 4 | 185 | — |
| [`commands/fast`](modules/commands/fast/README.md) | 2 | 296 | — |
| [`commands/feedback`](modules/commands/feedback/README.md) | 2 | 52 | — |
| [`commands/files`](modules/commands/files/README.md) | 2 | 33 | — |
| [`commands/heapdump`](modules/commands/heapdump/README.md) | 2 | 31 | — |
| [`commands/help`](modules/commands/help/README.md) | 2 | 22 | — |
| [`commands/hooks`](modules/commands/hooks/README.md) | 2 | 25 | — |
| [`commands/ide`](modules/commands/ide/README.md) | 2 | 658 | — |
| [`commands/install-github-app`](modules/commands/install-github-app/README.md) | 14 | 2366 | — |
| [`commands/install-slack-app`](modules/commands/install-slack-app/README.md) | 2 | 44 | — |
| [`commands/keybindings`](modules/commands/keybindings/README.md) | 2 | 68 | — |
| [`commands/login`](modules/commands/login/README.md) | 2 | 119 | — |
| [`commands/logout`](modules/commands/logout/README.md) | 2 | 93 | — |
| [`commands/mcp`](modules/commands/mcp/README.md) | 4 | 646 | `claude mcp xaa` — manage the XAA (SEP-990) IdP connection. |
| [`commands/memory`](modules/commands/memory/README.md) | 2 | 101 | — |
| [`commands/mobile`](modules/commands/mobile/README.md) | 2 | 286 | — |
| [`commands/model`](modules/commands/model/README.md) | 2 | 314 | — |
| [`commands/output-style`](modules/commands/output-style/README.md) | 2 | 19 | — |
| [`commands/passes`](modules/commands/passes/README.md) | 2 | 47 | — |
| [`commands/permissions`](modules/commands/permissions/README.md) | 2 | 22 | — |
| [`commands/plan`](modules/commands/plan/README.md) | 2 | 134 | — |
| [`commands/plugin`](modules/commands/plugin/README.md) | 17 | 7592 | Post-install/post-enable config prompt. |
| [`commands/pr_comments`](modules/commands/pr_comments/README.md) | 1 | 51 | — |
| [`commands/privacy-settings`](modules/commands/privacy-settings/README.md) | 2 | 73 | — |
| [`commands/rate-limit-options`](modules/commands/rate-limit-options/README.md) | 2 | 230 | — |
| [`commands/release-notes`](modules/commands/release-notes/README.md) | 2 | 63 | — |
| [`commands/reload-plugins`](modules/commands/reload-plugins/README.md) | 2 | 81 | /reload-plugins — Layer-3 refresh. Applies pending plugin changes to the |
| [`commands/remote-env`](modules/commands/remote-env/README.md) | 2 | 23 | — |
| [`commands/remote-setup`](modules/commands/remote-setup/README.md) | 3 | 391 | — |
| [`commands/rename`](modules/commands/rename/README.md) | 3 | 169 | — |
| [`commands/resume`](modules/commands/resume/README.md) | 2 | 288 | — |
| [`commands/review`](modules/commands/review/README.md) | 4 | 486 | Teleported /ultrareview execution. Creates a CCR session with the current repo, |
| [`commands/rewind`](modules/commands/rewind/README.md) | 2 | 28 | — |
| [`commands/sandbox-toggle`](modules/commands/sandbox-toggle/README.md) | 2 | 134 | — |
| [`commands/session`](modules/commands/session/README.md) | 2 | 157 | — |
| [`commands/skills`](modules/commands/skills/README.md) | 2 | 19 | — |
| [`commands/stats`](modules/commands/stats/README.md) | 2 | 18 | — |
| [`commands/status`](modules/commands/status/README.md) | 2 | 21 | — |
| [`commands/stickers`](modules/commands/stickers/README.md) | 2 | 29 | — |
| [`commands/tag`](modules/commands/tag/README.md) | 2 | 228 | — |
| [`commands/tasks`](modules/commands/tasks/README.md) | 2 | 20 | — |
| [`commands/terminalSetup`](modules/commands/terminalSetup/README.md) | 2 | 555 | — |
| [`commands/theme`](modules/commands/theme/README.md) | 2 | 68 | — |
| [`commands/thinkback`](modules/commands/thinkback/README.md) | 2 | 568 | — |
| [`commands/thinkback-play`](modules/commands/thinkback-play/README.md) | 2 | 62 | — |
| [`commands/upgrade`](modules/commands/upgrade/README.md) | 2 | 55 | — |
| [`commands/usage`](modules/commands/usage/README.md) | 2 | 17 | — |
| [`commands/vim`](modules/commands/vim/README.md) | 2 | 51 | — |
| [`commands/voice`](modules/commands/voice/README.md) | 2 | 172 | — |

## `components/`

**Directories**: 51  ·  **Files**: 389

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`components`](modules/components/README.md) | 113 | 24379 | — |
| [`components/agents`](modules/components/agents/README.md) | 13 | 3034 | — |
| [`components/agents/new-agent-creation`](modules/components/agents/new-agent-creation/README.md) | 1 | 97 | — |
| [`components/agents/new-agent-creation/wizard-steps`](modules/components/agents/new-agent-creation/wizard-steps/README.md) | 12 | 1419 | — |
| [`components/ClaudeCodeHint`](modules/components/ClaudeCodeHint/README.md) | 1 | 78 | — |
| [`components/CustomSelect`](modules/components/CustomSelect/README.md) | 10 | 3029 | — |
| [`components/design-system`](modules/components/design-system/README.md) | 16 | 2254 | — |
| [`components/DesktopUpsell`](modules/components/DesktopUpsell/README.md) | 1 | 171 | — |
| [`components/diff`](modules/components/diff/README.md) | 3 | 956 | — |
| [`components/FeedbackSurvey`](modules/components/FeedbackSurvey/README.md) | 9 | 1381 | — |
| [`components/grove`](modules/components/grove/README.md) | 1 | 463 | — |
| [`components/HelpV2`](modules/components/HelpV2/README.md) | 3 | 289 | — |
| [`components/HighlightedCode`](modules/components/HighlightedCode/README.md) | 1 | 193 | — |
| [`components/hooks`](modules/components/hooks/README.md) | 6 | 1250 | — |
| [`components/LogoV2`](modules/components/LogoV2/README.md) | 15 | 2497 | — |
| [`components/LspRecommendation`](modules/components/LspRecommendation/README.md) | 1 | 88 | — |
| [`components/ManagedSettingsSecurityDialog`](modules/components/ManagedSettingsSecurityDialog/README.md) | 2 | 294 | — |
| [`components/mcp`](modules/components/mcp/README.md) | 12 | 3884 | — |
| [`components/mcp/utils`](modules/components/mcp/utils/README.md) | 1 | 49 | — |
| [`components/memory`](modules/components/memory/README.md) | 2 | 483 | — |
| [`components/messages`](modules/components/messages/README.md) | 33 | 5542 | — |
| [`components/messages/UserToolResultMessage`](modules/components/messages/UserToolResultMessage/README.md) | 8 | 515 | — |
| [`components/Passes`](modules/components/Passes/README.md) | 1 | 184 | — |
| [`components/permissions`](modules/components/permissions/README.md) | 15 | 2743 | — |
| [`components/permissions/AskUserQuestionPermissionRequest`](modules/components/permissions/AskUserQuestionPermissionRequest/README.md) | 7 | 2169 | — |
| [`components/permissions/BashPermissionRequest`](modules/components/permissions/BashPermissionRequest/README.md) | 2 | 629 | — |
| [`components/permissions/ComputerUseApproval`](modules/components/permissions/ComputerUseApproval/README.md) | 1 | 441 | — |
| [`components/permissions/EnterPlanModePermissionRequest`](modules/components/permissions/EnterPlanModePermissionRequest/README.md) | 1 | 122 | — |
| [`components/permissions/ExitPlanModePermissionRequest`](modules/components/permissions/ExitPlanModePermissionRequest/README.md) | 1 | 768 | — |
| [`components/permissions/FileEditPermissionRequest`](modules/components/permissions/FileEditPermissionRequest/README.md) | 1 | 182 | — |
| [`components/permissions/FilePermissionDialog`](modules/components/permissions/FilePermissionDialog/README.md) | 5 | 823 | — |
| [`components/permissions/FilesystemPermissionRequest`](modules/components/permissions/FilesystemPermissionRequest/README.md) | 1 | 115 | — |
| [`components/permissions/FileWritePermissionRequest`](modules/components/permissions/FileWritePermissionRequest/README.md) | 2 | 250 | — |
| [`components/permissions/NotebookEditPermissionRequest`](modules/components/permissions/NotebookEditPermissionRequest/README.md) | 2 | 401 | — |
| [`components/permissions/PowerShellPermissionRequest`](modules/components/permissions/PowerShellPermissionRequest/README.md) | 2 | 326 | — |
| [`components/permissions/rules`](modules/components/permissions/rules/README.md) | 8 | 2380 | — |
| [`components/permissions/SedEditPermissionRequest`](modules/components/permissions/SedEditPermissionRequest/README.md) | 1 | 230 | — |
| [`components/permissions/SkillPermissionRequest`](modules/components/permissions/SkillPermissionRequest/README.md) | 1 | 369 | — |
| [`components/permissions/WebFetchPermissionRequest`](modules/components/permissions/WebFetchPermissionRequest/README.md) | 1 | 258 | — |
| [`components/PromptInput`](modules/components/PromptInput/README.md) | 21 | 5182 | — |
| [`components/sandbox`](modules/components/sandbox/README.md) | 5 | 700 | — |
| [`components/Settings`](modules/components/Settings/README.md) | 4 | 2577 | — |
| [`components/shell`](modules/components/shell/README.md) | 4 | 378 | — |
| [`components/skills`](modules/components/skills/README.md) | 1 | 237 | — |
| [`components/Spinner`](modules/components/Spinner/README.md) | 12 | 1481 | — |
| [`components/StructuredDiff`](modules/components/StructuredDiff/README.md) | 2 | 525 | — |
| [`components/tasks`](modules/components/tasks/README.md) | 12 | 3950 | Shared utilities for displaying task status across different task types. |
| [`components/teams`](modules/components/teams/README.md) | 2 | 795 | — |
| [`components/TrustDialog`](modules/components/TrustDialog/README.md) | 2 | 536 | — |
| [`components/ui`](modules/components/ui/README.md) | 3 | 513 | — |
| [`components/wizard`](modules/components/wizard/README.md) | 5 | 326 | — |

## `constants/`

**Directories**: 1  ·  **Files**: 21

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`constants`](modules/constants/README.md) | 21 | 2669 | — |

## `context/`

**Directories**: 1  ·  **Files**: 9

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`context`](modules/context/README.md) | 9 | 1013 | — |

## `coordinator/`

**Directories**: 1  ·  **Files**: 1

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`coordinator`](modules/coordinator/README.md) | 1 | 370 | — |

## `entrypoints/`

**Directories**: 2  ·  **Files**: 8

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`entrypoints`](modules/entrypoints/README.md) | 5 | 1442 | Main entrypoint for Claude Code Agent SDK types. |
| [`entrypoints/sdk`](modules/entrypoints/sdk/README.md) | 3 | 2617 | SDK Core Types - Common serializable types used by both SDK consumers and SDK builders. |

## `hooks/`

**Directories**: 4  ·  **Files**: 104

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`hooks`](modules/hooks/README.md) | 83 | 16559 | REPL integration hook for `claude ssh` sessions. |
| [`hooks/notifs`](modules/hooks/notifs/README.md) | 16 | 1358 | — |
| [`hooks/toolPermission`](modules/hooks/toolPermission/README.md) | 2 | 628 | Centralized analytics/telemetry logging for tool permission decisions. |
| [`hooks/toolPermission/handlers`](modules/hooks/toolPermission/handlers/README.md) | 3 | 763 | — |

## `ink/`

**Directories**: 6  ·  **Files**: 96

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`ink`](modules/ink/README.md) | 43 | 13349 | Query the terminal and await responses without timeouts. |
| [`ink/components`](modules/ink/components/README.md) | 18 | 2246 | — |
| [`ink/events`](modules/ink/events/README.md) | 10 | 807 | — |
| [`ink/hooks`](modules/ink/hooks/README.md) | 12 | 689 | — |
| [`ink/layout`](modules/ink/layout/README.md) | 4 | 567 | -- |
| [`ink/termio`](modules/ink/termio/README.md) | 9 | 2280 | ANSI Parser - Semantic Action Generator |

## `keybindings/`

**Directories**: 1  ·  **Files**: 14

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`keybindings`](modules/keybindings/README.md) | 14 | 3173 | User keybinding configuration loader with hot-reload support. |

## `memdir/`

**Directories**: 1  ·  **Files**: 8

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`memdir`](modules/memdir/README.md) | 8 | 1744 | — |

## `migrations/`

**Directories**: 1  ·  **Files**: 11

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`migrations`](modules/migrations/README.md) | 11 | 614 | — |

## `moreright/`

**Directories**: 1  ·  **Files**: 1

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`moreright`](modules/moreright/README.md) | 1 | 26 | Stub for external builds — the real hook is internal only. |

## `native-ts/`

**Directories**: 4  ·  **Files**: 4

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`native-ts`](modules/native-ts/README.md) | 0 | 0 | — |
| [`native-ts/color-diff`](modules/native-ts/color-diff/README.md) | 1 | 1000 | Pure TypeScript port of vendor/color-diff-src. |
| [`native-ts/file-index`](modules/native-ts/file-index/README.md) | 1 | 371 | Pure-TypeScript port of vendor/file-index-src (Rust NAPI module). |
| [`native-ts/yoga-layout`](modules/native-ts/yoga-layout/README.md) | 2 | 2714 | Pure-TypeScript port of yoga-layout (Meta's flexbox engine). |

## `outputStyles/`

**Directories**: 1  ·  **Files**: 1

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`outputStyles`](modules/outputStyles/README.md) | 1 | 99 | — |

## `plugins/`

**Directories**: 2  ·  **Files**: 2

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`plugins`](modules/plugins/README.md) | 1 | 160 | — |
| [`plugins/bundled`](modules/plugins/bundled/README.md) | 1 | 24 | Built-in Plugin Initialization |

## `query/`

**Directories**: 1  ·  **Files**: 4

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`query`](modules/query/README.md) | 4 | 656 | — |

## `remote/`

**Directories**: 1  ·  **Files**: 4

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`remote`](modules/remote/README.md) | 4 | 1131 | — |

## `root/`

**Directories**: 1  ·  **Files**: 18

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`.`](modules/./README.md) | 18 | 11986 | These side-effects must run before all other imports: |

## `schemas/`

**Directories**: 1  ·  **Files**: 1

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`schemas`](modules/schemas/README.md) | 1 | 223 | Hook Zod schemas extracted to break import cycles. |

## `screens/`

**Directories**: 1  ·  **Files**: 3

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`screens`](modules/screens/README.md) | 3 | 5980 | — |

## `server/`

**Directories**: 1  ·  **Files**: 3

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`server`](modules/server/README.md) | 3 | 361 | — |

## `services/`

**Directories**: 21  ·  **Files**: 130

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`services`](modules/services/README.md) | 16 | 4922 | Anthropic voice_stream speech-to-text client for push-to-talk. |
| [`services/AgentSummary`](modules/services/AgentSummary/README.md) | 1 | 180 | Periodic background summarization for coordinator mode sub-agents. |
| [`services/analytics`](modules/services/analytics/README.md) | 9 | 4049 | Analytics service - public API for event logging |
| [`services/api`](modules/services/api/README.md) | 20 | 10497 | Files API client for managing files |
| [`services/autoDream`](modules/services/autoDream/README.md) | 4 | 554 | Background memory consolidation. Fires the /dream prompt as a forked |
| [`services/compact`](modules/services/compact/README.md) | 11 | 3971 | EXPERIMENT: Session memory compaction |
| [`services/extractMemories`](modules/services/extractMemories/README.md) | 2 | 771 | Extracts durable memories from the current session transcript |
| [`services/lsp`](modules/services/lsp/README.md) | 7 | 2467 | — |
| [`services/MagicDocs`](modules/services/MagicDocs/README.md) | 2 | 383 | Magic Docs automatically maintains markdown documentation files marked with special headers. |
| [`services/mcp`](modules/services/mcp/README.md) | 23 | 12333 | — |
| [`services/oauth`](modules/services/oauth/README.md) | 5 | 1056 | OAuth client for handling authentication flows with Claude services |
| [`services/plugins`](modules/services/plugins/README.md) | 3 | 1619 | Core plugin operations (install, uninstall, enable, disable, update) |
| [`services/policyLimits`](modules/services/policyLimits/README.md) | 2 | 692 | — |
| [`services/PromptSuggestion`](modules/services/PromptSuggestion/README.md) | 2 | 1516 | — |
| [`services/remoteManagedSettings`](modules/services/remoteManagedSettings/README.md) | 5 | 955 | Leaf state module for the remote-managed-settings sync cache. |
| [`services/SessionMemory`](modules/services/SessionMemory/README.md) | 3 | 1029 | Session Memory automatically maintains a markdown file with notes about the current conversation. |
| [`services/settingsSync`](modules/services/settingsSync/README.md) | 2 | 650 | — |
| [`services/teamMemorySync`](modules/services/teamMemorySync/README.md) | 5 | 2172 | — |
| [`services/tips`](modules/services/tips/README.md) | 3 | 764 | — |
| [`services/tools`](modules/services/tools/README.md) | 4 | 3117 | — |
| [`services/toolUseSummary`](modules/services/toolUseSummary/README.md) | 1 | 113 | — |

## `skills/`

**Directories**: 2  ·  **Files**: 20

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`skills`](modules/skills/README.md) | 3 | 1353 | — |
| [`skills/bundled`](modules/skills/bundled/README.md) | 17 | 2733 | Content for the claude-api bundled skill. |

## `state/`

**Directories**: 1  ·  **Files**: 6

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`state`](modules/state/README.md) | 6 | 1196 | Selectors for deriving computed state from AppState. |

## `tasks/`

**Directories**: 6  ·  **Files**: 12

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`tasks`](modules/tasks/README.md) | 4 | 711 | LocalMainSessionTask - Handles backgrounding the main session query. |
| [`tasks/DreamTask`](modules/tasks/DreamTask/README.md) | 1 | 158 | Background task entry for auto-dream (memory consolidation subagent). |
| [`tasks/InProcessTeammateTask`](modules/tasks/InProcessTeammateTask/README.md) | 2 | 248 | InProcessTeammateTask - Manages in-process teammate lifecycle |
| [`tasks/LocalAgentTask`](modules/tasks/LocalAgentTask/README.md) | 1 | 683 | — |
| [`tasks/LocalShellTask`](modules/tasks/LocalShellTask/README.md) | 3 | 642 | Pure (non-React) kill helpers for LocalShellTask. |
| [`tasks/RemoteAgentTask`](modules/tasks/RemoteAgentTask/README.md) | 1 | 856 | — |

## `tools/`

**Directories**: 44  ·  **Files**: 184

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`tools`](modules/tools/README.md) | 1 | 41 | — |
| [`tools/AgentTool`](modules/tools/AgentTool/README.md) | 14 | 6086 | Shared utilities for displaying agent information. |
| [`tools/AgentTool/built-in`](modules/tools/AgentTool/built-in/README.md) | 6 | 716 | — |
| [`tools/AskUserQuestionTool`](modules/tools/AskUserQuestionTool/README.md) | 2 | 311 | — |
| [`tools/BashTool`](modules/tools/BashTool/README.md) | 18 | 12429 | If the first line of a bash command is a `# comment` (not a `#!` shebang), |
| [`tools/BriefTool`](modules/tools/BriefTool/README.md) | 5 | 615 | Upload BriefTool attachments to private_api so web viewers can preview them. |
| [`tools/ConfigTool`](modules/tools/ConfigTool/README.md) | 5 | 814 | — |
| [`tools/EnterPlanModeTool`](modules/tools/EnterPlanModeTool/README.md) | 4 | 333 | — |
| [`tools/EnterWorktreeTool`](modules/tools/EnterWorktreeTool/README.md) | 4 | 181 | — |
| [`tools/ExitPlanModeTool`](modules/tools/ExitPlanModeTool/README.md) | 4 | 609 | External stub for ExitPlanModeTool prompt - excludes Ant-only allowedPrompts section |
| [`tools/ExitWorktreeTool`](modules/tools/ExitWorktreeTool/README.md) | 4 | 390 | — |
| [`tools/FileEditTool`](modules/tools/FileEditTool/README.md) | 6 | 1818 | In its own file to avoid circular dependencies |
| [`tools/FileReadTool`](modules/tools/FileReadTool/README.md) | 5 | 1607 | Read tool output limits.  Two caps apply to text reads: |
| [`tools/FileWriteTool`](modules/tools/FileWriteTool/README.md) | 3 | 859 | — |
| [`tools/GlobTool`](modules/tools/GlobTool/README.md) | 3 | 270 | — |
| [`tools/GrepTool`](modules/tools/GrepTool/README.md) | 3 | 798 | — |
| [`tools/ListMcpResourcesTool`](modules/tools/ListMcpResourcesTool/README.md) | 3 | 174 | — |
| [`tools/LSPTool`](modules/tools/LSPTool/README.md) | 6 | 2011 | — |
| [`tools/McpAuthTool`](modules/tools/McpAuthTool/README.md) | 1 | 216 | — |
| [`tools/MCPTool`](modules/tools/MCPTool/README.md) | 4 | 1090 | Classify an MCP tool as a search/read operation for UI collapsing. |
| [`tools/NotebookEditTool`](modules/tools/NotebookEditTool/README.md) | 4 | 591 | In its own file to avoid circular dependencies |
| [`tools/PowerShellTool`](modules/tools/PowerShellTool/README.md) | 14 | 8973 | Command semantics configuration for interpreting exit codes in PowerShell. |
| [`tools/ReadMcpResourceTool`](modules/tools/ReadMcpResourceTool/README.md) | 3 | 213 | — |
| [`tools/RemoteTriggerTool`](modules/tools/RemoteTriggerTool/README.md) | 3 | 195 | — |
| [`tools/REPLTool`](modules/tools/REPLTool/README.md) | 2 | 87 | — |
| [`tools/ScheduleCronTool`](modules/tools/ScheduleCronTool/README.md) | 5 | 548 | — |
| [`tools/SendMessageTool`](modules/tools/SendMessageTool/README.md) | 4 | 1001 | — |
| [`tools/shared`](modules/tools/shared/README.md) | 2 | 1372 | Shell-agnostic git operation tracking for usage metrics. |
| [`tools/SkillTool`](modules/tools/SkillTool/README.md) | 4 | 1481 | — |
| [`tools/SleepTool`](modules/tools/SleepTool/README.md) | 1 | 18 | — |
| [`tools/SyntheticOutputTool`](modules/tools/SyntheticOutputTool/README.md) | 1 | 164 | — |
| [`tools/TaskCreateTool`](modules/tools/TaskCreateTool/README.md) | 3 | 198 | — |
| [`tools/TaskGetTool`](modules/tools/TaskGetTool/README.md) | 3 | 156 | — |
| [`tools/TaskListTool`](modules/tools/TaskListTool/README.md) | 3 | 169 | — |
| [`tools/TaskOutputTool`](modules/tools/TaskOutputTool/README.md) | 2 | 586 | — |
| [`tools/TaskStopTool`](modules/tools/TaskStopTool/README.md) | 3 | 182 | — |
| [`tools/TaskUpdateTool`](modules/tools/TaskUpdateTool/README.md) | 3 | 487 | — |
| [`tools/TeamCreateTool`](modules/tools/TeamCreateTool/README.md) | 4 | 363 | — |
| [`tools/TeamDeleteTool`](modules/tools/TeamDeleteTool/README.md) | 4 | 179 | — |
| [`tools/testing`](modules/tools/testing/README.md) | 1 | 74 | This testing-only tool will always pop up a permission dialog when called by |
| [`tools/TodoWriteTool`](modules/tools/TodoWriteTool/README.md) | 3 | 303 | — |
| [`tools/ToolSearchTool`](modules/tools/ToolSearchTool/README.md) | 3 | 596 | — |
| [`tools/WebFetchTool`](modules/tools/WebFetchTool/README.md) | 5 | 1136 | For legal and security concerns, we typically only allow Web Fetch to access |
| [`tools/WebSearchTool`](modules/tools/WebSearchTool/README.md) | 3 | 572 | — |

## `types/`

**Directories**: 11  ·  **Files**: 11

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`types`](modules/types/README.md) | 7 | 2078 | Pure permission type definitions extracted to break import cycles. |
| [`types/generated`](modules/types/generated/README.md) | 0 | 0 | — |
| [`types/generated/events_mono`](modules/types/generated/events_mono/README.md) | 0 | 0 | — |
| [`types/generated/events_mono/claude_code`](modules/types/generated/events_mono/claude_code/README.md) | 0 | 0 | — |
| [`types/generated/events_mono/claude_code/v1`](modules/types/generated/events_mono/claude_code/v1/README.md) | 1 | 866 | Code generated by protoc-gen-ts_proto. DO NOT EDIT. |
| [`types/generated/events_mono/common`](modules/types/generated/events_mono/common/README.md) | 0 | 0 | — |
| [`types/generated/events_mono/common/v1`](modules/types/generated/events_mono/common/v1/README.md) | 1 | 101 | Code generated by protoc-gen-ts_proto. DO NOT EDIT. |
| [`types/generated/events_mono/growthbook`](modules/types/generated/events_mono/growthbook/README.md) | 0 | 0 | — |
| [`types/generated/events_mono/growthbook/v1`](modules/types/generated/events_mono/growthbook/v1/README.md) | 1 | 224 | Code generated by protoc-gen-ts_proto. DO NOT EDIT. |
| [`types/generated/google`](modules/types/generated/google/README.md) | 0 | 0 | — |
| [`types/generated/google/protobuf`](modules/types/generated/google/protobuf/README.md) | 1 | 188 | Code generated by protoc-gen-ts_proto. DO NOT EDIT. |

## `upstreamproxy/`

**Directories**: 1  ·  **Files**: 2

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`upstreamproxy`](modules/upstreamproxy/README.md) | 2 | 742 | CCR upstreamproxy — container-side wiring. |

## `utils/`

**Directories**: 36  ·  **Files**: 564

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`utils`](modules/utils/README.md) | 298 | 91057 | --------------------------------------------------------------------------- |
| [`utils/background`](modules/utils/background/README.md) | 0 | 0 | — |
| [`utils/background/remote`](modules/utils/background/remote/README.md) | 2 | 335 | — |
| [`utils/bash`](modules/utils/bash/README.md) | 15 | 12108 | Heredoc extraction and restoration utilities. |
| [`utils/bash/specs`](modules/utils/bash/specs/README.md) | 8 | 221 | — |
| [`utils/claudeInChrome`](modules/utils/claudeInChrome/README.md) | 7 | 2344 | Chrome Native Host - Pure TypeScript Implementation |
| [`utils/computerUse`](modules/utils/computerUse/README.md) | 15 | 2176 | CLI `ComputerExecutor` implementation. Wraps two native modules: |
| [`utils/deepLink`](modules/utils/deepLink/README.md) | 6 | 1394 | — |
| [`utils/dxt`](modules/utils/dxt/README.md) | 2 | 316 | — |
| [`utils/filePersistence`](modules/utils/filePersistence/README.md) | 2 | 415 | File persistence orchestrator |
| [`utils/git`](modules/utils/git/README.md) | 3 | 1078 | Filesystem-based git state reading — avoids spawning git subprocesses. |
| [`utils/github`](modules/utils/github/README.md) | 1 | 30 | — |
| [`utils/hooks`](modules/utils/hooks/README.md) | 17 | 3738 | Hook event system for broadcasting hook execution events. |
| [`utils/mcp`](modules/utils/mcp/README.md) | 2 | 459 | — |
| [`utils/memory`](modules/utils/memory/README.md) | 2 | 22 | — |
| [`utils/messages`](modules/utils/messages/README.md) | 2 | 388 | — |
| [`utils/model`](modules/utils/model/README.md) | 16 | 2726 | Ensure that any model codenames introduced here are also added to |
| [`utils/nativeInstaller`](modules/utils/nativeInstaller/README.md) | 5 | 3023 | — |
| [`utils/permissions`](modules/utils/permissions/README.md) | 24 | 9433 | Pattern lists for dangerous shell-tool allow-rule prefixes. |
| [`utils/plugins`](modules/utils/plugins/README.md) | 44 | 20565 | — |
| [`utils/powershell`](modules/utils/powershell/README.md) | 3 | 2308 | PowerShell static command prefix extraction. |
| [`utils/processUserInput`](modules/utils/processUserInput/README.md) | 4 | 1769 | — |
| [`utils/sandbox`](modules/utils/sandbox/README.md) | 2 | 999 | Adapter layer that wraps @anthropic-ai/sandbox-runtime with Claude CLI-specific integrations. |
| [`utils/secureStorage`](modules/utils/secureStorage/README.md) | 6 | 635 | Minimal module for firing macOS keychain reads in parallel with main.tsx |
| [`utils/settings`](modules/utils/settings/README.md) | 16 | 4051 | Tracks timestamps of in-process settings-file writes so the chokidar watcher |
| [`utils/settings/mdm`](modules/utils/settings/mdm/README.md) | 3 | 530 | MDM (Mobile Device Management) profile enforcement for Claude Code managed settings. |
| [`utils/shell`](modules/utils/shell/README.md) | 10 | 3079 | Shared command validation maps for shell tools (BashTool, PowerShellTool, etc.). |
| [`utils/skills`](modules/utils/skills/README.md) | 1 | 312 | — |
| [`utils/suggestions`](modules/utils/suggestions/README.md) | 5 | 1218 | — |
| [`utils/swarm`](modules/utils/swarm/README.md) | 13 | 4499 | Synchronized Permission Prompts for Agent Swarms |
| [`utils/swarm/backends`](modules/utils/swarm/backends/README.md) | 9 | 3071 | Teammate mode snapshot module. |
| [`utils/task`](modules/utils/task/README.md) | 5 | 1228 | — |
| [`utils/telemetry`](modules/utils/telemetry/README.md) | 9 | 4053 | Beta Session Tracing for Claude Code |
| [`utils/teleport`](modules/utils/teleport/README.md) | 4 | 959 | Git bundle creation + upload for CCR seed-bundle seeding. |
| [`utils/todo`](modules/utils/todo/README.md) | 1 | 19 | — |
| [`utils/ultraplan`](modules/utils/ultraplan/README.md) | 2 | 478 | CCR session polling for /ultraplan. Waits for an approved ExitPlanMode |

## `vim/`

**Directories**: 1  ·  **Files**: 5

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`vim`](modules/vim/README.md) | 5 | 1518 | — |

## `voice/`

**Directories**: 1  ·  **Files**: 1

| Directory | Files | Lines | Purpose |
|-----------|-------|-------|---------|
| [`voice`](modules/voice/README.md) | 1 | 55 | — |

