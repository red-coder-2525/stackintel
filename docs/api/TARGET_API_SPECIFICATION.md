# Target API Specification (`StackIntel /api/v1`)

> **Phase 5 Deliverable** — Versioned REST API contract for the Spring Boot 3.x backend (`springdoc-openapi` / Swagger UI available at `/swagger-ui.html` in dev).

## 1. API Conventions

- **Base Path**: `/api/v1`
- **Content-Type**: `application/json` (UTF-8)
- **Authentication**: Cookie-based `HttpSession` (`JSESSIONID`, `HttpOnly`, `SameSite=Lax`) issued via Spring Security GitHub OAuth2 (`/oauth2/authorization/github`). Mutating endpoints (`POST`, `PUT`, `PATCH`, `DELETE`) require a valid CSRF token (`X-XSRF-TOKEN` via `CookieCsrfTokenRepository`).
- **Standard Pagination Envelope (`PageResponse<T>`)**:
  ```json
  {
    "items": [],
    "page": 0,
    "size": 20,
    "totalElements": 142,
    "totalPages": 8,
    "hasNext": true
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
| **Auth** | `GET /api/v1/auth/me` | Optional (`200` with `authenticated: false` or `401`) | Current user profile & onboarding status (no OAuth token!) |
| **Auth** | `POST /api/v1/auth/logout` | Authenticated | Invalidate session & revoke GitHub OAuth token |
| **Users** | `GET /api/v1/users/me/preferences` | Authenticated | Get detected & preferred languages/frameworks |
| **Users** | `PUT /api/v1/users/me/preferences` | Authenticated | Update preferences (and complete onboarding) |
| **Users** | `POST /api/v1/users/me/github-sync` | Authenticated | Re-scan GitHub profile for languages & topics |
| **Repositories** | `GET /api/v1/repositories` | Public / Optional Auth | Search/filter/sort repositories (language, stack, stars, health) |
| **Repositories** | `GET /api/v1/repositories/{owner}/{repo}` | Public / Optional Auth | Repository detail, languages, health report, & GSoC tags |
| **Issues** | `GET /api/v1/issues` | Public / Optional Auth | Search/filter/sort open issues (language, difficulty, beginner, labels, claimed) |
| **Issues** | `GET /api/v1/issues/{owner}/{repo}/{number}` | Public / Optional Auth | Full issue detail (sanitized HTML), repo health, & difficulty breakdown |
| **Organizations** | `GET /api/v1/organizations` | Public | Discover GSoC organizations by `year`, `category`, `q` |
| **Organizations** | `GET /api/v1/organizations/{slug}` | Public | Organization detail + participating repositories |
| **Bookmarks** | `GET /api/v1/bookmarks` | Authenticated | List user's saved/archived repositories and issues |
| **Bookmarks** | `POST /api/v1/bookmarks` | Authenticated | Save a repository or issue bookmark |
| **Bookmarks** | `PATCH /api/v1/bookmarks/{id}` | Authenticated | Archive or unarchive a bookmark (`{ archived: boolean }`) |
| **Bookmarks** | `DELETE /api/v1/bookmarks/{id}` | Authenticated | Delete a bookmark owned by the current user |
| **Recommendations** | `GET /api/v1/recommendations` | Authenticated | Personalized open issues & repos scored by user stack |
| **Stats** | `GET /api/v1/stats` | Public | Platform counts (`repositoriesIndexed`, `issuesIndexed`, `organizationsIndexed`) |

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
        "githubId": 123456,
        "login": "octocat",
        "name": "The Octocat",
        "avatarUrl": "https://avatars.githubusercontent.com/u/583231",
        "onboardingCompleted": true
      }
    }
    ```
  - When unauthenticated: `{ "authenticated": false, "user": null }`.
  - **Security invariant**: Never includes OAuth access tokens.

#### `POST /api/v1/auth/logout`
- **Auth**: Authenticated (`401` if anonymous).
- **Behavior**: Revokes stored encrypted GitHub token via GitHub `DELETE /applications/{clientId}/token`, clears `access_token_encrypted`, invalidates `HttpSession`, clears `JSESSIONID`.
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
    "preferredFrameworks": ["Spring Boot", "Next.js"]
  }
  ```

#### `PUT /api/v1/users/me/preferences`
- **Auth**: Authenticated (`401`).
- **Request DTO** (`UpdatePreferencesRequest`):
  - `languages`: `@NotNull @Size(max = 20)` list of `@NotBlank @Size(max = 64)`
  - `frameworks`: `@NotNull @Size(max = 30)` list of `@NotBlank @Size(max = 64)`
  - `completeOnboarding`: `Boolean` (optional, default `true` when called from onboarding)
- **Response (`200`)**: Updated preferences DTO.

#### `POST /api/v1/users/me/github-sync`
- **Auth**: Authenticated (`401`).
- **Behavior**: Calls `GitHubGateway.fetchUserProfile(login, decryptedToken)`, updates `detected_languages`, `detected_topics`, and `last_github_sync_at`.
- **Response (`200`)**: `{ "detectedLanguages": [...], "detectedTopics": [...], "syncedAt": "..." }`.

---

### 3.2 Repository Discovery

#### `GET /api/v1/repositories`
- **Query Params** (Bean Validated):
  - `q`: `String` (optional, max 120 chars)
  - `language`: `String` (optional, max 64 chars)
  - `stack`: `FRONTEND | BACKEND | FULLSTACK | OTHER` (optional)
  - `minStars`: `Integer` (`@Min(0)`, optional)
  - `minHealth`: `Integer` (`@Min(0) @Max(100)`, optional)
  - `gsocOnly`: `Boolean` (default `false`)
  - `sort`: `stars | health | updated` (default `stars`)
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
    "hasNext": false
  }
  ```

