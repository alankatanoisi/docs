## `assistant`

**Path**: `assistant`

**Files**: 1  ·  **Exports**: 6  ·  **Lines**: 88

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`sessionHistory.ts`](#sessionHistoryts) | 88 | 6 | — |

### `sessionHistory.ts`

**Lines**: 88  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `HISTORY_PAGE_SIZE` | const | — |
| `HistoryPage` | type | — |
| `HistoryAuthCtx` | type | — |
| `createHistoryAuthCtx` | function | Prepare auth + headers + base URL once, reuse across pages. |
| `fetchLatestEvents` | function | Newest page: last `limit` events, chronological, via anchor_to_latest. |
| `fetchOlderEvents` | function | Older page: events immediately before `beforeId` cursor. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `HistoryPage` | type |
| `SessionEventsResponse` | type |
| `HistoryAuthCtx` | type |

---

