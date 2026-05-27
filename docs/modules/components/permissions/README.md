### `components/permissions`

**Path**: `components` › `permissions`

**Files**: 15  ·  **Exports**: 26  ·  **Lines**: 2743

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`FallbackPermissionRequest.tsx`](#FallbackPermissionRequesttsx) | 333 | 1 | — |
| [`hooks.ts`](#hooksts) | 210 | 2 | — |
| [`PermissionDecisionDebugInfo.tsx`](#PermissionDecisionDebugInfotsx) | 460 | 1 | — |
| [`PermissionDialog.tsx`](#PermissionDialogtsx) | 72 | 1 | — |
| [`PermissionExplanation.tsx`](#PermissionExplanationtsx) | 272 | 2 | — |
| [`PermissionPrompt.tsx`](#PermissionPrompttsx) | 336 | 5 | — |
| [`PermissionRequest.tsx`](#PermissionRequesttsx) | 217 | 3 | — |
| [`PermissionRequestTitle.tsx`](#PermissionRequestTitletsx) | 66 | 1 | — |
| [`PermissionRuleExplanation.tsx`](#PermissionRuleExplanationtsx) | 121 | 2 | — |
| [`SandboxPermissionRequest.tsx`](#SandboxPermissionRequesttsx) | 163 | 2 | — |
| [`shellPermissionHelpers.tsx`](#shellPermissionHelperstsx) | 164 | 1 | — |
| [`useShellPermissionFeedback.ts`](#useShellPermissionFeedbackts) | 149 | 1 | — |
| [`utils.ts`](#utilsts) | 26 | 1 | — |
| [`WorkerBadge.tsx`](#WorkerBadgetsx) | 49 | 2 | — |
| [`WorkerPendingPermission.tsx`](#WorkerPendingPermissiontsx) | 105 | 1 | — |

### Subdirectories

- [`AskUserQuestionPermissionRequest/`](AskUserQuestionPermissionRequest/README.md) — 7 files
- [`BashPermissionRequest/`](BashPermissionRequest/README.md) — 2 files
- [`ComputerUseApproval/`](ComputerUseApproval/README.md) — 1 files
- [`EnterPlanModePermissionRequest/`](EnterPlanModePermissionRequest/README.md) — 1 files
- [`ExitPlanModePermissionRequest/`](ExitPlanModePermissionRequest/README.md) — 1 files
- [`FileEditPermissionRequest/`](FileEditPermissionRequest/README.md) — 1 files
- [`FilePermissionDialog/`](FilePermissionDialog/README.md) — 5 files
- [`FileWritePermissionRequest/`](FileWritePermissionRequest/README.md) — 2 files
- [`FilesystemPermissionRequest/`](FilesystemPermissionRequest/README.md) — 1 files
- [`NotebookEditPermissionRequest/`](NotebookEditPermissionRequest/README.md) — 2 files
- [`PowerShellPermissionRequest/`](PowerShellPermissionRequest/README.md) — 2 files
- [`SedEditPermissionRequest/`](SedEditPermissionRequest/README.md) — 1 files
- [`SkillPermissionRequest/`](SkillPermissionRequest/README.md) — 1 files
- [`WebFetchPermissionRequest/`](WebFetchPermissionRequest/README.md) — 1 files
- [`rules/`](rules/README.md) — 8 files

### `FallbackPermissionRequest.tsx`

**Lines**: 333  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FallbackPermissionRequest` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FallbackOptionValue` | type |

---

### `hooks.ts`

**Lines**: 210  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `UnaryEvent` | type | — |
| `usePermissionRequestLogging` | function | Logs permission request events using analytics and unary logging. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `UnaryEvent` | type |

---

### `PermissionDecisionDebugInfo.tsx`

**Lines**: 460  ·  **Exports**: 1  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PermissionDecisionDebugInfo` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionDecisionInfoItemProps` | type |
| `Props` | type |

---

### `PermissionDialog.tsx`

**Lines**: 72  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PermissionDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `PermissionExplanation.tsx`

**Lines**: 272  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `usePermissionExplainerUI` | function | Hook that manages the permission explainer state. |
| `PermissionExplainerContent` | function | Content component - shows loading (via Suspense) or explanation when visible |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionExplanationProps` | type |
| `ExplainerState` | type |

---

### `PermissionPrompt.tsx`

**Lines**: 336  ·  **Exports**: 5  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FeedbackType` | type | — |
| `PermissionPromptOption` | type | — |
| `ToolAnalyticsContext` | type | — |
| `PermissionPromptProps` | type | — |
| `PermissionPrompt` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FeedbackType` | type |
| `PermissionPromptOption` | type |
| `ToolAnalyticsContext` | type |
| `PermissionPromptProps` | type |

---

### `PermissionRequest.tsx`

**Lines**: 217  ·  **Exports**: 3  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PermissionRequestProps` | type | — |
| `ToolUseConfirm` | type | — |
| `PermissionRequest` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionRequestProps` | type |
| `ToolUseConfirm` | type |

---

### `PermissionRequestTitle.tsx`

**Lines**: 66  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PermissionRequestTitle` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `PermissionRuleExplanation.tsx`

**Lines**: 121  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PermissionRuleExplanationProps` | type | — |
| `PermissionRuleExplanation` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionRuleExplanationProps` | type |
| `DecisionReasonStrings` | type |

---

### `SandboxPermissionRequest.tsx`

**Lines**: 163  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `SandboxPermissionRequestProps` | type | — |
| `SandboxPermissionRequest` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `SandboxPermissionRequestProps` | type |

---

### `shellPermissionHelpers.tsx`

**Lines**: 164  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateShellSuggestionsLabel` | function | — |

---

### `useShellPermissionFeedback.ts`

**Lines**: 149  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useShellPermissionFeedback` | function | Shared feedback-mode state + handlers for shell permission dialogs (Bash, |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `utils.ts`

**Lines**: 26  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `logUnaryPermissionEvent` | function | — |

---

### `WorkerBadge.tsx`

**Lines**: 49  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `WorkerBadgeProps` | type | — |
| `WorkerBadge` | function | Renders a colored badge showing the worker's name for permission prompts. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `WorkerBadgeProps` | type |

---

### `WorkerPendingPermission.tsx`

**Lines**: 105  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `WorkerPendingPermission` | function | Visual indicator shown on workers while waiting for leader to approve a permission request. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

