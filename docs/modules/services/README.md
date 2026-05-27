## `services`

Anthropic voice_stream speech-to-text client for push-to-talk.

**Path**: `services`

**Files**: 16  ·  **Exports**: 86  ·  **Lines**: 4922

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`awaySummary.ts`](#awaySummaryts) | 75 | 1 | — |
| [`claudeAiLimits.ts`](#claudeAiLimitsts) | 516 | 13 | — |
| [`claudeAiLimitsHook.ts`](#claudeAiLimitsHookts) | 24 | 1 | — |
| [`diagnosticTracking.ts`](#diagnosticTrackingts) | 398 | 4 | — |
| [`internalLogging.ts`](#internalLoggingts) | 91 | 2 | — |
| [`mcpServerApproval.tsx`](#mcpServerApprovaltsx) | 41 | 1 | — |
| [`mockRateLimits.ts`](#mockRateLimitsts) | 883 | 21 | Mock rate limits for testing [ANT-ONLY] |
| [`notifier.ts`](#notifierts) | 157 | 2 | — |
| [`preventSleep.ts`](#preventSleepts) | 166 | 3 | Prevents macOS from sleeping while Claude is working. |
| [`rateLimitMessages.ts`](#rateLimitMessagests) | 345 | 7 | Centralized rate limit message generation |
| [`rateLimitMocking.ts`](#rateLimitMockingts) | 145 | 5 | Facade for rate limit header processing |
| [`tokenEstimation.ts`](#tokenEstimationts) | 496 | 8 | — |
| [`vcr.ts`](#vcrts) | 407 | 2 | — |
| [`voice.ts`](#voicets) | 526 | 8 | Voice service: audio recording for push-to-talk voice input. |
| [`voiceKeyterms.ts`](#voiceKeytermsts) | 107 | 2 | Voice keyterms for improving STT accuracy in the voice_stream endpoint. |
| [`voiceStreamSTT.ts`](#voiceStreamSTTts) | 545 | 6 | Anthropic voice_stream speech-to-text client for push-to-talk. |

### Subdirectories

- [`AgentSummary/`](AgentSummary/README.md) — 1 files
- [`MagicDocs/`](MagicDocs/README.md) — 2 files
- [`PromptSuggestion/`](PromptSuggestion/README.md) — 2 files
- [`SessionMemory/`](SessionMemory/README.md) — 3 files
- [`analytics/`](analytics/README.md) — 9 files
- [`api/`](api/README.md) — 20 files
- [`autoDream/`](autoDream/README.md) — 4 files
- [`compact/`](compact/README.md) — 11 files
- [`extractMemories/`](extractMemories/README.md) — 2 files
- [`lsp/`](lsp/README.md) — 7 files
- [`mcp/`](mcp/README.md) — 23 files
- [`oauth/`](oauth/README.md) — 5 files
- [`plugins/`](plugins/README.md) — 3 files
- [`policyLimits/`](policyLimits/README.md) — 2 files
- [`remoteManagedSettings/`](remoteManagedSettings/README.md) — 5 files
- [`settingsSync/`](settingsSync/README.md) — 2 files
- [`teamMemorySync/`](teamMemorySync/README.md) — 5 files
- [`tips/`](tips/README.md) — 3 files
- [`toolUseSummary/`](toolUseSummary/README.md) — 1 files
- [`tools/`](tools/README.md) — 4 files

### `awaySummary.ts`

**Lines**: 75  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateAwaySummary` | function | Generates a short session recap for the "while you were away" card. |

---

### `claudeAiLimits.ts`

**Lines**: 516  ·  **Exports**: 13  ·  **Types**: 9

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getRateLimitDisplayName` | function | — |
| `OverageDisabledReason` | type | — |
| `ClaudeAILimits` | type | — |
| `currentLimits` | let | — |
| `getRawUtilization` | function | — |
| `statusListeners` | const | — |
| `emitStatusChange` | function | — |
| `checkQuotaStatus` | function | — |
| `extractQuotaStatusFromHeaders` | function | — |
| `extractQuotaStatusFromError` | function | — |
| `getRateLimitErrorMessage` | re-export | — |
| `getRateLimitWarning` | re-export | — |
| `getUsingOverageText` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `QuotaStatus` | type |
| `RateLimitType` | type |
| `EarlyWarningThreshold` | type |
| `EarlyWarningConfig` | type |
| `OverageDisabledReason` | type |
| `ClaudeAILimits` | type |
| `RawWindowUtilization` | type |
| `RawUtilization` | type |
| `StatusChangeListener` | type |

---

### `claudeAiLimitsHook.ts`

**Lines**: 24  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useClaudeAiLimits` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ClaudeAILimits` | type |

---

### `diagnosticTracking.ts`

**Lines**: 398  ·  **Exports**: 4  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Diagnostic` | interface | — |
| `DiagnosticFile` | interface | — |
| `DiagnosticTrackingService` | class | — |
| `diagnosticTracker` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Diagnostic` | interface |
| `DiagnosticFile` | interface |

---

### `internalLogging.ts`

**Lines**: 91  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getContainerId` | const | Get the OCI container ID from within a running container |
| `logPermissionContextForAnts` | function | Logs an event with the current namespace and tool permission context |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `mcpServerApproval.tsx`

**Lines**: 41  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `handleMcpjsonServerApprovals` | function | Show MCP server approval dialogs for pending project servers. |

---

### `mockRateLimits.ts`

Mock rate limits for testing [ANT-ONLY]
This allows testing various rate limit scenarios without hitting actual limits

⚠️  WARNING: This is for internal testing/demo purposes only!
The mock headers may not exactly match the API specification or real-world behavior.
Always validate against actual API responses before relying on this for production features.

**Lines**: 883  ·  **Exports**: 21  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MockHeaderKey` | type | — |
| `MockScenario` | type | — |
| `setMockHeader` | function | — |
| `addExceededLimit` | function | — |
| `setMockEarlyWarning` | function | — |
| `clearMockEarlyWarning` | function | — |
| `setMockRateLimitScenario` | function | — |
| `getMockHeaderless429Message` | function | — |
| `getMockHeaders` | function | — |
| `getMockStatus` | function | — |
| `clearMockHeaders` | function | — |
| `applyMockHeaders` | function | — |
| `shouldProcessMockLimits` | function | — |
| `getCurrentMockScenario` | function | — |
| `getScenarioDescription` | function | — |
| `setMockSubscriptionType` | function | — |
| `getMockSubscriptionType` | function | — |
| `shouldUseMockSubscription` | function | — |
| `setMockBillingAccess` | function | — |
| `isMockFastModeRateLimitScenario` | function | — |
| `checkMockFastModeRateLimit` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MockHeaders` | type |
| `MockHeaderKey` | type |
| `MockScenario` | type |
| `ExceededLimit` | type |

---

### `notifier.ts`

**Lines**: 157  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `NotificationOptions` | type | — |
| `sendNotification` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `NotificationOptions` | type |

---

### `preventSleep.ts`

Prevents macOS from sleeping while Claude is working.

Uses the built-in `caffeinate` command to create a power assertion that
prevents idle sleep. This keeps the Mac awake during API requests and
tool execution so long-running operations don't get interrupted.

The caffeinate process is spawned with a timeout and periodically restarted.
This provides self-healing behavior: if the Node process is killed with
SIGKILL (which doesn't run cleanup handlers), the orphaned caffeinate will
automatically exit after the timeout expires.

Only runs on macOS - no-op on other platforms.

**Lines**: 166  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `startPreventSleep` | function | Increment the reference count and start preventing sleep if needed. |
| `stopPreventSleep` | function | Decrement the reference count and allow sleep if no more work is pending. |
| `forceStopPreventSleep` | function | Force stop preventing sleep, regardless of reference count. |

---

### `rateLimitMessages.ts`

Centralized rate limit message generation
Single source of truth for all rate limit-related messages

**Lines**: 345  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RATE_LIMIT_ERROR_PREFIXES` | const | All possible rate limit error message prefixes |
| `isRateLimitErrorMessage` | function | Check if a message is a rate limit error |
| `RateLimitMessage` | type | — |
| `getRateLimitMessage` | function | Get the appropriate rate limit message based on limit state |
| `getRateLimitErrorMessage` | function | Get error message for API errors (used in errors.ts) |
| `getRateLimitWarning` | function | Get warning message for UI footer |
| `getUsingOverageText` | function | Get notification text for overage mode transitions |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RateLimitMessage` | type |

---

### `rateLimitMocking.ts`

Facade for rate limit header processing
This isolates mock logic from production code

**Lines**: 145  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `processRateLimitHeaders` | function | Process headers, applying mocks if /mock-limits command is active |
| `shouldProcessRateLimits` | function | Check if we should process rate limits (either real subscriber or /mock-limits command) |
| `checkMockRateLimitError` | function | — |
| `isMockRateLimitError` | function | Check if this is a mock 429 error that shouldn't be retried |
| `shouldProcessMockLimits` | re-export | — |

---

### `tokenEstimation.ts`

**Lines**: 496  ·  **Exports**: 8  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `countTokensWithAPI` | function | — |
| `countMessagesTokensWithAPI` | function | — |
| `roughTokenCountEstimation` | function | — |
| `bytesPerTokenForFileType` | function | Returns an estimated bytes-per-token ratio for a given file extension. |
| `roughTokenCountEstimationForFileType` | function | — |
| `countTokensViaHaikuFallback` | function | — |
| `roughTokenCountEstimationForMessages` | function | — |
| `roughTokenCountEstimationForMessage` | function | — |

---

### `vcr.ts`

**Lines**: 407  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `withVCR` | function | — |
| `withTokenCountVCR` | function | — |

---

### `voice.ts`

Voice service: audio recording for push-to-talk voice input.

Recording uses native audio capture (cpal) on macOS, Linux, and Windows
for in-process mic access. Falls back to SoX `rec` or arecord (ALSA)
on Linux if the native module is unavailable.

**Lines**: 526  ·  **Exports**: 8  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `_resetArecordProbeForTesting` | function | — |
| `_resetAlsaCardsForTesting` | function | — |
| `checkVoiceDependencies` | function | — |
| `RecordingAvailability` | type | — |
| `requestMicrophonePermission` | function | — |
| `checkRecordingAvailability` | function | — |
| `startRecording` | function | — |
| `stopRecording` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AudioNapi` | type |
| `ArecordProbeResult` | type |
| `PackageManagerInfo` | type |
| `RecordingAvailability` | type |

---

### `voiceKeyterms.ts`

Voice keyterms for improving STT accuracy in the voice_stream endpoint.

Provides domain-specific vocabulary hints (Deepgram "keywords") so the STT
engine correctly recognises coding terminology, project names, and branch
names that would otherwise be misheard.

**Lines**: 107  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `splitIdentifier` | function | Split an identifier (camelCase, PascalCase, kebab-case, snake_case, or |
| `getVoiceKeyterms` | function | — |

---

### `voiceStreamSTT.ts`

Anthropic voice_stream speech-to-text client for push-to-talk.

Only reachable in ant builds (gated by feature('VOICE_MODE') in useVoice.ts import).

Connects to Anthropic's voice_stream WebSocket endpoint using the same
OAuth credentials as Claude Code.  The endpoint uses conversation_engine
backed models for speech-to-text.  Designed for hold-to-talk: hold the
keybinding to record, release to stop and submit.

The wire protocol uses JSON control messages (KeepAlive, CloseStream) and
binary audio frames.  The server responds with TranscriptText and
TranscriptEndpoint JSON messages.

**Lines**: 545  ·  **Exports**: 6  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FINALIZE_TIMEOUTS_MS` | const | — |
| `VoiceStreamCallbacks` | type | — |
| `FinalizeSource` | type | — |
| `VoiceStreamConnection` | type | — |
| `isVoiceStreamAvailable` | function | — |
| `connectVoiceStream` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `VoiceStreamCallbacks` | type |
| `FinalizeSource` | type |
| `VoiceStreamConnection` | type |
| `VoiceStreamTranscriptText` | type |
| `VoiceStreamTranscriptEndpoint` | type |
| `VoiceStreamTranscriptError` | type |
| `VoiceStreamMessage` | type |

---

