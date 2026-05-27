## `context`

**Path**: `context`

**Files**: 9  ·  **Exports**: 36  ·  **Lines**: 1013

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`fpsMetrics.tsx`](#fpsMetricstsx) | 30 | 2 | — |
| [`mailbox.tsx`](#mailboxtsx) | 38 | 2 | — |
| [`modalContext.tsx`](#modalContexttsx) | 58 | 4 | — |
| [`notifications.tsx`](#notificationstsx) | 240 | 3 | — |
| [`overlayContext.tsx`](#overlayContexttsx) | 151 | 3 | — |
| [`promptOverlayContext.tsx`](#promptOverlayContexttsx) | 125 | 6 | — |
| [`QueuedMessageContext.tsx`](#QueuedMessageContexttsx) | 63 | 2 | — |
| [`stats.tsx`](#statstsx) | 220 | 9 | — |
| [`voice.tsx`](#voicetsx) | 88 | 5 | — |

### `fpsMetrics.tsx`

**Lines**: 30  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FpsMetricsProvider` | function | — |
| `useFpsMetrics` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FpsMetricsGetter` | type |
| `Props` | type |

---

### `mailbox.tsx`

**Lines**: 38  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `MailboxProvider` | function | — |
| `useMailbox` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `modalContext.tsx`

**Lines**: 58  ·  **Exports**: 4  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ModalContext` | const | — |
| `useIsInsideModal` | function | — |
| `useModalOrTerminalSize` | function | — |
| `useModalScrollRef` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ModalCtx` | type |

---

### `notifications.tsx`

**Lines**: 240  ·  **Exports**: 3  ·  **Types**: 7

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `Notification` | type | — |
| `useNotifications` | function | — |
| `getNext` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Priority` | type |
| `BaseNotification` | type |
| `TextNotification` | type |
| `JSXNotification` | type |
| `AddNotificationFn` | type |
| `RemoveNotificationFn` | type |
| `Notification` | type |

---

### `overlayContext.tsx`

**Lines**: 151  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useRegisterOverlay` | function | — |
| `useIsOverlayActive` | function | — |
| `useIsModalOverlayActive` | function | — |

---

### `promptOverlayContext.tsx`

**Lines**: 125  ·  **Exports**: 6  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PromptOverlayData` | type | — |
| `PromptOverlayProvider` | function | — |
| `usePromptOverlay` | function | — |
| `usePromptOverlayDialog` | function | — |
| `useSetPromptOverlay` | function | Register suggestion data for the floating overlay. Clears on unmount. |
| `useSetPromptOverlayDialog` | function | Register a dialog node to float above the prompt. Clears on unmount. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PromptOverlayData` | type |
| `Setter` | type |

---

### `QueuedMessageContext.tsx`

**Lines**: 63  ·  **Exports**: 2  ·  **Types**: 2

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useQueuedMessage` | function | Width reduction for container padding (e.g., 4 for paddingX={2}) |
| `QueuedMessageProvider` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `QueuedMessageContextValue` | type |
| `Props` | type |

---

### `stats.tsx`

**Lines**: 220  ·  **Exports**: 9  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `StatsStore` | type | — |
| `createStatsStore` | function | — |
| `StatsContext` | const | — |
| `StatsProvider` | function | — |
| `useStats` | function | — |
| `useCounter` | function | — |
| `useGauge` | function | — |
| `useTimer` | function | — |
| `useSet` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `StatsStore` | type |
| `Histogram` | type |
| `Props` | type |

---

### `voice.tsx`

**Lines**: 88  ·  **Exports**: 5  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `VoiceState` | type | — |
| `VoiceProvider` | function | — |
| `useVoiceState` | function | Subscribe to a slice of voice state. Only re-renders when the selected |
| `useSetVoiceState` | function | Get the voice state setter. Stable reference — never causes re-renders. |
| `useGetVoiceState` | function | Get a synchronous reader for fresh state inside callbacks. Unlike |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `VoiceState` | type |
| `VoiceStore` | type |
| `Props` | type |

---

