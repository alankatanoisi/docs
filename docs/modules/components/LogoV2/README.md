### `components/LogoV2`

**Path**: `components` › `LogoV2`

**Files**: 15  ·  **Exports**: 31  ·  **Lines**: 2497

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`AnimatedAsterisk.tsx`](#AnimatedAsterisktsx) | 50 | 1 | — |
| [`AnimatedClawd.tsx`](#AnimatedClawdtsx) | 124 | 1 | — |
| [`ChannelsNotice.tsx`](#ChannelsNoticetsx) | 266 | 1 | — |
| [`Clawd.tsx`](#Clawdtsx) | 240 | 2 | — |
| [`CondensedLogo.tsx`](#CondensedLogotsx) | 161 | 1 | — |
| [`EmergencyTip.tsx`](#EmergencyTiptsx) | 58 | 1 | — |
| [`Feed.tsx`](#Feedtsx) | 112 | 4 | — |
| [`FeedColumn.tsx`](#FeedColumntsx) | 59 | 1 | — |
| [`feedConfigs.tsx`](#feedConfigstsx) | 92 | 4 | — |
| [`GuestPassesUpsell.tsx`](#GuestPassesUpselltsx) | 70 | 3 | — |
| [`LogoV2.tsx`](#LogoV2tsx) | 543 | 1 | — |
| [`Opus1mMergeNotice.tsx`](#Opus1mMergeNoticetsx) | 55 | 2 | — |
| [`OverageCreditUpsell.tsx`](#OverageCreditUpselltsx) | 166 | 7 | — |
| [`VoiceModeNotice.tsx`](#VoiceModeNoticetsx) | 68 | 1 | — |
| [`WelcomeV2.tsx`](#WelcomeV2tsx) | 433 | 1 | — |

### `AnimatedAsterisk.tsx`

**Lines**: 50  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AnimatedAsterisk` | function | — |

---

### `AnimatedClawd.tsx`

**Lines**: 124  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AnimatedClawd` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Frame` | type |

---

### `ChannelsNotice.tsx`

**Lines**: 266  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ChannelsNotice` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Unmatched` | type |

---

### `Clawd.tsx`

**Lines**: 240  ·  **Exports**: 2  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ClawdPose` | type | — |
| `Clawd` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ClawdPose` | type |
| `Props` | type |
| `Segments` | type |

---

### `CondensedLogo.tsx`

**Lines**: 161  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `CondensedLogo` | function | — |

---

### `EmergencyTip.tsx`

**Lines**: 58  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `EmergencyTip` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `TipOfFeed` | type |

---

### `Feed.tsx`

**Lines**: 112  ·  **Exports**: 4  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FeedLine` | type | — |
| `FeedConfig` | type | — |
| `calculateFeedWidth` | function | — |
| `Feed` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FeedLine` | type |
| `FeedConfig` | type |
| `FeedProps` | type |

---

### `FeedColumn.tsx`

**Lines**: 59  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FeedColumn` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FeedColumnProps` | type |

---

### `feedConfigs.tsx`

**Lines**: 92  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `createRecentActivityFeed` | function | — |
| `createWhatsNewFeed` | function | — |
| `createProjectOnboardingFeed` | function | — |
| `createGuestPassesFeed` | function | — |

---

### `GuestPassesUpsell.tsx`

**Lines**: 70  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `useShowGuestPassesUpsell` | function | — |
| `incrementGuestPassesSeenCount` | function | — |
| `GuestPassesUpsell` | function | — |

---

### `LogoV2.tsx`

**Lines**: 543  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `LogoV2` | function | — |

---

### `Opus1mMergeNotice.tsx`

**Lines**: 55  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `shouldShowOpus1mMergeNotice` | function | — |
| `Opus1mMergeNotice` | function | — |

---

### `OverageCreditUpsell.tsx`

**Lines**: 166  ·  **Exports**: 7  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isEligibleForOverageCreditGrant` | function | — |
| `shouldShowOverageCreditUpsell` | function | — |
| `maybeRefreshOverageCreditCache` | function | Kick off a background fetch if the cache is empty. Safe to call |
| `useShowOverageCreditUpsell` | function | — |
| `incrementOverageCreditUpsellSeenCount` | function | — |
| `OverageCreditUpsell` | function | — |
| `createOverageCreditFeed` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `Props` | type |

---

### `VoiceModeNotice.tsx`

**Lines**: 68  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `VoiceModeNotice` | function | — |

---

### `WelcomeV2.tsx`

**Lines**: 433  ·  **Exports**: 1  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `WelcomeV2` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AppleTerminalWelcomeV2Props` | type |

---

