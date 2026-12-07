# Target API Specification (`StackIntel /api/v1`)

> **Phase 5 & Pre-Implementation Source of Truth** — Versioned REST API contract for the Spring Boot 3.x backend (`springdoc-openapi` / Swagger UI available at `/swagger-ui.html` in dev).

## 1. API Conventions

- **Base Path**: `/api/v1`
- **Content-Type**: `application/json` (UTF-8)
- **Authentication & CSRF**:
  - Cookie-based `HttpSession` (`JSESSIONID`, `HttpOnly`, `SameSite=Lax`, `Secure` in prod) issued via Spring Security GitHub OAuth2 (`/oauth2/authorization/github`).
  - Mutating endpoints (`POST`, `PUT`, `PATCH`, `DELETE`) require CSRF token header `X-XSRF-TOKEN` (`CookieCsrfTokenRepository`).
- **Read-Path Isolation Guarantee**:
  - All ordinary `GET` discovery, detail, bookmark, and recommendation endpoints read **exclusively from MySQL**. They never block on outbound GitHub API calls. If a record is `PENDING` or stale, the response includes freshness metadata and enqueues a background `sync_jobs` task (respecting cooldowns).
- **Pagination Contract (Decision 5)**:
  - Offset pagination via query params `page` (`@Min(0)`, default `0`) and `size` (`@Min(1) @Max(50)`, default `20`).
  - Every list query applies a deterministic secondary sort `, id DESC` (or `, id ASC` for ascending sorts) so records with identical primary sort keys never reorder across pages.
  - Non-numeric `page`/`size`, `page < 0`, `size < 1`, `size > 50`, or unknown `sort` values return `400 Bad Request` (`ApiErrorResponse`).
  - **Keyset Migration Path**: `PageResponse<T>` reserves optional `nextCursor` (`String | null`, Base64url-encoded `(lastSortValue, lastId)`) and database indexes are ordered `(filter_cols..., sort_col DESC, id DESC)` so deep-page keyset pagination can be introduced without schema or index redesign.
  ```json
  {
    "items": [],
    "page": 0,
    "size": 20,
    "totalElements": 142,
    "totalPages": 8,
    "hasNext": true,
    "nextCursor": null
  }
  ```
- **Standard Error Envelope (`ApiErrorResponse`)**:
  ```json
  {
    "timestamp": "2026-12-07T11:30:00Z",
    "status": 400,
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "path": "/api/v1/repositories",
    "fieldErrors": [{ "field": "minStars", "message": "must be >= 0" }]
  }
  ```

---

## 2. Endpoint Summary

| Domain | Method & Path | Auth | Purpose |
|---|---|---|---|
| **Auth** | `GET /api/v1/auth/me` | Public (`authenticated: false` if anonymous) | Current user profile & onboarding status (no OAuth token) |
| **Auth** | `POST /api/v1/auth/logout` | Authenticated (`401`) | Invalidate session & revoke GitHub OAuth token |
| **Users** | `GET /api/v1/users/me/preferences` | Authenticated (`401`) | Get detected & preferred languages/frameworks |
| **Users** | `PUT /api/v1/users/me/preferences` | Authenticated (`401`) | Update preferences (and complete onboarding) |
| **Users** | `POST /api/v1/users/me/github-sync` | Authenticated (`401`, 5m cooldown -> `429`) | Explicitly re-scan GitHub profile for languages & topics |
| **Repositories** | `GET /api/v1/repositories` | Public / Optional Auth | Search/filter/sort persisted repositories (language, stack, stars, health) |
| **Repositories** | `GET /api/v1/repositories/{owner}/{repo}` | Public / Optional Auth | Repository detail, languages, health report + freshness status, GSoC tags |
| **Issues** | `GET /api/v1/issues` | Public / Optional Auth | Search/filter/sort persisted open issues (language, stack, difficulty, labels, claimed) |
| **Issues** | `GET /api/v1/issues/{owner}/{repo}/{number}` | Public / Optional Auth | Issue detail (sanitized HTML), repo health, difficulty + freshness status |
| **Organizations** | `GET /api/v1/organizations` | Public | Discover GSoC organizations by `year`, `category`, `q` |
| **Organizations** | `GET /api/v1/organizations/{slug}` | Public | Organization detail + participating repositories |
| **Bookmarks** | `GET /api/v1/bookmarks` | Authenticated (`401`) | List user's saved/archived repositories and issues |
| **Bookmarks** | `POST /api/v1/bookmarks` | Authenticated (`401`) | Save a repository or issue bookmark |
| **Bookmarks** | `PATCH /api/v1/bookmarks/{id}` | Authenticated (`401` + ownership) | Archive or unarchive a bookmark (`{ archived: boolean }`) |
| **Bookmarks** | `DELETE /api/v1/bookmarks/{id}` | Authenticated (`401` + ownership) | Delete a bookmark owned by the current user |
| **Recommendations** | `GET /api/v1/recommendations` | Authenticated (`401`) | Personalized open issues scored by user stack |
| **Stats** | `GET /api/v1/stats` | Public | Platform counts (`repositoriesIndexed`, `openIssuesIndexed`, `gsocOrganizations`) |

