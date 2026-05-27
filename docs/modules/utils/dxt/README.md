### `utils/dxt`

**Path**: `utils` › `dxt`

**Files**: 2  ·  **Exports**: 9  ·  **Lines**: 316

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`helpers.ts`](#helpersts) | 89 | 4 | — |
| [`zip.ts`](#zipts) | 227 | 5 | — |

### `helpers.ts`

**Lines**: 89  ·  **Exports**: 4  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `validateManifest` | function | — |
| `parseAndValidateManifestFromText` | function | Parses and validates a DXT manifest from raw text data. |
| `parseAndValidateManifestFromBytes` | function | Parses and validates a DXT manifest from raw binary data. |
| `generateExtensionId` | function | Generates an extension ID from author name and extension name. |

---

### `zip.ts`

**Lines**: 227  ·  **Exports**: 5  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isPathSafe` | function | Validates a file path to prevent path traversal attacks |
| `validateZipFile` | function | Validates a single file during zip extraction |
| `unzipFile` | function | — |
| `parseZipModes` | function | — |
| `readAndUnzipFile` | function | Reads a zip file from disk asynchronously and unzips it. |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `ZipValidationState` | type |
| `ZipFileMetadata` | type |
| `FileValidationResult` | type |

---

