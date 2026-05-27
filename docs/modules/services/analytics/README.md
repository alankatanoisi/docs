### `services/analytics`

Analytics service - public API for event logging

**Path**: `services` › `analytics`

**Files**: 9  ·  **Exports**: 68  ·  **Lines**: 4049

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`config.ts`](#configts) | 39 | 2 | Shared analytics configuration |
| [`datadog.ts`](#datadogts) | 308 | 3 | — |
| [`firstPartyEventLogger.ts`](#firstPartyEventLoggerts) | 450 | 10 | — |
| [`firstPartyEventLoggingExporter.ts`](#firstPartyEventLoggingExporterts) | 807 | 1 | — |
| [`growthbook.ts`](#growthbookts) | 1156 | 22 | — |
| [`index.ts`](#indexts) | 174 | 8 | Analytics service - public API for event logging |
| [`metadata.ts`](#metadatats) | 974 | 18 | Shared event metadata enrichment for analytics systems |
| [`sink.ts`](#sinkts) | 115 | 2 | Analytics sink implementation |
| [`sinkKillswitch.ts`](#sinkKillswitchts) | 26 | 2 | — |

### `config.ts`

Shared analytics configuration

Common logic for determining when analytics should be disabled
across all analytics systems (Datadog, 1P)

**Lines**: 39  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isAnalyticsDisabled` | function | — |
| `isFeedbackSurveyDisabled` | function | — |

---

### `datadog.ts`

**Lines**: 308  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initializeDatadog` | const | — |
| `shutdownDatadog` | function | Flush remaining Datadog logs and shut down. |
| `trackDatadogEvent` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DatadogLog` | type |

---

### `firstPartyEventLogger.ts`

**Lines**: 450  ·  **Exports**: 10  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EventSamplingConfig` | type | Configuration for sampling individual event types. |
| `getEventSamplingConfig` | function | Get the event sampling configuration from GrowthBook. |
| `shouldSampleEvent` | function | — |
| `shutdown1PEventLogging` | function | Flush and shutdown the 1P event logger. |
| `is1PEventLoggingEnabled` | function | — |
| `logEventTo1P` | function | — |
| `GrowthBookExperimentData` | type | GrowthBook experiment event data for logging |
| `logGrowthBookExperimentTo1P` | function | — |
| `initialize1PEventLogging` | function | — |
| `reinitialize1PEventLoggingIfConfigChanged` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `EventSamplingConfig` | type |
| `BatchConfig` | type |
| `GrowthBookExperimentData` | type |

---

### `firstPartyEventLoggingExporter.ts`

**Lines**: 807  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FirstPartyEventLoggingExporter` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FirstPartyEventLoggingEvent` | type |
| `FirstPartyEventLoggingPayload` | type |

---

### `growthbook.ts`

**Lines**: 1156  ·  **Exports**: 22  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `GrowthBookUserAttributes` | type | User attributes sent to GrowthBook for targeting. |
| `onGrowthBookRefresh` | function | — |
| `hasGrowthBookEnvOverride` | function | Check if a feature has an env-var override (CLAUDE_INTERNAL_FC_OVERRIDES). |
| `getAllGrowthBookFeatures` | function | Enumerate all known GrowthBook features and their current resolved values |
| `getGrowthBookConfigOverrides` | function | — |
| `setGrowthBookConfigOverride` | function | — |
| `clearGrowthBookConfigOverrides` | function | — |
| `getApiBaseUrlHost` | function | — |
| `initializeGrowthBook` | const | Initialize GrowthBook client (blocks until ready) |
| `getFeatureValue_DEPRECATED` | function | @deprecated Use getFeatureValue_CACHED_MAY_BE_STALE instead, which is non-blocking. |
| `getFeatureValue_CACHED_MAY_BE_STALE` | function | — |
| `getFeatureValue_CACHED_WITH_REFRESH` | function | — |
| `checkStatsigFeatureGate_CACHED_MAY_BE_STALE` | function | — |
| `checkSecurityRestrictionGate` | function | — |
| `checkGate_CACHED_OR_BLOCKING` | function | — |
| `refreshGrowthBookAfterAuthChange` | function | — |
| `resetGrowthBook` | function | Reset GrowthBook client state (primarily for testing) |
| `refreshGrowthBookFeatures` | function | — |
| `setupPeriodicGrowthBookRefresh` | function | — |
| `stopPeriodicGrowthBookRefresh` | function | Stop periodic refresh (for testing or cleanup) |
| `getDynamicConfig_BLOCKS_ON_INIT` | function | Get a dynamic config value - blocks until GrowthBook is initialized. |
| `getDynamicConfig_CACHED_MAY_BE_STALE` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `GitHubActionsMetadata` | type |
| `GrowthBookUserAttributes` | type |
| `MalformedFeatureDefinition` | type |
| `StoredExperimentData` | type |
| `GrowthBookRefreshListener` | type |

---

### `index.ts`

Analytics service - public API for event logging

This module serves as the main entry point for analytics events in Claude CLI.

DESIGN: This module has NO dependencies to avoid import cycles.
Events are queued until attachAnalyticsSink() is called during app initialization.
The sink handles routing to Datadog and 1P event logging.
Marker type for verifying analytics metadata doesn't contain sensitive data

This type forces explicit verification that string values being logged
don't contain code snippets, file paths, or other sensitive information.

Usage: `myString as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`

**Lines**: 174  ·  **Exports**: 8  ·  **Types**: 5

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type | — |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type | — |
| `stripProtoFields` | function | — |
| `AnalyticsSink` | type | Sink interface for the analytics backend |
| `attachAnalyticsSink` | function | — |
| `logEvent` | function | — |
| `logEventAsync` | function | — |
| `_resetForTesting` | function | Reset analytics state for testing purposes only. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `LogEventMetadata` | type |
| `QueuedEvent` | type |
| `AnalyticsSink` | type |

---

### `metadata.ts`

Shared event metadata enrichment for analytics systems

This module provides a single source of truth for collecting and formatting
event metadata across all analytics systems (Datadog, 1P).

**Lines**: 974  ·  **Exports**: 18  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type | — |
| `sanitizeToolNameForAnalytics` | function | — |
| `isToolDetailsLoggingEnabled` | function | — |
| `isAnalyticsToolDetailsLoggingEnabled` | function | — |
| `mcpToolDetailsForAnalytics` | function | Spreadable helper for logEvent payloads — returns {mcpServerName, mcpToolName} |
| `extractMcpToolDetails` | function | — |
| `extractSkillName` | function | — |
| `extractToolInputForTelemetry` | function | — |
| `getFileExtensionForAnalytics` | function | — |
| `getFileExtensionsFromBashCommand` | function | — |
| `EnvContext` | type | Environment context metadata |
| `ProcessMetrics` | type | Process metrics included with all analytics events. |
| `EventMetadata` | type | Core event metadata shared across all analytics systems |
| `EnrichMetadataOptions` | type | Options for enriching event metadata |
| `getEventMetadata` | function | — |
| `FirstPartyEventLoggingCoreMetadata` | type | Core event metadata for 1P event logging (snake_case format). |
| `FirstPartyEventLoggingMetadata` | type | Complete event logging metadata format for 1P events. |
| `to1PEventFormat` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `EnvContext` | type |
| `ProcessMetrics` | type |
| `EventMetadata` | type |
| `EnrichMetadataOptions` | type |
| `FirstPartyEventLoggingCoreMetadata` | type |
| `FirstPartyEventLoggingMetadata` | type |

---

### `sink.ts`

Analytics sink implementation

This module contains the actual analytics routing logic and should be
initialized during app startup. It routes events to Datadog and 1P event
logging.

Usage: Call initializeAnalyticsSink() during app startup to attach the sink.

**Lines**: 115  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `initializeAnalyticsGates` | function | — |
| `initializeAnalyticsSink` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LogEventMetadata` | type |

---

### `sinkKillswitch.ts`

**Lines**: 26  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SinkName` | type | — |
| `isSinkKilled` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SinkName` | type |

---