---

## 3. Detailed Endpoint Contracts

### 3.1 Authentication & User Profile

#### `GET /api/v1/auth/me`
- **Response (`200`)**:
  - When authenticated:
    ```json
    {
      "authenticated": true,
      "user": {
        "id": 12,
        "githubUserId": "123456",
        "login": "octocat",
        "name": "The Octocat",
        "avatarUrl": "https://avatars.githubusercontent.com/u/583231",
        "onboardingCompleted": true
      }
    }
    ```
  - When unauthenticated: `{ "authenticated": false, "user": null }`.
  - **Security invariant**: Never includes OAuth access tokens (`SEC-01`). `githubUserId` is read from `oauth_accounts.provider_user_id`.

#### `POST /api/v1/auth/logout`
- **Auth**: Authenticated (`401` if anonymous).
- **Behavior**: Best-effort revocation of stored encrypted GitHub token via `DELETE /applications/{clientId}/token`, clears `access_token_encrypted`, invalidates `HttpSession`, expires `JSESSIONID`.
- **Response**: `204 No Content`.

#### `GET /api/v1/users/me/preferences`
- **Auth**: Authenticated (`401`).
- **Response (`200`)**:
  ```json
  {
    "onboardingCompleted": true,
    "detectedLanguages": ["TypeScript", "Java"],
    "detectedTopics": ["spring-boot", "nextjs"],
    "preferredLanguages": ["Java", "TypeScript"],
    "preferredFrameworks": ["Spring Boot", "Next.js"],
    "lastGithubSyncAt": "2026-12-07T10:15:00Z"
  }
  ```

#### `PUT /api/v1/users/me/preferences`
- **Auth**: Authenticated (`401`).
- **Request DTO** (`UpdatePreferencesRequest`):
  - `languages`: `@NotNull @Size(max = 20)` list of `@NotBlank @Size(max = 64)`
  - `frameworks`: `@NotNull @Size(max = 30)` list of `@NotBlank @Size(max = 64)`
  - `completeOnboarding`: `Boolean` (optional, default `true`)
- **Response (`200`)**: Updated preferences DTO.

#### `POST /api/v1/users/me/github-sync`
- **Auth**: Authenticated (`401`).
- **Cooldown**: Enforces a 5-minute cooldown against `user_preferences.last_github_sync_at`; returns `429 Too Many Requests` (`COOLDOWN_ACTIVE`) if invoked too soon.
- **Behavior**: Calls `GitHubGateway.fetchUserProfile(login, decryptedToken)`, updates `detected_languages`, `detected_topics`, and `last_github_sync_at`.
- **Response (`200`)**: `{ "detectedLanguages": [...], "detectedTopics": [...], "syncedAt": "..." }`.

---

### 3.2 Repository Discovery

