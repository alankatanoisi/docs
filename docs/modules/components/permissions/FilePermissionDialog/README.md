#### `components/permissions/FilePermissionDialog`

**Path**: `components` › `permissions` › `FilePermissionDialog`

**Files**: 5  ·  **Exports**: 20  ·  **Lines**: 823

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`FilePermissionDialog.tsx`](#FilePermissionDialogtsx) | 204 | 2 | — |
| [`ideDiffConfig.ts`](#ideDiffConfigts) | 43 | 5 | — |
| [`permissionOptions.tsx`](#permissionOptionstsx) | 177 | 6 | — |
| [`useFilePermissionDialog.ts`](#useFilePermissionDialogts) | 213 | 4 | — |
| [`usePermissionHandler.ts`](#usePermissionHandlerts) | 186 | 3 | — |

### `FilePermissionDialog.tsx`

**Lines**: 204  ·  **Exports**: 2  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FilePermissionDialogProps` | type | — |
| `FilePermissionDialog` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FilePermissionDialogProps` | type |

---

### `ideDiffConfig.ts`

**Lines**: 43  ·  **Exports**: 5  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `FileEdit` | interface | — |
| `IDEDiffConfig` | interface | — |
| `IDEDiffChangeInput` | interface | — |
| `IDEDiffSupport` | interface | — |
| `createSingleEditDiffConfig` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `FileEdit` | interface |
| `IDEDiffConfig` | interface |
| `IDEDiffChangeInput` | interface |
| `IDEDiffSupport` | interface |

---

### `permissionOptions.tsx`

**Lines**: 177  ·  **Exports**: 6  ·  **Types**: 3

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `isInClaudeFolder` | function | Check if a path is within the project's .claude/ folder. |
| `isInGlobalClaudeFolder` | function | Check if a path is within the global ~/.claude/ folder. |
| `PermissionOption` | type | — |
| `PermissionOptionWithLabel` | type | — |
| `FileOperationType` | type | — |
| `getFilePermissionOptions` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `PermissionOption` | type |
| `PermissionOptionWithLabel` | type |
| `FileOperationType` | type |

---

### `useFilePermissionDialog.ts`

**Lines**: 213  ·  **Exports**: 4  ·  **Types**: 8

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `ToolInput` | interface | — |
| `UseFilePermissionDialogProps` | type | — |
| `UseFilePermissionDialogResult` | type | — |
| `useFilePermissionDialog` | function | Hook for handling file permission dialogs with common logic |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `FileOperationType` | type |
| `PermissionOption` | type |
| `PermissionOptionWithLabel` | type |
| `PermissionHandlerParams` | type |
| `ToolInput` | interface |
| `UseFilePermissionDialogProps` | type |
| `UseFilePermissionDialogResult` | type |

---

### `usePermissionHandler.ts`

**Lines**: 186  ·  **Exports**: 3  ·  **Types**: 4

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `PermissionHandlerParams` | type | — |
| `PermissionHandlerOptions` | type | — |
| `PERMISSION_HANDLERS` | const | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |
| `CompletionType` | type |
| `PermissionHandlerParams` | type |
| `PermissionHandlerOptions` | type |

---

