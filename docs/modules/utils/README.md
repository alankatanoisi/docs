## `utils`

---------------------------------------------------------------------------
readFileInRange — line-oriented file reader with two code paths
---------------------------------------------------------------------------

**Path**: `utils`

**Files**: 298  ·  **Exports**: 2029  ·  **Lines**: 91057

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`abortController.ts`](#abortControllerts) | 100 | 2 | — |
| [`activityManager.ts`](#activityManagerts) | 165 | 2 | — |
| [`advisor.ts`](#advisorts) | 146 | 12 | — |
| [`agentContext.ts`](#agentContextts) | 179 | 9 | Agent context for analytics attribution using AsyncLocalStorage. |
| [`agenticSessionSearch.ts`](#agenticSessionSearchts) | 308 | 1 | — |
| [`agentId.ts`](#agentIdts) | 100 | 4 | Deterministic Agent ID System |
| [`agentSwarmsEnabled.ts`](#agentSwarmsEnabledts) | 45 | 1 | — |
| [`analyzeContext.ts`](#analyzeContextts) | 1383 | 8 | — |
| [`ansiToPng.ts`](#ansiToPngts) | 335 | 2 | Render ANSI-escaped terminal text directly to a PNG image. |
| [`ansiToSvg.ts`](#ansiToSvgts) | 273 | 8 | Converts ANSI-escaped terminal text to SVG format |
| [`api.ts`](#apits) | 719 | 10 | — |
| [`apiPreconnect.ts`](#apiPreconnectts) | 72 | 1 | Preconnect to the Anthropic API to overlap TCP+TLS handshake with startup. |
| [`appleTerminalBackup.ts`](#appleTerminalBackupts) | 125 | 5 | — |
| [`argumentSubstitution.ts`](#argumentSubstitutionts) | 146 | 4 | Utility for substituting $ARGUMENTS placeholders in skill/command prompts. |
| [`array.ts`](#arrayts) | 14 | 3 | — |
| [`asciicast.ts`](#asciicastts) | 240 | 6 | — |
| [`attachments.ts`](#attachmentsts) | 3998 | 51 | — |
| [`attribution.ts`](#attributionts) | 394 | 4 | — |
| [`auth.ts`](#authts) | 2003 | 57 | — |
| [`authFileDescriptor.ts`](#authFileDescriptorts) | 197 | 7 | — |
| [`authPortable.ts`](#authPortablets) | 20 | 2 | — |
| [`autoModeDenials.ts`](#autoModeDenialsts) | 27 | 3 | Tracks commands recently denied by the auto mode classifier. |
| [`autoRunIssue.tsx`](#autoRunIssuetsx) | 122 | 5 | — |
| [`autoUpdater.ts`](#autoUpdaterts) | 562 | 16 | — |
| [`aws.ts`](#awsts) | 75 | 6 | — |
| [`awsAuthStatusManager.ts`](#awsAuthStatusManagerts) | 82 | 2 | Singleton manager for cloud-provider authentication status (AWS Bedrock, |
| [`backgroundHousekeeping.ts`](#backgroundHousekeepingts) | 95 | 1 | — |
| [`betas.ts`](#betasts) | 435 | 13 | — |
| [`billing.ts`](#billingts) | 79 | 3 | — |
| [`binaryCheck.ts`](#binaryCheckts) | 54 | 2 | — |
| [`browser.ts`](#browserts) | 69 | 2 | — |
| [`bufferedWriter.ts`](#bufferedWriterts) | 101 | 2 | — |
| [`bundledMode.ts`](#bundledModets) | 23 | 2 | Detects if the current runtime is Bun. |
| [`caCerts.ts`](#caCertsts) | 116 | 2 | — |
| [`caCertsConfig.ts`](#caCertsConfigts) | 89 | 1 | Config/settings-backed NODE_EXTRA_CA_CERTS population for `caCerts.ts`. |
| [`cachePaths.ts`](#cachePathsts) | 39 | 1 | — |
| [`CircularBuffer.ts`](#CircularBufferts) | 85 | 1 | A fixed-size circular buffer that automatically evicts the oldest items |
| [`classifierApprovals.ts`](#classifierApprovalsts) | 89 | 10 | Tracks which tool uses were auto-approved by classifiers. |
| [`classifierApprovalsHook.ts`](#classifierApprovalsHookts) | 18 | 1 | React hook for classifierApprovals store. |
| [`claudeCodeHints.ts`](#claudeCodeHintsts) | 194 | 11 | Claude Code hints protocol. |
| [`claudeDesktop.ts`](#claudeDesktopts) | 153 | 2 | — |
| [`claudemd.ts`](#claudemdts) | 1480 | 21 | Files are loaded in the following order: |
| [`cleanup.ts`](#cleanupts) | 603 | 12 | — |
| [`cleanupRegistry.ts`](#cleanupRegistryts) | 26 | 2 | Global registry for cleanup functions that should run during graceful shutdown. |
| [`cliArgs.ts`](#cliArgsts) | 61 | 2 | Parse a CLI flag value early, before Commander.js processes arguments. |
| [`cliHighlight.ts`](#cliHighlightts) | 55 | 3 | highlight.js's type defs carry `/// <reference lib="dom" />`. SSETransport, |
| [`codeIndexing.ts`](#codeIndexingts) | 207 | 4 | Utility functions for detecting code indexing tool usage. |
| [`collapseBackgroundBashNotifications.ts`](#collapseBackgroundBashNotificationsts) | 85 | 1 | — |
| [`collapseHookSummaries.ts`](#collapseHookSummariests) | 60 | 1 | — |
| [`collapseReadSearch.ts`](#collapseReadSearchts) | 1110 | 9 | — |
| [`collapseTeammateShutdowns.ts`](#collapseTeammateShutdownsts) | 56 | 1 | — |
| [`combinedAbortSignal.ts`](#combinedAbortSignalts) | 48 | 1 | — |
| [`commandLifecycle.ts`](#commandLifecyclets) | 22 | 2 | — |
| [`commitAttribution.ts`](#commitAttributionts) | 962 | 30 | — |
| [`completionCache.ts`](#completionCachets) | 167 | 2 | — |
| [`concurrentSessions.ts`](#concurrentSessionsts) | 205 | 8 | — |
| [`config.ts`](#configts) | 1818 | 47 | — |
| [`configConstants.ts`](#configConstantsts) | 22 | 3 | These constants are in a separate file to avoid circular dependency issues. |
| [`contentArray.ts`](#contentArrayts) | 52 | 1 | Utility for inserting a block into a content array relative to tool_result |
| [`context.ts`](#contextts) | 222 | 12 | — |
| [`contextAnalysis.ts`](#contextAnalysists) | 273 | 2 | — |
| [`contextSuggestions.ts`](#contextSuggestionsts) | 236 | 3 | — |
| [`controlMessageCompat.ts`](#controlMessageCompatts) | 33 | 1 | Normalize camelCase `requestId` → snake_case `request_id` on incoming |
| [`conversationRecovery.ts`](#conversationRecoveryts) | 598 | 8 | — |
| [`cron.ts`](#cronts) | 309 | 4 | Minimal cron expression parsing and next-run calculation. |
| [`cronJitterConfig.ts`](#cronJitterConfigts) | 76 | 1 | GrowthBook-backed cron jitter configuration. |
| [`cronScheduler.ts`](#cronSchedulerts) | 566 | 4 | Non-React scheduler core for .claude/scheduled_tasks.json. |
| [`cronTasks.ts`](#cronTasksts) | 459 | 15 | Scheduled prompts, stored in <project>/.claude/scheduled_tasks.json. |
| [`cronTasksLock.ts`](#cronTasksLockts) | 196 | 3 | Scheduler lease lock for .claude/scheduled_tasks.json. |
| [`crossProjectResume.ts`](#crossProjectResumets) | 76 | 2 | — |
| [`crypto.ts`](#cryptots) | 14 | 1 | Indirection point for the package.json "browser" field. When bun builds |
| [`Cursor.ts`](#Cursorts) | 1531 | 18 | — |
| [`cwd.ts`](#cwdts) | 33 | 3 | — |
| [`debug.ts`](#debugts) | 269 | 13 | — |
| [`debugFilter.ts`](#debugFilterts) | 158 | 5 | — |
| [`desktopDeepLink.ts`](#desktopDeepLinkts) | 237 | 3 | — |
| [`detectRepository.ts`](#detectRepositoryts) | 179 | 7 | — |
| [`diagLogs.ts`](#diagLogsts) | 95 | 2 | — |
| [`diff.ts`](#diffts) | 178 | 6 | — |
| [`directMemberMessage.ts`](#directMemberMessagets) | 70 | 3 | — |
| [`displayTags.ts`](#displayTagsts) | 52 | 3 | Matches any XML-like `<tag>…</tag>` block (lowercase tag names, optional |
| [`doctorContextWarnings.ts`](#doctorContextWarningsts) | 266 | 3 | — |
| [`doctorDiagnostic.ts`](#doctorDiagnosticts) | 626 | 6 | — |
| [`earlyInput.ts`](#earlyInputts) | 192 | 6 | Early Input Capture |
| [`editor.ts`](#editorts) | 184 | 3 | — |
| [`effort.ts`](#effortts) | 330 | 20 | — |
| [`embeddedTools.ts`](#embeddedToolsts) | 30 | 2 | — |
| [`env.ts`](#envts) | 348 | 5 | — |
| [`envDynamic.ts`](#envDynamicts) | 152 | 4 | — |
| [`envUtils.ts`](#envUtilsts) | 184 | 13 | — |
| [`envValidation.ts`](#envValidationts) | 39 | 2 | — |
| [`errorLogSink.ts`](#errorLogSinkts) | 236 | 5 | Error log sink implementation |
| [`errors.ts`](#errorsts) | 239 | 18 | — |
| [`exampleCommands.ts`](#exampleCommandsts) | 185 | 4 | — |
| [`execFileNoThrow.ts`](#execFileNoThrowts) | 151 | 3 | This file represents useful wrappers over node:child_process |
| [`execFileNoThrowPortable.ts`](#execFileNoThrowPortablets) | 90 | 4 | — |
| [`execSyncWrapper.ts`](#execSyncWrapperts) | 39 | 5 | — |
| [`exportRenderer.tsx`](#exportRenderertsx) | 98 | 2 | — |
| [`extraUsage.ts`](#extraUsagets) | 24 | 1 | — |
| [`fastMode.ts`](#fastModets) | 533 | 23 | — |
| [`file.ts`](#filets) | 585 | 25 | — |
| [`fileHistory.ts`](#fileHistoryts) | 1116 | 14 | — |
| [`fileOperationAnalytics.ts`](#fileOperationAnalyticsts) | 72 | 1 | — |
| [`fileRead.ts`](#fileReadts) | 103 | 5 | Sync file-read path, extracted from file.ts. |
| [`fileReadCache.ts`](#fileReadCachets) | 97 | 1 | — |
| [`fileStateCache.ts`](#fileStateCachets) | 143 | 8 | — |
| [`findExecutable.ts`](#findExecutablets) | 18 | 1 | — |
| [`fingerprint.ts`](#fingerprintts) | 77 | 4 | — |
| [`forkedAgent.ts`](#forkedAgentts) | 690 | 13 | Helper for running forked agent query loops with usage tracking. |
| [`format.ts`](#formatts) | 309 | 16 | Pure display formatters — leaf-safe (no Ink). Width-aware truncation lives in ./truncate.ts. |
| [`formatBriefTimestamp.ts`](#formatBriefTimestampts) | 82 | 1 | Format an ISO timestamp for the brief/chat message label line. |
| [`fpsTracker.ts`](#fpsTrackerts) | 48 | 2 | — |
| [`frontmatterParser.ts`](#frontmatterParserts) | 371 | 10 | Frontmatter parser for markdown files |
| [`fsOperations.ts`](#fsOperationsts) | 771 | 12 | — |
| [`fullscreen.ts`](#fullscreents) | 203 | 8 | — |
| [`generatedFiles.ts`](#generatedFilests) | 137 | 2 | — |
| [`generators.ts`](#generatorsts) | 89 | 3 | — |
| [`genericProcessUtils.ts`](#genericProcessUtilsts) | 185 | 5 | — |
| [`getWorktreePaths.ts`](#getWorktreePathsts) | 71 | 1 | — |
| [`getWorktreePathsPortable.ts`](#getWorktreePathsPortablets) | 28 | 1 | — |
| [`ghPrStatus.ts`](#ghPrStatusts) | 107 | 4 | — |
| [`git.ts`](#gitts) | 927 | 28 | — |
| [`gitDiff.ts`](#gitDiffts) | 533 | 11 | — |
| [`githubRepoPathMapping.ts`](#githubRepoPathMappingts) | 163 | 5 | — |
| [`gitSettings.ts`](#gitSettingsts) | 19 | 1 | Git-related behaviors that depend on user settings. |
| [`glob.ts`](#globts) | 131 | 2 | — |
| [`gracefulShutdown.ts`](#gracefulShutdownts) | 530 | 6 | — |
| [`groupToolUses.ts`](#groupToolUsests) | 183 | 3 | — |
| [`handlePromptSubmit.ts`](#handlePromptSubmitts) | 611 | 3 | — |
| [`hash.ts`](#hashts) | 47 | 3 | djb2 string hash — fast non-cryptographic hash returning a signed 32-bit int. |
| [`headlessProfiler.ts`](#headlessProfilerts) | 179 | 3 | Headless mode profiling utility for measuring per-turn latency in -p (print) mode. |
| [`heapDumpService.ts`](#heapDumpServicets) | 304 | 4 | Service for heap dump capture. |
| [`heatmap.ts`](#heatmapts) | 199 | 2 | — |
| [`highlightMatch.tsx`](#highlightMatchtsx) | 28 | 1 | — |
| [`hooks.ts`](#hooksts) | 5023 | 38 | Hooks are user-defined shell commands that can be executed at various points |
| [`horizontalScroll.ts`](#horizontalScrollts) | 138 | 2 | — |
| [`http.ts`](#httpts) | 137 | 6 | HTTP utility constants and helpers |
| [`hyperlink.ts`](#hyperlinkts) | 40 | 3 | — |
| [`ide.ts`](#idets) | 1495 | 31 | — |
| [`idePathConversion.ts`](#idePathConversionts) | 91 | 3 | Path conversion utilities for IDE communication |
| [`idleTimeout.ts`](#idleTimeoutts) | 54 | 1 | — |
| [`imagePaste.ts`](#imagePastets) | 417 | 9 | — |
| [`imageResizer.ts`](#imageResizerts) | 881 | 12 | — |
| [`imageStore.ts`](#imageStorets) | 168 | 6 | — |
| [`imageValidation.ts`](#imageValidationts) | 105 | 3 | — |
| [`immediateCommand.ts`](#immediateCommandts) | 16 | 1 | — |
| [`ink.ts`](#inkts) | 27 | 1 | — |
| [`inProcessTeammateHelpers.ts`](#inProcessTeammateHelpersts) | 103 | 4 | In-Process Teammate Helpers |
| [`intl.ts`](#intlts) | 95 | 7 | Shared Intl object instances with lazy initialization. |
| [`iTermBackup.ts`](#iTermBackupts) | 74 | 2 | — |
| [`jetbrains.ts`](#jetbrainsts) | 192 | 3 | — |
| [`json.ts`](#jsonts) | 278 | 5 | — |
| [`jsonRead.ts`](#jsonReadts) | 17 | 1 | Leaf stripBOM — extracted from json.ts to break settings → json → log → |
| [`keyboardShortcuts.ts`](#keyboardShortcutsts) | 15 | 2 | Special characters that macOS Option+key produces, mapped to their |
| [`lazySchema.ts`](#lazySchemats) | 9 | 1 | Returns a memoized factory function that constructs the value on first call. |
| [`listSessionsImpl.ts`](#listSessionsImplts) | 455 | 5 | Standalone implementation of listSessions for the Agent SDK. |
| [`localInstaller.ts`](#localInstallerts) | 163 | 6 | Utilities for handling local installation |
| [`lockfile.ts`](#lockfilets) | 44 | 4 | Lazy accessor for proper-lockfile. |
| [`log.ts`](#logts) | 363 | 12 | — |
| [`logoV2Utils.ts`](#logoV2Utilsts) | 351 | 13 | — |
| [`mailbox.ts`](#mailboxts) | 74 | 3 | — |
| [`managedEnv.ts`](#managedEnvts) | 200 | 2 | — |
| [`managedEnvConstants.ts`](#managedEnvConstantsts) | 192 | 3 | Environment variables that control inference routing: which provider to use, |
| [`markdown.ts`](#markdownts) | 382 | 4 | — |
| [`markdownConfigLoader.ts`](#markdownConfigLoaderts) | 601 | 8 | — |
| [`mcpInstructionsDelta.ts`](#mcpInstructionsDeltats) | 131 | 4 | — |
| [`mcpOutputStorage.ts`](#mcpOutputStoragets) | 190 | 7 | — |
| [`mcpValidation.ts`](#mcpValidationts) | 209 | 8 | — |
| [`mcpWebSocketTransport.ts`](#mcpWebSocketTransportts) | 201 | 1 | — |
| [`memoize.ts`](#memoizets) | 270 | 3 | — |
| [`memoryFileDetection.ts`](#memoryFileDetectionts) | 290 | 9 | — |
| [`messagePredicates.ts`](#messagePredicatests) | 9 | 1 | — |
| [`messageQueueManager.ts`](#messageQueueManagerts) | 548 | 32 | — |
| [`messages.ts`](#messagests) | 5513 | 114 | — |
| [`modelCost.ts`](#modelCostts) | 232 | 14 | — |
| [`modifiers.ts`](#modifiersts) | 37 | 3 | — |
| [`mtls.ts`](#mtlsts) | 180 | 8 | — |
| [`notebook.ts`](#notebookts) | 225 | 3 | — |
| [`objectGroupBy.ts`](#objectGroupByts) | 19 | 1 | https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-object.groupby |
| [`pasteStore.ts`](#pasteStorets) | 105 | 4 | — |
| [`path.ts`](#pathts) | 156 | 6 | — |
| [`pdf.ts`](#pdfts) | 301 | 8 | — |
| [`pdfUtils.ts`](#pdfUtilsts) | 71 | 4 | — |
| [`peerAddress.ts`](#peerAddressts) | 22 | 1 | Peer address parsing — kept separate from peerRegistry.ts so that |
| [`planModeV2.ts`](#planModeV2ts) | 96 | 5 | — |
| [`plans.ts`](#plansts) | 398 | 10 | — |
| [`platform.ts`](#platformts) | 151 | 7 | — |
| [`preflightChecks.tsx`](#preflightCheckstsx) | 151 | 2 | — |
| [`privacyLevel.ts`](#privacyLevelts) | 56 | 4 | Privacy level controls how much nonessential network traffic and telemetry |
| [`process.ts`](#processts) | 69 | 5 | — |
| [`profilerBase.ts`](#profilerBasets) | 47 | 3 | Shared infrastructure for profiler modules (startupProfiler, queryProfiler, |
| [`promptCategory.ts`](#promptCategoryts) | 50 | 2 | — |
| [`promptEditor.ts`](#promptEditorts) | 189 | 3 | — |
| [`promptShellExecution.ts`](#promptShellExecutionts) | 184 | 1 | — |
| [`proxy.ts`](#proxyts) | 427 | 14 | @aws-sdk/credential-provider-node and @smithy/node-http-handler are imported |
| [`queryContext.ts`](#queryContextts) | 180 | 2 | Shared helpers for building the API cache-key prefix (systemPrompt, |
| [`QueryGuard.ts`](#QueryGuardts) | 122 | 1 | Synchronous state machine for the query lifecycle, compatible with |
| [`queryHelpers.ts`](#queryHelpersts) | 553 | 4 | — |
| [`queryProfiler.ts`](#queryProfilerts) | 302 | 4 | Query profiling utility for measuring and reporting time spent in the query |
| [`queueProcessor.ts`](#queueProcessorts) | 96 | 2 | — |
| [`readEditContext.ts`](#readEditContextts) | 228 | 7 | — |
| [`readFileInRange.ts`](#readFileInRangets) | 384 | 3 | --------------------------------------------------------------------------- |
| [`releaseNotes.ts`](#releaseNotests) | 361 | 11 | — |
| [`renderOptions.ts`](#renderOptionsts) | 78 | 1 | — |
| [`ripgrep.ts`](#ripgrepts) | 680 | 6 | — |
| [`sanitization.ts`](#sanitizationts) | 92 | 6 | Unicode Sanitization for Hidden Character Attack Mitigation |
| [`screenshotClipboard.ts`](#screenshotClipboardts) | 122 | 1 | — |
| [`sdkEventQueue.ts`](#sdkEventQueuets) | 135 | 4 | — |
| [`semanticBoolean.ts`](#semanticBooleants) | 30 | 1 | — |
| [`semanticNumber.ts`](#semanticNumberts) | 37 | 1 | — |
| [`semver.ts`](#semverts) | 60 | 6 | Semver comparison utilities that use Bun.semver when available |
| [`sequential.ts`](#sequentialts) | 57 | 1 | — |
| [`sessionActivity.ts`](#sessionActivityts) | 134 | 7 | Session activity tracking with refcount-based heartbeat timer. |
| [`sessionEnvironment.ts`](#sessionEnvironmentts) | 167 | 5 | — |
| [`sessionEnvVars.ts`](#sessionEnvVarsts) | 23 | 4 | Session-scoped environment variables set via /env. |
| [`sessionFileAccessHooks.ts`](#sessionFileAccessHooksts) | 251 | 2 | Session file access analytics hooks. |
| [`sessionIngressAuth.ts`](#sessionIngressAuthts) | 141 | 3 | — |
| [`sessionRestore.ts`](#sessionRestorets) | 552 | 9 | — |
| [`sessionStart.ts`](#sessionStartts) | 233 | 3 | — |
| [`sessionState.ts`](#sessionStatets) | 151 | 10 | — |
| [`sessionStorage.ts`](#sessionStoragets) | 5106 | 94 | — |
| [`sessionStoragePortable.ts`](#sessionStoragePortablets) | 794 | 18 | Portable session storage utilities. |
| [`sessionTitle.ts`](#sessionTitlets) | 130 | 2 | Session title generation via Haiku. |
| [`sessionUrl.ts`](#sessionUrlts) | 65 | 2 | — |
| [`set.ts`](#setts) | 54 | 4 | Note: this code is hot, so is optimized for speed. |
| [`Shell.ts`](#Shellts) | 475 | 7 | — |
| [`ShellCommand.ts`](#ShellCommandts) | 466 | 5 | — |
| [`shellConfig.ts`](#shellConfigts) | 168 | 7 | Utilities for managing shell configuration files (like .bashrc, .zshrc) |
| [`sideQuery.ts`](#sideQueryts) | 223 | 2 | — |
| [`sideQuestion.ts`](#sideQuestionts) | 156 | 3 | Side Question ("/btw") feature - allows asking quick questions without |
| [`signal.ts`](#signalts) | 44 | 2 | Tiny listener-set primitive for pure event signals (no stored state). |
| [`sinks.ts`](#sinksts) | 17 | 1 | — |
| [`slashCommandParsing.ts`](#slashCommandParsingts) | 61 | 2 | Centralized utilities for parsing slash commands |
| [`sleep.ts`](#sleepts) | 85 | 2 | Abort-responsive sleep. Resolves after `ms` milliseconds, or immediately |
| [`sliceAnsi.ts`](#sliceAnsits) | 92 | 1 | — |
| [`slowOperations.ts`](#slowOperationsts) | 287 | 10 | — |
| [`standaloneAgent.ts`](#standaloneAgentts) | 24 | 1 | Standalone agent utilities for sessions with custom names/colors |
| [`startupProfiler.ts`](#startupProfilerts) | 195 | 5 | Startup profiling utility for measuring and reporting time spent in various |
| [`staticRender.tsx`](#staticRendertsx) | 116 | 2 | — |
| [`stats.ts`](#statsts) | 1062 | 9 | — |
| [`statsCache.ts`](#statsCachets) | 435 | 11 | — |
| [`status.tsx`](#statustsx) | 362 | 12 | — |
| [`statusNoticeDefinitions.tsx`](#statusNoticeDefinitionstsx) | 198 | 5 | — |
| [`statusNoticeHelpers.ts`](#statusNoticeHelpersts) | 21 | 2 | — |
| [`stream.ts`](#streamts) | 77 | 1 | — |
| [`streamJsonStdoutGuard.ts`](#streamJsonStdoutGuardts) | 124 | 3 | — |
| [`streamlinedTransform.ts`](#streamlinedTransformts) | 202 | 2 | Transforms SDK messages for streamlined output mode. |
| [`stringUtils.ts`](#stringUtilsts) | 236 | 10 | General string utility functions and classes for safe string accumulation |
| [`subprocessEnv.ts`](#subprocessEnvts) | 100 | 2 | — |
| [`systemDirectories.ts`](#systemDirectoriests) | 75 | 2 | — |
| [`systemPrompt.ts`](#systemPromptts) | 124 | 3 | — |
| [`systemPromptType.ts`](#systemPromptTypets) | 15 | 2 | Branded type for system prompt arrays. |
| [`systemTheme.ts`](#systemThemets) | 120 | 5 | Terminal dark/light mode detection for the 'auto' theme setting. |
| [`taggedId.ts`](#taggedIdts) | 55 | 1 | Tagged ID encoding compatible with the API's tagged_id.py format. |
| [`tasks.ts`](#tasksts) | 863 | 31 | — |
| [`teamDiscovery.ts`](#teamDiscoveryts) | 82 | 3 | Team Discovery - Utilities for discovering teams and teammate status |
| [`teammate.ts`](#teammatets) | 293 | 19 | Teammate utilities for agent swarm coordination |
| [`teammateContext.ts`](#teammateContextts) | 97 | 5 | TeammateContext - Runtime context for in-process teammates |
| [`teammateMailbox.ts`](#teammateMailboxts) | 1184 | 54 | Teammate Mailbox - File-based messaging system for agent swarms |
| [`teamMemoryOps.ts`](#teamMemoryOpsts) | 89 | 4 | — |
| [`telemetryAttributes.ts`](#telemetryAttributests) | 72 | 1 | — |
| [`teleport.tsx`](#teleporttsx) | 1226 | 15 | — |
| [`tempfile.ts`](#tempfilets) | 32 | 1 | — |
| [`terminal.ts`](#terminalts) | 132 | 2 | — |
| [`terminalPanel.ts`](#terminalPanelts) | 192 | 2 | Built-in terminal panel toggled with Meta+J. |
| [`textHighlighting.ts`](#textHighlightingts) | 167 | 3 | — |
| [`theme.ts`](#themets) | 640 | 7 | — |
| [`thinking.ts`](#thinkingts) | 163 | 8 | — |
| [`timeouts.ts`](#timeoutsts) | 40 | 2 | Constants for timeout values |
| [`tmuxSocket.ts`](#tmuxSocketts) | 428 | 11 | TMUX SOCKET ISOLATION |
| [`tokenBudget.ts`](#tokenBudgetts) | 74 | 3 | Shorthand (+500k) anchored to start/end to avoid false positives in natural language. |
| [`tokens.ts`](#tokensts) | 262 | 9 | — |
| [`toolErrors.ts`](#toolErrorsts) | 133 | 3 | — |
| [`toolPool.ts`](#toolPoolts) | 80 | 3 | — |
| [`toolResultStorage.ts`](#toolResultStoragets) | 1041 | 29 | Utility for persisting large tool results to disk instead of truncating them. |
| [`toolSchemaCache.ts`](#toolSchemaCachets) | 27 | 2 | — |
| [`toolSearch.ts`](#toolSearchts) | 757 | 13 | Tool Search utilities for dynamically discovering deferred tools. |
| [`transcriptSearch.ts`](#transcriptSearchts) | 203 | 3 | — |
| [`treeify.ts`](#treeifyts) | 171 | 3 | — |
| [`truncate.ts`](#truncatets) | 180 | 6 | Width-aware truncation/wrapping — needs ink/stringWidth (not leaf-safe). |
| [`unaryLogging.ts`](#unaryLoggingts) | 40 | 2 | — |
| [`undercover.ts`](#undercoverts) | 90 | 3 | Undercover mode — safety utilities for contributing to public/open-source repos. |
| [`user.ts`](#userts) | 195 | 7 | — |
| [`userAgent.ts`](#userAgentts) | 11 | 1 | User-Agent string helpers. |
| [`userPromptKeywords.ts`](#userPromptKeywordsts) | 28 | 2 | Checks if input matches negative keyword patterns |
| [`uuid.ts`](#uuidts) | 28 | 2 | — |
| [`warningHandler.ts`](#warningHandlerts) | 122 | 3 | — |
| [`which.ts`](#whichts) | 83 | 2 | — |
| [`windowsPaths.ts`](#windowsPathsts) | 174 | 4 | — |
| [`withResolvers.ts`](#withResolversts) | 14 | 1 | Polyfill for Promise.withResolvers() (ES2024, Node 22+). |
| [`words.ts`](#wordsts) | 801 | 2 | Random word slug generator for plan IDs |
| [`workloadContext.ts`](#workloadContextts) | 58 | 4 | Turn-scoped workload tag via AsyncLocalStorage. |
| [`worktree.ts`](#worktreets) | 1520 | 20 | — |
| [`worktreeModeEnabled.ts`](#worktreeModeEnabledts) | 12 | 1 | Worktree mode is now unconditionally enabled for all users. |
| [`xdg.ts`](#xdgts) | 66 | 4 | XDG Base Directory utilities for Claude CLI Native Installer |
| [`xml.ts`](#xmlts) | 17 | 2 | Escape XML/HTML special characters for safe interpolation into element |
| [`yaml.ts`](#yamlts) | 16 | 1 | YAML parsing wrapper. |
| [`zodToJsonSchema.ts`](#zodToJsonSchemats) | 24 | 2 | Converts Zod v4 schemas to JSON Schema using native toJSONSchema. |

### Subdirectories

- [`background/`](background/README.md) — 0 files
- [`bash/`](bash/README.md) — 15 files
- [`claudeInChrome/`](claudeInChrome/README.md) — 7 files
- [`computerUse/`](computerUse/README.md) — 15 files
- [`deepLink/`](deepLink/README.md) — 6 files
- [`dxt/`](dxt/README.md) — 2 files
- [`filePersistence/`](filePersistence/README.md) — 2 files
- [`git/`](git/README.md) — 3 files
- [`github/`](github/README.md) — 1 files
- [`hooks/`](hooks/README.md) — 17 files
- [`mcp/`](mcp/README.md) — 2 files
- [`memory/`](memory/README.md) — 2 files
- [`messages/`](messages/README.md) — 2 files
- [`model/`](model/README.md) — 16 files
- [`nativeInstaller/`](nativeInstaller/README.md) — 5 files
- [`permissions/`](permissions/README.md) — 24 files
- [`plugins/`](plugins/README.md) — 44 files
- [`powershell/`](powershell/README.md) — 3 files
- [`processUserInput/`](processUserInput/README.md) — 4 files
- [`sandbox/`](sandbox/README.md) — 2 files
- [`secureStorage/`](secureStorage/README.md) — 6 files
- [`settings/`](settings/README.md) — 16 files
- [`shell/`](shell/README.md) — 10 files
- [`skills/`](skills/README.md) — 1 files
- [`suggestions/`](suggestions/README.md) — 5 files
- [`swarm/`](swarm/README.md) — 13 files
- [`task/`](task/README.md) — 5 files
- [`telemetry/`](telemetry/README.md) — 9 files
- [`teleport/`](teleport/README.md) — 4 files
- [`todo/`](todo/README.md) — 1 files
- [`ultraplan/`](ultraplan/README.md) — 2 files

### `abortController.ts`

**Lines**: 100  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createAbortController` | function | — |
| `createChildAbortController` | function | — |

---

### `activityManager.ts`

**Lines**: 165  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ActivityManager` | class | ActivityManager handles generic activity tracking for both user and CLI operations. |
| `activityManager` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ActivityManagerOptions` | type |

---

### `advisor.ts`

**Lines**: 146  ·  **Exports**: 12  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AdvisorServerToolUseBlock` | type | — |
| `AdvisorToolResultBlock` | type | — |
| `AdvisorBlock` | type | — |
| `isAdvisorBlock` | function | — |
| `isAdvisorEnabled` | function | — |
| `canUserConfigureAdvisor` | function | — |
| `getExperimentAdvisorModels` | function | — |
| `modelSupportsAdvisor` | function | — |
| `isValidAdvisorModel` | function | — |
| `getInitialAdvisorSetting` | function | — |
| `getAdvisorUsage` | function | — |
| `ADVISOR_TOOL_INSTRUCTIONS` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AdvisorServerToolUseBlock` | type |
| `AdvisorToolResultBlock` | type |
| `AdvisorBlock` | type |
| `AdvisorConfig` | type |

---

### `agentContext.ts`

Agent context for analytics attribution using AsyncLocalStorage.

This module provides a way to track agent identity across async operations
without parameter drilling. Supports two agent types:

1. Subagents (Agent tool): Run in-process for quick, delegated tasks.
   Context: SubagentContext with agentType: 'subagent'

2. In-process teammates: Part of a swarm with team coordination.
   Context: TeammateAgentContext with agentType: 'teammate'

For swarm teammates in separate processes (tmux/iTerm2), use environment
variables instead: CLAUDE_CODE_AGENT_ID, CLAUDE_CODE_PARENT_SESSION_ID

WHY AsyncLocalStorage (not AppState):
When agents are backgrounded (ctrl+b), multiple agents can run concurrently
in the same process. AppState is a single shared state that would be
overwritten, causing Agent A's events to incorrectly use Agent B's context.
AsyncLocalStorage isolates each async execution chain, so concurrent agents
don't interfere with each other.

**Lines**: 179  ·  **Exports**: 9  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SubagentContext` | type | Context for subagents (Agent tool agents). |
| `TeammateAgentContext` | type | Context for in-process teammates. |
| `AgentContext` | type | Discriminated union for agent context. |
| `getAgentContext` | function | Get the current agent context, if any. |
| `runWithAgentContext` | function | Run an async function with the given agent context. |
| `isSubagentContext` | function | Type guard to check if context is a SubagentContext. |
| `isTeammateAgentContext` | function | Type guard to check if context is a TeammateAgentContext. |
| `getSubagentLogName` | function | — |
| `consumeInvokingRequestId` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SubagentContext` | type |
| `TeammateAgentContext` | type |
| `AgentContext` | type |

---

### `agenticSessionSearch.ts`

**Lines**: 308  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `agenticSessionSearch` | function | Performs an agentic search using Claude to find relevant sessions |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgenticSearchResult` | type |

---

### `agentId.ts`

Deterministic Agent ID System

This module provides helper functions for formatting and parsing deterministic
agent IDs used in the swarm/teammate system.

## ID Formats

**Agent IDs**: `agentName@teamName`
- Example: `team-lead@my-project`, `researcher@my-project`
- The @ symbol acts as a separator between agent name and team name

**Request IDs**: `{requestType}-{timestamp}@{agentId}`
- Example: `shutdown-1702500000000@researcher@my-project`
- Used for shutdown requests, plan approvals, etc.

## Why Deterministic IDs?

Deterministic IDs provide several benefits:

1. **Reproducibility**: The same agent spawned with the same name in the same team
   always gets the same ID, enabling reconnection after crashes/restarts.

2. **Human-readable**: IDs are meaningful and debuggable (e.g., `tester@my-project`).

3. **Predictable**: Team leads can compute a teammate's ID without looking it up,
   simplifying message routing and task assignment.

## Constraints

- Agent names must NOT contain `@` (it's used as the separator)
- Use `sanitizeAgentName()` from TeammateTool.ts to strip @ from names
Formats an agent ID in the format `agentName@teamName`.

**Lines**: 100  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatAgentId` | function | Formats an agent ID in the format `agentName@teamName`. |
| `parseAgentId` | function | Parses an agent ID into its components. |
| `generateRequestId` | function | Formats a request ID in the format `{requestType}-{timestamp}@{agentId}`. |
| `parseRequestId` | function | Parses a request ID into its components. |

---

### `agentSwarmsEnabled.ts`

**Lines**: 45  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isAgentSwarmsEnabled` | function | — |

---

### `analyzeContext.ts`

**Lines**: 1383  ·  **Exports**: 8  ·  **Types**: 17

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TOOL_TOKEN_COUNT_OVERHEAD` | const | — |
| `DeferredBuiltinTool` | interface | — |
| `SystemToolDetail` | interface | — |
| `SystemPromptSectionDetail` | interface | — |
| `ContextData` | interface | Individual skill details |
| `countToolDefinitionTokens` | function | — |
| `countMcpToolTokens` | function | — |
| `analyzeContextUsage` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Tool` | type |
| `ToolPermissionContext` | type |
| `Tools` | type |
| `ToolUseContext` | type |
| `ContextCategory` | interface |
| `GridSquare` | interface |
| `MemoryFile` | interface |
| `McpTool` | interface |
| `DeferredBuiltinTool` | interface |
| `SystemToolDetail` | interface |
| `SystemPromptSectionDetail` | interface |
| `Agent` | interface |
| `SlashCommandInfo` | interface |
| `SkillFrontmatter` | interface |
| `SkillInfo` | interface |
| `ContextData` | interface |
| `MessageBreakdown` | type |

---

### `ansiToPng.ts`

Render ANSI-escaped terminal text directly to a PNG image.

Replaces the previous ansiToSvg → @resvg/resvg-wasm pipeline. The SVG was
just a lossy intermediate format for what is fundamentally a grid of
(char, fg-color, bold) cells on a flat background. This module skips SVG
entirely: it blits a bundled 24×48 bitmap font directly into an RGBA
Uint8Array, then encodes the result as a PNG using node:zlib.

Why not resvg-wasm: 2.36MB of embedded WASM, a 2.1MB runtime font load
from a hardcoded system path (returning [] → blank screenshots when the
font isn't found), and ~224ms per render. This path is ~5–15ms, zero
external deps, identical output on mac/linux/windows.

Font: Fira Code Regular rasterized at 24×48 with 8-bit anti-aliased alpha
(SIL OFL 1.1 — see scripts/LICENSE-FiraCode). Covers printable ASCII plus
the unicode chars used by /stats output. Regenerate with:
  bun scripts/generate-bitmap-font.ts

**Lines**: 335  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AnsiToPngOptions` | type | — |
| `ansiToPng` | function | Render ANSI-escaped text directly to a PNG buffer. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnsiColor` | type |
| `ParsedLine` | type |
| `AnsiToPngOptions` | type |

---

### `ansiToSvg.ts`

Converts ANSI-escaped terminal text to SVG format
Supports basic ANSI color codes (foreground colors)

**Lines**: 273  ·  **Exports**: 8  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AnsiColor` | type | — |
| `DEFAULT_FG` | const | — |
| `DEFAULT_BG` | const | — |
| `TextSpan` | type | — |
| `ParsedLine` | type | — |
| `parseAnsi` | function | — |
| `AnsiToSvgOptions` | type | — |
| `ansiToSvg` | function | Convert ANSI text to SVG |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnsiColor` | type |
| `TextSpan` | type |
| `ParsedLine` | type |
| `AnsiToSvgOptions` | type |

---

### `api.ts`

**Lines**: 719  ·  **Exports**: 10  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CacheScope` | type | — |
| `SystemPromptBlock` | type | — |
| `toolToAPISchema` | function | — |
| `logAPIPrefix` | function | Log stats about first block for analyzing prefix matching config |
| `splitSysPromptPrefix` | function | — |
| `appendSystemContext` | function | — |
| `prependUserContext` | function | — |
| `logContextMetrics` | function | Log metrics about context and system prompt size |
| `normalizeToolInput` | function | — |
| `normalizeToolInputForAPI` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `BetaToolWithExtras` | type |
| `CacheScope` | type |
| `SystemPromptBlock` | type |

---

### `apiPreconnect.ts`

Preconnect to the Anthropic API to overlap TCP+TLS handshake with startup.

The TCP+TLS handshake is ~100-200ms that normally blocks inside the first
API call. Kicking a fire-and-forget fetch during init lets the handshake
happen in parallel with action-handler work (~100ms of setup/commands/mcp
before the API request in -p mode; unbounded "user is typing" window in
interactive mode).

Bun's fetch shares a keep-alive connection pool globally, so the real API
request reuses the warmed connection.

Called from init.ts AFTER applyExtraCACertsFromConfig() + configureGlobalAgents()
so settings.json env vars are applied and the TLS cert store is finalized.
The early cli.tsx call site was removed — it ran before settings.json loaded,
so ANTHROPIC_BASE_URL/proxy/mTLS in settings would be invisible and preconnect
would warm the wrong pool (or worse, lock BoringSSL's cert store before
NODE_EXTRA_CA_CERTS was applied).

Skipped when:
- proxy/mTLS/unix socket configured (preconnect would use wrong transport —
  the SDK passes a custom dispatcher/agent that doesn't share the global pool)
- Bedrock/Vertex/Foundry (different endpoints, different auth)

**Lines**: 72  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `preconnectAnthropicApi` | function | — |

---

### `appleTerminalBackup.ts`

**Lines**: 125  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `markTerminalSetupInProgress` | function | — |
| `markTerminalSetupComplete` | function | — |
| `getTerminalPlistPath` | function | — |
| `backupTerminalPreferences` | function | — |
| `checkAndRestoreTerminalBackup` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RestoreResult` | type |

---

### `argumentSubstitution.ts`

Utility for substituting $ARGUMENTS placeholders in skill/command prompts.

Supports:
- $ARGUMENTS - replaced with the full arguments string
- $ARGUMENTS[0], $ARGUMENTS[1], etc. - replaced with individual indexed arguments
- $0, $1, etc. - shorthand for $ARGUMENTS[0], $ARGUMENTS[1]
- Named arguments (e.g., $foo, $bar) - when argument names are defined in frontmatter

Arguments are parsed using shell-quote for proper shell argument handling.

**Lines**: 146  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseArguments` | function | — |
| `parseArgumentNames` | function | — |
| `generateProgressiveArgumentHint` | function | — |
| `substituteArguments` | function | — |

---

### `array.ts`

**Lines**: 14  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `intersperse` | function | — |
| `count` | function | — |
| `uniq` | function | — |

---

### `asciicast.ts`

**Lines**: 240  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getRecordFilePath` | function | — |
| `_resetRecordingStateForTesting` | function | — |
| `getSessionRecordingPaths` | function | Find all .cast files for the current session. |
| `renameRecordingForSession` | function | — |
| `flushAsciicastRecorder` | function | Flush pending recording data to disk. |
| `installAsciicastRecorder` | function | Install the asciicast recorder. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AsciicastRecorder` | type |

---

### `attachments.ts`

**Lines**: 3998  ·  **Exports**: 51  ·  **Types**: 31

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TODO_REMINDER_CONFIG` | const | — |
| `PLAN_MODE_ATTACHMENT_CONFIG` | const | — |
| `AUTO_MODE_ATTACHMENT_CONFIG` | const | — |
| `RELEVANT_MEMORIES_CONFIG` | const | — |
| `VERIFY_PLAN_REMINDER_CONFIG` | const | — |
| `FileAttachment` | type | — |
| `CompactFileReferenceAttachment` | type | Path relative to CWD at creation time, for stable display |
| `PDFReferenceAttachment` | type | Path relative to CWD at creation time, for stable display |
| `AlreadyReadFileAttachment` | type | Path relative to CWD at creation time, for stable display |
| `AgentMentionAttachment` | type | Path relative to CWD at creation time, for stable display |
| `AsyncHookResponseAttachment` | type | — |
| `HookAttachment` | type | — |
| `HookPermissionDecisionAttachment` | type | — |
| `HookSystemMessageAttachment` | type | — |
| `HookCancelledAttachment` | type | — |
| `HookErrorDuringExecutionAttachment` | type | — |
| `HookSuccessAttachment` | type | — |
| `HookNonBlockingErrorAttachment` | type | — |
| `Attachment` | type | — |
| `TeammateMailboxAttachment` | type | — |
| `TeamContextAttachment` | type | — |
| `getAttachments` | function | This is janky |
| `getQueuedCommandAttachments` | function | — |
| `getAgentPendingMessageAttachments` | function | — |
| `getDateChangeAttachments` | function | — |
| `getDeferredToolsDeltaAttachment` | function | — |
| `getAgentListingDeltaAttachment` | function | — |
| `getMcpInstructionsDeltaAttachment` | function | — |
| `getDirectoriesToProcess` | function | — |
| `memoryFilesToAttachments` | function | Exported for testing — regression guard for LRU-eviction re-injection. |
| `getChangedFiles` | function | — |
| `collectSurfacedMemories` | function | — |
| `readMemoriesForSurfacing` | function | — |
| `memoryHeader` | function | Header string for a relevant-memory block.  Exported so messages.ts |
| `MemoryPrefetch` | type | — |
| `startRelevantMemoryPrefetch` | function | — |
| `collectRecentSuccessfulTools` | function | — |
| `filterDuplicateMemoryAttachments` | function | — |
| `resetSentSkillNames` | function | — |
| `suppressNextSkillListing` | function | — |
| `filterToBundledAndMcp` | function | — |
| `extractAtMentionedFiles` | function | — |
| `extractMcpResourceMentions` | function | — |
| `extractAgentMentions` | function | — |
| `parseAtMentionedFileLines` | function | — |
| `tryGetPDFReference` | function | Check if a PDF file should be represented as a lightweight reference |
| `generateFileAttachment` | function | — |
| `createAttachmentMessage` | function | — |
| `getVerifyPlanReminderTurnCount` | function | — |
| `getCompactionReminderAttachment` | function | — |
| `getContextEfficiencyAttachment` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `Tools` | type |
| `ToolUseContext` | type |
| `ToolPermissionContext` | type |
| `Output` | type |
| `Task` | type |
| `MemoryFileInfo` | type |
| `QueuedCommand` | type |
| `DeferredToolsDeltaScanContext` | type |
| `ClientSideInstruction` | type |
| `HookBlockingError` | type |
| `InstructionsMemoryType` | type |
| `FileAttachment` | type |
| `CompactFileReferenceAttachment` | type |
| `PDFReferenceAttachment` | type |
| `AlreadyReadFileAttachment` | type |
| `AgentMentionAttachment` | type |
| `AsyncHookResponseAttachment` | type |
| `HookAttachment` | type |
| `HookPermissionDecisionAttachment` | type |
| `HookSystemMessageAttachment` | type |
| `HookCancelledAttachment` | type |
| `HookErrorDuringExecutionAttachment` | type |
| `HookSuccessAttachment` | type |
| `HookNonBlockingErrorAttachment` | type |
| `Attachment` | type |
| `TeammateMailboxAttachment` | type |
| `TeamContextAttachment` | type |
| `MemoryPrefetch` | type |
| `ToolResultBlock` | type |
| `AtMentionedFileLines` | interface |

---

### `attribution.ts`

**Lines**: 394  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AttributionTexts` | type | — |
| `getAttributionTexts` | function | — |
| `countUserPromptsInMessages` | function | — |
| `getEnhancedPRAttribution` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AttributionData` | type |
| `AttributionTexts` | type |

---

### `auth.ts`

**Lines**: 2003  ·  **Exports**: 57  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isAnthropicAuthEnabled` | function | Whether we are supporting direct 1P auth. |
| `getAuthTokenSource` | function | Where the auth token is being sourced from, if any. |
| `ApiKeySource` | type | — |
| `getAnthropicApiKey` | function | — |
| `hasAnthropicApiKeyAuth` | function | — |
| `getAnthropicApiKeyWithSource` | function | — |
| `getConfiguredApiKeyHelper` | function | Get the configured apiKeyHelper from settings. |
| `isAwsAuthRefreshFromProjectSettings` | function | Check if the configured awsAuthRefresh comes from project settings |
| `isAwsCredentialExportFromProjectSettings` | function | Check if the configured awsCredentialExport comes from project settings |
| `calculateApiKeyHelperTTL` | function | Calculate TTL in milliseconds for the API key helper cache |
| `getApiKeyHelperElapsedMs` | function | — |
| `getApiKeyFromApiKeyHelper` | function | — |
| `getApiKeyFromApiKeyHelperCached` | function | Sync cache reader — returns the last fetched apiKeyHelper value without executing. |
| `clearApiKeyHelperCache` | function | — |
| `prefetchApiKeyFromApiKeyHelperIfSafe` | function | — |
| `refreshAwsAuth` | function | — |
| `refreshAndGetAwsCredentials` | const | Refresh AWS authentication and get credentials with cache clearing |
| `clearAwsCredentialsCache` | function | — |
| `isGcpAuthRefreshFromProjectSettings` | function | Check if the configured gcpAuthRefresh comes from project settings |
| `checkGcpCredentialsValid` | function | Check if GCP credentials are currently valid by attempting to get an access token. |
| `refreshGcpAuth` | function | — |
| `refreshGcpCredentialsIfNeeded` | const | Refresh GCP authentication if needed. |
| `clearGcpCredentialsCache` | function | — |
| `prefetchGcpCredentialsIfSafe` | function | — |
| `prefetchAwsCredentialsAndBedRockInfoIfSafe` | function | — |
| `getApiKeyFromConfigOrMacOSKeychain` | const | @private Use {@link getAnthropicApiKey} or {@link getAnthropicApiKeyWithSource} |
| `saveApiKey` | function | — |
| `isCustomApiKeyApproved` | function | — |
| `removeApiKey` | function | — |
| `saveOAuthTokensIfNeeded` | function | — |
| `getClaudeAIOAuthTokens` | const | — |
| `clearOAuthTokenCache` | function | — |
| `handleOAuth401Error` | function | — |
| `getClaudeAIOAuthTokensAsync` | function | Reads OAuth tokens asynchronously, avoiding blocking keychain reads. |
| `checkAndRefreshOAuthTokenIfNeeded` | function | — |
| `isClaudeAISubscriber` | function | — |
| `hasProfileScope` | function | — |
| `is1PApiCustomer` | function | — |
| `getOauthAccountInfo` | function | Gets OAuth account information when Anthropic auth is enabled. |
| `isOverageProvisioningAllowed` | function | Checks if overage/extra usage provisioning is allowed for this organization. |
| `hasOpusAccess` | function | — |
| `getSubscriptionType` | function | — |
| `isMaxSubscriber` | function | — |
| `isTeamSubscriber` | function | — |
| `isTeamPremiumSubscriber` | function | — |
| `isEnterpriseSubscriber` | function | — |
| `isProSubscriber` | function | — |
| `getRateLimitTier` | function | — |
| `getSubscriptionName` | function | — |
| `isUsing3PServices` | function | Check if using third-party services (Bedrock or Vertex or Foundry) |
| `isOtelHeadersHelperFromProjectOrLocalSettings` | function | Check if the configured otelHeadersHelper comes from project settings (projectSettings or localSetti |
| `getOtelHeadersFromHelper` | function | — |
| `isConsumerSubscriber` | function | — |
| `UserAccountInfo` | type | — |
| `getAccountInformation` | function | — |
| `OrgValidationResult` | type | Result of org validation — either success or a descriptive error. |
| `validateForceLoginOrg` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AccountInfo` | type |
| `ApiKeySource` | type |
| `UserAccountInfo` | type |
| `OrgValidationResult` | type |

---

### `authFileDescriptor.ts`

**Lines**: 197  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CCR_OAUTH_TOKEN_PATH` | const | — |
| `CCR_API_KEY_PATH` | const | — |
| `CCR_SESSION_INGRESS_TOKEN_PATH` | const | — |
| `maybePersistTokenForSubprocesses` | function | Best-effort write of the token to a well-known location for subprocess |
| `readTokenFromWellKnownFile` | function | Fallback read from a well-known file. The path only exists in CCR (env-manager |
| `getOAuthTokenFromFileDescriptor` | function | Get the CCR-injected OAuth token. See getCredentialFromFd for FD-vs-disk |
| `getApiKeyFromFileDescriptor` | function | Get the CCR-injected API key. See getCredentialFromFd for FD-vs-disk |

---

### `authPortable.ts`

**Lines**: 20  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `maybeRemoveApiKeyFromMacOSKeychainThrows` | function | — |
| `normalizeApiKeyForConfig` | function | — |

---

### `autoModeDenials.ts`

Tracks commands recently denied by the auto mode classifier.
Populated from useCanUseTool.ts, read from RecentDenialsTab.tsx in /permissions.

**Lines**: 27  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AutoModeDenial` | type | — |
| `recordAutoModeDenial` | function | — |
| `getAutoModeDenials` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AutoModeDenial` | type |

---

### `autoRunIssue.tsx`

**Lines**: 122  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AutoRunIssueNotification` | function | Component that shows a notification about running /issue command |
| `AutoRunIssueReason` | type | — |
| `shouldAutoRunIssue` | function | Determines if /issue should auto-run for Ant users |
| `getAutoRunCommand` | function | Returns the appropriate command to auto-run based on the reason |
| `getAutoRunIssueReasonText` | function | Gets a human-readable description of why /issue is being auto-run |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |
| `AutoRunIssueReason` | type |

---

### `autoUpdater.ts`

**Lines**: 562  ·  **Exports**: 16  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InstallStatus` | type | — |
| `AutoUpdaterResult` | type | — |
| `MaxVersionConfig` | type | — |
| `assertMinVersion` | function | — |
| `getMaxVersion` | function | — |
| `getMaxVersionMessage` | function | Returns the server-driven message explaining the known issue, if configured. |
| `shouldSkipVersion` | function | Checks if a target version should be skipped due to user's minimumVersion setting. |
| `getLockFilePath` | function | Get the path to the lock file |
| `checkGlobalInstallPermissions` | function | — |
| `getLatestVersion` | function | — |
| `NpmDistTags` | type | — |
| `getNpmDistTags` | function | Get npm dist-tags (latest and stable versions) from the registry. |
| `getLatestVersionFromGcs` | function | Get the latest version from GCS bucket for a given release channel. |
| `getGcsDistTags` | function | Get available versions from GCS bucket (for native installations). |
| `getVersionHistory` | function | — |
| `installGlobalPackage` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `InstallStatus` | type |
| `AutoUpdaterResult` | type |
| `MaxVersionConfig` | type |
| `NpmDistTags` | type |

---

### `aws.ts`

**Lines**: 75  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AwsCredentials` | type | AWS short-term credentials format. |
| `AwsStsOutput` | type | Output from `aws sts get-session-token` or `aws sts assume-role`. |
| `isAwsCredentialsProviderError` | function | — |
| `isValidAwsStsOutput` | function | Typeguard to validate AWS STS assume-role output |
| `checkStsCallerIdentity` | function | Throws if STS caller identity cannot be retrieved. |
| `clearAwsIniCache` | function | Clear AWS credential provider cache by forcing a refresh |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AwsCredentials` | type |
| `AwsStsOutput` | type |
| `AwsError` | type |

---

### `awsAuthStatusManager.ts`

Singleton manager for cloud-provider authentication status (AWS Bedrock,
GCP Vertex). Communicates auth refresh state between auth utilities and
React components / SDK output. The SDK 'auth_status' message shape is
provider-agnostic, so a single manager serves all providers.

Legacy name: originally AWS-only; now used by all cloud auth refresh flows.

**Lines**: 82  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AwsAuthStatus` | type | — |
| `AwsAuthStatusManager` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AwsAuthStatus` | type |

---

### `backgroundHousekeeping.ts`

**Lines**: 95  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startBackgroundHousekeeping` | function | — |

---

### `betas.ts`

**Lines**: 435  ·  **Exports**: 13  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `filterAllowedSdkBetas` | function | Filter SDK betas to only include allowed ones. |
| `modelSupportsISP` | function | — |
| `modelSupportsContextManagement` | function | — |
| `modelSupportsStructuredOutputs` | function | — |
| `modelSupportsAutoMode` | function | — |
| `getToolSearchBetaHeader` | function | Get the correct tool search beta header for the current API provider. |
| `shouldIncludeFirstPartyOnlyBetas` | function | Check if experimental betas should be included. |
| `shouldUseGlobalCacheScope` | function | Global-scope prompt caching is firstParty only. Foundry is excluded because |
| `getAllModelBetas` | const | — |
| `getModelBetas` | const | — |
| `getBedrockExtraBodyParamsBetas` | const | — |
| `getMergedBetas` | function | — |
| `clearBetasCaches` | function | — |

---

### `billing.ts`

**Lines**: 79  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `hasConsoleBillingAccess` | function | — |
| `setMockBillingAccessOverride` | function | — |
| `hasClaudeAiBillingAccess` | function | — |

---

### `binaryCheck.ts`

**Lines**: 54  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isBinaryInstalled` | function | — |
| `clearBinaryCache` | function | Clear the binary check cache (useful for testing) |

---

### `browser.ts`

**Lines**: 69  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `openPath` | function | Open a file or folder path using the system's default handler. |
| `openBrowser` | function | — |

---

### `bufferedWriter.ts`

**Lines**: 101  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BufferedWriter` | type | — |
| `createBufferedWriter` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WriteFn` | type |
| `BufferedWriter` | type |

---

### `bundledMode.ts`

Detects if the current runtime is Bun.
Returns true when:
- Running a JS file via the `bun` command
- Running a Bun-compiled standalone executable

**Lines**: 23  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isRunningWithBun` | function | — |
| `isInBundledMode` | function | Detects if running as a Bun-compiled standalone executable. |

---

### `caCerts.ts`

**Lines**: 116  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getCACertificates` | const | — |
| `clearCACertsCache` | function | Clear the CA certificates cache. |

---

### `caCertsConfig.ts`

Config/settings-backed NODE_EXTRA_CA_CERTS population for `caCerts.ts`.

Split from `caCerts.ts` because `config.ts` → `file.ts` →
`permissions/filesystem.ts` → `commands.ts` transitively pulls in ~5300
modules (REPL, React, every slash command). `proxy.ts`/`mtls.ts` (and
therefore anything using HTTPS through our proxy agent — WebSocketTransport,
CCRClient, telemetry) must NOT depend on that graph, or the Agent SDK
bundle (`connectRemoteControl` path) bloats from ~0.4 MB to ~10.8 MB.

`getCACertificates()` only reads `process.env.NODE_EXTRA_CA_CERTS`. This
module is the one place allowed to import `config.ts` to *populate* that
env var at CLI startup. Only `init.ts` imports this file.

**Lines**: 89  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `applyExtraCACertsFromConfig` | function | — |

---

### `cachePaths.ts`

**Lines**: 39  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CACHE_PATHS` | const | — |

---

### `CircularBuffer.ts`

A fixed-size circular buffer that automatically evicts the oldest items
when the buffer is full. Useful for maintaining a rolling window of data.

**Lines**: 85  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CircularBuffer` | class | A fixed-size circular buffer that automatically evicts the oldest items |

---

### `classifierApprovals.ts`

Tracks which tool uses were auto-approved by classifiers.
Populated from useCanUseTool.ts and permissions.ts, read from UserToolSuccessMessage.tsx.

**Lines**: 89  ·  **Exports**: 10  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setClassifierApproval` | function | — |
| `getClassifierApproval` | function | — |
| `setYoloClassifierApproval` | function | — |
| `getYoloClassifierApproval` | function | — |
| `setClassifierChecking` | function | — |
| `clearClassifierChecking` | function | — |
| `subscribeClassifierChecking` | const | — |
| `isClassifierChecking` | function | — |
| `deleteClassifierApproval` | function | — |
| `clearClassifierApprovals` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ClassifierApproval` | type |

---

### `classifierApprovalsHook.ts`

React hook for classifierApprovals store.
Split from classifierApprovals.ts so pure-state importers (permissions.ts,
toolExecution.ts, postCompactCleanup.ts) do not pull React into print.ts.

**Lines**: 18  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useIsClassifierChecking` | function | — |

---

### `claudeCodeHints.ts`

Claude Code hints protocol.

CLIs and SDKs running under Claude Code can emit a self-closing
`<claude-code-hint />` tag to stderr (merged into stdout by the shell
tools). The harness scans tool output for these tags, strips them before
the output reaches the model, and surfaces an install prompt to the
user — no inference, no proactive execution.

This file provides both the parser and a small module-level store for
the pending hint. The store is a single slot (not a queue) — we surface
at most one prompt per session, so there's no reason to accumulate.
React subscribes via useSyncExternalStore.

See docs/claude-code-hints.md for the vendor-facing spec.

**Lines**: 194  ·  **Exports**: 11  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ClaudeCodeHintType` | type | — |
| `ClaudeCodeHint` | type | — |
| `extractClaudeCodeHints` | function | — |
| `setPendingHint` | function | Raw store write. Callers should gate first (see module comment). |
| `clearPendingHint` | function | Clear the slot without flipping the session flag — for rejected hints. |
| `markShownThisSession` | function | Flip the once-per-session flag. Call only when a dialog is actually shown. |
| `subscribeToPendingHint` | const | Flip the once-per-session flag. Call only when a dialog is actually shown. |
| `getPendingHintSnapshot` | function | — |
| `hasShownHintThisSession` | function | — |
| `_resetClaudeCodeHintStore` | function | Test-only reset. |
| `_test` | const | Test-only reset. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ClaudeCodeHintType` | type |
| `ClaudeCodeHint` | type |

---

### `claudeDesktop.ts`

**Lines**: 153  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getClaudeDesktopConfigPath` | function | — |
| `readClaudeDesktopMcpServers` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `McpServerConfig` | type |

---

### `claudemd.ts`

Files are loaded in the following order:

1. Managed memory (eg. /etc/claude-code/CLAUDE.md) - Global instructions for all users
2. User memory (~/.claude/CLAUDE.md) - Private global instructions for all projects
3. Project memory (CLAUDE.md, .claude/CLAUDE.md, and .claude/rules/*.md in project roots) - Instructions checked into the codebase
4. Local memory (CLAUDE.local.md in project roots) - Private project-specific instructions

Files are loaded in reverse order of priority, i.e. the latest files are highest priority
with the model paying more attention to them.

File discovery:
- User memory is loaded from the user's home directory
- Project and Local files are discovered by traversing from the current directory up to root
- Files closer to the current directory have higher priority (loaded later)
- CLAUDE.md, .claude/CLAUDE.md, and all .md files in .claude/rules/ are checked in each directory for Project memory

Memory @include directive:
- Memory files can include other files using @ notation
- Syntax: @path, @./relative/path, @~/home/path, or @/absolute/path
- @path (without prefix) is treated as a relative path (same as @./path)
- Works in leaf text nodes only (not inside code blocks or code strings)
- Included files are added as separate entries before the including file
- Circular references are prevented by tracking processed files
- Non-existent files are silently ignored

**Lines**: 1480  ·  **Exports**: 21  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MAX_MEMORY_CHARACTER_COUNT` | const | — |
| `MemoryFileInfo` | type | — |
| `stripHtmlComments` | function | — |
| `processMemoryFile` | function | — |
| `processMdRules` | function | — |
| `getMemoryFiles` | const | — |
| `clearMemoryFileCaches` | function | — |
| `resetGetMemoryFilesCache` | function | — |
| `getLargeMemoryFiles` | function | — |
| `filterInjectedMemoryFiles` | function | — |
| `getClaudeMds` | const | — |
| `getManagedAndUserConditionalRules` | function | — |
| `getMemoryFilesForNestedDirectory` | function | — |
| `getConditionalRulesForCwdLevelDirectory` | function | — |
| `processConditionedMdRules` | function | — |
| `ExternalClaudeMdInclude` | type | — |
| `getExternalClaudeMdIncludes` | function | — |
| `hasExternalClaudeMdIncludes` | function | — |
| `shouldShowClaudeMdExternalIncludesWarning` | function | — |
| `isMemoryFilePath` | function | Check if a file path is a memory file (CLAUDE.md, CLAUDE.local.md, or .claude/rules/*.md) |
| `getAllMemoryFilePaths` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstructionsLoadReason` | type |
| `InstructionsMemoryType` | type |
| `MemoryFileInfo` | type |
| `MarkdownToken` | type |
| `ExternalClaudeMdInclude` | type |

---

### `cleanup.ts`

**Lines**: 603  ·  **Exports**: 12  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CleanupResult` | type | — |
| `addCleanupResults` | function | — |
| `convertFileNameToDate` | function | — |
| `cleanupOldMessageFiles` | function | — |
| `cleanupOldSessionFiles` | function | — |
| `cleanupOldPlanFiles` | function | — |
| `cleanupOldFileHistoryBackups` | function | — |
| `cleanupOldSessionEnvDirs` | function | — |
| `cleanupOldDebugLogs` | function | — |
| `cleanupNpmCacheForAnthropicPackages` | function | Clean up old npm cache entries for Anthropic packages. |
| `cleanupOldVersionsThrottled` | function | — |
| `cleanupOldMessageFilesInBackground` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CleanupResult` | type |

---

### `cleanupRegistry.ts`

Global registry for cleanup functions that should run during graceful shutdown.
This module is separate from gracefulShutdown.ts to avoid circular dependencies.
Global registry for cleanup functions

**Lines**: 26  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerCleanup` | function | Register a cleanup function to run during graceful shutdown. |
| `runCleanupFunctions` | function | Run all registered cleanup functions. |

---

### `cliArgs.ts`

Parse a CLI flag value early, before Commander.js processes arguments.
Supports both space-separated (--flag value) and equals-separated (--flag=value) syntax.

This function is intended for flags that must be parsed before init() runs,
such as --settings which affects configuration loading. For normal flag parsing,
rely on Commander.js which handles this automatically.

@param flagName The flag name including dashes (e.g., '--settings')
@param argv Optional argv array to parse (defaults to process.argv)
@returns The value if found, undefined otherwise

**Lines**: 61  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `eagerParseCliFlag` | function | — |
| `extractArgsAfterDoubleDash` | function | — |

---

### `cliHighlight.ts`

highlight.js's type defs carry `/// <reference lib="dom" />`. SSETransport,
mcp/client, ssh, dumpPrompts use DOM types (TextDecodeOptions, RequestInfo)
that only typecheck because this file's `typeof import('highlight.js')` pulls
lib.dom in. tsconfig has lib: ["ESNext"] only — fixing the actual DOM-type
deps is a separate sweep; this ref preserves the status quo.
/ <reference lib="dom" />

**Lines**: 55  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CliHighlight` | type | — |
| `getCliHighlightPromise` | function | — |
| `getLanguageName` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CliHighlight` | type |

---

### `codeIndexing.ts`

Utility functions for detecting code indexing tool usage.

Tracks usage of common code indexing solutions like Sourcegraph, Cody, etc.
both via CLI commands and MCP server integrations.
Known code indexing tool identifiers.
These are the normalized names used in analytics events.

**Lines**: 207  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CodeIndexingTool` | type | Known code indexing tool identifiers. |
| `detectCodeIndexingFromCommand` | function | — |
| `detectCodeIndexingFromMcpTool` | function | — |
| `detectCodeIndexingFromMcpServerName` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CodeIndexingTool` | type |

---

### `collapseBackgroundBashNotifications.ts`

**Lines**: 85  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `collapseBackgroundBashNotifications` | function | — |

---

### `collapseHookSummaries.ts`

**Lines**: 60  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `collapseHookSummaries` | function | Collapses consecutive hook summary messages with the same hookLabel |

---

### `collapseReadSearch.ts`

**Lines**: 1110  ·  **Exports**: 9  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SearchOrReadResult` | type | Result of checking if a tool use is a search or read operation. |
| `getToolSearchOrReadInfo` | function | Checks if a tool is a search/read operation using the tool's isSearchOrReadCommand method. |
| `getSearchOrReadFromContent` | function | Check if a tool_use content block is a search/read operation. |
| `getToolUseIdsFromCollapsedGroup` | function | Get all tool use IDs from a collapsed read/search group. |
| `hasAnyToolInProgress` | function | Check if any tool in a collapsed group is in progress. |
| `getDisplayMessageFromCollapsed` | function | Get the underlying NormalizedMessage for display (timestamp/model). |
| `collapseReadSearchGroups` | function | — |
| `getSearchReadSummaryText` | function | — |
| `summarizeRecentActivities` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BranchAction` | type |
| `CommitKind` | type |
| `PrAction` | type |
| `SearchOrReadResult` | type |
| `GroupAccumulator` | type |

---

### `collapseTeammateShutdowns.ts`

**Lines**: 56  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `collapseTeammateShutdowns` | function | Collapses consecutive in-process teammate shutdown task_status attachments |

---

### `combinedAbortSignal.ts`

**Lines**: 48  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createCombinedAbortSignal` | function | — |

---

### `commandLifecycle.ts`

**Lines**: 22  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setCommandLifecycleListener` | function | — |
| `notifyCommandLifecycle` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CommandLifecycleState` | type |
| `CommandLifecycleListener` | type |

---

### `commitAttribution.ts`

**Lines**: 962  ·  **Exports**: 30  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getAttributionRepoRoot` | function | — |
| `getRepoClassCached` | function | Synchronously return the cached repo classification. |
| `isInternalModelRepoCached` | function | Synchronously return the cached result of isInternalModelRepo(). |
| `isInternalModelRepo` | const | Check if the current repo is in the allowlist for internal model names. |
| `sanitizeSurfaceKey` | function | Sanitize a surface key to use public model names. |
| `sanitizeModelName` | function | Sanitize a model name to its public equivalent. |
| `AttributionState` | type | Attribution state for tracking Claude's contributions to files. |
| `AttributionSummary` | type | Summary of Claude's contribution for a commit. |
| `FileAttribution` | type | Per-file attribution details for git notes. |
| `AttributionData` | type | Full attribution data for git notes JSON. |
| `getClientSurface` | function | Get the current client surface from environment. |
| `buildSurfaceKey` | function | Build a surface key that includes the model name. |
| `computeContentHash` | function | Compute SHA-256 hash of content. |
| `normalizeFilePath` | function | Normalize file path to relative path from cwd for consistent tracking. |
| `expandFilePath` | function | Expand a relative path to absolute path. |
| `createEmptyAttributionState` | function | Create an empty attribution state for a new session. |
| `getFileMtime` | function | Get a file's modification time (mtimeMs), falling back to Date.now() if |
| `trackFileModification` | function | Track a file modification by Claude. |
| `trackFileCreation` | function | Track a file creation by Claude (e.g., via bash command). |
| `trackFileDeletion` | function | Track a file deletion by Claude (e.g., via bash rm command). |
| `trackBulkFileChanges` | function | Track multiple file changes in bulk, mutating a single Map copy. |
| `calculateCommitAttribution` | function | Calculate final attribution for staged files. |
| `getGitDiffSize` | function | — |
| `isFileDeleted` | function | Check if a file was deleted in the staged changes. |
| `getStagedFiles` | function | Get staged files from git. |
| `isGitTransientState` | function | Check if we're in a transient git state (rebase, merge, cherry-pick). |
| `stateToSnapshotMessage` | function | Convert attribution state to snapshot message for persistence. |
| `restoreAttributionStateFromSnapshots` | function | Restore attribution state from snapshot messages. |
| `attributionRestoreStateFromLog` | function | Restore attribution state from log snapshots on session resume. |
| `incrementPromptCount` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AttributionState` | type |
| `AttributionSummary` | type |
| `FileAttribution` | type |
| `AttributionData` | type |

---

### `completionCache.ts`

**Lines**: 167  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setupShellCompletion` | function | Generate and cache the completion script, then add a source line to the |
| `regenerateCompletionCache` | function | Regenerate cached shell completion scripts in ~/.claude/. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ShellInfo` | type |

---

### `concurrentSessions.ts`

**Lines**: 205  ·  **Exports**: 8  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SessionKind` | type | — |
| `SessionStatus` | type | — |
| `isBgSession` | function | True when this REPL is running inside a `claude --bg` tmux session. |
| `registerSession` | function | — |
| `updateSessionName` | function | — |
| `updateSessionBridgeId` | function | — |
| `updateSessionActivity` | function | Push live activity state for `claude ps`. Fire-and-forget from REPL's |
| `countConcurrentSessions` | function | Count live concurrent CLI sessions (including this one). |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionKind` | type |
| `SessionStatus` | type |

---

### `config.ts`

**Lines**: 1818  ·  **Exports**: 47  ·  **Types**: 15

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PastedContent` | type | — |
| `SerializedStructuredHistoryEntry` | interface | — |
| `HistoryEntry` | interface | — |
| `ReleaseChannel` | type | — |
| `ProjectConfig` | type | — |
| `InstallMethod` | type | — |
| `NotificationChannel` | type | — |
| `AccountInfo` | type | — |
| `EditorMode` | type | — |
| `DiffTool` | type | — |
| `OutputStyle` | type | — |
| `GlobalConfig` | type | — |
| `DEFAULT_GLOBAL_CONFIG` | const | — |
| `GLOBAL_CONFIG_KEYS` | const | — |
| `GlobalConfigKey` | type | — |
| `isGlobalConfigKey` | function | — |
| `PROJECT_CONFIG_KEYS` | const | — |
| `ProjectConfigKey` | type | — |
| `resetTrustDialogAcceptedCacheForTesting` | function | — |
| `checkHasTrustDialogAccepted` | function | — |
| `isPathTrusted` | function | — |
| `isProjectConfigKey` | function | — |
| `saveGlobalConfig` | function | — |
| `getGlobalConfigWriteCount` | function | — |
| `CONFIG_WRITE_DISPLAY_THRESHOLD` | const | — |
| `getGlobalConfig` | function | — |
| `getRemoteControlAtStartup` | function | — |
| `getCustomApiKeyStatus` | function | — |
| `enableConfigs` | function | — |
| `getProjectPathForConfig` | const | — |
| `getCurrentProjectConfig` | function | — |
| `saveCurrentProjectConfig` | function | — |
| `isAutoUpdaterDisabled` | function | — |
| `shouldSkipPluginAutoupdate` | function | — |
| `AutoUpdaterDisabledReason` | type | — |
| `formatAutoUpdaterDisabledReason` | function | — |
| `getAutoUpdaterDisabledReason` | function | — |
| `getOrCreateUserID` | function | — |
| `recordFirstStartTime` | function | — |
| `getMemoryPath` | function | — |
| `getManagedClaudeRulesDir` | function | — |
| `getUserClaudeRulesDir` | function | — |
| `_getConfigForTesting` | const | — |
| `_wouldLoseAuthStateForTesting` | const | — |
| `_setGlobalConfigCacheForTesting` | function | — |
| `EDITOR_MODES` | re-export | — |
| `NOTIFICATION_CHANNELS` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PastedContent` | type |
| `SerializedStructuredHistoryEntry` | interface |
| `HistoryEntry` | interface |
| `ReleaseChannel` | type |
| `ProjectConfig` | type |
| `InstallMethod` | type |
| `NotificationChannel` | type |
| `AccountInfo` | type |
| `EditorMode` | type |
| `DiffTool` | type |
| `OutputStyle` | type |
| `GlobalConfig` | type |
| `GlobalConfigKey` | type |
| `ProjectConfigKey` | type |
| `AutoUpdaterDisabledReason` | type |

---

### `configConstants.ts`

These constants are in a separate file to avoid circular dependency issues.
Do NOT add imports to this file - it must remain dependency-free.

**Lines**: 22  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `NOTIFICATION_CHANNELS` | const | — |
| `EDITOR_MODES` | const | — |
| `TEAMMATE_MODES` | const | — |

---

### `contentArray.ts`

Utility for inserting a block into a content array relative to tool_result
blocks. Used by the API layer to position supplementary content (e.g.,
cache editing directives) correctly within user messages.

Placement rules:
- If tool_result blocks exist: insert after the last one
- Otherwise: insert before the last block
- If the inserted block would be the final element, a text continuation
  block is appended (some APIs require the prompt not to end with
  non-text content)
Inserts a block into the content array after the last tool_result block.
Mutates the array in place.

@param content - The content array to modify
@param block - The block to insert

**Lines**: 52  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `insertBlockAfterToolResults` | function | — |

---

### `context.ts`

**Lines**: 222  ·  **Exports**: 12  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MODEL_CONTEXT_WINDOW_DEFAULT` | const | — |
| `COMPACT_MAX_OUTPUT_TOKENS` | const | — |
| `CAPPED_DEFAULT_MAX_TOKENS` | const | — |
| `ESCALATED_MAX_TOKENS` | const | — |
| `is1mContextDisabled` | function | Check if 1M context is disabled via environment variable. |
| `has1mContext` | function | — |
| `modelSupports1M` | function | — |
| `getContextWindowForModel` | function | — |
| `getSonnet1mExpTreatmentEnabled` | function | — |
| `calculateContextPercentages` | function | Calculate context window usage percentage from token usage data. |
| `getModelMaxOutputTokens` | function | Returns the model's default and upper limit for max output tokens. |
| `getMaxThinkingTokensForModel` | function | — |

---

### `contextAnalysis.ts`

**Lines**: 273  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `analyzeContext` | function | — |
| `tokenStatsToStatsigMetrics` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TokenStats` | type |

---

### `contextSuggestions.ts`

**Lines**: 236  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SuggestionSeverity` | type | — |
| `ContextSuggestion` | type | — |
| `generateContextSuggestions` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SuggestionSeverity` | type |
| `ContextSuggestion` | type |

---

### `controlMessageCompat.ts`

Normalize camelCase `requestId` → snake_case `request_id` on incoming
control messages (control_request, control_response).

Older iOS app builds send `requestId` due to a missing Swift CodingKeys
mapping. Without this shim, `isSDKControlRequest` in replBridge.ts rejects
the message (it checks `'request_id' in value`), and structuredIO.ts reads
`message.response.request_id` as undefined — both silently drop the message.

If both `request_id` and `requestId` are present, snake_case wins.
Mutates the object in place.

**Lines**: 33  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `normalizeControlMessageKeys` | function | — |

---

### `conversationRecovery.ts`

**Lines**: 598  ·  **Exports**: 8  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeleportRemoteResponse` | type | — |
| `TurnInterruptionState` | type | — |
| `DeserializeResult` | type | — |
| `deserializeMessages` | function | — |
| `deserializeMessagesWithInterruptDetection` | function | — |
| `restoreSkillStateFromMessages` | function | — |
| `loadMessagesFromJsonlPath` | function | — |
| `loadConversationForResume` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileHistorySnapshot` | type |
| `TeleportRemoteResponse` | type |
| `TurnInterruptionState` | type |
| `DeserializeResult` | type |
| `InternalInterruptionState` | type |

---

### `cron.ts`

Minimal cron expression parsing and next-run calculation.

Supports the standard 5-field cron subset:
minute hour day-of-month month day-of-week

Field syntax: wildcard, N, step (star-slash-N), range (N-M), list (N,M,...).
No L, W, ?, or name aliases. All times are interpreted in the process's
local timezone — "0 9 * * *" means 9am wherever the CLI is running.

**Lines**: 309  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CronFields` | type | — |
| `parseCronExpression` | function | Parse a 5-field cron expression into expanded number arrays. |
| `computeNextCronRun` | function | — |
| `cronToHuman` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CronFields` | type |
| `FieldRange` | type |

---

### `cronJitterConfig.ts`

GrowthBook-backed cron jitter configuration.

Separated from cronScheduler.ts so the scheduler can be bundled in the
Agent SDK public build without pulling in analytics/growthbook.ts and
its large transitive dependency set (settings/hooks/config cycle).

Usage:
REPL (useScheduledTasks.ts): pass `getJitterConfig: getCronJitterConfig`
Daemon/SDK: omit getJitterConfig → DEFAULT_CRON_JITTER_CONFIG applies.

**Lines**: 76  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getCronJitterConfig` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CronJitterConfig` | type |

---

### `cronScheduler.ts`

Non-React scheduler core for .claude/scheduled_tasks.json.
Shared by REPL (via useScheduledTasks) and SDK/-p mode (print.ts).

Lifecycle: poll getScheduledTasksEnabled() until true (flag flips when
CronCreate runs or a skill on: trigger fires) → load tasks + watch the
file + start a 1s check timer → on fire, call onFire(prompt). stop()
tears everything down.

**Lines**: 566  ·  **Exports**: 4  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isRecurringTaskAged` | function | — |
| `CronScheduler` | type | — |
| `createCronScheduler` | function | — |
| `buildMissedTaskNotification` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `CronJitterConfig` | type |
| `CronTask` | type |
| `CronSchedulerOptions` | type |
| `CronScheduler` | type |

---

### `cronTasks.ts`

Scheduled prompts, stored in <project>/.claude/scheduled_tasks.json.

Tasks come in two flavors:
- One-shot (recurring: false/undefined) — fire once, then auto-delete.
- Recurring (recurring: true) — fire on schedule, reschedule from now,
persist until explicitly deleted via CronDelete or auto-expire after
a configurable limit (DEFAULT_CRON_JITTER_CONFIG.recurringMaxAgeMs).

File format:
{ "tasks": [{ id, cron, prompt, createdAt, recurring?, permanent? }] }

**Lines**: 459  ·  **Exports**: 15  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CronTask` | type | — |
| `getCronFilePath` | function | Path to the cron file. `dir` defaults to getProjectRoot() — pass it |
| `readCronTasks` | function | — |
| `hasCronTasksSync` | function | Sync check for whether the cron file has any valid tasks. Used by |
| `writeCronTasks` | function | Overwrite .claude/scheduled_tasks.json with the given tasks. Creates .claude/ if |
| `addCronTask` | function | — |
| `removeCronTasks` | function | — |
| `markCronTasksFired` | function | — |
| `listAllCronTasks` | function | — |
| `nextCronRunMs` | function | Next fire time in epoch ms for a cron string, strictly after `fromMs`. |
| `CronJitterConfig` | type | — |
| `DEFAULT_CRON_JITTER_CONFIG` | const | — |
| `jitteredNextCronRunMs` | function | — |
| `oneShotJitteredNextCronRunMs` | function | — |
| `findMissedTasks` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CronTask` | type |
| `CronFile` | type |
| `CronJitterConfig` | type |

---

### `cronTasksLock.ts`

Scheduler lease lock for .claude/scheduled_tasks.json.

When multiple Claude sessions run in the same project directory, only one
should drive the cron scheduler. The first session to acquire this lock
becomes the scheduler; others stay passive and periodically probe the lock.
If the owner dies (PID no longer running), a passive session takes over.

Pattern mirrors computerUseLock.ts: O_EXCL atomic create, PID liveness
probe, stale-lock recovery, cleanup-on-exit.

**Lines**: 196  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SchedulerLockOptions` | type | — |
| `tryAcquireSchedulerLock` | function | — |
| `releaseSchedulerLock` | function | Release the scheduler lock if the current session owns it. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SchedulerLock` | type |
| `SchedulerLockOptions` | type |

---

### `crossProjectResume.ts`

**Lines**: 76  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CrossProjectResumeResult` | type | — |
| `checkCrossProjectResume` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CrossProjectResumeResult` | type |

---

### `crypto.ts`

Indirection point for the package.json "browser" field. When bun builds
browser-sdk.js with --target browser, this file is swapped for
crypto.browser.ts — avoiding a ~500KB crypto-browserify polyfill that Bun
would otherwise inline for `import ... from 'crypto'`. Node/bun builds use
this file unchanged.

NOTE: `export { randomUUID } from 'crypto'` (re-export syntax) breaks under
bun-internal's bytecode compilation — the generated bytecode shows the
import but the binding doesn't link (`ReferenceError: randomUUID is not
defined`). The explicit import-then-export below produces a correct live
binding. See integration-tests-ant-native failure on PR #20957/#21178.

**Lines**: 14  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `randomUUID` | re-export | — |

---

### `Cursor.ts`

**Lines**: 1531  ·  **Exports**: 18  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `pushToKillRing` | function | — |
| `getLastKill` | function | — |
| `getKillRingItem` | function | — |
| `getKillRingSize` | function | — |
| `clearKillRing` | function | — |
| `resetKillAccumulation` | function | — |
| `recordYank` | function | — |
| `canYankPop` | function | — |
| `yankPop` | function | — |
| `updateYankLength` | function | — |
| `resetYankState` | function | — |
| `VIM_WORD_CHAR_REGEX` | const | — |
| `WHITESPACE_REGEX` | const | — |
| `isVimWordChar` | const | — |
| `isVimWhitespace` | const | — |
| `isVimPunctuation` | const | — |
| `Cursor` | class | — |
| `MeasuredText` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WrappedText` | type |
| `Position` | type |

---

### `cwd.ts`

**Lines**: 33  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `runWithCwdOverride` | function | — |
| `pwd` | function | Get the current working directory |
| `getCwd` | function | Get the current working directory or the original working directory if the current one is not availa |

---

### `debug.ts`

**Lines**: 269  ·  **Exports**: 13  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DebugLogLevel` | type | — |
| `getMinDebugLogLevel` | const | — |
| `isDebugMode` | const | — |
| `enableDebugLogging` | function | Enables debug logging mid-session (e.g. via /debug). Non-ants don't write |
| `getDebugFilter` | const | — |
| `isDebugToStdErr` | const | — |
| `getDebugFilePath` | const | — |
| `setHasFormattedOutput` | function | — |
| `getHasFormattedOutput` | function | — |
| `flushDebugLogs` | function | — |
| `logForDebugging` | function | — |
| `getDebugLogPath` | function | — |
| `logAntError` | function | Logs errors for Ants only, always visible in production. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DebugFilter` | type |
| `DebugLogLevel` | type |

---

### `debugFilter.ts`

**Lines**: 158  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DebugFilter` | type | — |
| `parseDebugFilter` | const | — |
| `extractDebugCategories` | function | — |
| `shouldShowDebugCategories` | function | — |
| `shouldShowDebugMessage` | function | Main function to check if a debug message should be shown |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DebugFilter` | type |

---

### `desktopDeepLink.ts`

**Lines**: 237  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DesktopInstallStatus` | type | — |
| `getDesktopInstallStatus` | function | Check Desktop install status including version compatibility. |
| `openCurrentSessionInDesktop` | function | Build and open a deep link to resume the current session in Claude Desktop. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DesktopInstallStatus` | type |

---

### `detectRepository.ts`

**Lines**: 179  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ParsedRepository` | type | — |
| `clearRepositoryCaches` | function | — |
| `detectCurrentRepository` | function | — |
| `detectCurrentRepositoryWithHost` | function | Like detectCurrentRepository, but also returns the host (e.g. "github.com" |
| `getCachedRepository` | function | — |
| `parseGitRemote` | function | — |
| `parseGitHubRepository` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParsedRepository` | type |

---

### `diagLogs.ts`

**Lines**: 95  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `logForDiagnosticsNoPII` | function | — |
| `withDiagnosticsTiming` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DiagnosticLogLevel` | type |
| `DiagnosticLogEntry` | type |

---

### `diff.ts`

**Lines**: 178  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CONTEXT_LINES` | const | — |
| `DIFF_TIMEOUT_MS` | const | — |
| `adjustHunkLineNumbers` | function | Shifts hunk line numbers by offset. Use when getPatchForDisplay received |
| `countLinesChanged` | function | — |
| `getPatchFromContents` | function | — |
| `getPatchForDisplay` | function | — |

---

### `directMemberMessage.ts`

**Lines**: 70  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseDirectMemberMessage` | function | Parse `@agent-name message` syntax for direct team member messaging. |
| `DirectMessageResult` | type | — |
| `sendDirectMemberMessage` | function | Send a direct message to a team member, bypassing the model. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DirectMessageResult` | type |
| `WriteToMailboxFn` | type |

---

### `displayTags.ts`

Matches any XML-like `<tag>…</tag>` block (lowercase tag names, optional
attributes, multi-line content). Used to strip system-injected wrapper tags
from display titles — IDE context, slash-command markers, hook output,
task notifications, channel messages, etc. A generic pattern avoids
maintaining an ever-growing allowlist that falls behind as new notification
types are added.

Only matches lowercase tag names (`[a-z][\w-]*`) so user prose mentioning
JSX/HTML components ("fix the <Button> layout", "<!DOCTYPE html>") passes
through — those start with uppercase or `!`. The non-greedy body with a
backreferenced closing tag keeps adjacent blocks separate; unpaired angle
brackets ("when x < y") don't match.

**Lines**: 52  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `stripDisplayTags` | function | — |
| `stripDisplayTagsAllowEmpty` | function | — |
| `stripIdeContextTags` | function | Strip only IDE-injected context tags (ide_opened_file, ide_selection). |

---

### `doctorContextWarnings.ts`

**Lines**: 266  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ContextWarning` | type | — |
| `ContextWarnings` | type | — |
| `checkContextWarnings` | function | Check all context warnings for the doctor command |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ContextWarning` | type |
| `ContextWarnings` | type |

---

### `doctorDiagnostic.ts`

**Lines**: 626  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `InstallationType` | type | — |
| `DiagnosticInfo` | type | — |
| `getCurrentInstallationType` | function | — |
| `getInvokedBinary` | function | — |
| `detectLinuxGlobPatternWarnings` | function | — |
| `getDoctorDiagnostic` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstallMethod` | type |
| `InstallationType` | type |
| `DiagnosticInfo` | type |

---

### `earlyInput.ts`

Early Input Capture

This module captures terminal input that is typed before the REPL is fully
initialized. Users often type `claude` and immediately start typing their
prompt, but those early keystrokes would otherwise be lost during startup.

Usage:
1. Call startCapturingEarlyInput() as early as possible in cli.tsx
2. When REPL is ready, call consumeEarlyInput() to get any buffered text
3. stopCapturingEarlyInput() is called automatically when input is consumed

**Lines**: 192  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startCapturingEarlyInput` | function | — |
| `stopCapturingEarlyInput` | function | Stop capturing early input. |
| `consumeEarlyInput` | function | Consume any early input that was captured. |
| `hasEarlyInput` | function | Check if there is any early input available without consuming it. |
| `seedEarlyInput` | function | Seed the early input buffer with text that will appear pre-filled |
| `isCapturingEarlyInput` | function | Check if early input capture is currently active. |

---

### `editor.ts`

**Lines**: 184  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `classifyGuiEditor` | function | — |
| `openFileInExternalEditor` | function | — |
| `getExternalEditor` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SpawnOptions` | type |
| `SpawnSyncOptions` | type |

---

### `effort.ts`

**Lines**: 330  ·  **Exports**: 20  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EFFORT_LEVELS` | const | — |
| `EffortValue` | type | — |
| `modelSupportsEffort` | function | — |
| `modelSupportsMaxEffort` | function | — |
| `isEffortLevel` | function | — |
| `parseEffortValue` | function | — |
| `toPersistableEffort` | function | — |
| `getInitialEffortSetting` | function | — |
| `resolvePickerEffortPersistence` | function | — |
| `getEffortEnvOverride` | function | — |
| `resolveAppliedEffort` | function | — |
| `getDisplayedEffortLevel` | function | Resolve the effort level to show the user. Wraps resolveAppliedEffort |
| `getEffortSuffix` | function | — |
| `isValidNumericEffort` | function | — |
| `convertEffortValueToLevel` | function | — |
| `getEffortLevelDescription` | function | — |
| `getEffortValueDescription` | function | — |
| `OpusDefaultEffortConfig` | type | — |
| `getOpusDefaultEffortConfig` | function | — |
| `getDefaultEffortForModel` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EffortValue` | type |
| `OpusDefaultEffortConfig` | type |

---

### `embeddedTools.ts`

**Lines**: 30  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `hasEmbeddedSearchTools` | function | — |
| `embeddedSearchToolsBinaryPath` | function | Path to the bun binary that contains the embedded search tools. |

---

### `env.ts`

**Lines**: 348  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getGlobalClaudeFile` | const | — |
| `JETBRAINS_IDES` | const | — |
| `detectDeploymentEnvironment` | const | Detects the deployment environment/platform based on environment variables |
| `env` | const | — |
| `getHostPlatformForAnalytics` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Platform` | type |

---

### `envDynamic.ts`

**Lines**: 152  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getTerminalWithJetBrainsDetectionAsync` | function | — |
| `getTerminalWithJetBrainsDetection` | function | — |
| `initJetBrainsDetection` | function | Initialize JetBrains IDE detection asynchronously. |
| `envDynamic` | const | — |

---

### `envUtils.ts`

**Lines**: 184  ·  **Exports**: 13  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getClaudeConfigHomeDir` | const | — |
| `getTeamsDir` | function | — |
| `hasNodeOption` | function | Check if NODE_OPTIONS contains a specific flag. |
| `isEnvTruthy` | function | — |
| `isEnvDefinedFalsy` | function | — |
| `isBareMode` | function | — |
| `parseEnvVars` | function | Parses an array of environment variable strings into a key-value object |
| `getAWSRegion` | function | Get the AWS region with fallback to default |
| `getDefaultVertexRegion` | function | Get the default Vertex AI region |
| `shouldMaintainProjectWorkingDir` | function | Check if bash commands should maintain project working directory (reset to original after each comma |
| `isRunningOnHomespace` | function | Check if running on Homespace (ant-internal cloud environment) |
| `isInProtectedNamespace` | function | — |
| `getVertexRegionForModel` | function | Get the Vertex AI region for a specific model. |

---

### `envValidation.ts`

**Lines**: 39  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EnvVarValidationResult` | type | — |
| `validateBoundedIntEnvVar` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvVarValidationResult` | type |

---

### `errorLogSink.ts`

Error log sink implementation

This module contains the heavy implementation for error logging and should be
initialized during app startup. It handles file-based error logging to disk.

Usage: Call initializeErrorLogSink() during app startup to attach the sink.

DESIGN: This module is separate from log.ts to avoid import cycles.
log.ts has NO heavy dependencies - events are queued until this sink is attached.

**Lines**: 236  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getErrorsPath` | function | Gets the path to the errors log file. |
| `getMCPLogsPath` | function | Gets the path to MCP logs for a server. |
| `_flushLogWritersForTesting` | function | Flush all buffered log writers. Used for testing. |
| `_clearLogWritersForTesting` | function | Clear all buffered log writers. Used for testing. |
| `initializeErrorLogSink` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `JsonlWriter` | type |

---

### `errors.ts`

**Lines**: 239  ·  **Exports**: 18  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ClaudeError` | class | — |
| `MalformedCommandError` | class | — |
| `AbortError` | class | — |
| `isAbortError` | function | — |
| `ConfigParseError` | class | Custom error class for configuration file parsing errors |
| `ShellError` | class | — |
| `TeleportOperationError` | class | — |
| `TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | class | — |
| `hasExactErrorMessage` | function | — |
| `toError` | function | Normalize an unknown value into an Error. |
| `errorMessage` | function | Extract a string message from an unknown error-like value. |
| `getErrnoCode` | function | Extract the errno code (e.g., 'ENOENT', 'EACCES') from a caught error. |
| `isENOENT` | function | True if the error is ENOENT (file or directory does not exist). |
| `getErrnoPath` | function | Extract the errno path (the filesystem path that triggered the error) |
| `shortErrorStack` | function | — |
| `isFsInaccessible` | function | — |
| `AxiosErrorKind` | type | — |
| `classifyAxiosError` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AxiosErrorKind` | type |

---

### `exampleCommands.ts`

**Lines**: 185  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `countAndSortItems` | function | Counts occurrences of items in an array and returns the top N items |
| `pickDiverseCoreFiles` | function | Picks up to `want` basenames from a frequency-sorted list of paths, |
| `getExampleCommandFromCache` | const | — |
| `refreshExampleCommands` | const | — |

---

### `execFileNoThrow.ts`

This file represents useful wrappers over node:child_process
These wrappers ease error handling and cross-platform compatbility
By using execa, Windows automatically gets shell escaping + BAT / CMD handling

**Lines**: 151  ·  **Exports**: 3  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `execFileNoThrow` | function | — |
| `execFileNoThrowWithCwd` | function | execFile, but always resolves (never throws) |
| `execSyncWithDefaults_DEPRECATED` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExecFileOptions` | type |
| `ExecFileWithCwdOptions` | type |
| `ExecaResultWithError` | type |

---

### `execFileNoThrowPortable.ts`

**Lines**: 90  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `execSyncWithDefaults_DEPRECATED` | function | @deprecated Use `execa` directly with `{ shell: true, reject: false }` for non-blocking execution. |
| `execSyncWithDefaults_DEPRECATED` | function | @deprecated Use `execa` directly with `{ shell: true, reject: false }` for non-blocking execution. |
| `execSyncWithDefaults_DEPRECATED` | function | @deprecated Use `execa` directly with `{ shell: true, reject: false }` for non-blocking execution. |
| `execSyncWithDefaults_DEPRECATED` | function | @deprecated Use `execa` directly with `{ shell: true, reject: false }` for non-blocking execution. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExecSyncOptions` | type |

---

### `execSyncWrapper.ts`

**Lines**: 39  ·  **Exports**: 5  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `execSync_DEPRECATED` | function | — |
| `execSync_DEPRECATED` | function | — |
| `execSync_DEPRECATED` | function | — |
| `execSync_DEPRECATED` | function | — |
| `execSync_DEPRECATED` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExecSyncOptions` | type |
| `ExecSyncOptionsWithBufferEncoding` | type |
| `ExecSyncOptionsWithStringEncoding` | type |

---

### `exportRenderer.tsx`

**Lines**: 98  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `streamRenderedMessages` | function | — |
| `renderMessagesToPlainText` | function | Renders messages to a plain text string suitable for export. |

---

### `extraUsage.ts`

**Lines**: 24  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isBilledAsExtraUsage` | function | — |

---

### `fastMode.ts`

**Lines**: 533  ·  **Exports**: 23  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isFastModeEnabled` | function | — |
| `isFastModeAvailable` | function | — |
| `getFastModeUnavailableReason` | function | — |
| `FAST_MODE_MODEL_DISPLAY` | const | — |
| `getFastModeModel` | function | — |
| `getInitialFastModeSetting` | function | — |
| `isFastModeSupportedByModel` | function | — |
| `FastModeRuntimeState` | type | — |
| `CooldownReason` | type | — |
| `onCooldownTriggered` | const | — |
| `onCooldownExpired` | const | — |
| `getFastModeRuntimeState` | function | — |
| `triggerFastModeCooldown` | function | — |
| `clearFastModeCooldown` | function | — |
| `handleFastModeRejectedByAPI` | function | Called when the API rejects a fast mode request (e.g., 400 "Fast mode is |
| `onFastModeOverageRejection` | const | — |
| `handleFastModeOverageRejection` | function | Called when a 429 indicates fast mode was rejected because extra usage |
| `isFastModeCooldown` | function | — |
| `getFastModeState` | function | — |
| `FastModeDisabledReason` | type | — |
| `onOrgFastModeChanged` | const | — |
| `resolveFastModeStatusFromCache` | function | Resolve orgStatus from the persisted cache without making any API calls. |
| `prefetchFastModeStatus` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ModelSetting` | type |
| `AuthType` | type |
| `FastModeRuntimeState` | type |
| `CooldownReason` | type |
| `FastModeDisabledReason` | type |
| `FastModeOrgStatus` | type |
| `FastModeResponse` | type |

---

### `file.ts`

**Lines**: 585  ·  **Exports**: 25  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `File` | type | — |
| `pathExists` | function | Check if a path exists asynchronously. |
| `MAX_OUTPUT_SIZE` | const | — |
| `readFileSafe` | function | — |
| `getFileModificationTime` | function | — |
| `getFileModificationTimeAsync` | function | — |
| `writeTextContent` | function | — |
| `detectFileEncoding` | function | — |
| `detectLineEndings` | function | — |
| `convertLeadingTabsToSpaces` | function | — |
| `getAbsoluteAndRelativePaths` | function | — |
| `getDisplayPath` | function | — |
| `findSimilarFile` | function | Find files with the same name but different extensions in the same directory |
| `FILE_NOT_FOUND_CWD_NOTE` | const | Marker included in file-not-found error messages that contain a cwd note. |
| `suggestPathUnderCwd` | function | — |
| `isCompactLinePrefixEnabled` | function | — |
| `addLineNumbers` | function | Adds cat -n style line numbers to the content. |
| `stripLineNumberPrefix` | function | Inverse of addLineNumbers — strips the `N→` or `N\t` prefix from a single |
| `isDirEmpty` | function | Checks if a directory is empty. |
| `readFileSyncCached` | function | Reads a file with caching to avoid redundant I/O operations. |
| `writeFileSyncAndFlush_DEPRECATED` | function | — |
| `getDesktopPath` | function | — |
| `isFileWithinReadSizeLimit` | function | — |
| `normalizePathForComparison` | function | Normalize a file path for comparison, handling platform differences. |
| `pathsEqual` | function | Compare two file paths for equality, handling Windows case-insensitivity. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LineEndingType` | type |
| `File` | type |

---

### `fileHistory.ts`

**Lines**: 1116  ·  **Exports**: 14  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FileHistoryBackup` | type | — |
| `FileHistorySnapshot` | type | — |
| `FileHistoryState` | type | — |
| `DiffStats` | type | — |
| `fileHistoryEnabled` | function | — |
| `fileHistoryTrackEdit` | function | — |
| `fileHistoryMakeSnapshot` | function | Adds a snapshot in the file history and backs up any modified tracked files. |
| `fileHistoryRewind` | function | Rewinds the file system to a previous snapshot. |
| `fileHistoryCanRestore` | function | — |
| `fileHistoryGetDiffStats` | function | Computes diff stats for a file snapshot by counting the number of files that would be changed |
| `fileHistoryHasAnyChanges` | function | — |
| `checkOriginFileChanged` | function | — |
| `fileHistoryRestoreStateFromLog` | function | Restores file history snapshot state for a given log option. |
| `copyFileHistoryForResume` | function | Copy file history snapshots for a given log option. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BackupFileName` | type |
| `FileHistoryBackup` | type |
| `FileHistorySnapshot` | type |
| `FileHistoryState` | type |
| `DiffStats` | type |

---

### `fileOperationAnalytics.ts`

**Lines**: 72  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `logFileOperation` | function | Logs file operation analytics to Statsig |

---

### `fileRead.ts`

Sync file-read path, extracted from file.ts.

file.ts sits in the settings SCC via log.ts → types/logs.ts → types/message.ts →
Tool.ts → commands.ts → … Anything that needs readFileSync from file.ts
pulls in the whole chain. This leaf imports only fsOperations and debug,
both of which terminate in Node builtins.

detectFileEncoding/detectLineEndings stay in file.ts — they call logError
(log.ts → SCC) on unexpected failures. The -ForResolvedPath/-ForString
helpers here are the pure parts; callers who need the logging wrappers
import from file.ts.

**Lines**: 103  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LineEndingType` | type | — |
| `detectEncodingForResolvedPath` | function | — |
| `detectLineEndingsForString` | function | — |
| `readFileSyncWithMetadata` | function | — |
| `readFileSync` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LineEndingType` | type |

---

### `fileReadCache.ts`

**Lines**: 97  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `fileReadCache` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CachedFileData` | type |

---

### `fileStateCache.ts`

**Lines**: 143  ·  **Exports**: 8  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FileState` | type | — |
| `READ_FILE_STATE_CACHE_SIZE` | const | — |
| `FileStateCache` | class | — |
| `createFileStateCacheWithSizeLimit` | function | — |
| `cacheToObject` | function | — |
| `cacheKeys` | function | — |
| `cloneFileStateCache` | function | — |
| `mergeFileStateCaches` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileState` | type |

---

### `findExecutable.ts`

**Lines**: 18  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `findExecutable` | function | — |

---

### `fingerprint.ts`

**Lines**: 77  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FINGERPRINT_SALT` | const | Hardcoded salt from backend validation. |
| `extractFirstMessageText` | function | — |
| `computeFingerprint` | function | — |
| `computeFingerprintFromMessages` | function | — |

---

### `forkedAgent.ts`

Helper for running forked agent query loops with usage tracking.

This utility ensures forked agents:
1. Share identical cache-critical params with the parent to guarantee prompt cache hits
2. Track full usage metrics across the entire query loop
3. Log metrics via the tengu_fork_agent_query event when complete
4. Isolate mutable state to prevent interference with the main agent loop

**Lines**: 690  ·  **Exports**: 13  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CacheSafeParams` | type | — |
| `saveCacheSafeParams` | function | — |
| `getLastCacheSafeParams` | function | — |
| `ForkedAgentParams` | type | — |
| `ForkedAgentResult` | type | Skip writing new prompt cache entries on the last message. For |
| `createCacheSafeParams` | function | — |
| `createGetAppStateWithAllowedTools` | function | Creates a modified getAppState that adds allowed tools to the permission context. |
| `PreparedForkedContext` | type | Result from preparing a forked command context. |
| `prepareForkedCommandContext` | function | Prepares the context for executing a forked command/skill. |
| `extractResultText` | function | Extracts result text from agent messages. |
| `SubagentContextOverrides` | type | — |
| `createSubagentContext` | function | — |
| `runForkedAgent` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ContentReplacementState` | type |
| `CacheSafeParams` | type |
| `ForkedAgentParams` | type |
| `ForkedAgentResult` | type |
| `PreparedForkedContext` | type |
| `SubagentContextOverrides` | type |

---

### `format.ts`

Pure display formatters — leaf-safe (no Ink). Width-aware truncation lives in ./truncate.ts.

**Lines**: 309  ·  **Exports**: 16  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatFileSize` | function | Formats a byte count to a human-readable string (KB, MB, GB). |
| `formatSecondsShort` | function | Formats milliseconds as seconds with 1 decimal place (e.g. `1234` → `"1.2s"`). |
| `formatDuration` | function | — |
| `formatNumber` | function | — |
| `formatTokens` | function | — |
| `formatRelativeTime` | function | — |
| `formatRelativeTimeAgo` | function | — |
| `formatLogMetadata` | function | Formats log metadata for display (time, size or message count, branch, tag, PR) |
| `formatResetTime` | function | — |
| `formatResetText` | function | — |
| `truncate` | re-export | — |
| `truncatePathMiddle` | re-export | — |
| `truncateStartToWidth` | re-export | — |
| `truncateToWidth` | re-export | — |
| `truncateToWidthNoEllipsis` | re-export | — |
| `wrapText` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RelativeTimeStyle` | type |
| `RelativeTimeOptions` | type |

---

### `formatBriefTimestamp.ts`

Format an ISO timestamp for the brief/chat message label line.

Display scales with age (like a messaging app):
  - same day:      "1:30 PM" or "13:30" (locale-dependent)
  - within 6 days: "Sunday, 4:15 PM" (locale-dependent)
  - older:         "Sunday, Feb 20, 4:30 PM" (locale-dependent)

Respects POSIX locale env vars (LC_ALL > LC_TIME > LANG) for time format
(12h/24h), weekday names, month names, and overall structure.
Bun/V8's `toLocaleString(undefined)` ignores these on macOS, so we
convert them to BCP 47 tags ourselves.

`now` is injectable for tests.

**Lines**: 82  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatBriefTimestamp` | function | — |

---

### `fpsTracker.ts`

**Lines**: 48  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FpsMetrics` | type | — |
| `FpsTracker` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FpsMetrics` | type |

---

### `frontmatterParser.ts`

Frontmatter parser for markdown files
Extracts and parses YAML frontmatter between --- delimiters

**Lines**: 371  ·  **Exports**: 10  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FrontmatterData` | type | — |
| `ParsedMarkdown` | type | — |
| `FRONTMATTER_REGEX` | const | — |
| `parseFrontmatter` | function | Parses markdown content to extract frontmatter and content |
| `splitPathInFrontmatter` | function | — |
| `parsePositiveIntFromFrontmatter` | function | — |
| `coerceDescriptionToString` | function | — |
| `parseBooleanFrontmatter` | function | Parse a boolean frontmatter value. |
| `FrontmatterShell` | type | Shell values accepted in `shell:` frontmatter for .md `!`-block execution. |
| `parseShellFrontmatter` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FrontmatterData` | type |
| `ParsedMarkdown` | type |
| `FrontmatterShell` | type |

---

### `fsOperations.ts`

**Lines**: 771  ·  **Exports**: 12  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FsOperations` | type | Simplified filesystem operations interface based on Node.js fs module. |
| `safeResolvePath` | function | — |
| `isDuplicatePath` | function | — |
| `resolveDeepestExistingAncestorSync` | function | — |
| `getPathsForPermissionCheck` | function | — |
| `NodeFsOperations` | const | — |
| `setFsImplementation` | function | Overrides the filesystem implementation. Note: This function does not |
| `getFsImplementation` | function | Gets the currently active filesystem implementation |
| `setOriginalFsImplementation` | function | Resets the filesystem implementation to the default Node.js implementation. |
| `ReadFileRangeResult` | type | — |
| `readFileRange` | function | Read up to `maxBytes` from a file starting at `offset`. |
| `tailFile` | function | Read the last `maxBytes` of a file. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FsOperations` | type |
| `ReadFileRangeResult` | type |

---

### `fullscreen.ts`

**Lines**: 203  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isTmuxControlMode` | function | — |
| `_resetTmuxControlModeProbeForTesting` | function | — |
| `isFullscreenEnvEnabled` | function | Runtime env-var check only. Ants default to on (CLAUDE_CODE_NO_FLICKER=0 |
| `isMouseTrackingEnabled` | function | — |
| `isMouseClicksDisabled` | function | — |
| `isFullscreenActive` | function | — |
| `maybeGetTmuxMouseHint` | function | — |
| `_resetForTesting` | function | Test-only: reset module-level once-per-session flags. |

---

### `generatedFiles.ts`

**Lines**: 137  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isGeneratedFile` | function | — |
| `filterGeneratedFiles` | function | — |

---

### `generators.ts`

**Lines**: 89  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `lastX` | function | — |
| `returnValue` | function | — |
| `toArray` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `QueuedGenerator` | type |

---

### `genericProcessUtils.ts`

**Lines**: 185  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isProcessRunning` | function | — |
| `getAncestorPidsAsync` | function | — |
| `getProcessCommand` | function | — |
| `getAncestorCommandsAsync` | function | — |
| `getChildPids` | function | Gets the child process IDs for a given process |

---

### `getWorktreePaths.ts`

**Lines**: 71  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getWorktreePaths` | function | — |

---

### `getWorktreePathsPortable.ts`

**Lines**: 28  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getWorktreePathsPortable` | function | — |

---

### `ghPrStatus.ts`

**Lines**: 107  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PrReviewState` | type | — |
| `PrStatus` | type | — |
| `deriveReviewState` | function | Derive review state from GitHub API values. |
| `fetchPrStatus` | function | Fetch PR status for the current branch using `gh pr view`. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PrReviewState` | type |
| `PrStatus` | type |

---

### `git.ts`

**Lines**: 927  ·  **Exports**: 28  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `findGitRoot` | const | — |
| `findCanonicalGitRoot` | const | — |
| `gitExe` | const | — |
| `getIsGit` | const | — |
| `getGitDir` | function | — |
| `isAtGitRoot` | function | — |
| `dirIsInGitRepo` | const | — |
| `getHead` | const | — |
| `getBranch` | const | — |
| `getDefaultBranch` | const | — |
| `getRemoteUrl` | const | — |
| `normalizeGitRemoteUrl` | function | — |
| `getRepoRemoteHash` | function | — |
| `getIsHeadOnRemote` | const | — |
| `hasUnpushedCommits` | const | — |
| `getIsClean` | const | — |
| `getChangedFiles` | const | — |
| `GitFileStatus` | type | — |
| `getFileStatus` | const | — |
| `getWorktreeCount` | const | — |
| `stashToCleanState` | const | — |
| `GitRepoState` | type | — |
| `getGitState` | function | — |
| `getGithubRepo` | function | — |
| `PreservedGitState` | type | Preserved git state for issue submission. |
| `findRemoteBase` | function | Find the best remote branch to use as a base. |
| `preserveGitStateForIssue` | function | — |
| `isCurrentDirectoryBareGitRepo` | function | eslint-disable custom-rules/no-sync-fs -- sync permission-eval check |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `GitFileStatus` | type |
| `GitRepoState` | type |
| `PreservedGitState` | type |

---

### `gitDiff.ts`

**Lines**: 533  ·  **Exports**: 11  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `GitDiffStats` | type | — |
| `PerFileStats` | type | — |
| `GitDiffResult` | type | — |
| `fetchGitDiff` | function | — |
| `fetchGitDiffHunks` | function | Fetch git diff hunks on-demand (for DiffDialog). |
| `NumstatResult` | type | — |
| `parseGitNumstat` | function | — |
| `parseGitDiff` | function | — |
| `parseShortstat` | function | — |
| `ToolUseDiff` | type | — |
| `fetchSingleFileGitDiff` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `GitDiffStats` | type |
| `PerFileStats` | type |
| `GitDiffResult` | type |
| `NumstatResult` | type |
| `ToolUseDiff` | type |

---

### `githubRepoPathMapping.ts`

**Lines**: 163  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `updateGithubRepoPathMapping` | function | — |
| `getKnownPathsForRepo` | function | Gets known local paths for a given GitHub repository. |
| `filterExistingPaths` | function | Filters paths to only those that exist on the filesystem. |
| `validateRepoAtPath` | function | — |
| `removePathFromRepo` | function | — |

---

### `gitSettings.ts`

Git-related behaviors that depend on user settings.

This lives outside git.ts because git.ts is in the vscode extension's
dep graph and must stay free of settings.ts, which transitively pulls
@opentelemetry/api + undici (forbidden in vscode). It's also a cycle:
settings.ts → git/gitignore.ts → git.ts, so git.ts → settings.ts loops.

If you're tempted to add `import settings` to git.ts — don't. Put it here.

**Lines**: 19  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `shouldIncludeGitInstructions` | function | — |

---

### `glob.ts`

**Lines**: 131  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `extractGlobBaseDirectory` | function | Extracts the static base directory from a glob pattern. |
| `glob` | function | — |

---

### `gracefulShutdown.ts`

**Lines**: 530  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setupGracefulShutdown` | const | Set up global signal handlers for graceful shutdown |
| `gracefulShutdownSync` | function | — |
| `isShuttingDown` | function | Check if graceful shutdown is in progress |
| `resetShutdownState` | function | Reset shutdown state - only for use in tests |
| `getPendingShutdownForTesting` | function | Returns the in-flight shutdown promise, if any. Only for use in tests |
| `gracefulShutdown` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `groupToolUses.ts`

**Lines**: 183  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MessageWithoutProgress` | type | — |
| `GroupingResult` | type | — |
| `applyGrouping` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MessageWithoutProgress` | type |
| `GroupingResult` | type |

---

### `handlePromptSubmit.ts`

**Lines**: 611  ·  **Exports**: 3  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PromptInputHelpers` | type | — |
| `HandlePromptSubmitParams` | type | — |
| `handlePromptSubmit` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PromptInputMode` | type |
| `QueuedCommand` | type |
| `BaseExecutionParams` | type |
| `ExecuteUserInputParams` | type |
| `PromptInputHelpers` | type |
| `HandlePromptSubmitParams` | type |

---

### `hash.ts`

djb2 string hash — fast non-cryptographic hash returning a signed 32-bit int.
Deterministic across runtimes (unlike Bun.hash which uses wyhash). Use as a
fallback when Bun.hash isn't available, or when you need on-disk-stable
output (e.g. cache directory names that must survive runtime upgrades).

**Lines**: 47  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `djb2Hash` | function | — |
| `hashContent` | function | Hash arbitrary content for change detection. Bun.hash is ~100x faster than |
| `hashPair` | function | — |

---

### `headlessProfiler.ts`

Headless mode profiling utility for measuring per-turn latency in -p (print) mode.

Tracks key timing phases per turn:
- Time to system message output (turn 0 only)
- Time to first query started
- Time to first API response (TTFT)

Uses Node.js built-in performance hooks API for standard timing measurement.
Sampled logging: 100% of ant users, 5% of external users.

Set CLAUDE_CODE_PROFILE_STARTUP=1 for detailed logging output.

**Lines**: 179  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `headlessProfilerStartTurn` | function | Start a new turn for profiling. Clears previous marks, increments turn number, |
| `headlessProfilerCheckpoint` | function | Record a checkpoint with the given name. |
| `logHeadlessProfilerTurn` | function | Log headless latency metrics for the current turn to Statsig. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `heapDumpService.ts`

Service for heap dump capture.
Used by the /heapdump command.

**Lines**: 304  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HeapDumpResult` | type | — |
| `MemoryDiagnostics` | type | Memory diagnostics captured alongside heap dump. |
| `captureMemoryDiagnostics` | function | Capture memory diagnostics. |
| `performHeapDump` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HeapSpaceInfo` | type |
| `HeapDumpResult` | type |
| `MemoryDiagnostics` | type |

---

### `heatmap.ts`

**Lines**: 199  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HeatmapOptions` | type | — |
| `generateHeatmap` | function | Generates a GitHub-style activity heatmap for the terminal |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HeatmapOptions` | type |
| `Percentiles` | type |

---

### `highlightMatch.tsx`

**Lines**: 28  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `highlightMatch` | function | Inverse-highlight every occurrence of `query` in `text` (case-insensitive). |

---

### `hooks.ts`

Hooks are user-defined shell commands that can be executed at various points
in Claude Code's lifecycle.

**Lines**: 5023  ·  **Exports**: 38  ·  **Types**: 21

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSessionEndHookTimeoutMs` | function | — |
| `shouldSkipHookDueToTrust` | function | — |
| `createBaseHookInput` | function | Creates the base hook input that's common to all hook types |
| `HookBlockingError` | interface | — |
| `ElicitationResponse` | type | Re-export ElicitResult from MCP SDK as ElicitationResponse for backward compat. |
| `HookResult` | interface | Re-export ElicitResult from MCP SDK as ElicitationResponse for backward compat. |
| `AggregatedHookResult` | type | — |
| `getMatchingHooks` | function | — |
| `getPreToolHookBlockingMessage` | function | — |
| `getStopHookMessage` | function | Format a list of blocking errors from a Stop hook's configured commands. |
| `getTeammateIdleHookMessage` | function | Format a blocking error from a TeammateIdle hook. |
| `getTaskCreatedHookMessage` | function | Format a blocking error from a TaskCreated hook. |
| `getTaskCompletedHookMessage` | function | Format a blocking error from a TaskCompleted hook. |
| `getUserPromptSubmitHookBlockingMessage` | function | Format a list of blocking errors from a UserPromptSubmit hook's configured commands. |
| `HookOutsideReplResult` | type | — |
| `hasBlockingResult` | function | — |
| `executeNotificationHooks` | function | — |
| `executeStopFailureHooks` | function | — |
| `executePreCompactHooks` | function | — |
| `executePostCompactHooks` | function | — |
| `executeSessionEndHooks` | function | — |
| `ConfigChangeSource` | type | — |
| `executeConfigChangeHooks` | function | — |
| `executeCwdChangedHooks` | function | — |
| `executeFileChangedHooks` | function | — |
| `InstructionsLoadReason` | type | — |
| `InstructionsMemoryType` | type | — |
| `hasInstructionsLoadedHook` | function | — |
| `executeInstructionsLoadedHooks` | function | — |
| `ElicitationHookResult` | type | Result of an elicitation hook execution (non-REPL path). |
| `ElicitationResultHookResult` | type | Result of an elicitation-result hook execution (non-REPL path). |
| `executeElicitationHooks` | function | — |
| `executeElicitationResultHooks` | function | — |
| `executeStatusLineCommand` | function | — |
| `executeFileSuggestionCommand` | function | — |
| `hasWorktreeCreateHook` | function | — |
| `executeWorktreeCreateHook` | function | — |
| `executeWorktreeRemoveHook` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `HookCallback` | type |
| `HookCallbackMatcher` | type |
| `PromptRequest` | type |
| `PromptResponse` | type |
| `PermissionRequestResult` | type |
| `SessionDerivedHookMatcher` | type |
| `FunctionHook` | type |
| `HookBlockingError` | interface |
| `ElicitationResponse` | type |
| `HookResult` | interface |
| `AggregatedHookResult` | type |
| `IfConditionMatcher` | type |
| `FunctionHookMatcher` | type |
| `MatchedHook` | type |
| `HookOutsideReplResult` | type |
| `ConfigChangeSource` | type |
| `InstructionsLoadReason` | type |
| `InstructionsMemoryType` | type |
| `ElicitationHookResult` | type |
| `ElicitationResultHookResult` | type |

---

### `horizontalScroll.ts`

**Lines**: 138  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HorizontalScrollWindow` | type | — |
| `calculateHorizontalScrollWindow` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HorizontalScrollWindow` | type |

---

### `http.ts`

HTTP utility constants and helpers

**Lines**: 137  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getUserAgent` | function | — |
| `getMCPUserAgent` | function | — |
| `getWebFetchUserAgent` | function | — |
| `AuthHeaders` | type | — |
| `getAuthHeaders` | function | Get authentication headers for API requests |
| `withOAuth401Retry` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AuthHeaders` | type |

---

### `hyperlink.ts`

**Lines**: 40  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OSC8_START` | const | — |
| `OSC8_END` | const | — |
| `createHyperlink` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HyperlinkOptions` | type |

---

### `ide.ts`

**Lines**: 1495  ·  **Exports**: 31  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DetectedIDEInfo` | type | — |
| `IdeType` | type | — |
| `isVSCodeIde` | function | — |
| `isJetBrainsIde` | function | — |
| `isSupportedVSCodeTerminal` | const | — |
| `isSupportedJetBrainsTerminal` | const | — |
| `isSupportedTerminal` | const | — |
| `getTerminalIdeType` | function | — |
| `getSortedIdeLockfiles` | function | Gets sorted IDE lockfiles from ~/.claude/ide directory |
| `getIdeLockfilesPaths` | function | — |
| `cleanupStaleIdeLockfiles` | function | Cleans up stale IDE lockfiles |
| `IDEExtensionInstallationStatus` | interface | — |
| `maybeInstallIDEExtension` | function | — |
| `findAvailableIDE` | function | — |
| `detectIDEs` | function | Detects IDEs that have a running extension/plugin. |
| `maybeNotifyIDEConnected` | function | — |
| `hasAccessToIDEExtensionDiffFeature` | function | — |
| `isIDEExtensionInstalled` | function | — |
| `isCursorInstalled` | function | — |
| `isWindsurfInstalled` | function | — |
| `isVSCodeInstalled` | function | — |
| `detectRunningIDEs` | function | Detects running IDEs and returns an array of IdeType for those that are running. |
| `detectRunningIDEsCached` | function | Returns cached IDE detection results, or performs detection if cache is empty. |
| `resetDetectRunningIDEs` | function | Resets the cache for detectRunningIDEsCached. |
| `getConnectedIdeName` | function | — |
| `getIdeClientName` | function | — |
| `toIDEDisplayName` | function | — |
| `getConnectedIdeClient` | function | Gets the connected IDE client from a list of MCP clients |
| `closeOpenDiffs` | function | Notifies the IDE that a new prompt has been submitted. |
| `initializeIdeIntegration` | function | — |
| `callIdeRpc` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LockfileJsonContent` | type |
| `IdeLockfileInfo` | type |
| `DetectedIDEInfo` | type |
| `IdeType` | type |
| `IdeConfig` | type |
| `IDEExtensionInstallationStatus` | interface |

---

### `idePathConversion.ts`

Path conversion utilities for IDE communication
Handles conversions between Claude's environment and the IDE's environment

**Lines**: 91  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `IDEPathConverter` | interface | — |
| `WindowsToWSLConverter` | class | Converter for Windows IDE + WSL Claude scenario |
| `checkWSLDistroMatch` | function | Check if distro names match for WSL UNC paths |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `IDEPathConverter` | interface |

---

### `idleTimeout.ts`

**Lines**: 54  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createIdleTimeoutManager` | function | — |

---

### `imagePaste.ts`

**Lines**: 417  ·  **Exports**: 9  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PASTE_THRESHOLD` | const | — |
| `ImageWithDimensions` | type | — |
| `hasImageInClipboard` | function | Check if clipboard contains an image without retrieving it. |
| `getImageFromClipboard` | function | — |
| `getImagePathFromClipboard` | function | — |
| `IMAGE_EXTENSION_REGEX` | const | — |
| `isImageFilePath` | function | Check if a given text represents an image file path |
| `asImageFilePath` | function | Clean and normalize a text string that might be an image file path |
| `tryReadImageFromPath` | function | Try to find and read an image file, falling back to clipboard search |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ImageDimensions` | type |
| `SupportedPlatform` | type |
| `ImageWithDimensions` | type |

---

### `imageResizer.ts`

**Lines**: 881  ·  **Exports**: 12  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ImageResizeError` | class | Error thrown when image resizing fails and the image exceeds the API limit. |
| `ImageDimensions` | type | — |
| `ResizeResult` | interface | — |
| `maybeResizeAndDownsampleImageBuffer` | function | Extracted from FileReadTool's readImage function |
| `ImageBlockWithDimensions` | interface | — |
| `maybeResizeAndDownsampleImageBlock` | function | Resizes an image content block if needed |
| `compressImageBuffer` | function | — |
| `compressImageBufferWithTokenLimit` | function | Compresses an image buffer to fit within a token limit. |
| `compressImageBlock` | function | Compresses an image block to fit within a maximum byte size. |
| `detectImageFormatFromBuffer` | function | Detect image format from a buffer using magic bytes |
| `detectImageFormatFromBase64` | function | Detect image format from base64 data using magic bytes |
| `createImageMetadataText` | function | Creates a text description of image metadata including dimensions and source path. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SharpFunction` | type |
| `SharpInstance` | type |
| `ImageMediaType` | type |
| `ImageDimensions` | type |
| `ResizeResult` | interface |
| `ImageCompressionContext` | interface |
| `CompressedImageResult` | interface |
| `ImageBlockWithDimensions` | interface |

---

### `imageStore.ts`

**Lines**: 168  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `cacheImagePath` | function | Cache the image path immediately (fast, no file I/O). |
| `storeImage` | function | Store an image from pastedContents to disk. |
| `storeImages` | function | Store all images from pastedContents to disk. |
| `getStoredImagePath` | function | Get the file path for a stored image by ID. |
| `clearStoredImagePaths` | function | Clear the in-memory cache of stored image paths. |
| `cleanupOldImageCaches` | function | Clean up old image cache directories from previous sessions. |

---

### `imageValidation.ts`

**Lines**: 105  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OversizedImage` | type | Information about an oversized image. |
| `ImageSizeError` | class | Error thrown when one or more images exceed the API size limit. |
| `validateImagesForAPI` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OversizedImage` | type |

---

### `immediateCommand.ts`

**Lines**: 16  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `shouldInferenceConfigCommandBeImmediate` | function | — |

---

### `ink.ts`

**Lines**: 27  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `toInkColor` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentColorName` | type |

---

### `inProcessTeammateHelpers.ts`

In-Process Teammate Helpers

Helper functions for in-process teammate integration.
Provides utilities to:
- Find task ID by agent name
- Handle plan approval responses
- Update awaitingPlanApproval state
- Detect permission-related messages

**Lines**: 103  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `findInProcessTeammateTaskId` | function | — |
| `setAwaitingPlanApproval` | function | — |
| `handlePlanApprovalResponse` | function | — |
| `isPermissionRelatedResponse` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InProcessTeammateTaskState` | type |
| `PlanApprovalResponseMessage` | type |
| `SetAppState` | type |

---

### `intl.ts`

Shared Intl object instances with lazy initialization.

Intl constructors are expensive (~0.05-0.1ms each), so we cache instances
for reuse across the codebase instead of creating new ones each time.
Lazy initialization ensures we only pay the cost when actually needed.
Segmenters for Unicode text processing (lazily initialized)

**Lines**: 95  ·  **Exports**: 7  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getGraphemeSegmenter` | function | — |
| `firstGrapheme` | function | Extract the first grapheme cluster from a string. |
| `lastGrapheme` | function | Extract the last grapheme cluster from a string. |
| `getWordSegmenter` | function | — |
| `getRelativeTimeFormat` | function | — |
| `getTimeZone` | function | — |
| `getSystemLocaleLanguage` | function | — |

---

### `iTermBackup.ts`

**Lines**: 74  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `markITerm2SetupComplete` | function | — |
| `checkAndRestoreITerm2Backup` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RestoreResult` | type |

---

### `jetbrains.ts`

**Lines**: 192  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isJetBrainsPluginInstalled` | function | — |
| `isJetBrainsPluginInstalledCached` | function | — |
| `isJetBrainsPluginInstalledCachedSync` | function | Returns the cached result of isJetBrainsPluginInstalled synchronously. |

---

### `json.ts`

**Lines**: 278  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `safeParseJSON` | const | — |
| `safeParseJSONC` | function | Safely parse JSON with comments (jsonc). |
| `parseJSONL` | function | Parses JSONL data from a string or Buffer, skipping malformed lines. |
| `readJSONLFile` | function | — |
| `addItemToJSONCArray` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CachedParse` | type |
| `BunJSONLParseChunk` | type |

---

### `jsonRead.ts`

Leaf stripBOM — extracted from json.ts to break settings → json → log →
types/logs → … → settings. json.ts imports this for its memoized+logging
safeParseJSON; leaf callers that can't import json.ts use stripBOM +
jsonParse inline (syncCacheState does this).

UTF-8 BOM (U+FEFF): PowerShell 5.x writes UTF-8 with BOM by default
(Out-File, Set-Content). We can't control user environments, so strip on
read. Without this, JSON.parse fails with "Unexpected token".

**Lines**: 17  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `stripBOM` | function | — |

---

### `keyboardShortcuts.ts`

Special characters that macOS Option+key produces, mapped to their
keybinding equivalents. Used to detect Option+key shortcuts on macOS
terminals that don't have "Option as Meta" enabled.

**Lines**: 15  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MACOS_OPTION_SPECIAL_CHARS` | const | — |
| `isMacosOptionChar` | function | — |

---

### `lazySchema.ts`

Returns a memoized factory function that constructs the value on first call.
Used to defer Zod schema construction from module init time to first access.

**Lines**: 9  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `lazySchema` | function | Returns a memoized factory function that constructs the value on first call. |

---

### `listSessionsImpl.ts`

Standalone implementation of listSessions for the Agent SDK.

Dependencies are kept minimal and portable — no bootstrap/state.ts,
no analytics, no bun:bundle, no module-scope mutable state. This module
can be imported safely from the SDK entrypoint without triggering CLI
initialization or pulling in expensive dependency chains.

**Lines**: 455  ·  **Exports**: 5  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SessionInfo` | type | Session metadata returned by listSessions. |
| `ListSessionsOptions` | type | Epoch ms — from first entry's ISO timestamp. Undefined if unparseable. |
| `parseSessionInfoFromLite` | function | — |
| `listCandidates` | function | Lists candidate session files in a directory via readdir, optionally |
| `listSessionsImpl` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionInfo` | type |
| `ListSessionsOptions` | type |
| `Candidate` | type |

---

### `localInstaller.ts`

Utilities for handling local installation

**Lines**: 163  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getLocalClaudePath` | function | — |
| `isRunningFromLocalInstallation` | function | Check if we're running from our managed local installation |
| `ensureLocalPackageEnvironment` | function | Ensure the local package environment is set up |
| `installOrUpdateClaudePackage` | function | Install or update Claude CLI package in the local directory |
| `localInstallationExists` | function | Check if local installation exists. |
| `getShellType` | function | Get shell type to determine appropriate path setup |

---

### `lockfile.ts`

Lazy accessor for proper-lockfile.

proper-lockfile depends on graceful-fs, which monkey-patches every fs
method on first require (~8ms). Static imports of proper-lockfile pull this
cost into the startup path even when no locking happens (e.g. `--help`).

Import this module instead of `proper-lockfile` directly. The underlying
package is only loaded the first time a lock function is actually called.

**Lines**: 44  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `lock` | function | — |
| `lockSync` | function | — |
| `unlock` | function | — |
| `check` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Lockfile` | type |

---

### `log.ts`

**Lines**: 363  ·  **Exports**: 12  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getLogDisplayTitle` | function | — |
| `dateToFilename` | function | — |
| `ErrorLogSink` | type | Sink interface for the error logging backend |
| `attachErrorLogSink` | function | — |
| `logError` | function | — |
| `getInMemoryErrors` | function | — |
| `loadErrorLogs` | function | Loads the list of error logs |
| `getErrorLogByIndex` | function | Gets an error log by its index |
| `logMCPError` | function | — |
| `logMCPDebug` | function | — |
| `captureAPIRequest` | function | Captures the last API request for inclusion in bug reports. |
| `_resetErrorLogForTesting` | function | Reset error log state for testing purposes only. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LogOption` | type |
| `SerializedMessage` | type |
| `ErrorLogSink` | type |
| `QueuedErrorEvent` | type |

---

### `logoV2Utils.ts`

**Lines**: 351  ·  **Exports**: 13  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LayoutMode` | type | — |
| `LayoutDimensions` | type | — |
| `getLayoutMode` | function | Determines the layout mode based on terminal width |
| `calculateLayoutDimensions` | function | Calculates layout dimensions for the LogoV2 component |
| `calculateOptimalLeftWidth` | function | Calculates optimal left panel width based on content |
| `formatWelcomeMessage` | function | Formats the welcome message based on username |
| `truncatePath` | function | Truncates a path in the middle if it's too long. |
| `getRecentActivity` | function | Preloads recent conversations for display in Logo v2 |
| `getRecentActivitySync` | function | Gets cached activity synchronously |
| `formatReleaseNoteForDisplay` | function | Formats release notes for display, with smart truncation |
| `getLogoDisplayData` | function | Gets the common logo display data used by both LogoV2 and CondensedLogo |
| `formatModelAndBilling` | function | Determines how to display model and billing information based on available width |
| `getRecentReleaseNotesSync` | function | Gets recent release notes for Logo v2 display |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LayoutMode` | type |
| `LayoutDimensions` | type |

---

### `mailbox.ts`

**Lines**: 74  ·  **Exports**: 3  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MessageSource` | type | — |
| `Message` | type | — |
| `Mailbox` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MessageSource` | type |
| `Message` | type |
| `Waiter` | type |

---

### `managedEnv.ts`

**Lines**: 200  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `applySafeConfigEnvironmentVariables` | function | — |
| `applyConfigEnvironmentVariables` | function | — |

---

### `managedEnvConstants.ts`

Environment variables that control inference routing: which provider to use,
which endpoint to hit, and which model IDs to send.

When CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST is truthy in the spawn env, these
are stripped from settings-sourced env so the host's routing config isn't
overridden by a user's ~/.claude/settings.json — e.g. a Bedrock setup for
terminal CLI that would break a host that only supports first-party auth.

@[MODEL LAUNCH]: New models usually don't need changes here —
VERTEX_REGION_CLAUDE_* is prefix-matched. New providers or new routing
config vars (endpoint, project, region, auth) do.

**Lines**: 192  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isProviderManagedEnvVar` | function | — |
| `DANGEROUS_SHELL_SETTINGS` | const | Dangerous shell settings that can execute arbitrary shell code |
| `SAFE_ENV_VARS` | const | — |

---

### `markdown.ts`

**Lines**: 382  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `configureMarked` | function | — |
| `applyMarkdown` | function | — |
| `formatToken` | function | — |
| `padAligned` | function | Pad `content` to `targetWidth` according to alignment. `displayWidth` is the |

---

### `markdownConfigLoader.ts`

**Lines**: 601  ·  **Exports**: 8  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CLAUDE_CONFIG_DIRECTORIES` | const | — |
| `ClaudeConfigDirectory` | type | — |
| `MarkdownFile` | type | — |
| `extractDescriptionFromMarkdown` | function | Extracts a description from markdown content |
| `parseAgentToolsFromFrontmatter` | function | Parse tools from agent frontmatter |
| `parseSlashCommandToolsFromFrontmatter` | function | Parse allowed-tools from slash command frontmatter |
| `getProjectDirsUpToHome` | function | — |
| `loadMarkdownFilesForSubdir` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `SettingSource` | type |
| `ClaudeConfigDirectory` | type |
| `MarkdownFile` | type |

---

### `mcpInstructionsDelta.ts`

**Lines**: 131  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `McpInstructionsDelta` | type | — |
| `ClientSideInstruction` | type | — |
| `isMcpInstructionsDeltaEnabled` | function | — |
| `getMcpInstructionsDelta` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `McpInstructionsDelta` | type |
| `ClientSideInstruction` | type |

---

### `mcpOutputStorage.ts`

**Lines**: 190  ·  **Exports**: 7  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getFormatDescription` | function | Generates a format description string based on the MCP result type and schema. |
| `getLargeOutputInstructions` | function | — |
| `extensionForMimeType` | function | Map a mime type to a file extension. Conservative: known types get their |
| `isBinaryContentType` | function | Heuristic for whether a content-type header indicates binary content that |
| `PersistBinaryResult` | type | — |
| `persistBinaryContent` | function | — |
| `getBinaryBlobSavedMessage` | function | Build a short message telling Claude where binary content was saved. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `PersistBinaryResult` | type |

---

### `mcpValidation.ts`

**Lines**: 209  ·  **Exports**: 8  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MCP_TOKEN_COUNT_THRESHOLD_FACTOR` | const | — |
| `IMAGE_TOKEN_ESTIMATE` | const | — |
| `getMaxMcpOutputTokens` | function | — |
| `MCPToolResult` | type | — |
| `getContentSizeEstimate` | function | — |
| `mcpContentNeedsTruncation` | function | — |
| `truncateMcpContent` | function | — |
| `truncateMcpContentIfNeeded` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MCPToolResult` | type |

---

### `mcpWebSocketTransport.ts`

**Lines**: 201  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `WebSocketTransport` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `JSONRPCMessage` | type |
| `WebSocketLike` | type |

---

### `memoize.ts`

**Lines**: 270  ·  **Exports**: 3  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `memoizeWithTTL` | function | — |
| `memoizeWithTTLAsync` | function | — |
| `memoizeWithLRU` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CacheEntry` | type |
| `MemoizedFunction` | type |
| `LRUMemoizedFunction` | type |

---

### `memoryFileDetection.ts`

**Lines**: 290  ·  **Exports**: 9  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `detectSessionFileType` | function | Detects if a file path is a session-related file under ~/.claude. |
| `detectSessionPatternType` | function | Checks if a glob/pattern string indicates session file access intent. |
| `isAutoMemFile` | function | Check if a file path is within the memdir directory. |
| `MemoryScope` | type | — |
| `memoryScopeForPath` | function | — |
| `isAutoManagedMemoryFile` | function | — |
| `isMemoryDirectory` | function | — |
| `isShellCommandTargetingMemory` | function | — |
| `isAutoManagedMemoryPattern` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MemoryScope` | type |

---

### `messagePredicates.ts`

**Lines**: 9  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isHumanTurn` | function | — |

---

### `messageQueueManager.ts`

**Lines**: 548  ·  **Exports**: 32  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SetAppState` | type | — |
| `subscribeToCommandQueue` | const | Subscribe to command queue changes. |
| `getCommandQueueSnapshot` | function | Get current snapshot of the command queue. |
| `getCommandQueue` | function | Get a mutable copy of the current queue. |
| `getCommandQueueLength` | function | Get the current queue length without copying. |
| `hasCommandsInQueue` | function | Check if there are commands in the queue. |
| `recheckCommandQueue` | function | Trigger a re-check by notifying subscribers. |
| `enqueue` | function | Add a command to the queue. |
| `enqueuePendingNotification` | function | Add a task notification to the queue. |
| `dequeue` | function | — |
| `dequeueAll` | function | Remove and return all commands from the queue. |
| `peek` | function | Return the highest-priority command without removing it, or undefined if empty. |
| `dequeueAllMatching` | function | Remove and return all commands matching a predicate, preserving priority order. |
| `remove` | function | Remove specific commands from the queue by reference identity. |
| `removeByFilter` | function | Remove commands matching a predicate. |
| `clearCommandQueue` | function | Clear all commands from the queue. |
| `resetCommandQueue` | function | Clear all commands and reset snapshot. |
| `isPromptInputModeEditable` | function | — |
| `isQueuedCommandEditable` | function | — |
| `isQueuedCommandVisible` | function | Whether this queued command should render in the queue preview under the |
| `PopAllEditableResult` | type | — |
| `popAllEditable` | function | — |
| `subscribeToPendingNotifications` | const | @deprecated Use subscribeToCommandQueue |
| `getPendingNotificationsSnapshot` | function | @deprecated Use getCommandQueueSnapshot |
| `hasPendingNotifications` | const | @deprecated Use hasCommandsInQueue |
| `getPendingNotificationsCount` | const | @deprecated Use getCommandQueueLength |
| `recheckPendingNotifications` | const | @deprecated Use recheckCommandQueue |
| `dequeuePendingNotification` | function | @deprecated Use dequeue |
| `resetPendingNotifications` | const | @deprecated Use resetCommandQueue |
| `clearPendingNotifications` | const | @deprecated Use clearCommandQueue |
| `getCommandsByMaxPriority` | function | — |
| `isSlashCommand` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SetAppState` | type |
| `PopAllEditableResult` | type |

---

### `messages.ts`

**Lines**: 5513  ·  **Exports**: 114  ·  **Types**: 15

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `withMemoryCorrectionHint` | function | Appends a memory correction hint to a rejection/cancellation message |
| `deriveShortMessageId` | function | Derive a short stable message ID (6-char base36 string) from a UUID. |
| `INTERRUPT_MESSAGE` | const | — |
| `INTERRUPT_MESSAGE_FOR_TOOL_USE` | const | — |
| `CANCEL_MESSAGE` | const | — |
| `REJECT_MESSAGE` | const | — |
| `REJECT_MESSAGE_WITH_REASON_PREFIX` | const | — |
| `SUBAGENT_REJECT_MESSAGE` | const | — |
| `SUBAGENT_REJECT_MESSAGE_WITH_REASON_PREFIX` | const | — |
| `PLAN_REJECTION_PREFIX` | const | — |
| `DENIAL_WORKAROUND_GUIDANCE` | const | Shared guidance for permission denials, instructing the model on appropriate workarounds. |
| `AUTO_REJECT_MESSAGE` | function | — |
| `DONT_ASK_REJECT_MESSAGE` | function | — |
| `NO_RESPONSE_REQUESTED` | const | — |
| `SYNTHETIC_TOOL_RESULT_PLACEHOLDER` | const | — |
| `isClassifierDenial` | function | Check if a tool result message is a classifier denial. |
| `buildYoloRejectionMessage` | function | — |
| `buildClassifierUnavailableMessage` | function | Build a message for when the auto mode classifier is temporarily unavailable. |
| `SYNTHETIC_MODEL` | const | — |
| `SYNTHETIC_MESSAGES` | const | — |
| `isSyntheticMessage` | function | — |
| `getLastAssistantMessage` | function | — |
| `hasToolCallsInLastAssistantTurn` | function | — |
| `createAssistantMessage` | function | — |
| `createAssistantAPIErrorMessage` | function | — |
| `createUserMessage` | function | — |
| `prepareUserContent` | function | — |
| `createUserInterruptionMessage` | function | — |
| `createSyntheticUserCaveatMessage` | function | Creates a new synthetic user caveat message for local commands (eg. bash, slash). |
| `formatCommandInputTags` | function | Formats the command-input breadcrumb the model sees when a slash command runs. |
| `createModelSwitchBreadcrumbs` | function | Builds the breadcrumb trail the SDK set_model control handler injects |
| `createProgressMessage` | function | — |
| `createToolResultStopMessage` | function | — |
| `extractTag` | function | — |
| `isNotEmptyMessage` | function | — |
| `deriveUUID` | function | — |
| `normalizeMessages` | function | — |
| `normalizeMessages` | function | — |
| `normalizeMessages` | function | — |
| `normalizeMessages` | function | — |
| `normalizeMessages` | function | — |
| `isToolUseRequestMessage` | function | — |
| `isToolUseResultMessage` | function | — |
| `reorderMessagesInUI` | function | — |
| `hasUnresolvedHooks` | function | — |
| `getToolResultIDs` | function | — |
| `getSiblingToolUseIDs` | function | — |
| `MessageLookups` | type | — |
| `buildMessageLookups` | function | — |
| `EMPTY_LOOKUPS` | const | Empty lookups for static rendering contexts that don't need real lookups. |
| `EMPTY_STRING_SET` | const | — |
| `buildSubagentLookups` | function | — |
| `getSiblingToolUseIDsFromLookup` | function | Get sibling tool use IDs using pre-computed lookup. O(1). |
| `getProgressMessagesFromLookup` | function | Get progress messages for a message using pre-computed lookup. O(1). |
| `hasUnresolvedHooksFromLookup` | function | Check for unresolved hooks using pre-computed lookup. O(1). |
| `getToolUseIDs` | function | — |
| `reorderAttachmentsForAPI` | function | Reorders messages so that attachments bubble up until they hit either: |
| `isSystemLocalCommandMessage` | function | — |
| `stripToolReferenceBlocksFromUserMessage` | function | Strips tool_reference blocks from tool_result content in a user message. |
| `stripCallerFieldFromAssistantMessage` | function | — |
| `normalizeMessagesForAPI` | function | — |
| `mergeUserMessagesAndToolResults` | function | — |
| `mergeAssistantMessages` | function | — |
| `mergeUserMessages` | function | — |
| `mergeUserContentBlocks` | function | — |
| `normalizeContentFromAPI` | function | — |
| `isEmptyMessageText` | function | — |
| `stripPromptXMLTags` | function | — |
| `getToolUseID` | function | — |
| `filterUnresolvedToolUses` | function | — |
| `getAssistantMessageText` | function | — |
| `getUserMessageText` | function | — |
| `textForResubmit` | function | — |
| `extractTextContent` | function | Extract text from an array of content blocks, joining text blocks with the |
| `getContentText` | function | — |
| `StreamingToolUse` | type | — |
| `StreamingThinking` | type | — |
| `handleMessageFromStream` | function | Handles messages from a stream, updating response length for deltas and appending completed messages |
| `wrapInSystemReminder` | function | — |
| `wrapMessagesInSystemReminder` | function | — |
| `PLAN_PHASE4_CONTROL` | const | — |
| `normalizeAttachmentForAPI` | function | — |
| `createSystemMessage` | function | — |
| `createPermissionRetryMessage` | function | — |
| `createBridgeStatusMessage` | function | — |
| `createScheduledTaskFireMessage` | function | — |
| `createStopHookSummaryMessage` | function | — |
| `createTurnDurationMessage` | function | — |
| `createAwaySummaryMessage` | function | — |
| `createMemorySavedMessage` | function | — |
| `createAgentsKilledMessage` | function | — |
| `createApiMetricsMessage` | function | — |
| `createCommandInputMessage` | function | — |
| `createCompactBoundaryMessage` | function | — |
| `createMicrocompactBoundaryMessage` | function | — |
| `createSystemAPIErrorMessage` | function | — |
| `isCompactBoundaryMessage` | function | Checks if a message is a compact boundary marker |
| `findLastCompactBoundaryIndex` | function | Finds the index of the last compact boundary marker in the messages array |
| `getMessagesAfterCompactBoundary` | function | — |
| `shouldShowUserMessage` | function | eslint-enable @typescript-eslint/no-require-imports |
| `isThinkingMessage` | function | — |
| `countToolCalls` | function | Count total calls to a specific tool in message history |
| `hasSuccessfulToolCall` | function | Check if the most recent tool call succeeded (has result without is_error) |
| `filterWhitespaceOnlyAssistantMessages` | function | — |
| `filterWhitespaceOnlyAssistantMessages` | function | — |
| `filterWhitespaceOnlyAssistantMessages` | function | — |
| `filterOrphanedThinkingOnlyMessages` | function | — |
| `filterOrphanedThinkingOnlyMessages` | function | — |
| `filterOrphanedThinkingOnlyMessages` | function | — |
| `stripSignatureBlocks` | function | — |
| `createToolUseSummaryMessage` | function | Creates a tool use summary message for SDK emission. |
| `ensureToolResultPairing` | function | — |
| `stripAdvisorBlocks` | function | Strip advisor blocks from messages. The API rejects server_tool_use blocks |
| `wrapCommandText` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `Attachment` | type |
| `HookAttachment` | type |
| `HookPermissionDecisionAttachment` | type |
| `HookAttachmentWithName` | type |
| `Tool` | type |
| `Tools` | type |
| `Output` | type |
| `ToolUseRequestMessage` | type |
| `ToolUseResultMessage` | type |
| `MessageLookups` | type |
| `ToolResultContentItem` | type |
| `StreamingToolUse` | type |
| `StreamingThinking` | type |
| `ThinkingBlockType` | type |

---

### `modelCost.ts`

**Lines**: 232  ·  **Exports**: 14  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModelCosts` | type | — |
| `COST_TIER_3_15` | const | — |
| `COST_TIER_15_75` | const | — |
| `COST_TIER_5_25` | const | — |
| `COST_TIER_30_150` | const | — |
| `COST_HAIKU_35` | const | — |
| `COST_HAIKU_45` | const | — |
| `getOpus46CostTier` | function | Get the cost tier for Opus 4.6 based on fast mode. |
| `MODEL_COSTS` | const | — |
| `getModelCosts` | function | — |
| `calculateUSDCost` | function | — |
| `calculateCostFromTokens` | function | Calculate cost from raw token counts without requiring a full BetaUsage object. |
| `formatModelPricing` | function | Format model costs as a pricing string for display |
| `getModelPricingString` | function | Get formatted pricing string for a model |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModelShortName` | type |
| `ModelCosts` | type |

---

### `modifiers.ts`

**Lines**: 37  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModifierKey` | type | — |
| `prewarmModifiers` | function | Pre-warm the native module by loading it in advance. |
| `isModifierPressed` | function | Check if a specific modifier key is currently pressed (synchronous). |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModifierKey` | type |

---

### `mtls.ts`

**Lines**: 180  ·  **Exports**: 8  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MTLSConfig` | type | — |
| `TLSConfig` | type | — |
| `getMTLSConfig` | const | Get mTLS configuration from environment variables |
| `getMTLSAgent` | const | Create an HTTPS agent with mTLS configuration |
| `getWebSocketTLSOptions` | function | Get TLS options for WebSocket connections |
| `getTLSFetchOptions` | function | Get fetch options with TLS configuration (mTLS + CA certs) for undici |
| `clearMTLSCache` | function | Clear the mTLS configuration cache. |
| `configureGlobalMTLS` | function | Configure global Node.js TLS settings |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MTLSConfig` | type |
| `TLSConfig` | type |

---

### `notebook.ts`

**Lines**: 225  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `readNotebook` | function | Reads and parses a Jupyter notebook file into processed cell data |
| `mapNotebookCellsToToolResult` | function | Maps notebook cell data to tool result block parameters with sophisticated text block merging |
| `parseCellId` | function | — |

---

### `objectGroupBy.ts`

https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-object.groupby

**Lines**: 19  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `objectGroupBy` | function | https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-object.groupby |

---

### `pasteStore.ts`

**Lines**: 105  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `hashPastedText` | function | Generate a hash for paste content to use as filename. |
| `storePastedText` | function | Store pasted text content to disk. |
| `retrievePastedText` | function | Retrieve pasted text content by its hash. |
| `cleanupOldPastes` | function | Clean up old paste files that are no longer referenced. |

---

### `path.ts`

**Lines**: 156  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `expandPath` | function | — |
| `toRelativePath` | function | — |
| `getDirectoryForPath` | function | — |
| `containsPathTraversal` | function | — |
| `normalizePathForConfigKey` | function | — |
| `sanitizePath` | re-export | — |

---

### `pdf.ts`

**Lines**: 301  ·  **Exports**: 8  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PDFError` | type | — |
| `PDFResult` | type | — |
| `readPDF` | function | Read a PDF file and return it as base64-encoded data. |
| `getPDFPageCount` | function | Get the number of pages in a PDF file using `pdfinfo` (from poppler-utils). |
| `PDFExtractPagesResult` | type | — |
| `resetPdftoppmCache` | function | Reset the pdftoppm availability cache. Used by tests only. |
| `isPdftoppmAvailable` | function | Check whether the `pdftoppm` binary (from poppler-utils) is available. |
| `extractPDFPages` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PDFError` | type |
| `PDFResult` | type |
| `PDFExtractPagesResult` | type |

---

### `pdfUtils.ts`

**Lines**: 71  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DOCUMENT_EXTENSIONS` | const | — |
| `parsePDFPageRange` | function | — |
| `isPDFSupported` | function | — |
| `isPDFExtension` | function | Check if a file extension is a PDF document. |

---

### `peerAddress.ts`

Peer address parsing — kept separate from peerRegistry.ts so that
SendMessageTool can import parseAddress without transitively loading
the bridge (axios) and UDS (fs, net) modules at tool-enumeration time.
Parse a URI-style address into scheme + target.

**Lines**: 22  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseAddress` | function | Parse a URI-style address into scheme + target. |

---

### `planModeV2.ts`

**Lines**: 96  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPlanModeV2AgentCount` | function | — |
| `getPlanModeV2ExploreAgentCount` | function | — |
| `isPlanModeInterviewPhaseEnabled` | function | Check if plan mode interview phase is enabled. |
| `PewterLedgerVariant` | type | — |
| `getPewterLedgerVariant` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PewterLedgerVariant` | type |

---

### `plans.ts`

**Lines**: 398  ·  **Exports**: 10  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPlanSlug` | function | Get or generate a word slug for the current session's plan. |
| `setPlanSlug` | function | Set a specific plan slug for a session (used when resuming a session) |
| `clearPlanSlug` | function | Clear the plan slug for the current session. |
| `clearAllPlanSlugs` | function | Clear ALL plan slug entries (all sessions). |
| `getPlansDirectory` | const | — |
| `getPlanFilePath` | function | — |
| `getPlan` | function | Get the plan content for a session |
| `copyPlanForResume` | function | — |
| `copyPlanForFork` | function | — |
| `persistFileSnapshotIfRemote` | function | Persist a snapshot of session files (plan, todos) to the transcript. |

---

### `platform.ts`

**Lines**: 151  ·  **Exports**: 7  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Platform` | type | — |
| `SUPPORTED_PLATFORMS` | const | — |
| `getPlatform` | const | — |
| `getWslVersion` | const | — |
| `LinuxDistroInfo` | type | — |
| `getLinuxDistroInfo` | const | — |
| `detectVcs` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Platform` | type |
| `LinuxDistroInfo` | type |

---

### `preflightChecks.tsx`

**Lines**: 151  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PreflightCheckResult` | interface | — |
| `PreflightStep` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PreflightCheckResult` | interface |
| `PreflightStepProps` | interface |

---

### `privacyLevel.ts`

Privacy level controls how much nonessential network traffic and telemetry
Claude Code generates.

Levels are ordered by restrictiveness:
  default < no-telemetry < essential-traffic

- default:            Everything enabled.
- no-telemetry:       Analytics/telemetry disabled (Datadog, 1P events, feedback survey).
- essential-traffic:  ALL nonessential network traffic disabled
                      (telemetry + auto-updates, grove, release notes, model capabilities, etc.).

The resolved level is the most restrictive signal from:
  CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC  →  essential-traffic
  DISABLE_TELEMETRY                         →  no-telemetry

**Lines**: 56  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPrivacyLevel` | function | — |
| `isEssentialTrafficOnly` | function | True when all nonessential network traffic should be suppressed. |
| `isTelemetryDisabled` | function | True when telemetry/analytics should be suppressed. |
| `getEssentialTrafficOnlyReason` | function | Returns the env var name responsible for the current essential-traffic restriction, |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PrivacyLevel` | type |

---

### `process.ts`

**Lines**: 69  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerProcessOutputErrorHandlers` | function | — |
| `writeToStdout` | function | callback to handle here |
| `writeToStderr` | function | — |
| `exitWithError` | function | — |
| `peekForStdinData` | function | — |

---

### `profilerBase.ts`

Shared infrastructure for profiler modules (startupProfiler, queryProfiler,
headlessProfiler). All three use the same perf_hooks timeline and the same
line format for detailed reports.

**Lines**: 47  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getPerformance` | function | — |
| `formatMs` | function | — |
| `formatTimelineLine` | function | — |

---

### `promptCategory.ts`

**Lines**: 50  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getQuerySourceForAgent` | function | — |
| `getQuerySourceForREPL` | function | — |

---

### `promptEditor.ts`

**Lines**: 189  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EditorResult` | type | — |
| `editFileInEditor` | function | — |
| `editPromptInEditor` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EditorResult` | type |

---

### `promptShellExecution.ts`

**Lines**: 184  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `executeShellCommandsInPrompt` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ShellOut` | type |
| `PromptShellTool` | type |

---

### `proxy.ts`

@aws-sdk/credential-provider-node and @smithy/node-http-handler are imported
dynamically in getAWSClientProxyConfig() to defer ~929KB of AWS SDK.
undici is lazy-required inside getProxyAgent/configureGlobalAgents to defer
~1.5MB when no HTTPS_PROXY/mTLS env vars are set (the common case).

**Lines**: 427  ·  **Exports**: 14  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `disableKeepAlive` | function | — |
| `_resetKeepAliveForTesting` | function | — |
| `getAddressFamily` | function | Convert dns.LookupOptions.family to a numeric address family value |
| `getProxyUrl` | function | Get the active proxy URL if one is configured |
| `getNoProxy` | function | Get the NO_PROXY environment variable value |
| `shouldBypassProxy` | function | — |
| `createAxiosInstance` | function | Axios instance with its own proxy agent. Same NO_PROXY/mTLS/CA |
| `getProxyAgent` | const | Get or create a memoized proxy agent for the given URI |
| `getWebSocketProxyAgent` | function | Get an HTTP agent configured for WebSocket proxy support |
| `getWebSocketProxyUrl` | function | Get the proxy URL for WebSocket connections under Bun. |
| `getProxyFetchOptions` | function | — |
| `configureGlobalAgents` | function | Configure global HTTP agents for both axios and undici |
| `getAWSClientProxyConfig` | function | Get AWS SDK client configuration with proxy support |
| `clearProxyCache` | function | Clear proxy agent cache. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TLSConfig` | type |
| `EnvLike` | type |

---

### `queryContext.ts`

Shared helpers for building the API cache-key prefix (systemPrompt,
userContext, systemContext) for query() calls.

Lives in its own file because it imports from context.ts and
constants/prompts.ts, which are high in the dependency graph. Putting
these imports in systemPrompt.ts or sideQuestion.ts (both reachable
from commands.ts) would create cycles. Only entrypoint-layer files
import from here (QueryEngine.ts, cli/print.ts).

**Lines**: 180  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `fetchSystemPromptParts` | function | — |
| `buildSideQuestionFallbackParams` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ThinkingConfig` | type |

---

### `QueryGuard.ts`

Synchronous state machine for the query lifecycle, compatible with
React's `useSyncExternalStore`.

Three states:
  idle        → no query, safe to dequeue and process
  dispatching → an item was dequeued, async chain hasn't reached onQuery yet
  running     → onQuery called tryStart(), query is executing

Transitions:
  idle → dispatching  (reserve)
  dispatching → running  (tryStart)
  idle → running  (tryStart, for direct user submissions)
  running → idle  (end / forceEnd)
  dispatching → idle  (cancelReservation, when processQueueIfReady fails)

`isActive` returns true for both dispatching and running, preventing
re-entry from the queue processor during the async gap.

Usage with React:
  const queryGuard = useRef(new QueryGuard()).current
  const isQueryActive = useSyncExternalStore(
    queryGuard.subscribe,
    queryGuard.getSnapshot,
  )

**Lines**: 122  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `QueryGuard` | class | — |

---

### `queryHelpers.ts`

**Lines**: 553  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PermissionPromptTool` | type | — |
| `isResultSuccessful` | function | — |
| `extractReadFilesFromMessages` | function | — |
| `extractBashToolsFromMessages` | function | Extract the top-level CLI tools used in BashTool calls from message history. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileStateCache` | type |
| `PermissionPromptTool` | type |

---

### `queryProfiler.ts`

Query profiling utility for measuring and reporting time spent in the query
pipeline from user input to first token arrival. Enable by setting CLAUDE_CODE_PROFILE_QUERY=1

Uses Node.js built-in performance hooks API for standard timing measurement.
Tracks each query session with detailed checkpoints for identifying bottlenecks.

Checkpoints tracked (in order):
- query_user_input_received: Start of profiling
- query_context_loading_start/end: Loading system prompts and contexts
- query_query_start: Entry to query call from REPL
- query_fn_entry: Entry to query() function
- query_microcompact_start/end: Microcompaction of messages
- query_autocompact_start/end: Autocompaction check
- query_setup_start/end: StreamingToolExecutor and model setup
- query_api_loop_start: Start of API retry loop
- query_api_streaming_start: Start of streaming API call
- query_tool_schema_build_start/end: Building tool schemas
- query_message_normalization_start/end: Normalizing messages
- query_client_creation_start/end: Creating Anthropic client
- query_api_request_sent: HTTP request dispatched (before await, inside retry body)
- query_response_headers_received: .withResponse() resolved (headers arrived)
- query_first_chunk_received: First streaming chunk received (TTFT)
- query_api_streaming_end: Streaming complete
- query_tool_execution_start/end: Tool execution
- query_recursive_call: Before recursive query call
- query_end: End of query

**Lines**: 302  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startQueryProfile` | function | Start profiling a new query session |
| `queryCheckpoint` | function | Record a checkpoint with the given name |
| `endQueryProfile` | function | End the current query profiling session |
| `logQueryProfileReport` | function | Log the query profile report to debug output |

---

### `queueProcessor.ts`

**Lines**: 96  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `processQueueIfReady` | function | — |
| `hasQueuedCommands` | function | Checks if the queue has pending commands. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ProcessQueueParams` | type |
| `ProcessQueueResult` | type |

---

### `readEditContext.ts`

**Lines**: 228  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CHUNK_SIZE` | const | — |
| `MAX_SCAN_BYTES` | const | — |
| `EditContext` | type | — |
| `readEditContext` | function | — |
| `openForScan` | function | Opens `path` for reading. Returns null on ENOENT. Caller owns close(). |
| `scanForContext` | function | Handle-accepting core of readEditContext. Caller owns open/close. |
| `readCapped` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EditContext` | type |

---

### `readFileInRange.ts`

---------------------------------------------------------------------------
readFileInRange — line-oriented file reader with two code paths
---------------------------------------------------------------------------

Returns lines [offset, offset + maxLines) from a file.

Fast path (regular files < 10 MB):
Opens the file, stats the fd, reads the whole file with readFile(),
then splits lines in memory.  This avoids the per-chunk async overhead
of createReadStream and is ~2x faster for typical source files.

Streaming path (large files, pipes, devices, etc.):
Uses createReadStream with manual indexOf('\n') scanning.  Content is
only accumulated for lines inside the requested range — lines outside
the range are counted (for totalLines) but discarded, so reading line
1 of a 100 GB file won't balloon RSS.

All event handlers (streamOnOpen/Data/End) are module-level named
functions with zero closures.  State lives in a StreamState object;
handlers access it via `this`, bound at registration time.

Lifecycle: `open`, `end`, and `error` use .once() (auto-remove).
`data` fires until the stream ends or is destroyed — either way the
stream and state become unreachable together and are GC'd.

On error (including maxBytes exceeded), stream.destroy(err) emits
'error' → reject (passed directly to .once('error')).

Both paths strip UTF-8 BOM and \r (CRLF → LF).

mtime comes from fstat/stat on the already-open fd — no extra open().

maxBytes behavior depends on options.truncateOnByteLimit:
false (default): legacy semantics — throws FileTooLargeError if the FILE
size (fast path) or total streamed bytes (streaming) exceed maxBytes.
true: caps SELECTED OUTPUT at maxBytes.  Stops at the last complete line
that fits; sets truncatedByBytes in the result.  Never throws.
---------------------------------------------------------------------------

**Lines**: 384  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ReadFileRangeResult` | type | — |
| `FileTooLargeError` | class | true when output was clipped to maxBytes under truncate mode |
| `readFileInRange` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ReadFileRangeResult` | type |
| `StreamState` | type |

---

### `releaseNotes.ts`

**Lines**: 361  ·  **Exports**: 11  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CHANGELOG_URL` | const | — |
| `_resetChangelogCacheForTesting` | function | @internal exported for tests |
| `migrateChangelogFromConfig` | function | Migrate changelog from old config-based storage to file-based storage. |
| `fetchAndStoreChangelog` | function | Fetch the changelog from GitHub and store it in cache file |
| `getStoredChangelog` | function | Get the stored changelog from cache file if available. |
| `getStoredChangelogFromMemory` | function | — |
| `parseChangelog` | function | Parses a changelog string in markdown format into a structured format |
| `getRecentReleaseNotes` | function | — |
| `getAllReleaseNotes` | function | — |
| `checkForReleaseNotes` | function | — |
| `checkForReleaseNotesSync` | function | — |

---

### `renderOptions.ts`

**Lines**: 78  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getBaseRenderOptions` | function | — |

---

### `ripgrep.ts`

**Lines**: 680  ·  **Exports**: 6  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ripgrepCommand` | function | — |
| `RipgrepTimeoutError` | class | Custom error class for ripgrep timeouts. |
| `ripGrepStream` | function | — |
| `ripGrep` | function | — |
| `countFilesRoundedRg` | const | — |
| `getRipgrepStatus` | function | Get ripgrep status and configuration info |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RipgrepConfig` | type |

---

### `sanitization.ts`

Unicode Sanitization for Hidden Character Attack Mitigation

This module implements security measures against Unicode-based hidden character attacks,
specifically targeting ASCII Smuggling and Hidden Prompt Injection vulnerabilities.
These attacks use invisible Unicode characters (such as Tag characters, format controls,
private use areas, and noncharacters) to hide malicious instructions that are invisible
to users but processed by AI models.

The vulnerability was demonstrated in HackerOne report #3086545 targeting Claude Desktop's
MCP (Model Context Protocol) implementation, where attackers could inject hidden instructions
using Unicode Tag characters that would be executed by Claude but remain invisible to users.

Reference: https://embracethered.com/blog/posts/2024/hiding-and-finding-text-with-unicode-tags/

This implementation provides comprehensive protection by:
1. Applying NFKC Unicode normalization to handle composed character sequences
2. Removing dangerous Unicode categories while preserving legitimate text and formatting
3. Supporting recursive sanitization of complex nested data structures
4. Maintaining performance with efficient regex processing

The sanitization is always enabled to protect against these attacks.

**Lines**: 92  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `partiallySanitizeUnicode` | function | — |
| `recursivelySanitizeUnicode` | function | — |
| `recursivelySanitizeUnicode` | function | — |
| `recursivelySanitizeUnicode` | function | — |
| `recursivelySanitizeUnicode` | function | — |
| `recursivelySanitizeUnicode` | function | — |

---

### `screenshotClipboard.ts`

**Lines**: 122  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `copyAnsiToClipboard` | function | — |

---

### `sdkEventQueue.ts`

**Lines**: 135  ·  **Exports**: 4  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SdkEvent` | type | — |
| `enqueueSdkEvent` | function | — |
| `drainSdkEvents` | function | — |
| `emitTaskTerminatedSdk` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TaskStartedEvent` | type |
| `TaskProgressEvent` | type |
| `TaskNotificationSdkEvent` | type |
| `SessionStateChangedEvent` | type |
| `SdkEvent` | type |

---

### `semanticBoolean.ts`

**Lines**: 30  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `semanticBoolean` | function | — |

---

### `semanticNumber.ts`

**Lines**: 37  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `semanticNumber` | function | — |

---

### `semver.ts`

Semver comparison utilities that use Bun.semver when available
and fall back to the npm `semver` package in Node.js environments.

Bun.semver.order() is ~20x faster than npm semver comparisons.
The npm semver fallback always uses { loose: true }.

**Lines**: 60  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `gt` | function | — |
| `gte` | function | — |
| `lt` | function | — |
| `lte` | function | — |
| `satisfies` | function | — |
| `order` | function | — |

---

### `sequential.ts`

**Lines**: 57  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `sequential` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `QueueItem` | type |

---

### `sessionActivity.ts`

Session activity tracking with refcount-based heartbeat timer.

The transport registers its keep-alive sender via registerSessionActivityCallback().
Callers (API streaming, tool execution) bracket their work with
startSessionActivity() / stopSessionActivity(). When the refcount is >0 a
periodic timer fires the registered callback every 30 seconds to keep the
container alive.

Sending keep-alives is gated behind CLAUDE_CODE_REMOTE_SEND_KEEPALIVES.
Diagnostic logging always fires to help diagnose idle gaps.

**Lines**: 134  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SessionActivityReason` | type | — |
| `registerSessionActivityCallback` | function | — |
| `unregisterSessionActivityCallback` | function | — |
| `sendSessionActivitySignal` | function | — |
| `isSessionActivityTrackingActive` | function | — |
| `startSessionActivity` | function | Increment the activity refcount. When it transitions from 0→1 and a callback |
| `stopSessionActivity` | function | Decrement the activity refcount. When it reaches 0, stop the heartbeat timer |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionActivityReason` | type |

---

### `sessionEnvironment.ts`

**Lines**: 167  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSessionEnvDirPath` | function | — |
| `getHookEnvFilePath` | function | — |
| `clearCwdEnvFiles` | function | — |
| `invalidateSessionEnvCache` | function | — |
| `getSessionEnvironmentScript` | function | — |

---

### `sessionEnvVars.ts`

Session-scoped environment variables set via /env.
Applied only to spawned child processes (via bash provider env overrides),
not to the REPL process itself.

**Lines**: 23  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSessionEnvVars` | function | — |
| `setSessionEnvVar` | function | — |
| `deleteSessionEnvVar` | function | — |
| `clearSessionEnvVars` | function | — |

---

### `sessionFileAccessHooks.ts`

Session file access analytics hooks.
Tracks access to session memory and transcript files via Read, Grep, Glob tools.
Also tracks memdir file access via Read, Grep, Glob, Edit, and Write tools.

**Lines**: 251  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isMemoryFileAccess` | function | Check if a tool use constitutes a memory file access. |
| `registerSessionFileAccessHooks` | function | Register session file access tracking hooks. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `sessionIngressAuth.ts`

**Lines**: 141  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getSessionIngressAuthToken` | function | — |
| `getSessionIngressAuthHeaders` | function | Build auth headers for the current session token. |
| `updateSessionIngressAuthToken` | function | Update the session ingress auth token in-process by setting the env var. |

---

### `sessionRestore.ts`

**Lines**: 552  ·  **Exports**: 9  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `restoreSessionStateFromLog` | function | Restore session state (file history, attribution, todos) from log on resume. |
| `computeRestoredAttributionState` | function | Compute restored attribution state from log snapshots. |
| `computeStandaloneAgentContext` | function | Compute standalone agent context (name/color) for session resume. |
| `restoreAgentFromSession` | function | — |
| `refreshAgentDefinitionsForModeSwitch` | function | — |
| `ProcessedResume` | type | Result of processing a resumed/continued conversation for rendering. |
| `restoreWorktreeForResume` | function | — |
| `exitRestoredWorktree` | function | — |
| `processResumedConversation` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AgentDefinition` | type |
| `AgentDefinitionsResult` | type |
| `AttributionState` | type |
| `ResumeResult` | type |
| `ProcessedResume` | type |
| `CoordinatorModeApi` | type |
| `ResumeLoadResult` | type |

---

### `sessionStart.ts`

**Lines**: 233  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `takeInitialUserMessage` | function | — |
| `processSessionStartHooks` | function | — |
| `processSetupHooks` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionStartHooksOptions` | type |

---

### `sessionState.ts`

**Lines**: 151  ·  **Exports**: 10  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SessionState` | type | — |
| `RequiresActionDetails` | type | — |
| `SessionExternalMetadata` | type | — |
| `setSessionStateChangedListener` | function | — |
| `setSessionMetadataChangedListener` | function | — |
| `setPermissionModeChangedListener` | function | — |
| `getSessionState` | function | — |
| `notifySessionStateChanged` | function | — |
| `notifySessionMetadataChanged` | function | — |
| `notifyPermissionModeChanged` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionState` | type |
| `RequiresActionDetails` | type |
| `SessionExternalMetadata` | type |
| `SessionStateChangedListener` | type |
| `SessionMetadataChangedListener` | type |
| `PermissionModeChangedListener` | type |

---

### `sessionStorage.ts`

**Lines**: 5106  ·  **Exports**: 94  ·  **Types**: 24

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isTranscriptMessage` | function | — |
| `isChainParticipant` | function | — |
| `isEphemeralToolProgress` | function | — |
| `getProjectsDir` | function | — |
| `getTranscriptPath` | function | — |
| `getTranscriptPathForSession` | function | — |
| `MAX_TRANSCRIPT_READ_BYTES` | const | — |
| `setAgentTranscriptSubdir` | function | — |
| `clearAgentTranscriptSubdir` | function | — |
| `getAgentTranscriptPath` | function | — |
| `AgentMetadata` | type | — |
| `writeAgentMetadata` | function | — |
| `readAgentMetadata` | function | — |
| `RemoteAgentMetadata` | type | — |
| `writeRemoteAgentMetadata` | function | — |
| `readRemoteAgentMetadata` | function | — |
| `deleteRemoteAgentMetadata` | function | — |
| `listRemoteAgentMetadata` | function | Scan the remote-agents/ directory for all persisted metadata files. |
| `sessionIdExists` | function | — |
| `getNodeEnv` | function | — |
| `getUserType` | function | — |
| `isCustomTitleEnabled` | function | — |
| `getProjectDir` | const | — |
| `resetProjectFlushStateForTesting` | function | Reset the Project singleton's flush state for testing. |
| `resetProjectForTesting` | function | Reset the entire Project singleton for testing. |
| `setSessionFileForTesting` | function | — |
| `setInternalEventWriter` | function | Register a CCR v2 internal event writer for transcript persistence. |
| `setInternalEventReader` | function | Register a CCR v2 internal event reader for session resume. |
| `setRemoteIngressUrlForTesting` | function | Set the remote ingress URL on the current Project for testing. |
| `TeamInfo` | type | — |
| `recordTranscript` | function | — |
| `recordSidechainTranscript` | function | — |
| `recordQueueOperation` | function | — |
| `removeTranscriptMessage` | function | Remove a message from the transcript by UUID. |
| `recordFileHistorySnapshot` | function | — |
| `recordAttributionSnapshot` | function | — |
| `recordContentReplacement` | function | — |
| `resetSessionFilePointer` | function | Reset the session file pointer after switchSession/regenerateSessionId. |
| `adoptResumedSessionFile` | function | — |
| `recordContextCollapseCommit` | function | Append a context-collapse commit entry to the transcript. One entry per |
| `recordContextCollapseSnapshot` | function | Snapshot the staged queue + spawn state. Written after each ctx-agent |
| `flushSessionStorage` | function | — |
| `hydrateRemoteSession` | function | — |
| `hydrateFromCCRv2InternalEvents` | function | — |
| `getFirstMeaningfulUserMessageTextContent` | function | Gets the last user message that was processed (i.e., before any non-user message appears). |
| `removeExtraFields` | function | — |
| `buildConversationChain` | function | — |
| `checkResumeConsistency` | function | — |
| `loadTranscriptFromFile` | function | — |
| `fetchLogs` | function | — |
| `saveCustomTitle` | function | eslint-enable custom-rules/no-sync-fs |
| `saveAiGeneratedTitle` | function | — |
| `saveTaskSummary` | function | — |
| `saveTag` | function | — |
| `linkSessionToPR` | function | Link a session to a GitHub pull request. |
| `getCurrentSessionTag` | function | — |
| `getCurrentSessionTitle` | function | — |
| `getCurrentSessionAgentColor` | function | — |
| `restoreSessionMetadata` | function | Restore session metadata into in-memory cache on resume. |
| `clearSessionMetadata` | function | Clear all cached session metadata (title, tag, agent name/color). |
| `reAppendSessionMetadata` | function | — |
| `saveAgentName` | function | — |
| `saveAgentColor` | function | — |
| `saveAgentSetting` | function | Cache the session agent setting. Written to disk by materializeSessionFile |
| `cacheSessionTitle` | function | Cache a session title set at startup (--name). Written to disk by |
| `saveMode` | function | Cache the session mode. Written to disk by materializeSessionFile on the |
| `saveWorktreeState` | function | — |
| `getSessionIdFromLog` | function | Extracts the session ID from a log. |
| `isLiteLog` | function | Checks if a log is a lite log that needs full loading. |
| `loadFullLog` | function | Loads full messages for a lite log by reading its JSONL file. |
| `searchSessionsByCustomTitle` | function | — |
| `loadTranscriptFile` | function | Loads all messages, summaries, and file history snapshots from a transcript file. |
| `clearSessionMessagesCache` | function | Clear the memoized session messages cache. |
| `doesMessageExistInSession` | function | Check if a message UUID exists in the session storage |
| `getLastSessionLog` | function | — |
| `loadMessageLogs` | function | Loads the list of message logs |
| `loadAllProjectsMessageLogs` | function | Loads message logs from all project directories. |
| `loadAllProjectsMessageLogsProgressive` | function | — |
| `SessionLogResult` | type | Result of loading session logs with progressive enrichment support. |
| `loadSameRepoMessageLogs` | function | Index into allStatLogs where progressive loading should continue from |
| `loadSameRepoMessageLogsProgressive` | function | — |
| `getAgentTranscript` | function | — |
| `extractAgentIdsFromMessages` | function | — |
| `extractTeammateTranscriptsFromTasks` | function | — |
| `loadSubagentTranscripts` | function | Load subagent transcripts for the given agent IDs |
| `loadAllSubagentTranscriptsFromDisk` | function | — |
| `isLoggableMessage` | function | — |
| `cleanMessagesForLogging` | function | — |
| `getLogByIndex` | function | Gets a log by its index |
| `findUnresolvedToolUse` | function | Looks up unresolved tool uses in the transcript by tool_use_id. |
| `getSessionFilesWithMtime` | function | Gets all session JSONL files in a project directory with their stats. |
| `loadAllLogsFromSessionFile` | function | Loads all logs from a single session file with full message data. |
| `getSessionFilesLite` | function | Returns lite LogOption[] from pure filesystem metadata (stat only). |
| `enrichLogs` | function | Enriches enough lite logs from `allLogs` (starting at `startIndex`) to |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AgentId` | type |
| `SessionId` | type |
| `ContentReplacementEntry` | type |
| `ContextCollapseCommitEntry` | type |
| `ContextCollapseSnapshotEntry` | type |
| `Entry` | type |
| `FileHistorySnapshotMessage` | type |
| `LogOption` | type |
| `PersistedWorktreeSession` | type |
| `SerializedMessage` | type |
| `TranscriptMessage` | type |
| `Transcript` | type |
| `LegacyProgressEntry` | type |
| `AgentMetadata` | type |
| `RemoteAgentMetadata` | type |
| `InternalEventWriter` | type |
| `InternalEventReader` | type |
| `TeamInfo` | type |
| `Seg` | type |
| `WithSnipMeta` | type |
| `ChainAssistant` | type |
| `SessionLogResult` | type |
| `LiteMetadata` | type |

---

### `sessionStoragePortable.ts`

Portable session storage utilities.

Pure Node.js — no internal dependencies on logging, experiments, or feature
flags. Shared between the CLI (src/utils/sessionStorage.ts) and the VS Code
extension (packages/claude-vscode/src/common-host/sessionStorage.ts).

**Lines**: 794  ·  **Exports**: 18  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LITE_READ_BUF_SIZE` | const | Size of the head/tail buffer for lite metadata reads. |
| `validateUuid` | function | — |
| `unescapeJsonString` | function | Unescape a JSON string value extracted as raw text. |
| `extractJsonStringField` | function | Extracts a simple JSON string field value from raw text without full parsing. |
| `extractLastJsonStringField` | function | Like extractJsonStringField but finds the LAST occurrence. |
| `extractFirstPromptFromHead` | function | — |
| `readHeadAndTail` | function | — |
| `LiteSessionFile` | type | — |
| `readSessionLite` | function | Opens a single session file, stats it, and reads head + tail in one fd. |
| `MAX_SANITIZED_LENGTH` | const | Maximum length for a single filesystem path component (directory or file name). |
| `sanitizePath` | function | — |
| `getProjectsDir` | function | — |
| `getProjectDir` | function | — |
| `canonicalizePath` | function | — |
| `findProjectDir` | function | — |
| `resolveSessionFilePath` | function | — |
| `SKIP_PRECOMPACT_THRESHOLD` | const | File size below which precompact filtering is skipped. |
| `readTranscriptForLoad` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LiteSessionFile` | type |
| `Sink` | type |
| `LoadState` | type |

---

### `sessionTitle.ts`

Session title generation via Haiku.

Standalone module with minimal dependencies so it can be imported from
print.ts (SDK control request handler) without pulling in the React/chalk/
git dependency chain that teleport.tsx carries.

This is the single source of truth for AI-generated session titles across
all surfaces. Previously there were separate Haiku title generators:
- teleport.tsx generateTitleAndBranch (6-word title + branch for CCR)
- rename/generateSessionName.ts (kebab-case name for /rename)
Each remains for backwards compat; new callers should use this module.

**Lines**: 130  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `extractConversationText` | function | Flatten a message array into a single text string for Haiku title input. |
| `generateSessionTitle` | function | — |

---

### `sessionUrl.ts`

**Lines**: 65  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ParsedSessionUrl` | type | — |
| `parseSessionIdentifier` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParsedSessionUrl` | type |

---

### `set.ts`

Note: this code is hot, so is optimized for speed.

**Lines**: 54  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `difference` | function | Note: this code is hot, so is optimized for speed. |
| `intersects` | function | Note: this code is hot, so is optimized for speed. |
| `every` | function | Note: this code is hot, so is optimized for speed. |
| `union` | function | Note: this code is hot, so is optimized for speed. |

---

### `Shell.ts`

**Lines**: 475  ·  **Exports**: 7  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ShellConfig` | type | — |
| `findSuitableShell` | function | Determines the best available shell to use. |
| `getShellConfig` | const | — |
| `getPsProvider` | const | — |
| `ExecOptions` | type | — |
| `exec` | function | Execute a shell command using the environment snapshot |
| `setCwd` | function | Set the current working directory |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ShellCommand` | type |
| `ShellConfig` | type |
| `ExecOptions` | type |

---

### `ShellCommand.ts`

**Lines**: 466  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ExecResult` | type | — |
| `ShellCommand` | type | Error message when the command failed before spawning (e.g., deleted cwd). |
| `wrapSpawn` | function | Wraps a child process to enable flexible handling of shell command execution. |
| `createAbortedCommand` | function | — |
| `createFailedCommand` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ExecResult` | type |
| `ShellCommand` | type |

---

### `shellConfig.ts`

Utilities for managing shell configuration files (like .bashrc, .zshrc)
Used for managing claude aliases and PATH entries

**Lines**: 168  ·  **Exports**: 7  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CLAUDE_ALIAS_REGEX` | const | — |
| `getShellConfigPaths` | function | Get the paths to shell configuration files |
| `filterClaudeAliases` | function | — |
| `readFileLines` | function | Read a file and split it into lines |
| `writeFileLines` | function | Write lines back to a file |
| `findClaudeAlias` | function | Check if a claude alias exists in any shell config file |
| `findValidClaudeAlias` | function | Check if a claude alias exists and points to a valid executable |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvLike` | type |
| `ShellConfigOptions` | type |

---

### `sideQuery.ts`

**Lines**: 223  ·  **Exports**: 2  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SideQueryOptions` | type | — |
| `sideQuery` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MessageParam` | type |
| `TextBlockParam` | type |
| `Tool` | type |
| `ToolChoice` | type |
| `BetaMessage` | type |
| `BetaJSONOutputFormat` | type |
| `BetaThinkingConfigParam` | type |
| `SideQueryOptions` | type |

---

### `sideQuestion.ts`

Side Question ("/btw") feature - allows asking quick questions without
interrupting the main agent context.

Uses runForkedAgent to leverage prompt caching from the parent context
while keeping the side question response separate from main conversation.

**Lines**: 156  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `findBtwTriggerPositions` | function | Find positions of "/btw" keyword at the start of text for highlighting. |
| `SideQuestionResult` | type | — |
| `runSideQuestion` | function | Run a side question using a forked agent. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SideQuestionResult` | type |

---

### `signal.ts`

Tiny listener-set primitive for pure event signals (no stored state).

Collapses the ~8-line `const listeners = new Set(); function subscribe(){…};
function notify(){for(const l of listeners) l()}` boilerplate that was
duplicated ~15× across the codebase into a one-liner.

Distinct from a store (AppState, createStore) — there is no snapshot, no
getState. Use this when subscribers only need to know "something happened",
optionally with event args, not "what is the current value".

Usage:
  const changed = createSignal<[SettingSource]>()
  export const subscribe = changed.subscribe
  // later: changed.emit('userSettings')

**Lines**: 44  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Signal` | type | — |
| `createSignal` | function | Remove all listeners. Useful in dispose/reset paths. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Signal` | type |

---

### `sinks.ts`

**Lines**: 17  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initSinks` | function | — |

---

### `slashCommandParsing.ts`

Centralized utilities for parsing slash commands

**Lines**: 61  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ParsedSlashCommand` | type | Centralized utilities for parsing slash commands |
| `parseSlashCommand` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ParsedSlashCommand` | type |

---

### `sleep.ts`

Abort-responsive sleep. Resolves after `ms` milliseconds, or immediately
when `signal` aborts (so backoff loops don't block shutdown).

By default, abort resolves silently; the caller should check
`signal.aborted` after the await. Pass `throwOnAbort: true` to have
abort reject — useful when the sleep is deep inside a retry loop
and you want the rejection to bubble up and cancel the whole operation.

Pass `abortError` to customize the rejection error (implies
`throwOnAbort: true`). Useful for retry loops that catch a specific
error class (e.g. `APIUserAbortError`).

**Lines**: 85  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `sleep` | function | — |
| `withTimeout` | function | — |

---

### `sliceAnsi.ts`

**Lines**: 92  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (sliceAnsi)` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnsiCode` | type |

---

### `slowOperations.ts`

**Lines**: 287  ·  **Exports**: 10  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `callerFrame` | function | Extract the first stack frame outside this file, so the DevBar warning |
| `slowLogging` | const | — |
| `jsonStringify` | function | — |
| `jsonStringify` | function | — |
| `jsonStringify` | function | — |
| `jsonParse` | const | — |
| `clone` | function | — |
| `cloneDeep` | function | — |
| `writeFileSync_DEPRECATED` | function | — |
| `SLOW_OPERATION_THRESHOLD_MS` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WriteFileOptionsWithFlush` | type |

---

### `standaloneAgent.ts`

Standalone agent utilities for sessions with custom names/colors

These helpers provide access to standalone agent context (name and color)
for sessions that are NOT part of a swarm team. When a session is part
of a swarm, these functions return undefined to let swarm context take
precedence.

**Lines**: 24  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getStandaloneAgentName` | function | Returns the standalone agent name if set and not a swarm teammate. |

---

### `startupProfiler.ts`

Startup profiling utility for measuring and reporting time spent in various
initialization phases.

Two modes:
1. Sampled logging: 100% of ant users, 0.1% of external users - logs phases to Statsig
2. Detailed profiling: CLAUDE_CODE_PROFILE_STARTUP=1 - full report with memory snapshots

Uses Node.js built-in performance hooks API for standard timing measurement.

**Lines**: 195  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `profileCheckpoint` | function | Record a checkpoint with the given name |
| `profileReport` | function | — |
| `isDetailedProfilingEnabled` | function | — |
| `getStartupPerfLogPath` | function | — |
| `logStartupPerf` | function | Log startup performance phases to Statsig. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `staticRender.tsx`

**Lines**: 116  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderToAnsiString` | function | Renders a React node to a string with ANSI escape codes (for terminal output). |
| `renderToString` | function | Renders a React node to a plain text string (ANSI codes stripped). |

---

### `stats.ts`

**Lines**: 1062  ·  **Exports**: 9  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DailyActivity` | type | — |
| `DailyModelTokens` | type | — |
| `StreakInfo` | type | — |
| `SessionStats` | type | — |
| `ClaudeCodeStats` | type | — |
| `aggregateClaudeCodeStats` | function | Aggregates stats from all Claude Code sessions across all projects. |
| `StatsDateRange` | type | — |
| `aggregateClaudeCodeStatsForRange` | function | Aggregates stats for a specific date range. |
| `readSessionStartDate` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PersistedStatsCache` | type |
| `DailyActivity` | type |
| `DailyModelTokens` | type |
| `StreakInfo` | type |
| `SessionStats` | type |
| `ClaudeCodeStats` | type |
| `ProcessedStats` | type |
| `ProcessOptions` | type |
| `StatsDateRange` | type |

---

### `statsCache.ts`

**Lines**: 435  ·  **Exports**: 11  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `STATS_CACHE_VERSION` | const | — |
| `withStatsCacheLock` | function | Execute a function while holding the stats cache lock. |
| `PersistedStatsCache` | type | Persisted stats cache stored on disk. |
| `getStatsCachePath` | function | — |
| `loadStatsCache` | function | Load the stats cache from disk. |
| `saveStatsCache` | function | Save the stats cache to disk atomically. |
| `mergeCacheWithNewStats` | function | Merge new stats into an existing cache. |
| `toDateString` | function | Extract the date portion (YYYY-MM-DD) from a Date object. |
| `getTodayDateString` | function | Get today's date in YYYY-MM-DD format. |
| `getYesterdayDateString` | function | Get yesterday's date in YYYY-MM-DD format. |
| `isDateBefore` | function | Check if a date string is before another date string. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PersistedStatsCache` | type |

---

### `status.tsx`

**Lines**: 362  ·  **Exports**: 12  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Property` | type | — |
| `Diagnostic` | type | — |
| `buildSandboxProperties` | function | — |
| `buildIDEProperties` | function | — |
| `buildMcpProperties` | function | — |
| `buildMemoryDiagnostics` | function | — |
| `buildSettingSourcesProperties` | function | — |
| `buildInstallationDiagnostics` | function | — |
| `buildInstallationHealthDiagnostics` | function | — |
| `buildAccountProperties` | function | — |
| `buildAPIProviderProperties` | function | — |
| `getModelDisplayLabel` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Property` | type |
| `Diagnostic` | type |

---

### `statusNoticeDefinitions.tsx`

**Lines**: 198  ·  **Exports**: 5  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `StatusNoticeType` | type | — |
| `StatusNoticeContext` | type | — |
| `StatusNoticeDefinition` | type | — |
| `statusNoticeDefinitions` | const | — |
| `getActiveNotices` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `StatusNoticeType` | type |
| `StatusNoticeContext` | type |
| `StatusNoticeDefinition` | type |

---

### `statusNoticeHelpers.ts`

**Lines**: 21  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AGENT_DESCRIPTIONS_THRESHOLD` | const | — |
| `getAgentDescriptionsTotalTokens` | function | Calculate cumulative token estimate for agent descriptions |

---

### `stream.ts`

**Lines**: 77  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Stream` | class | — |

---

### `streamJsonStdoutGuard.ts`

**Lines**: 124  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `STDOUT_GUARD_MARKER` | const | Sentinel written to stderr ahead of any diverted non-JSON line, so that |
| `installStreamJsonStdoutGuard` | function | — |
| `_resetStreamJsonStdoutGuardForTesting` | function | Testing-only reset. Restores the real stdout.write and clears the line |

---

### `streamlinedTransform.ts`

Transforms SDK messages for streamlined output mode.

Streamlined mode is a "distillation-resistant" output format that:
- Keeps text messages intact
- Summarizes tool calls with cumulative counts (resets when text appears)
- Omits thinking content
- Strips tool list and model info from init messages

**Lines**: 202  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createStreamlinedTransformer` | function | Create a stateful transformer that accumulates tool counts between text messages. |
| `shouldIncludeInStreamlined` | function | Check if a message should be included in streamlined output. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ToolCounts` | type |

---

### `stringUtils.ts`

General string utility functions and classes for safe string accumulation
Escapes special regex characters in a string so it can be used as a literal
pattern in a RegExp constructor.

**Lines**: 236  ·  **Exports**: 10  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `escapeRegExp` | function | Escapes special regex characters in a string so it can be used as a literal |
| `capitalize` | function | — |
| `plural` | function | — |
| `firstLineOf` | function | Returns the first line of a string without allocating a split array. |
| `countCharInString` | function | Counts occurrences of `char` in `str` using indexOf jumps instead of |
| `normalizeFullWidthDigits` | function | Normalize full-width (zenkaku) digits to half-width digits. |
| `normalizeFullWidthSpace` | function | Normalize full-width (zenkaku) space to half-width space. |
| `safeJoinLines` | function | — |
| `EndTruncatingAccumulator` | class | A string accumulator that safely handles large outputs by truncating from the end |
| `truncateToLines` | function | — |

---

### `subprocessEnv.ts`

**Lines**: 100  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `registerUpstreamProxyEnvFn` | function | Called from init.ts to wire up the proxy env function after the upstreamproxy |
| `subprocessEnv` | function | — |

---

### `systemDirectories.ts`

**Lines**: 75  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SystemDirectories` | type | — |
| `getSystemDirectories` | function | Get cross-platform system directories |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SystemDirectories` | type |
| `EnvLike` | type |
| `SystemDirectoriesOptions` | type |

---

### `systemPrompt.ts`

**Lines**: 124  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `buildEffectiveSystemPrompt` | function | — |
| `asSystemPrompt` | re-export | — |
| `type SystemPrompt` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `systemPromptType.ts`

Branded type for system prompt arrays.

This module is intentionally dependency-free so it can be imported
from anywhere without risking circular initialization issues.

**Lines**: 15  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SystemPrompt` | type | — |
| `asSystemPrompt` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SystemPrompt` | type |

---

### `systemTheme.ts`

Terminal dark/light mode detection for the 'auto' theme setting.

Detection is based on the terminal's actual background color (queried via
OSC 11 by systemThemeWatcher.ts) rather than the OS appearance setting —
a dark terminal on a light-mode OS should still resolve to 'dark'.

The detected theme is cached module-level so callers can resolve 'auto'
without awaiting the async OSC round-trip. The cache is seeded from
$COLORFGBG (synchronous, set by some terminals at launch) and then
updated by the watcher once the OSC 11 response arrives.

**Lines**: 120  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SystemTheme` | type | — |
| `getSystemThemeName` | function | Get the current terminal theme. Cached after first detection; the watcher |
| `setCachedSystemTheme` | function | Update the cached terminal theme. Called by the watcher when the OSC 11 |
| `resolveThemeSetting` | function | Resolve a ThemeSetting (which may be 'auto') to a concrete ThemeName. |
| `themeFromOscColor` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SystemTheme` | type |
| `Rgb` | type |

---

### `taggedId.ts`

Tagged ID encoding compatible with the API's tagged_id.py format.

Produces IDs like "user_01PaGUP2rbg1XDh7Z9W1CEpd" from a UUID string.
The format is: {tag}_{version}{base58(uuid_as_128bit_int)}

This must stay in sync with api/api/common/utils/tagged_id.py.

**Lines**: 55  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `toTaggedId` | function | — |

---

### `tasks.ts`

**Lines**: 863  ·  **Exports**: 31  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setLeaderTeamName` | function | Sets the leader's team name for task list resolution. |
| `clearLeaderTeamName` | function | Clears the leader's team name. |
| `onTasksUpdated` | const | Register a listener to be called when tasks are updated in this process. |
| `notifyTasksUpdated` | function | — |
| `TASK_STATUSES` | const | — |
| `TaskStatusSchema` | const | — |
| `TaskStatus` | type | — |
| `TaskSchema` | const | — |
| `Task` | type | — |
| `isTodoV2Enabled` | function | — |
| `resetTaskList` | function | — |
| `getTaskListId` | function | — |
| `sanitizePathComponent` | function | Sanitizes a string for safe use in file paths. |
| `getTasksDir` | function | — |
| `getTaskPath` | function | — |
| `ensureTasksDir` | function | — |
| `createTask` | function | Creates a new task with a unique ID. |
| `getTask` | function | — |
| `updateTask` | function | — |
| `deleteTask` | function | — |
| `listTasks` | function | — |
| `blockTask` | function | — |
| `ClaimTaskResult` | type | — |
| `ClaimTaskOptions` | type | — |
| `claimTask` | function | — |
| `TeamMember` | type | Team member info (subset of TeamFile member structure) |
| `AgentStatus` | type | Agent status based on task ownership |
| `getAgentStatuses` | function | — |
| `UnassignTasksResult` | type | Result of unassigning tasks from a teammate |
| `unassignTeammateTasks` | function | — |
| `DEFAULT_TASKS_MODE_TASK_LIST_ID` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TaskStatus` | type |
| `Task` | type |
| `ClaimTaskResult` | type |
| `ClaimTaskOptions` | type |
| `TeamMember` | type |
| `AgentStatus` | type |
| `UnassignTasksResult` | type |

---

### `teamDiscovery.ts`

Team Discovery - Utilities for discovering teams and teammate status

Scans ~/.claude/teams/ to find teams where the current session is the leader.
Used by the Teams UI in the footer to show team status.

**Lines**: 82  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeamSummary` | type | — |
| `TeammateStatus` | type | — |
| `getTeammateStatuses` | function | Get detailed teammate statuses for a team |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeamSummary` | type |
| `TeammateStatus` | type |

---

### `teammate.ts`

Teammate utilities for agent swarm coordination

These helpers identify whether this Claude Code instance is running as a
spawned teammate in a swarm. Teammates receive their identity via CLI
arguments (--agent-id, --team-name, etc.) which are stored in dynamicTeamContext.

For in-process teammates (running in the same process), AsyncLocalStorage
provides isolated context per teammate, preventing concurrent overwrites.

Priority order for identity resolution:
1. AsyncLocalStorage (in-process teammates) - via teammateContext.ts
2. dynamicTeamContext (tmux teammates via CLI args)
Re-export in-process teammate utilities from teammateContext.ts

**Lines**: 293  ·  **Exports**: 19  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getParentSessionId` | function | Returns the parent session ID for this teammate. |
| `setDynamicTeamContext` | function | Set the dynamic team context (called when joining a team at runtime) |
| `clearDynamicTeamContext` | function | Clear the dynamic team context (called when leaving a team) |
| `getDynamicTeamContext` | function | Get the current dynamic team context (for inspection/debugging) |
| `getAgentId` | function | Returns the agent ID if this session is running as a teammate in a swarm, |
| `getAgentName` | function | Returns the agent name if this session is running as a teammate in a swarm. |
| `getTeamName` | function | — |
| `isTeammate` | function | Returns true if this session is running as a teammate in a swarm. |
| `getTeammateColor` | function | Returns the teammate's assigned color, |
| `isPlanModeRequired` | function | Returns true if this teammate session requires plan mode before implementation. |
| `isTeamLead` | function | — |
| `hasActiveInProcessTeammates` | function | Checks if there are any active in-process teammates running. |
| `hasWorkingInProcessTeammates` | function | Checks if there are in-process teammates still actively working on tasks. |
| `waitForTeammatesToBecomeIdle` | function | Returns a promise that resolves when all working in-process teammates become idle. |
| `createTeammateContext` | re-export | — |
| `getTeammateContext` | re-export | — |
| `isInProcessTeammate` | re-export | — |
| `runWithTeammateContext` | re-export | — |
| `type TeammateContext` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeammateContext` | type |

---

### `teammateContext.ts`

TeammateContext - Runtime context for in-process teammates

This module provides AsyncLocalStorage-based context for in-process teammates,
enabling concurrent teammate execution without global state conflicts.

Relationship with other teammate identity mechanisms:
- Env vars (CLAUDE_CODE_AGENT_ID): Process-based teammates spawned via tmux
- dynamicTeamContext (teammate.ts): Process-based teammates joining at runtime
- TeammateContext (this file): In-process teammates via AsyncLocalStorage

The helper functions in teammate.ts check AsyncLocalStorage first, then
dynamicTeamContext, then env vars.

**Lines**: 97  ·  **Exports**: 5  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeammateContext` | type | Runtime context for in-process teammates. |
| `getTeammateContext` | function | Get the current in-process teammate context, if running as one. |
| `runWithTeammateContext` | function | — |
| `isInProcessTeammate` | function | Check if current execution is within an in-process teammate. |
| `createTeammateContext` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeammateContext` | type |

---

### `teammateMailbox.ts`

Teammate Mailbox - File-based messaging system for agent swarms

Each teammate has an inbox file at .claude/teams/{team_name}/inboxes/{agent_name}.json
Other teammates can write messages to it, and the recipient sees them as attachments.

Note: Inboxes are keyed by agent name within a team.

**Lines**: 1184  ·  **Exports**: 54  ·  **Types**: 14

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeammateMessage` | type | — |
| `getInboxPath` | function | Get the path to a teammate's inbox file |
| `readMailbox` | function | Read all messages from a teammate's inbox |
| `readUnreadMessages` | function | Read only unread messages from a teammate's inbox |
| `writeToMailbox` | function | — |
| `markMessageAsReadByIndex` | function | — |
| `markMessagesAsRead` | function | — |
| `clearMailbox` | function | Clear a teammate's inbox (delete all messages) |
| `formatTeammateMessages` | function | Format teammate messages as XML for attachment display |
| `IdleNotificationMessage` | type | Structured message sent when a teammate becomes idle (via Stop hook) |
| `createIdleNotification` | function | Creates an idle notification message to send to the team leader |
| `isIdleNotification` | function | Checks if a message text contains an idle notification |
| `PermissionRequestMessage` | type | Permission request message sent from worker to leader via mailbox. |
| `PermissionResponseMessage` | type | Permission response message sent from leader to worker via mailbox. |
| `createPermissionRequestMessage` | function | Creates a permission request message to send to the team leader |
| `createPermissionResponseMessage` | function | Creates a permission response message to send back to a worker |
| `isPermissionRequest` | function | Checks if a message text contains a permission request |
| `isPermissionResponse` | function | Checks if a message text contains a permission response |
| `SandboxPermissionRequestMessage` | type | Sandbox permission request message sent from worker to leader via mailbox |
| `SandboxPermissionResponseMessage` | type | Sandbox permission response message sent from leader to worker via mailbox |
| `createSandboxPermissionRequestMessage` | function | Creates a sandbox permission request message to send to the team leader |
| `createSandboxPermissionResponseMessage` | function | Creates a sandbox permission response message to send back to a worker |
| `isSandboxPermissionRequest` | function | Checks if a message text contains a sandbox permission request |
| `isSandboxPermissionResponse` | function | Checks if a message text contains a sandbox permission response |
| `PlanApprovalRequestMessageSchema` | const | Message sent when a teammate requests plan approval from the team leader |
| `PlanApprovalRequestMessage` | type | — |
| `PlanApprovalResponseMessageSchema` | const | Message sent by the team leader in response to a plan approval request |
| `PlanApprovalResponseMessage` | type | — |
| `ShutdownRequestMessageSchema` | const | Shutdown request message sent from leader to teammate via mailbox |
| `ShutdownRequestMessage` | type | — |
| `ShutdownApprovedMessageSchema` | const | Shutdown approved message sent from teammate to leader via mailbox |
| `ShutdownApprovedMessage` | type | — |
| `ShutdownRejectedMessageSchema` | const | Shutdown rejected message sent from teammate to leader via mailbox |
| `ShutdownRejectedMessage` | type | — |
| `createShutdownRequestMessage` | function | Creates a shutdown request message to send to a teammate |
| `createShutdownApprovedMessage` | function | Creates a shutdown approved message to send to the team leader |
| `createShutdownRejectedMessage` | function | Creates a shutdown rejected message to send to the team leader |
| `sendShutdownRequestToMailbox` | function | — |
| `isShutdownRequest` | function | Checks if a message text contains a shutdown request |
| `isPlanApprovalRequest` | function | Checks if a message text contains a plan approval request |
| `isShutdownApproved` | function | Checks if a message text contains a shutdown approved message |
| `isShutdownRejected` | function | Checks if a message text contains a shutdown rejected message |
| `isPlanApprovalResponse` | function | Checks if a message text contains a plan approval response |
| `TaskAssignmentMessage` | type | Task assignment message sent when a task is assigned to a teammate |
| `isTaskAssignment` | function | Checks if a message text contains a task assignment |
| `TeamPermissionUpdateMessage` | type | Team permission update message sent from leader to teammates via mailbox |
| `isTeamPermissionUpdate` | function | Checks if a message text contains a team permission update |
| `ModeSetRequestMessageSchema` | const | Mode set request message sent from leader to teammate via mailbox |
| `ModeSetRequestMessage` | type | — |
| `createModeSetRequestMessage` | function | Creates a mode set request message to send to a teammate |
| `isModeSetRequest` | function | Checks if a message text contains a mode set request |
| `isStructuredProtocolMessage` | function | — |
| `markMessagesAsReadByPredicate` | function | Marks only messages matching a predicate as read, leaving others unread. |
| `getLastPeerDmSummary` | function | Extracts a "[to {name}] {summary}" string from the last assistant message |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeammateMessage` | type |
| `IdleNotificationMessage` | type |
| `PermissionRequestMessage` | type |
| `PermissionResponseMessage` | type |
| `SandboxPermissionRequestMessage` | type |
| `SandboxPermissionResponseMessage` | type |
| `PlanApprovalRequestMessage` | type |
| `PlanApprovalResponseMessage` | type |
| `ShutdownRequestMessage` | type |
| `ShutdownApprovedMessage` | type |
| `ShutdownRejectedMessage` | type |
| `TaskAssignmentMessage` | type |
| `TeamPermissionUpdateMessage` | type |
| `ModeSetRequestMessage` | type |

---

### `teamMemoryOps.ts`

**Lines**: 89  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isTeamMemorySearch` | function | Check if a search tool use targets team memory files by examining its path. |
| `isTeamMemoryWriteOrEdit` | function | Check if a Write or Edit tool use targets a team memory file. |
| `appendTeamMemorySummaryParts` | function | Append team memory summary parts to the parts array. |
| `isTeamMemFile` | re-export | — |

---

### `telemetryAttributes.ts`

**Lines**: 72  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getTelemetryAttributes` | function | — |

---

### `teleport.tsx`

**Lines**: 1226  ·  **Exports**: 15  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TeleportResult` | type | — |
| `TeleportProgressStep` | type | — |
| `TeleportProgressCallback` | type | — |
| `validateGitState` | function | Validates that the git working directory is clean (ignoring untracked files) |
| `processMessagesForTeleportResume` | function | — |
| `checkOutTeleportedSessionBranch` | function | Checks out the specified branch for a teleported session |
| `RepoValidationResult` | type | Result of repository validation for teleport |
| `validateSessionRepository` | function | — |
| `teleportResumeCodeSession` | function | — |
| `teleportToRemoteWithErrorHandling` | function | — |
| `teleportFromSessionsAPI` | function | — |
| `PollRemoteSessionResponse` | type | Response type for polling remote session events (uses SDK events format) |
| `pollRemoteSessionEvents` | function | Polls remote session events. Pass the previous response's `lastEventId` |
| `teleportToRemote` | function | — |
| `archiveRemoteSession` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TeleportResult` | type |
| `TeleportProgressStep` | type |
| `TeleportProgressCallback` | type |
| `TeleportToRemoteResponse` | type |
| `TitleAndBranch` | type |
| `RepoValidationResult` | type |
| `PollRemoteSessionResponse` | type |
| `EventsResponse` | type |

---

### `tempfile.ts`

**Lines**: 32  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateTempFilePath` | function | — |

---

### `terminal.ts`

**Lines**: 132  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderTruncatedContent` | function | — |
| `isOutputLineTruncated` | function | Fast check: would OutputLine truncate this content? Counts raw newlines |

---

### `terminalPanel.ts`

Built-in terminal panel toggled with Meta+J.

Uses tmux for shell persistence: a separate tmux server with a per-instance
socket (e.g., "claude-panel-a1b2c3d4") holds the shell session. Each Claude
Code instance gets its own isolated terminal panel that persists within the
session but is destroyed when the instance exits.

Meta+J is bound to detach-client inside tmux, so pressing it returns to
Claude Code while the shell keeps running. Next toggle re-attaches to the
same session.

When tmux is not available, falls back to a non-persistent shell via spawnSync.

Uses the same suspend-Ink pattern as the external editor (promptEditor.ts).

**Lines**: 192  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getTerminalPanelSocket` | function | Get the tmux socket name for the terminal panel. |
| `getTerminalPanel` | function | Return the singleton TerminalPanel, creating it lazily on first use. |

---

### `textHighlighting.ts`

**Lines**: 167  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TextHighlight` | type | — |
| `TextSegment` | type | — |
| `segmentTextByHighlights` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnsiCode` | type |
| `Token` | type |
| `TextHighlight` | type |
| `TextSegment` | type |

---

### `theme.ts`

**Lines**: 640  ·  **Exports**: 7  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Theme` | type | — |
| `THEME_NAMES` | const | — |
| `ThemeName` | type | A renderable theme. Always resolvable to a concrete color palette. |
| `THEME_SETTINGS` | const | A renderable theme. Always resolvable to a concrete color palette. |
| `ThemeSetting` | type | A theme preference as stored in user config. `'auto'` follows the system |
| `getTheme` | function | — |
| `themeColorToAnsi` | function | Converts a theme color to an ANSI escape sequence for use with asciichart. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Theme` | type |
| `ThemeName` | type |
| `ThemeSetting` | type |

---

### `thinking.ts`

**Lines**: 163  ·  **Exports**: 8  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ThinkingConfig` | type | — |
| `isUltrathinkEnabled` | function | Build-time gate (feature) + runtime gate (GrowthBook). The build flag |
| `hasUltrathinkKeyword` | function | Check if text contains the "ultrathink" keyword. |
| `findThinkingTriggerPositions` | function | Find positions of "ultrathink" keyword in text (for UI highlighting/notification) |
| `getRainbowColor` | function | — |
| `modelSupportsThinking` | function | — |
| `modelSupportsAdaptiveThinking` | function | — |
| `shouldEnableThinkingByDefault` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ThinkingConfig` | type |

---

### `timeouts.ts`

Constants for timeout values

**Lines**: 40  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getDefaultBashTimeoutMs` | function | Get the default timeout for bash operations in milliseconds |
| `getMaxBashTimeoutMs` | function | Get the maximum timeout for bash operations in milliseconds |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvLike` | type |

---

### `tmuxSocket.ts`

TMUX SOCKET ISOLATION
=====================
This module manages an isolated tmux socket for Claude's operations.

WHY THIS EXISTS:
Without isolation, Claude could accidentally affect the user's tmux sessions.
For example, running `tmux kill-session` via the Bash tool would kill the
user's current session if they started Claude from within tmux.

HOW IT WORKS:
1. Claude creates its own tmux socket: `claude-<PID>` (e.g., `claude-12345`)
2. ALL Tmux tool commands use this socket via the `-L` flag
3. ALL Bash tool commands inherit TMUX env var pointing to this socket
   (set in Shell.ts via getClaudeTmuxEnv())

This means ANY tmux command run through Claude - whether via the Tmux tool
directly or via Bash - will operate on Claude's isolated socket, NOT the
user's tmux session.

IMPORTANT: The user's original TMUX env var is NOT used. After socket
initialization, getClaudeTmuxEnv() returns a value that overrides the
user's TMUX in all child processes spawned by Shell.ts.

**Lines**: 428  ·  **Exports**: 11  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getClaudeSocketName` | function | Gets the socket name for Claude's isolated tmux session. |
| `getClaudeSocketPath` | function | Gets the socket path if the socket has been initialized. |
| `setClaudeSocketInfo` | function | Sets socket info after initialization. |
| `isSocketInitialized` | function | Returns whether the socket has been initialized. |
| `getClaudeTmuxEnv` | function | — |
| `checkTmuxAvailable` | function | — |
| `isTmuxAvailable` | function | Returns the cached tmux availability status. |
| `markTmuxToolUsed` | function | Marks that the Tmux tool has been used at least once. |
| `hasTmuxToolBeenUsed` | function | Returns whether the Tmux tool has been used at least once. |
| `ensureSocketInitialized` | function | — |
| `resetSocketState` | function | — |

---

### `tokenBudget.ts`

Shorthand (+500k) anchored to start/end to avoid false positives in natural language.
Verbose (use/spend 2M tokens) matches anywhere.

**Lines**: 74  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseTokenBudget` | function | — |
| `findTokenBudgetPositions` | function | — |
| `getBudgetContinuationMessage` | function | — |

---

### `tokens.ts`

**Lines**: 262  ·  **Exports**: 9  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getTokenUsage` | function | — |
| `getTokenCountFromUsage` | function | — |
| `tokenCountFromLastAPIResponse` | function | — |
| `finalContextTokensFromLastResponse` | function | — |
| `messageTokenCountFromLastAPIResponse` | function | — |
| `getCurrentUsage` | function | — |
| `doesMostRecentAssistantMessageExceed200k` | function | — |
| `getAssistantMessageContentLength` | function | — |
| `tokenCountWithEstimation` | function | — |

---

### `toolErrors.ts`

**Lines**: 133  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `formatError` | function | — |
| `getErrorParts` | function | — |
| `formatZodValidationError` | function | — |

---

### `toolPool.ts`

**Lines**: 80  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isPrActivitySubscriptionTool` | function | — |
| `applyCoordinatorToolFilter` | function | — |
| `mergeAndFilterTools` | function | — |

---

### `toolResultStorage.ts`

Utility for persisting large tool results to disk instead of truncating them.

**Lines**: 1041  ·  **Exports**: 29  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TOOL_RESULTS_SUBDIR` | const | — |
| `PERSISTED_OUTPUT_TAG` | const | — |
| `PERSISTED_OUTPUT_CLOSING_TAG` | const | — |
| `TOOL_RESULT_CLEARED_MESSAGE` | const | — |
| `getPersistenceThreshold` | function | — |
| `PersistedToolResult` | type | — |
| `PersistToolResultError` | type | — |
| `getToolResultsDir` | function | Get the tool results directory for this session (projectDir/sessionId/tool-results) |
| `PREVIEW_SIZE_BYTES` | const | — |
| `getToolResultPath` | function | Get the filepath where a tool result would be persisted. |
| `ensureToolResultsDir` | function | Ensure the session-specific tool results directory exists |
| `persistToolResult` | function | — |
| `buildLargeToolResultMessage` | function | Build a message for large tool results with preview |
| `processToolResultBlock` | function | Process a tool result for inclusion in a message. |
| `processPreMappedToolResultBlock` | function | Process a pre-mapped tool result block. Applies persistence for large results |
| `isToolResultContentEmpty` | function | — |
| `generatePreview` | function | Generate a preview of content, truncating at a newline boundary when possible. |
| `isPersistError` | function | Type guard to check if persist result is an error |
| `ContentReplacementState` | type | — |
| `createContentReplacementState` | function | — |
| `cloneContentReplacementState` | function | — |
| `getPerMessageBudgetLimit` | function | — |
| `provisionContentReplacementState` | function | — |
| `ContentReplacementRecord` | type | — |
| `ToolResultReplacementRecord` | type | — |
| `enforceToolResultBudget` | function | — |
| `applyToolResultBudget` | function | — |
| `reconstructContentReplacementState` | function | — |
| `reconstructForSubagentResume` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PersistedToolResult` | type |
| `PersistToolResultError` | type |
| `ContentReplacementState` | type |
| `ContentReplacementRecord` | type |
| `ToolResultReplacementRecord` | type |
| `ToolResultCandidate` | type |
| `CandidatePartition` | type |

---

### `toolSchemaCache.ts`

**Lines**: 27  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getToolSchemaCache` | function | — |
| `clearToolSchemaCache` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CachedSchema` | type |

---

### `toolSearch.ts`

Tool Search utilities for dynamically discovering deferred tools.

When enabled, deferred tools (MCP and shouldDefer tools) are sent with
defer_loading: true and discovered via ToolSearchTool rather than being
loaded upfront.

**Lines**: 757  ·  **Exports**: 13  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getAutoToolSearchCharThreshold` | function | Get the character threshold for auto-enabling tool search for a given model. |
| `ToolSearchMode` | type | — |
| `getToolSearchMode` | function | — |
| `modelSupportsToolReference` | function | — |
| `isToolSearchEnabledOptimistic` | function | — |
| `isToolSearchToolAvailable` | function | — |
| `isToolSearchEnabled` | function | — |
| `isToolReferenceBlock` | function | Check if an object is a tool_reference block. |
| `extractDiscoveredToolNames` | function | — |
| `DeferredToolsDelta` | type | — |
| `DeferredToolsDeltaScanContext` | type | — |
| `isDeferredToolsDeltaEnabled` | function | True → announce deferred tools via persisted delta attachments. |
| `getDeferredToolsDelta` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ToolPermissionContext` | type |
| `Tools` | type |
| `ToolSearchMode` | type |
| `ToolResultBlock` | type |
| `DeferredToolsDelta` | type |
| `DeferredToolsDeltaScanContext` | type |

---

### `transcriptSearch.ts`

**Lines**: 203  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `renderableSearchText` | function | Flatten a RenderableMessage to lowercased searchable text. WeakMap- |
| `toolUseSearchText` | function | Tool invocation display: renderToolUseMessage shows input fields like |
| `toolResultSearchText` | function | Duck-type the tool's native Out for searchable text. Known shapes: |

---

### `treeify.ts`

**Lines**: 171  ·  **Exports**: 3  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TreeNode` | type | — |
| `TreeifyOptions` | type | — |
| `treeify` | function | Custom treeify implementation with Ink theme color support |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TreeNode` | type |
| `TreeifyOptions` | type |
| `TreeCharacters` | type |

---

### `truncate.ts`

Width-aware truncation/wrapping — needs ink/stringWidth (not leaf-safe).

**Lines**: 180  ·  **Exports**: 6  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `truncatePathMiddle` | function | — |
| `truncateToWidth` | function | Truncates a string to fit within a maximum display width, measured in terminal columns. |
| `truncateStartToWidth` | function | Truncates from the start of a string, keeping the tail end. |
| `truncateToWidthNoEllipsis` | function | Truncates a string to fit within a maximum display width, without appending an ellipsis. |
| `truncate` | function | — |
| `wrapText` | function | — |

---

### `unaryLogging.ts`

**Lines**: 40  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CompletionType` | type | — |
| `logUnaryEvent` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `CompletionType` | type |
| `LogEvent` | type |

---

### `undercover.ts`

Undercover mode — safety utilities for contributing to public/open-source repos.

When active, Claude Code adds safety instructions to commit/PR prompts and
strips all attribution to avoid leaking internal model codenames, project
names, or other Anthropic-internal information. The model is not told what
model it is.

Activation:
  - CLAUDE_CODE_UNDERCOVER=1 — force ON (even in internal repos)
  - Otherwise AUTO: active UNLESS the repo remote matches the internal
    allowlist (INTERNAL_MODEL_REPOS in commitAttribution.ts). Safe default
    is ON — Claude may push to public remotes from a CWD that isn't itself
    a git checkout (e.g. /tmp crash repro).
  - There is NO force-OFF. This guards against model codename leaks — if
    we're not confident we're in an internal repo, we stay undercover.

All code paths are gated on process.env.USER_TYPE === 'ant'. Since USER_TYPE is
a build-time --define, the bundler constant-folds these checks and dead-code-
eliminates the ant-only branches from external builds. In external builds every
function in this file reduces to a trivial return.

**Lines**: 90  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isUndercover` | function | — |
| `getUndercoverInstructions` | function | — |
| `shouldShowUndercoverAutoNotice` | function | — |

---

### `user.ts`

**Lines**: 195  ·  **Exports**: 7  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `GitHubActionsMetadata` | type | GitHub Actions metadata when running in CI |
| `CoreUserData` | type | Core user data used as base for all analytics providers. |
| `initUser` | function | Initialize user data asynchronously. Should be called early in startup. |
| `resetUserCache` | function | Reset all user data caches. Call on auth changes (login/logout/account switch) |
| `getCoreUserData` | const | Get core user data. |
| `getUserForGrowthBook` | function | Get user data for GrowthBook (same as core data with analytics metadata). |
| `getGitEmail` | const | Get the user's git email from `git config user.email`. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `GitHubActionsMetadata` | type |
| `CoreUserData` | type |

---

### `userAgent.ts`

User-Agent string helpers.

Kept dependency-free so SDK-bundled code (bridge, cli/transports) can
import without pulling in auth.ts and its transitive dependency tree.

**Lines**: 11  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getClaudeCodeUserAgent` | function | — |

---

### `userPromptKeywords.ts`

Checks if input matches negative keyword patterns

**Lines**: 28  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `matchesNegativeKeyword` | function | Checks if input matches negative keyword patterns |
| `matchesKeepGoingKeyword` | function | Checks if input matches keep going/continuation patterns |

---

### `uuid.ts`

**Lines**: 28  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `validateUuid` | function | Validate uuid |
| `createAgentId` | function | Generate a new agent ID with prefix for consistency with task IDs. |

---

### `warningHandler.ts`

**Lines**: 122  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MAX_WARNING_KEYS` | const | — |
| `resetWarningHandler` | function | — |
| `initializeWarningHandler` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `which.ts`

**Lines**: 83  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `which` | const | — |
| `whichSync` | const | — |

---

### `windowsPaths.ts`

**Lines**: 174  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `setShellIfWindows` | function | If Windows, set the SHELL environment variable to git-bash path. |
| `findGitBashPath` | const | Find the path where `bash.exe` included with git-bash exists, exiting the process if not found. |
| `windowsPathToPosixPath` | const | Convert a Windows path to a POSIX path using pure JS. |
| `posixPathToWindowsPath` | const | Convert a POSIX path to a Windows path using pure JS. |

---

### `withResolvers.ts`

Polyfill for Promise.withResolvers() (ES2024, Node 22+).
package.json declares "engines": { "node": ">=18.0.0" } so we can't use the native one.

**Lines**: 14  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `withResolvers` | function | Polyfill for Promise.withResolvers() (ES2024, Node 22+). |

---

### `words.ts`

Random word slug generator for plan IDs
Inspired by https://github.com/nas5w/random-word-slugs
with Claude-flavored words

**Lines**: 801  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateWordSlug` | function | Generate a random word slug in the format "adjective-verb-noun" |
| `generateShortWordSlug` | function | Generate a shorter random word slug in the format "adjective-noun" |

---

### `workloadContext.ts`

Turn-scoped workload tag via AsyncLocalStorage.

WHY a separate module from bootstrap/state.ts:
bootstrap is transitively imported by src/entrypoints/browser-sdk.ts, and
the browser bundle cannot import Node's async_hooks. This module is only
imported from CLI/SDK code paths that never end up in the browser build.

WHY AsyncLocalStorage (not a global mutable slot):
void-detached background agents (executeForkedSlashCommand, AgentTool)
yield at their first await. The parent turn's synchronous continuation —
including any `finally` block — runs to completion BEFORE the detached
closure resumes. A global setWorkload('cron') at the top of the closure
is deterministically clobbered. ALS captures context at invocation time
and survives every await in that chain, isolated from the parent. Same
pattern as agentContext.ts.

**Lines**: 58  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Workload` | type | Server-side sanitizer (_sanitize_entrypoint in claude_code.py) accepts |
| `WORKLOAD_CRON` | const | Server-side sanitizer (_sanitize_entrypoint in claude_code.py) accepts |
| `getWorkload` | function | — |
| `runWithWorkload` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Workload` | type |

---

### `worktree.ts`

**Lines**: 1520  ·  **Exports**: 20  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `validateWorktreeSlug` | function | — |
| `WorktreeSession` | type | — |
| `getCurrentWorktreeSession` | function | True if git sparse-checkout was applied via settings.worktree.sparsePaths. |
| `restoreWorktreeSession` | function | Restore the worktree session on --resume. The caller must have already |
| `generateTmuxSessionName` | function | — |
| `worktreeBranchName` | function | — |
| `copyWorktreeIncludeFiles` | function | — |
| `parsePRReference` | function | — |
| `isTmuxAvailable` | function | — |
| `getTmuxInstallInstructions` | function | — |
| `createTmuxSessionForWorktree` | function | — |
| `killTmuxSession` | function | — |
| `createWorktreeForSession` | function | — |
| `keepWorktree` | function | — |
| `cleanupWorktree` | function | — |
| `createAgentWorktree` | function | — |
| `removeAgentWorktree` | function | — |
| `cleanupStaleAgentWorktrees` | function | — |
| `hasWorktreeChanges` | function | — |
| `execIntoTmuxWorktree` | function | Fast-path handler for --worktree --tmux. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WorktreeSession` | type |
| `WorktreeCreateResult` | type |

---

### `worktreeModeEnabled.ts`

Worktree mode is now unconditionally enabled for all users.

Previously gated by GrowthBook flag 'tengu_worktree_mode', but the
CACHED_MAY_BE_STALE pattern returns the default (false) on first launch
before the cache is populated, silently swallowing --worktree.
See https://github.com/anthropics/claude-code/issues/27044.

**Lines**: 12  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isWorktreeModeEnabled` | function | — |

---

### `xdg.ts`

XDG Base Directory utilities for Claude CLI Native Installer

Implements the XDG Base Directory specification for organizing
native installer components across appropriate system directories.

@see https://specifications.freedesktop.org/basedir-spec/latest/

**Lines**: 66  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getXDGStateHome` | function | Get XDG state home directory |
| `getXDGCacheHome` | function | Get XDG cache home directory |
| `getXDGDataHome` | function | Get XDG data home directory |
| `getUserBinDir` | function | Get user bin directory (not technically XDG but follows the convention) |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EnvLike` | type |
| `XDGOptions` | type |

---

### `xml.ts`

Escape XML/HTML special characters for safe interpolation into element
text content (between tags). Use when untrusted strings (process stdout,
user input, external data) go inside `<tag>${here}</tag>`.

**Lines**: 17  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `escapeXml` | function | Escape XML/HTML special characters for safe interpolation into element |
| `escapeXmlAttr` | function | Escape for interpolation into a double- or single-quoted attribute value: |

---

### `yaml.ts`

YAML parsing wrapper.

Uses Bun.YAML (built-in, zero-cost) when running under Bun, otherwise falls
back to the `yaml` npm package. The package is lazy-required inside the
non-Bun branch so native Bun builds never load the ~270KB yaml parser.

**Lines**: 16  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `parseYaml` | function | — |

---

### `zodToJsonSchema.ts`

Converts Zod v4 schemas to JSON Schema using native toJSONSchema.

**Lines**: 24  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `JsonSchema7Type` | type | Converts Zod v4 schemas to JSON Schema using native toJSONSchema. |
| `zodToJsonSchema` | function | Converts a Zod v4 schema to JSON Schema format. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `JsonSchema7Type` | type |

---