#### `GET /api/v1/repositories`
- **Query Params**:
  - `q`: `String` (`@Size(max = 120)`)
  - `language`: `String` (`@Size(max = 64)`)
  - `stack`: `FRONTEND | BACKEND | FULLSTACK | OTHER`
  - `minStars`: `Integer` (`@Min(0)`)
  - `minHealth`: `Integer` (`@Min(0) @Max(100)`)
  - `gsocOnly`: `Boolean` (default `false`)
  - `sort`: `stars | health | updated` (default `stars`; any other value -> `400`)
  - `page`: `Integer` (`@Min(0)`, default `0`)
  - `size`: `Integer` (`@Min(1) @Max(50)`, default `20`)
- **Response (`200`)**: `PageResponse<RepositorySummaryDto>`:
  ```json
  {
    "items": [
      {
        "id": 42,
        "fullName": "spring-projects/spring-boot",
        "owner": "spring-projects",
        "name": "spring-boot",
        "description": "Spring Boot makes it easy to create stand-alone, production-grade Spring based Applications.",
        "htmlUrl": "https://github.com/spring-projects/spring-boot",
        "primaryLanguage": "Java",
        "languages": ["Java", "Kotlin"],
        "stackCategory": "BACKEND",
        "stargazerCount": 76000,
        "forkCount": 41000,
        "openIssuesCount": 450,
        "healthScore": 95,
        "healthStatus": "COMPLETE",
        "lastEnrichedAt": "2026-12-07T09:00:00Z",
        "isStale": false,
        "healthDetails": {
          "score": 95,
          "hasContributing": true,
          "hasLicense": true,
          "hasCodeOfConduct": true,
          "recentActivity": true,
          "starCount": 76000,
          "communitySize": "LARGE",
          "responseTime": "< 24 hours"
        },
        "gsocYears": [2024, 2025],
        "isBookmarked": false
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false,
    "nextCursor": null
  }
  ```
  - **Freshness Semantics**: When `healthStatus` is `PENDING` or `FAILED` (never calculated), `healthScore` and `healthDetails` are `null`. When stale (`lastEnrichedAt` older than `48h`), `isStale = true` and a background `REPO_ENRICH` job is enqueued if its cooldown elapsed.

#### `GET /api/v1/repositories/{owner}/{repo}`
- **Path Validation**: `owner` & `repo` match `^[A-Za-z0-9._-]+$`.
- **Response (`200`)**: `RepositoryDetailDto` (health report, freshness metadata, language byte breakdown, open beginner issue count, GSoC org tags, `isBookmarked`).
- **Error (`404`)**: Repository not indexed in MySQL.

---

### 3.3 Issue Discovery & Detail

#### `GET /api/v1/issues`
- **Query Params**:
  - `q`: `String` (`@Size(max = 120)`)
  - `language`: `String` (`@Size(max = 64)`)
  - `stack`: `FRONTEND | BACKEND | FULLSTACK | OTHER`
  - `difficulty`: `EASY | MEDIUM | HARD | ALL` (default `ALL`)
  - `beginnerOnly`: `Boolean` (default `false`)
  - `labels`: comma-separated sanitized label names (`@Size(max = 200)`)
  - `showClaimed`: `Boolean` (default `false`)
  - `minStars`: `Integer` (`@Min(0)`)
  - `sort`: `newest | oldest | most-commented | most-reactions | recently-updated | health-score` (default `newest`; invalid value -> `400`)
  - `page`: `Integer` (`@Min(0)`, default `0`)
  - `size`: `Integer` (`@Min(1) @Max(50)`, default `20`)
- **Response (`200`)**: `PageResponse<IssueSummaryDto>` with `difficulty`, `difficultyStatus` (`PENDING | COMPLETE | FAILED`), `difficultyReason`, `difficultyConfidence`, `lastSyncedAt`, `repository` summary (with `healthScore`, `healthStatus`, `isStale`), `labels`, `isBookmarked`.

