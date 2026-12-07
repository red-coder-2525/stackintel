# Security Architecture (`StackIntel`)

> **Pre-Implementation Finalization Deliverable** — Defines authentication, OAuth token encryption, session/CSRF/CORS controls, input validation, HTML sanitization, and logging security requirements mapped directly to Audit Findings `SEC-01`–`SEC-09`.

## 1. OAuth Identity & Session Architecture

### 1.1 Canonical Identity Ownership
- `users.id` (`BIGINT UNSIGNED AUTO_INCREMENT`) is the sole internal user identifier across all backend modules and tables (`user_preferences`, `bookmarks`, `oauth_accounts`).
- `oauth_accounts` is the sole authoritative owner of external provider bindings (`provider = 'GITHUB'`, `provider_user_id = <GitHub numeric ID string>`).
- Invariants enforced at the database layer:
  - `UNIQUE (provider, provider_user_id)` — prevents one GitHub account from mapping to multiple internal users.
  - `UNIQUE (user_id, provider)` — prevents linking multiple GitHub accounts to one user.

### 1.2 Authentication Flow & Session Security
- Implemented with **Spring Security OAuth2 Client** (`spring-boot-starter-oauth2-client`) with GitHub scopes `read:user user:email`.
- **Session Model**: Server-managed `HttpSession` via `JSESSIONID` cookie:
  - `HttpOnly = true` (inaccessible to browser JavaScript — resolves `SEC-01`)
  - `Secure = true` in production profile (HTTPS)
  - `SameSite = Lax` (allows top-level OAuth2 redirect callbacks while blocking cross-site POST cookie submission)
- **CSRF Protection**: Enabled for all state-changing endpoints (`POST`, `PUT`, `PATCH`, `DELETE`) using `CookieCsrfTokenRepository.withHttpOnlyFalse()` + `CsrfTokenRequestAttributeHandler` (standard SPA pattern) so the Next.js client reads `XSRF-TOKEN` and sends `X-XSRF-TOKEN`. OAuth2 login/callback endpoints use Spring Security's OAuth2 `state` parameter.
- **CORS Configuration**: Explicit allowlist via `STACKINTEL_CORS_ALLOWED_ORIGINS` (e.g., `http://localhost:3000` in dev, exact production origin in prod), `allowCredentials = true`, explicit methods (`GET, POST, PUT, PATCH, DELETE, OPTIONS`), never `*` with credentials.
- **Logout (`POST /api/v1/auth/logout`)**:
  1. Reads encrypted token from `oauth_accounts` for `currentUser.id`.
  2. Best-effort server-side revocation via GitHub `DELETE https://api.github.com/applications/{clientId}/token` (HTTP Basic Auth).
  3. Clears `access_token_encrypted` (`NULL`) in `oauth_accounts`.
  4. Invalidates `HttpSession`, clears `SecurityContextHolder`, and expires `JSESSIONID`.

---

## 2. OAuth Token Encryption at Rest (AES-256-GCM)

### 2.1 Cryptographic Specification
- **Cipher**: `AES/GCM/NoPadding` (JCA `javax.crypto.Cipher`)
- **Key Length**: 256-bit (32-byte) symmetric key.
- **IV / Nonce**: Fresh **96-bit (12-byte)** random nonce generated via `java.security.SecureRandom` for **every** encryption operation (never reused with the same key).
- **Authentication Tag**: **128-bit (16-byte)** GCM tag.
- **Additional Authenticated Data (AAD)**: UTF-8 bytes of `"{provider}:{providerUserId}"` (e.g., `"GITHUB:123456"`). Binds ciphertext to the exact account row so ciphertext cannot be copied between users.
- **Serialized Format**: `v{keyVersion}:{base64(12-byte IV || ciphertext || 16-byte tag)}` stored in `oauth_accounts.access_token_encrypted`, paired with `token_key_version SMALLINT UNSIGNED`.

