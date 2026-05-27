### `utils/telemetry`

Beta Session Tracing for Claude Code

**Path**: `utils` › `telemetry`

**Files**: 9  ·  **Exports**: 73  ·  **Lines**: 4053

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`betaSessionTracing.ts`](#betaSessionTracingts) | 492 | 9 | Beta Session Tracing for Claude Code |
| [`bigqueryExporter.ts`](#bigqueryExporterts) | 253 | 1 | — |
| [`events.ts`](#eventsts) | 76 | 2 | — |
| [`instrumentation.ts`](#instrumentationts) | 826 | 5 | — |
| [`logger.ts`](#loggerts) | 27 | 1 | — |
| [`perfettoTracing.ts`](#perfettoTracingts) | 1121 | 22 | Perfetto Tracing for Claude Code (Ant-only) |
| [`pluginTelemetry.ts`](#pluginTelemetryts) | 290 | 14 | Plugin telemetry helpers — shared field builders for plugin lifecycle events. |
| [`sessionTracing.ts`](#sessionTracingts) | 928 | 18 | Session Tracing for Claude Code using OpenTelemetry (BETA) |
| [`skillLoadedEvent.ts`](#skillLoadedEventts) | 40 | 1 | — |

### `betaSessionTracing.ts`

Beta Session Tracing for Claude Code

This module contains beta tracing features enabled when
ENABLE_BETA_TRACING_DETAILED=1 and BETA_TRACING_ENDPOINT are set.

For external users, tracing is enabled in SDK/headless mode, or in
interactive mode when the org is allowlisted via the
tengu_trace_lantern GrowthBook gate.
For ant users, tracing is enabled in all modes.

Visibility Rules:
| Content          | External | Ant  |
|------------------|----------|------|
| System prompts   | ✅                  | ✅   |
| Model output     | ✅                  | ✅   |
| Thinking output  | ❌                  | ✅   |
| Tools            | ✅                  | ✅   |
| new_context      | ✅                  | ✅   |

Features:
- Per-agent message tracking with hash-based deduplication
- System prompt logging (once per unique hash)
- Hook execution spans
- Detailed new_context attributes for LLM requests

**Lines**: 492  ·  **Exports**: 9  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `clearBetaTracingState` | function | Clear tracking state after compaction. |
| `isBetaTracingEnabled` | function | — |
| `truncateContent` | function | Truncate content to fit within Honeycomb limits. |
| `LLMRequestNewContext` | interface | — |
| `addBetaInteractionAttributes` | function | Add beta attributes to an interaction span. |
| `addBetaLLMRequestAttributes` | function | Add beta attributes to an LLM request span. |
| `addBetaLLMResponseAttributes` | function | Add beta attributes to endLLMRequestSpan. |
| `addBetaToolInputAttributes` | function | Add beta attributes to startToolSpan. |
| `addBetaToolResultAttributes` | function | Add beta attributes to endToolSpan. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `APIMessage` | type |
| `FormattedMessages` | interface |
| `LLMRequestNewContext` | interface |

---

### `bigqueryExporter.ts`

**Lines**: 253  ·  **Exports**: 1  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `BigQueryMetricsExporter` | class | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `MetricData` | type |
| `DataPoint` | type |
| `PushMetricExporter` | type |
| `ResourceMetrics` | type |
| `DataPoint` | type |
| `Metric` | type |
| `InternalMetricsPayload` | type |

---

### `events.ts`

**Lines**: 76  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `redactIfDisabled` | function | — |
| `logOTelEvent` | function | — |

---

### `instrumentation.ts`

**Lines**: 826  ·  **Exports**: 5  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `bootstrapTelemetry` | function | — |
| `parseExporterTypes` | function | — |
| `isTelemetryEnabled` | function | — |
| `initializeTelemetry` | function | — |
| `flushTelemetry` | function | Flush all pending telemetry data immediately. |

---

### `logger.ts`

**Lines**: 27  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ClaudeCodeDiagLogger` | class | — |

---

### `perfettoTracing.ts`

Perfetto Tracing for Claude Code (Ant-only)

This module generates traces in the Chrome Trace Event format that can be
viewed in ui.perfetto.dev or Chrome's chrome://tracing.

NOTE: This feature is ant-only and eliminated from external builds.

The trace file includes:
- Agent hierarchy (parent-child relationships in a swarm)
- API requests with TTFT, TTLT, prompt length, cache stats, msg ID, speculative flag
- Tool executions with name, duration, and token usage
- User input waiting time

Usage:
1. Enable via CLAUDE_CODE_PERFETTO_TRACE=1 or CLAUDE_CODE_PERFETTO_TRACE=<path>
2. Optionally set CLAUDE_CODE_PERFETTO_WRITE_INTERVAL_S=<positive integer> to write the
   trace file periodically (default: write only on exit).
3. Run Claude Code normally
4. Trace file is written to ~/.claude/traces/trace-<session-id>.json
   or to the specified path
5. Open in ui.perfetto.dev to visualize

**Lines**: 1121  ·  **Exports**: 22  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `TraceEventPhase` | type | Chrome Trace Event format types |
| `TraceEvent` | type | — |
| `initializePerfettoTracing` | function | Initialize Perfetto tracing |
| `isPerfettoTracingEnabled` | function | Check if Perfetto tracing is enabled |
| `registerAgent` | function | Register a new agent in the trace |
| `unregisterAgent` | function | Unregister an agent from the trace. |
| `startLLMRequestPerfettoSpan` | function | Start an API call span |
| `endLLMRequestPerfettoSpan` | function | End an API call span with response metadata |
| `startToolPerfettoSpan` | function | Start a tool execution span |
| `endToolPerfettoSpan` | function | End a tool execution span |
| `startUserInputPerfettoSpan` | function | Start a user input waiting span |
| `endUserInputPerfettoSpan` | function | End a user input waiting span |
| `emitPerfettoInstant` | function | Emit an instant event (marker) |
| `emitPerfettoCounter` | function | Emit a counter event for tracking metrics over time |
| `startInteractionPerfettoSpan` | function | Start an interaction span (wraps a full user request cycle) |
| `endInteractionPerfettoSpan` | function | End an interaction span |
| `getPerfettoEvents` | function | Get all recorded events (for testing) |
| `resetPerfettoTracer` | function | Reset the tracer state (for testing) |
| `triggerPeriodicWriteForTesting` | function | Trigger a periodic write immediately (for testing) |
| `evictStaleSpansForTesting` | function | Evict stale spans immediately (for testing) |
| `MAX_EVENTS_FOR_TESTING` | const | — |
| `evictOldestEventsForTesting` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TraceEventPhase` | type |
| `TraceEvent` | type |
| `AgentInfo` | type |
| `PendingSpan` | type |

---

### `pluginTelemetry.ts`

Plugin telemetry helpers — shared field builders for plugin lifecycle events.

Implements the twin-column privacy pattern: every user-defined-name field
emits both a raw value (routed to PII-tagged _PROTO_* BQ columns) and a
redacted twin (real name iff marketplace ∈ allowlist, else 'third-party').

plugin_id_hash provides an opaque per-plugin aggregation key with no privacy
dependency — sha256(name@marketplace + FIXED_SALT) truncated to 16 chars.
This answers distinct-count and per-plugin-trend questions that the
redacted column can't, without exposing user-defined names.

**Lines**: 290  ·  **Exports**: 14  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `hashPluginId` | function | — |
| `TelemetryPluginScope` | type | — |
| `getTelemetryPluginScope` | function | — |
| `EnabledVia` | type | How a plugin arrived in the session. Splits self-selected from org-pushed |
| `InvocationTrigger` | type | How a skill/command invocation was triggered. |
| `SkillExecutionContext` | type | Where a skill invocation executes. |
| `InstallSource` | type | How a plugin install was initiated. |
| `getEnabledVia` | function | — |
| `buildPluginTelemetryFields` | function | Common plugin telemetry fields keyed off name@marketplace. Returns the |
| `buildPluginCommandTelemetryFields` | function | — |
| `logPluginsEnabledForSession` | function | — |
| `PluginCommandErrorCategory` | type | Bounded-cardinality error bucket for CLI plugin operation failures. |
| `classifyPluginCommandError` | function | — |
| `logPluginLoadErrors` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |
| `TelemetryPluginScope` | type |
| `EnabledVia` | type |
| `InvocationTrigger` | type |
| `SkillExecutionContext` | type |
| `InstallSource` | type |
| `PluginCommandErrorCategory` | type |

---

### `sessionTracing.ts`

Session Tracing for Claude Code using OpenTelemetry (BETA)

This module provides a high-level API for creating and managing spans
to trace Claude Code workflows. Each user interaction creates a root
interaction span, which contains operation spans (LLM requests, tool calls, etc.).

Requirements:
- Enhanced telemetry is enabled via feature('ENHANCED_TELEMETRY_BETA')
- Configure OTEL_TRACES_EXPORTER (console, otlp, etc.)

**Lines**: 928  ·  **Exports**: 18  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isEnhancedTelemetryEnabled` | function | Check if enhanced telemetry is enabled. |
| `startInteractionSpan` | function | Start an interaction span. This wraps a user request -> Claude response cycle. |
| `endInteractionSpan` | function | — |
| `startLLMRequestSpan` | function | — |
| `endLLMRequestSpan` | function | — |
| `startToolSpan` | function | — |
| `startToolBlockedOnUserSpan` | function | — |
| `endToolBlockedOnUserSpan` | function | — |
| `startToolExecutionSpan` | function | — |
| `endToolExecutionSpan` | function | — |
| `endToolSpan` | function | — |
| `addToolContentEvent` | function | Add a span event with tool content/output data. |
| `getCurrentSpan` | function | — |
| `executeInSpan` | function | — |
| `startHookSpan` | function | — |
| `endHookSpan` | function | — |
| `isBetaTracingEnabled` | re-export | — |
| `type LLMRequestNewContext` | re-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `LLMRequestNewContext` | type |
| `APIMessage` | type |
| `SpanType` | type |
| `SpanContext` | interface |

---

### `skillLoadedEvent.ts`

**Lines**: 40  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `logSkillsLoaded` | function | Logs a tengu_skill_loaded event for each skill available at session startup. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED` | type |

---

