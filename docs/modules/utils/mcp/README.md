### `utils/mcp`

**Path**: `utils` › `mcp`

**Files**: 2  ·  **Exports**: 16  ·  **Lines**: 459

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`dateTimeParser.ts`](#dateTimeParserts) | 122 | 3 | — |
| [`elicitationValidation.ts`](#elicitationValidationts) | 337 | 13 | — |

### `dateTimeParser.ts`

**Lines**: 122  ·  **Exports**: 3  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `DateTimeParseResult` | type | — |
| `parseNaturalLanguageDateTime` | function | — |
| `looksLikeISO8601` | function | Check if a string looks like it might be an ISO 8601 date/time. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `DateTimeParseResult` | type |

---

### `elicitationValidation.ts`

**Lines**: 337  ·  **Exports**: 13  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ValidationResult` | type | — |
| `isEnumSchema` | const | Check if schema is a single-select enum (either legacy `enum` format or new `oneOf` format) |
| `isMultiSelectEnumSchema` | function | Check if schema is a multi-select enum (`type: "array"` with `items.enum` or `items.anyOf`) |
| `getMultiSelectValues` | function | Get values from a multi-select enum schema |
| `getMultiSelectLabels` | function | Get display labels from a multi-select enum schema |
| `getMultiSelectLabel` | function | Get label for a specific value in a multi-select enum |
| `getEnumValues` | function | Get enum values from EnumSchema (handles both legacy `enum` and new `oneOf` formats) |
| `getEnumLabels` | function | Get enum display labels from EnumSchema |
| `getEnumLabel` | function | Get label for a specific enum value |
| `validateElicitationInput` | function | — |
| `getFormatHint` | function | Returns a helpful placeholder/hint for a given format |
| `isDateTimeSchema` | function | Check if a schema is a date or date-time format that supports NL parsing |
| `validateElicitationInputAsync` | function | Async validation that attempts NL date/time parsing via Haiku |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ValidationResult` | type |

---