#### `GET /api/v1/issues/{owner}/{repo}/{number}`
- **Path Validation**: `owner` & `repo` match `^[A-Za-z0-9._-]+$`, `number` `@Min(1)`.
- **Response (`200`)**: `IssueDetailDto` including `bodyHtmlSanitized`, `commentsCount`, `reactionsCount`, `difficulty`, `difficultyStatus`, `difficultyReason`, `difficultyConfidence`, `repository` health report, and `isBookmarked`.
- **Error (`404`)**: Issue not indexed in MySQL.

---

### 3.4 GSoC Organizations

#### `GET /api/v1/organizations`
- **Query Params**: `year` (`@Min(2005) @Max(2100)`), `category` (`@Size(max = 100)`), `q` (`@Size(max = 120)`), `page` (`@Min(0)`, default `0`), `size` (`@Min(1) @Max(50)`, default `20`).
- **Response (`200`)**: `PageResponse<OrganizationSummaryDto>` (`id`, `slug`, `name`, `gsocYear`, `category`, `description`, `websiteUrl`, `githubOrgUrl`, `repositoryCount`).

#### `GET /api/v1/organizations/{slug}`
- **Path / Query Validation**: `slug` matches `^[a-z0-9-]+$`; optional `year` (`@Min(2005) @Max(2100)`).
- **Response (`200`)**: `OrganizationDetailDto` + participating `RepositorySummaryDto[]`.

---

### 3.5 Bookmarks (Repositories & Issues)

#### `GET /api/v1/bookmarks`
- **Auth**: Authenticated (`401`).
- **Query Params**: `status` (`active | archived | all`, default `active`), `targetType` (`REPOSITORY | ISSUE | ALL`, default `ALL`), `page` (`@Min(0)`, default `0`), `size` (`@Min(1) @Max(50)`, default `20`).
- **Response (`200`)**: `PageResponse<BookmarkDto>`:
  ```json
  {
    "items": [
      {
        "id": 15,
        "targetType": "ISSUE",
        "archived": false,
        "savedAt": "2026-12-07T10:00:00Z",
        "archivedAt": null,
        "repository": null,
        "issue": { "...IssueSummaryDto..." }
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false,
    "nextCursor": null
  }
  ```

#### `POST /api/v1/bookmarks`
- **Auth**: Authenticated (`401`).
- **Request DTO** (`CreateBookmarkRequest`):
  ```json
  {
    "targetType": "ISSUE",
    "targetId": 105
  }
  ```
  (`targetType` `@NotNull` in `REPOSITORY | ISSUE`, `targetId` `@NotNull @Positive`).
- **Idempotency**: Reactivates existing bookmark (`is_archived = false`, `archived_at = null`) if `(user_id, targetId)` already exists; returns `200`/`201` with `BookmarkDto`.
- **Errors**: `400` validation error, `404` if target repository/issue does not exist.

#### `PATCH /api/v1/bookmarks/{id}`
- **Auth**: Authenticated (`401`); ownership enforced (`WHERE id = ? AND user_id = ?`, returns `404` if missing or owned by another user).
- **Request DTO**: `{ "archived": @NotNull Boolean }`.
- **Response (`200`)**: Updated `BookmarkDto`.

#### `DELETE /api/v1/bookmarks/{id}`
- **Auth**: Authenticated (`401`); ownership enforced (`404` if missing or owned by another user).
- **Response**: `204 No Content`.

---

### 3.6 Recommendations & Stats

#### `GET /api/v1/recommendations`
- **Auth**: Authenticated (`401`).
- **Query Params**: `language` (`@Size(max = 64)`), `difficulty` (`EASY | MEDIUM | HARD | ALL`, default `ALL`), `page` (`@Min(0)`, default `0`), `size` (`@Min(1) @Max(50)`, default `20`).
- **Behavior**: Queries MySQL open issues matching user's `user_preferred_languages` & `user_preferred_frameworks` (zero synchronous GitHub calls).
- **Response (`200`)**: `{ userLanguages, userFrameworks, recommendations: PageResponse<IssueSummaryDto> }`.

#### `GET /api/v1/stats`
- **Response (`200`)**: `{ "repositoriesIndexed": 0, "openIssuesIndexed": 0, "gsocOrganizations": 0 }`.
