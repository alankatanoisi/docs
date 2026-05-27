## `commands`

**Path**: `commands`

**Files**: 15  ·  **Exports**: 24  ·  **Lines**: 5601

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`advisor.ts`](#advisorts) | 110 | 1 | — |
| [`bridge-kick.ts`](#bridge-kickts) | 201 | 1 | — |
| [`brief.ts`](#briefts) | 131 | 1 | — |
| [`commit-push-pr.ts`](#commit-push-prts) | 159 | 1 | — |
| [`commit.ts`](#committs) | 93 | 1 | — |
| [`createMovedToPluginCommand.ts`](#createMovedToPluginCommandts) | 66 | 1 | — |
| [`init-verifiers.ts`](#init-verifiersts) | 263 | 1 | — |
| [`init.ts`](#initts) | 257 | 1 | — |
| [`insights.ts`](#insightsts) | 3201 | 6 | — |
| [`install.tsx`](#installtsx) | 300 | 1 | — |
| [`review.ts`](#reviewts) | 58 | 2 | — |
| [`security-review.ts`](#security-reviewts) | 244 | 1 | — |
| [`statusline.tsx`](#statuslinetsx) | 24 | 1 | — |
| [`ultraplan.tsx`](#ultraplantsx) | 471 | 4 | — |
| [`version.ts`](#versionts) | 23 | 1 | — |

### Subdirectories

- [`add-dir/`](add-dir/README.md) — 3 files
- [`agents/`](agents/README.md) — 2 files
- [`ant-trace/`](ant-trace/README.md)
- [`autofix-pr/`](autofix-pr/README.md)
- [`backfill-sessions/`](backfill-sessions/README.md)
- [`branch/`](branch/README.md) — 2 files
- [`break-cache/`](break-cache/README.md)
- [`bridge/`](bridge/README.md) — 2 files
- [`btw/`](btw/README.md) — 2 files
- [`bughunter/`](bughunter/README.md)
- [`chrome/`](chrome/README.md) — 2 files
- [`clear/`](clear/README.md) — 4 files
- [`color/`](color/README.md) — 2 files
- [`compact/`](compact/README.md) — 2 files
- [`config/`](config/README.md) — 2 files
- [`context/`](context/README.md) — 3 files
- [`copy/`](copy/README.md) — 2 files
- [`cost/`](cost/README.md) — 2 files
- [`ctx_viz/`](ctx_viz/README.md)
- [`debug-tool-call/`](debug-tool-call/README.md)
- [`desktop/`](desktop/README.md) — 2 files
- [`diff/`](diff/README.md) — 2 files
- [`doctor/`](doctor/README.md) — 2 files
- [`effort/`](effort/README.md) — 2 files
- [`env/`](env/README.md)
- [`exit/`](exit/README.md) — 2 files
- [`export/`](export/README.md) — 2 files
- [`extra-usage/`](extra-usage/README.md) — 4 files
- [`fast/`](fast/README.md) — 2 files
- [`feedback/`](feedback/README.md) — 2 files
- [`files/`](files/README.md) — 2 files
- [`good-claude/`](good-claude/README.md)
- [`heapdump/`](heapdump/README.md) — 2 files
- [`help/`](help/README.md) — 2 files
- [`hooks/`](hooks/README.md) — 2 files
- [`ide/`](ide/README.md) — 2 files
- [`install-github-app/`](install-github-app/README.md) — 14 files
- [`install-slack-app/`](install-slack-app/README.md) — 2 files
- [`issue/`](issue/README.md)
- [`keybindings/`](keybindings/README.md) — 2 files
- [`login/`](login/README.md) — 2 files
- [`logout/`](logout/README.md) — 2 files
- [`mcp/`](mcp/README.md) — 4 files
- [`memory/`](memory/README.md) — 2 files
- [`mobile/`](mobile/README.md) — 2 files
- [`mock-limits/`](mock-limits/README.md)
- [`model/`](model/README.md) — 2 files
- [`oauth-refresh/`](oauth-refresh/README.md)
- [`onboarding/`](onboarding/README.md)
- [`output-style/`](output-style/README.md) — 2 files
- [`passes/`](passes/README.md) — 2 files
- [`perf-issue/`](perf-issue/README.md)
- [`permissions/`](permissions/README.md) — 2 files
- [`plan/`](plan/README.md) — 2 files
- [`plugin/`](plugin/README.md) — 17 files
- [`pr_comments/`](pr_comments/README.md) — 1 files
- [`privacy-settings/`](privacy-settings/README.md) — 2 files
- [`rate-limit-options/`](rate-limit-options/README.md) — 2 files
- [`release-notes/`](release-notes/README.md) — 2 files
- [`reload-plugins/`](reload-plugins/README.md) — 2 files
- [`remote-env/`](remote-env/README.md) — 2 files
- [`remote-setup/`](remote-setup/README.md) — 3 files
- [`rename/`](rename/README.md) — 3 files
- [`reset-limits/`](reset-limits/README.md)
- [`resume/`](resume/README.md) — 2 files
- [`review/`](review/README.md) — 4 files
- [`rewind/`](rewind/README.md) — 2 files
- [`sandbox-toggle/`](sandbox-toggle/README.md) — 2 files
- [`session/`](session/README.md) — 2 files
- [`share/`](share/README.md)
- [`skills/`](skills/README.md) — 2 files
- [`stats/`](stats/README.md) — 2 files
- [`status/`](status/README.md) — 2 files
- [`stickers/`](stickers/README.md) — 2 files
- [`summary/`](summary/README.md)
- [`tag/`](tag/README.md) — 2 files
- [`tasks/`](tasks/README.md) — 2 files
- [`teleport/`](teleport/README.md)
- [`terminalSetup/`](terminalSetup/README.md) — 2 files
- [`theme/`](theme/README.md) — 2 files
- [`thinkback/`](thinkback/README.md) — 2 files
- [`thinkback-play/`](thinkback-play/README.md) — 2 files
- [`upgrade/`](upgrade/README.md) — 2 files
- [`usage/`](usage/README.md) — 2 files
- [`vim/`](vim/README.md) — 2 files
- [`voice/`](voice/README.md) — 2 files

### `advisor.ts`

**Lines**: 110  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (advisor)` | default-export | — |

---

### `bridge-kick.ts`

**Lines**: 201  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (bridgeKick)` | default-export | — |

---

### `brief.ts`

**Lines**: 131  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (brief)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `BriefConfig` | type |

---

### `commit-push-pr.ts`

**Lines**: 159  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (command)` | default-export | — |

---

### `commit.ts`

**Lines**: 93  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (command)` | default-export | — |

---

### `createMovedToPluginCommand.ts`

**Lines**: 66  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createMovedToPluginCommand` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Options` | type |

---

### `init-verifiers.ts`

**Lines**: 263  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (command)` | default-export | — |

---

### `init.ts`

**Lines**: 257  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (command)` | default-export | — |

---

### `insights.ts`

**Lines**: 3201  ·  **Exports**: 6  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `deduplicateSessionBranches` | function | — |
| `detectMultiClauding` | function | Detects multi-clauding (using multiple Claude sessions concurrently). |
| `InsightsExport` | type | Structured export format for claudescope consumption |
| `buildExportData` | function | Build export data from already-computed values. |
| `generateUsageReport` | function | — |
| `default (usageReport)` | default-export | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `RemoteHostInfo` | type |
| `SessionMeta` | type |
| `SessionFacets` | type |
| `AggregatedData` | type |
| `InsightSection` | type |
| `InsightResults` | type |
| `InsightsExport` | type |
| `LiteSessionInfo` | type |

---

### `install.tsx`

**Lines**: 300  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `install` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `InstallProps` | interface |
| `InstallState` | type |

---

### `review.ts`

**Lines**: 58  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ultrareview` | re-export | — |
| `default (review)` | default-export | — |

---

### `security-review.ts`

**Lines**: 244  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (createMovedToPluginCommand)` | default-export | — |

---

### `statusline.tsx`

**Lines**: 24  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (statusline)` | default-export | — |

---

### `ultraplan.tsx`

**Lines**: 471  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CCR_TERMS_URL` | const | — |
| `buildUltraplanPrompt` | function | Assemble the initial CCR user message. seedPlan and blurb stay outside the |
| `stopUltraplan` | function | — |
| `launchUltraplan` | function | — |

---

### `version.ts`

**Lines**: 23  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `default (version)` | default-export | — |

---

