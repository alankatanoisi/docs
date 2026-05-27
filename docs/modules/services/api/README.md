### `services/api`

Files API client for managing files

**Path**: `services` › `api`

**Files**: 20  ·  **Exports**: 150  ·  **Lines**: 10497

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`adminRequests.ts`](#adminRequeststs) | 120 | 8 | — |
| [`bootstrap.ts`](#bootstrapts) | 142 | 1 | — |
| [`claude.ts`](#claudets) | 3420 | 21 | — |
| [`client.ts`](#clientts) | 390 | 2 | — |
| [`dumpPrompts.ts`](#dumpPromptsts) | 227 | 7 | — |
| [`emptyUsage.ts`](#emptyUsagets) | 23 | 1 | — |
| [`errors.ts`](#errorsts) | 1208 | 32 | — |
| [`errorUtils.ts`](#errorUtilsts) | 261 | 5 | — |
| [`filesApi.ts`](#filesApits) | 749 | 13 | Files API client for managing files |
| [`firstTokenDate.ts`](#firstTokenDatets) | 61 | 1 | — |
| [`grove.ts`](#grovets) | 358 | 10 | — |
| [`logging.ts`](#loggingts) | 789 | 5 | — |
| [`metricsOptOut.ts`](#metricsOptOutts) | 160 | 2 | — |
| [`overageCreditGrant.ts`](#overageCreditGrantts) | 138 | 5 | — |
| [`promptCacheBreakDetection.ts`](#promptCacheBreakDetectionts) | 728 | 8 | — |
| [`referral.ts`](#referralts) | 282 | 9 | — |
| [`sessionIngress.ts`](#sessionIngressts) | 515 | 6 | — |
| [`ultrareviewQuota.ts`](#ultrareviewQuotats) | 39 | 2 | — |
| [`usage.ts`](#usagets) | 64 | 4 | — |
| [`withRetry.ts`](#withRetryts) | 823 | 8 | — |

### `adminRequests.ts`

**Lines**: 120  ·  **Exports**: 8  ·  **Types**: 6

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AdminRequestType` | type | — |
| `AdminRequestStatus` | type | — |
| `AdminRequestSeatUpgradeDetails` | type | — |
| `AdminRequestCreateParams` | type | — |
| `AdminRequest` | type | — |
| `createAdminRequest` | function | — |
| `getMyAdminRequests` | function | Get pending admin request of a specific type for the current user. |
| `checkAdminRequestEligibility` | function | Check if a specific admin request type is allowed for this org. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AdminRequestType` | type |
| `AdminRequestStatus` | type |
| `AdminRequestSeatUpgradeDetails` | type |
| `AdminRequestCreateParams` | type |
| `AdminRequest` | type |
| `AdminRequestEligibilityResponse` | type |

---

### `bootstrap.ts`

**Lines**: 142  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `fetchBootstrapData` | function | Fetch bootstrap data from the API and persist to disk cache. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `BootstrapResponse` | type |

---

### `claude.ts`

**Lines**: 3420  ·  **Exports**: 21  ·  **Types**: 23

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getExtraBodyParams` | function | — |
| `getPromptCachingEnabled` | function | — |
| `getCacheControl` | function | — |
| `configureTaskBudgetParams` | function | — |
| `getAPIMetadata` | function | — |
| `verifyApiKey` | function | — |
| `userMessageToMessageParam` | function | — |
| `assistantMessageToMessageParam` | function | — |
| `Options` | type | — |
| `queryModelWithoutStreaming` | function | — |
| `stripExcessMediaItems` | function | Ensures messages contain at most `limit` media items (images + documents). |
| `cleanupStream` | function | Cleans up stream resources to prevent memory leaks. |
| `updateUsage` | function | — |
| `accumulateUsage` | function | Accumulates usage from one message into a total usage object. |
| `addCacheBreakpoints` | function | — |
| `buildSystemPromptBlocks` | function | — |
| `queryHaiku` | function | — |
| `queryWithModel` | function | Query a specific model through the Claude Code infrastructure. |
| `MAX_NON_STREAMING_TOKENS` | const | — |
| `adjustParamsForNonStreaming` | function | — |
| `getMaxOutputTokensForModel` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `QueryChainTracking` | type |
| `Tool` | type |
| `ToolPermissionContext` | type |
| `Tools` | type |
| `ConnectorTextBlock` | type |
| `ConnectorTextDelta` | type |
| `CacheScope` | type |
| `SystemPrompt` | type |
| `ThinkingConfig` | type |
| `LLMRequestNewContext` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `GlobalCacheStrategy` | type |
| `NonNullableUsage` | type |
| `RetryContext` | type |
| `JsonValue` | type |
| `JsonObject` | type |
| `JsonArray` | type |
| `TaskBudgetParam` | type |
| `Options` | type |
| `CachedMCEditsBlock` | type |
| `CachedMCPinnedEdits` | type |
| `HaikuOptions` | type |
| `QueryWithModelOptions` | type |

---

### `client.ts`

**Lines**: 390  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getAnthropicClient` | function | — |
| `CLIENT_REQUEST_ID_HEADER` | const | — |

---

### `dumpPrompts.ts`

**Lines**: 227  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getLastApiRequests` | function | — |
| `clearApiRequestCache` | function | — |
| `clearDumpState` | function | — |
| `clearAllDumpState` | function | — |
| `addApiRequestToCache` | function | — |
| `getDumpPromptsPath` | function | — |
| `createDumpPromptsFetch` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DumpState` | type |

---

### `emptyUsage.ts`

**Lines**: 23  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EMPTY_USAGE` | const | Zero-initialized usage object. Extracted from logging.ts so that |

---

### `errors.ts`

**Lines**: 1208  ·  **Exports**: 32  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `API_ERROR_MESSAGE_PREFIX` | const | — |
| `startsWithApiErrorPrefix` | function | — |
| `PROMPT_TOO_LONG_ERROR_MESSAGE` | const | — |
| `isPromptTooLongMessage` | function | — |
| `parsePromptTooLongTokenCounts` | function | — |
| `getPromptTooLongTokenGap` | function | — |
| `isMediaSizeError` | function | — |
| `isMediaSizeErrorMessage` | function | — |
| `CREDIT_BALANCE_TOO_LOW_ERROR_MESSAGE` | const | — |
| `INVALID_API_KEY_ERROR_MESSAGE` | const | — |
| `INVALID_API_KEY_ERROR_MESSAGE_EXTERNAL` | const | — |
| `ORG_DISABLED_ERROR_MESSAGE_ENV_KEY_WITH_OAUTH` | const | — |
| `ORG_DISABLED_ERROR_MESSAGE_ENV_KEY` | const | — |
| `TOKEN_REVOKED_ERROR_MESSAGE` | const | — |
| `CCR_AUTH_ERROR_MESSAGE` | const | — |
| `REPEATED_529_ERROR_MESSAGE` | const | — |
| `CUSTOM_OFF_SWITCH_MESSAGE` | const | — |
| `API_TIMEOUT_ERROR_MESSAGE` | const | — |
| `getPdfTooLargeErrorMessage` | function | — |
| `getPdfPasswordProtectedErrorMessage` | function | — |
| `getPdfInvalidErrorMessage` | function | — |
| `getImageTooLargeErrorMessage` | function | — |
| `getRequestTooLargeErrorMessage` | function | — |
| `OAUTH_ORG_NOT_ALLOWED_ERROR_MESSAGE` | const | — |
| `getTokenRevokedErrorMessage` | function | — |
| `getOauthOrgNotAllowedErrorMessage` | function | — |
| `isValidAPIMessage` | function | Type guard to check if a value is a valid Message response from the API |
| `extractUnknownErrorFormat` | function | Given a response that doesn't look quite right, see if it contains any known error types we can extr |
| `getAssistantMessageFromError` | function | — |
| `classifyAPIError` | function | Classifies an API error into a specific error type for analytics tracking. |
| `categorizeRetryableAPIError` | function | — |
| `getErrorMessageIfRefusal` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `ClaudeAILimits` | type |
| `OverageDisabledReason` | type |
| `AmazonError` | type |

---

### `errorUtils.ts`

**Lines**: 261  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ConnectionErrorDetails` | type | — |
| `extractConnectionErrorDetails` | function | Extracts connection error details from the error cause chain. |
| `getSSLErrorHint` | function | — |
| `sanitizeAPIError` | function | Detects if an error message contains HTML content (e.g., CloudFlare error pages) |
| `formatAPIError` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ConnectionErrorDetails` | type |
| `NestedAPIError` | type |

---

### `filesApi.ts`

Files API client for managing files

This module provides functionality to download and upload files to Anthropic Public Files API.
Used by the Claude Code agent to download file attachments at session startup.

API Reference: https://docs.anthropic.com/en/api/files-content

**Lines**: 749  ·  **Exports**: 13  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `File` | type | File specification parsed from CLI args |
| `FilesApiConfig` | type | Configuration for the files API client |
| `DownloadResult` | type | Result of a file download operation |
| `downloadFile` | function | — |
| `buildDownloadPath` | function | Normalizes a relative path, strips redundant prefixes, and builds the full |
| `downloadAndSaveFile` | function | — |
| `downloadSessionFiles` | function | — |
| `UploadResult` | type | Result of a file upload operation |
| `uploadFile` | function | — |
| `uploadSessionFiles` | function | — |
| `FileMetadata` | type | File metadata returned from listFilesCreatedAfter |
| `listFilesCreatedAfter` | function | — |
| `parseFileSpecs` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `File` | type |
| `FilesApiConfig` | type |
| `DownloadResult` | type |
| `RetryResult` | type |
| `UploadResult` | type |
| `FileMetadata` | type |

---

### `firstTokenDate.ts`

**Lines**: 61  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `fetchAndStoreClaudeCodeFirstTokenDate` | function | Fetch the user's first Claude Code token date and store in config. |

---

### `grove.ts`

**Lines**: 358  ·  **Exports**: 10  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AccountSettings` | type | — |
| `GroveConfig` | type | — |
| `ApiResult` | type | Result type that distinguishes between API failure and success. |
| `getGroveSettings` | const | — |
| `markGroveNoticeViewed` | function | Mark that the Grove notice has been viewed by the user |
| `updateGroveSettings` | function | Update Grove settings for the user account |
| `isQualifiedForGrove` | function | — |
| `getGroveNoticeConfig` | const | Get Grove Statsig configuration from the API. |
| `calculateShouldShowGrove` | function | Determines whether the Grove dialog should be shown. |
| `checkGroveForNonInteractive` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AccountSettings` | type |
| `GroveConfig` | type |
| `ApiResult` | type |

---

### `logging.ts`

**Lines**: 789  ·  **Exports**: 5  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `GlobalCacheStrategy` | type | — |
| `logAPIQuery` | function | — |
| `logAPIError` | function | — |
| `logAPISuccessAndDuration` | function | — |
| `EMPTY_USAGE` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Span` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `GlobalCacheStrategy` | type |
| `KnownGateway` | type |

---

### `metricsOptOut.ts`

**Lines**: 160  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `checkMetricsEnabled` | function | — |
| `_clearMetricsEnabledCacheForTesting` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MetricsEnabledResponse` | type |
| `MetricsStatus` | type |

---

### `overageCreditGrant.ts`

**Lines**: 138  ·  **Exports**: 5  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OverageCreditGrantInfo` | type | — |
| `getCachedOverageCreditGrant` | function | Get cached grant info. Returns null if no cache or cache is stale. |
| `invalidateOverageCreditGrantCache` | function | Drop the current org's cached entry so the next read refetches. |
| `refreshOverageCreditGrantCache` | function | Fetch and cache grant info. Fire-and-forget; call when an upsell surface |
| `formatGrantAmount` | function | Format the grant amount for display. Returns null if amount isn't available |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `OverageCreditGrantInfo` | type |
| `CachedGrantEntry` | type |

---

### `promptCacheBreakDetection.ts`

**Lines**: 728  ·  **Exports**: 8  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CACHE_TTL_1HOUR_MS` | const | — |
| `PromptStateSnapshot` | type | Extended tracking snapshot — everything that could affect the server-side |
| `recordPromptState` | function | Phase 1 (pre-call): Record the current prompt/tool state and detect what changed. |
| `checkResponseForCacheBreak` | function | Phase 2 (post-call): Check the API response's cache tokens to determine |
| `notifyCacheDeletion` | function | Call when cached microcompact sends cache_edits deletions. |
| `notifyCompaction` | function | Call after compaction to reset the cache read baseline. |
| `cleanupAgentTracking` | function | — |
| `resetPromptCacheBreakDetection` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `PreviousState` | type |
| `PendingChanges` | type |
| `PromptStateSnapshot` | type |

---

### `referral.ts`

**Lines**: 282  ·  **Exports**: 9  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `fetchReferralEligibility` | function | — |
| `fetchReferralRedemptions` | function | — |
| `checkCachedPassesEligibility` | function | Check cached passes eligibility from GlobalConfig |
| `formatCreditAmount` | function | — |
| `getCachedReferrerReward` | function | Get cached referrer reward info from eligibility cache |
| `getCachedRemainingPasses` | function | Get the cached remaining passes count from eligibility cache |
| `fetchAndStorePassesEligibility` | function | Fetch passes eligibility and store in GlobalConfig |
| `getCachedOrFetchPassesEligibility` | function | — |
| `prefetchPassesEligibility` | function | Prefetch passes eligibility on startup |

---

### `sessionIngress.ts`

**Lines**: 515  ·  **Exports**: 6  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `appendSessionLog` | function | Append a log entry to the session using JWT token |
| `getSessionLogs` | function | Get all session logs for hydration |
| `getSessionLogsViaOAuth` | function | Get all session logs for hydration via OAuth |
| `getTeleportEvents` | function | — |
| `clearSession` | function | Clear cached state for a session |
| `clearAllSessions` | function | Clear all cached session state (all sessions). |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SessionIngressError` | interface |
| `TeleportEventsResponse` | type |

---

### `ultrareviewQuota.ts`

**Lines**: 39  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `UltrareviewQuotaResponse` | type | — |
| `fetchUltrareviewQuota` | function | Peek the ultrareview quota for display and nudge decisions. Consume |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `UltrareviewQuotaResponse` | type |

---

### `usage.ts`

**Lines**: 64  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `RateLimit` | type | — |
| `ExtraUsage` | type | — |
| `Utilization` | type | — |
| `fetchUtilization` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RateLimit` | type |
| `ExtraUsage` | type |
| `Utilization` | type |

---

### `withRetry.ts`

**Lines**: 823  ·  **Exports**: 8  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BASE_DELAY_MS` | const | — |
| `RetryContext` | interface | — |
| `CannotRetryError` | class | — |
| `FallbackTriggeredError` | class | — |
| `getRetryDelay` | function | — |
| `parseMaxTokensContextOverflowError` | function | — |
| `is529Error` | function | — |
| `getDefaultMaxRetries` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `CooldownReason` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `RetryContext` | interface |
| `RetryOptions` | interface |

---