### 2.2 Key Management & Rotation
- **Environment Configuration**:
  - `STACKINTEL_TOKEN_ENCRYPTION_KEY`: Base64-encoded 32-byte active key (version `N`). Startup fails fast via `@ConfigurationProperties` validator if missing or not 32 bytes in non-test profiles.
  - `STACKINTEL_TOKEN_ENCRYPTION_KEYS_LEGACY`: Optional map/list (`"1:<base64>,2:<base64>"`) of retired decryption keys during rotation.
- **Rotation Workflow**:
  1. Deploy with new active key (`token_key_version = N+1`) and old key (`N`) in `STACKINTEL_TOKEN_ENCRYPTION_KEYS_LEGACY`.
  2. On read, `TokenEncryptor` parses the `v{version}:` prefix, decrypts with matching key, and if `version < currentVersion`, lazily re-encrypts with `currentVersion` (or via a bounded background rotation task).
  3. Once all non-null rows have `token_key_version >= N+1`, remove legacy key `N`.

### 2.3 Zero-Leakage Controls
- `OAuthAccount` entity defines an explicit `toString()` that omits `accessTokenEncrypted`.
- `AuthController` and `UserController` return `UserSummaryDto` / `AuthSessionDto` containing zero token or credential fields (`SEC-01`).
- HTTP client logging (`RestClient`) never logs `Authorization` headers, OAuth client secrets, or raw request/response bodies containing tokens.

---

## 3. Authorization & Resource Ownership

| Endpoint Group | Policy | Enforcement |
|---|---|---|
| `GET /api/v1/repositories/**`, `GET /api/v1/issues/**`, `GET /api/v1/organizations/**`, `GET /api/v1/stats`, `GET /api/v1/auth/me` | Public read (read-only MySQL data) | `permitAll()` |
| `POST /api/v1/auth/logout`, `/api/v1/users/me/**`, `/api/v1/bookmarks/**`, `/api/v1/recommendations` | Authenticated user required (`401`) | `authenticated()` + `@AuthenticationPrincipal` |
| `POST /api/v1/bookmarks`, `PATCH/DELETE /api/v1/bookmarks/{id}` | User owns resource (prevent IDOR) | Query/mutate strictly with `WHERE id = ? AND user_id = :currentUserId`; return `404` or `403` when absent/unowned (`SEC-05`) |
| `POST /api/v1/sync/**` (if exposed for manual/admin triggers) | Authenticated / Admin-guarded + cooldown | Rate/cooldown enforced in `SyncJobService` (`SEC-02`, `SEC-07`) |

---

## 4. Input Validation, Injection Defense & HTML Sanitization

- **Bean Validation (`SEC-06`)**: Every controller parameter and request DTO enforces `@Min`, `@Max`, `@Size`, `@NotBlank`, and slug `@Pattern("^[A-Za-z0-9._-]+$")`. Invalid values return `400 Bad Request` via `@RestControllerAdvice` (`ApiErrorResponse`).
- **SQL Injection Defense**: All database queries use Spring Data JPA parameterized bindings / Criteria API (`Specification`). Native SQL (if used for `EXPLAIN` tests or specialized queries) uses named/positional bind parameters only.
- **GitHub Query Injection Defense (`SEC-04`)**: `GitHubSearchQueryBuilder` enforces allowlisted `language` / `sort` / `label` tokens and strips/escapes GitHub qualifier syntax (`"`, `:`, `\r`, `\n`, boolean operators) from free-text `q`.
- **HTML Sanitization (`SEC-03`)**: Issue `bodyHTML` fetched from GitHub is sanitized server-side using **OWASP Java HTML Sanitizer** (`Sanitizers.FORMATTING.and(Sanitizers.BLOCKS).and(Sanitizers.LINKS).and(Sanitizers.IMAGES)` + code/table tags, enforcing `rel="noopener noreferrer"` and `https://`/`http://` schemes only) before persisting into `issues.body_html_sanitized`.
- **URL Validation**: Persisted `html_url` / `website_url` values must match `https?://` before persistence or rendering (`SEC-05`).
- **Error Sanitization**: `@RestControllerAdvice` never exposes stack traces, SQL errors, or internal class names in `ApiErrorResponse`.
