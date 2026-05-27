### `services/oauth`

OAuth client for handling authentication flows with Claude services

**Path**: `services` › `oauth`

**Files**: 5  ·  **Exports**: 19  ·  **Lines**: 1056

### Files

| File | Lines | Exports | Description |
|------|-------|---------|-------------|
| [`auth-code-listener.ts`](#auth-code-listenerts) | 212 | 1 | — |
| [`client.ts`](#clientts) | 567 | 12 | OAuth client for handling authentication flows with Claude services |
| [`crypto.ts`](#cryptots) | 24 | 3 | — |
| [`getOauthProfile.ts`](#getOauthProfilets) | 54 | 2 | — |
| [`index.ts`](#indexts) | 199 | 1 | — |

### `auth-code-listener.ts`

**Lines**: 212  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `AuthCodeListener` | class | — |

---

### `client.ts`

OAuth client for handling authentication flows with Claude services

**Lines**: 567  ·  **Exports**: 12  ·  **Types**: 1

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `shouldUseClaudeAIAuth` | function | Check if the user has Claude.ai authentication scope |
| `parseScopes` | function | — |
| `buildAuthUrl` | function | — |
| `exchangeCodeForTokens` | function | — |
| `refreshOAuthToken` | function | — |
| `fetchAndStoreUserRoles` | function | — |
| `createAndStoreApiKey` | function | — |
| `isOAuthTokenExpired` | function | — |
| `fetchProfileInfo` | function | — |
| `getOrganizationUUID` | function | Gets the organization UUID from the OAuth access token |
| `populateOAuthAccountInfoIfNeeded` | function | Populate the OAuth account info if it has not already been cached in config. |
| `storeOAuthAccountInfo` | function | — |

#### Types & Interfaces

| Name | Kind |
|------|------|
| `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` | type |

---

### `crypto.ts`

**Lines**: 24  ·  **Exports**: 3  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `generateCodeVerifier` | function | — |
| `generateCodeChallenge` | function | — |
| `generateState` | function | — |

---

### `getOauthProfile.ts`

**Lines**: 54  ·  **Exports**: 2  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `getOauthProfileFromApiKey` | function | — |
| `getOauthProfileFromOauthToken` | function | — |

---

### `index.ts`

**Lines**: 199  ·  **Exports**: 1  ·  **Types**: 0

#### Exports

| Symbol | Kind | Description |
|--------|------|-------------|
| `OAuthService` | class | — |

---