#### `GET /api/v1/repositories/{owner}/{repo}`
- **Path Validation**: `owner` & `repo` match `^[A-Za-z0-9._-]+$`.
- **Response (`200`)**: `RepositoryDetailDto` (includes full health breakdown, language byte breakdown, open beginner issue count, and linked GSoC organizations).
- **Error (`404`)**: Repository not found locally or on GitHub.

---

### 3.3 Issue Discovery & Detail

#### `GET /api/v1/issues`
- **Query Params**:
  - `q`: `String` (optional, max 120 chars)
  - `language`: `String` (optional)
  - `stack`: `FRONTEND | BACKEND | FULLSTACK | OTHER` (optional)
  - `difficulty`: `EASY | MEDIUM | HARD | ALL` (default `ALL`)
  - `beginnerOnly`: `Boolean` (default `false`)
  - `labels`: comma-separated allowlisted/sanitized labels (optional)
  - `showClaimed`: `Boolean` (default `false`)
  - `minStars`: `Integer` (`@Min(0)`, optional)
  - `sort`: `newest | oldest | most-commented | most-reactions | recently-updated | health-score` (default `newest`)
  - `page`: `Integer` (`@Min(0)`, default `0`)
  - `size`: `Integer` (`@Min(1) @Max(50)`, default `20`)
- **Behavior**: Filters accurately against MySQL `issues` + `repositories` + `issue_labels` (including `difficulty` and `minStars`) and triggers bounded GitHub sync when query coverage is sparse.
- **Response (`200`)**: `PageResponse<IssueSummaryDto>` including `difficulty`, `difficultyReason`, `difficultyConfidence`, `repository` summary, `healthScore`, `labels`, `isBookmarked`.

#### `GET /api/v1/issues/{owner}/{repo}/{number}`
- **Path Validation**: `owner` & `repo` valid GitHub slugs, `number` `@Min(1)`.
- **Response (`200`)**: `IssueDetailDto` including `bodyHtmlSanitized`, `commentsCount`, `reactionsCount`, `difficulty`, `difficultyReason`, `difficultyConfidence`, `repository` health report, and `isBookmarked`.

---

### 3.4 GSoC Organizations

#### `GET /api/v1/organizations`
- **Query Params**: `year` (optional `Integer`), `category` (optional), `q` (optional), `page` (default `0`), `size` (default `20`, max `50`).
- **Response (`200`)**: `PageResponse<OrganizationSummaryDto>` (`id`, `slug`, `name`, `gsocYear`, `category`, `description`, `websiteUrl`, `githubOrgUrl`, `repositoryCount`).

#### `GET /api/v1/organizations/{slug}`
- **Query Params**: `year` (optional; defaults to latest year for `slug`).
- **Response (`200`)**: `OrganizationDetailDto` + list of participating `RepositorySummaryDto`.

---

### 3.5 Bookmarks (Repositories & Issues)

#### `GET /api/v1/bookmarks`
- **Auth**: Authenticated (`401`).
- **Query Params**: `status` (`active | archived | all`, default `active`), `targetType` (`REPOSITORY | ISSUE | ALL`, default `ALL`), `page` (default `0`), `size` (default `20`, max `50`).
- **Response (`200`)**: `PageResponse<BookmarkDto>` containing `id`, `targetType`, `archived`, `savedAt`, `archivedAt`, and either `repository` or `issue` summary.

#### `POST /api/v1/bookmarks`
- **Auth**: Authenticated (`401`).
- **Request DTO** (`CreateBookmarkRequest`):
  ```json
  {
    "targetType": "ISSUE",
    "targetId": 105
  }
  ```
  (`targetType` in `REPOSITORY | ISSUE`, `targetId` `@NotNull @Positive`).
- **Idempotency**: Creating an already-existing bookmark reactivates it (`is_archived = false`) and returns `200`/`201` with the `BookmarkDto` (no duplicate row created).
- **Errors**: `404` if referenced repository/issue does not exist.

#### `PATCH /api/v1/bookmarks/{id}`
- **Auth**: Authenticated (`401`); ownership enforced (`404`/`403` if owned by another user).
- **Request DTO**: `{ "archived": true }`.
- **Response (`200`)**: Updated `BookmarkDto`.

#### `DELETE /api/v1/bookmarks/{id}`
- **Auth**: Authenticated (`401`); ownership enforced.
- **Response**: `204 No Content`.

---

### 3.6 Recommendations & Stats

#### `GET /api/v1/recommendations`
- **Auth**: Authenticated (`401`).
- **Query Params**: `language` (optional), `difficulty` (optional), `page` (default `0`), `size` (default `20`, max `50`).
- **Response (`200`)**: `{ userLanguages, userFrameworks, recommendations: PageResponse<IssueSummaryDto> }` (each item includes `matchScore` 0–100).

#### `GET /api/v1/stats`
- **Response (`200`)**: `{ "repositoriesIndexed": 0, "openIssuesIndexed": 0, "gsocOrganizations": 0 }`.
