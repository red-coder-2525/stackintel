# Target Architecture (`StackIntel`)

> **Phase 5 Deliverable** — Defines the target **Java 21 / Spring Boot 3.x / MySQL 8.x Modular Monolith** architecture paired with the existing **Next.js / React / TypeScript / Tailwind / shadcn/ui** frontend.

## 1. System Overview & Architectural Style

StackIntel evolves IssueScout into a **modular monolith** backend (`backend/`) exposing a versioned REST API (`/api/v1`) backed by a single **MySQL 8.x** relational database, consumed by the existing Next.js frontend.

```mermaid
flowchart TB
    Browser["Browser (Next.js App Router + React 19 + shadcn/ui)"]
    Backend["Spring Boot 3.x Modular Monolith (/api/v1)"]
    Security["Spring Security (OAuth2 Client + Session/CSRF)"]
    Modules["Domain Modules: auth, user, repository, issue, organization, discovery, difficulty, healthscore, recommendation, bookmark"]
    GitHubModule["GitHub Integration Adapter (RestClient / GraphQL + REST)"]
    MySQL[("MySQL 8.x (Flyway + InnoDB)")]
    GitHubAPI["GitHub GraphQL v4 & REST v3"]

    Browser -->|"HTTPS JSON + Session Cookie"| Backend
    Backend --> Security
    Security --> Modules
    Modules --> MySQL
    Modules --> GitHubModule
    GitHubModule -->|"Bounded Retries & Rate-Limit Aware"| GitHubAPI
```

### Explicit Non-Goals (Not Introduced)
- Microservices, Kafka, Kubernetes, Redis, Elasticsearch, GraphQL server for our own API, event-driven architecture, multiple databases, or speculative generic CRUD frameworks.

---

## 2. Backend Package Structure (`backend/`)

```text
backend/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/stackintel/
    │   │   ├── StackIntelApplication.java
    │   │   ├── config/                # Jackson, RestClient, Async executor, OpenAPI, CORS properties
    │   │   ├── security/              # SecurityFilterChain, OAuth2 success/failure handlers, TokenEncryptor, CurrentUser
    │   │   ├── common/
    │   │   │   ├── exception/         # Domain exceptions + @RestControllerAdvice
    │   │   │   ├── response/          # ApiErrorResponse, PageResponse<T>
    │   │   │   └── validation/        # Custom Bean Validation annotations
    │   │   ├── auth/                  # AuthController (/api/v1/auth/me, /logout), AuthService
    │   │   ├── user/                  # User, OAuthAccount, UserPreference, UserController, UserService
    │   │   ├── github/                # GitHubClient adapter, GraphQL/REST DTOs, query builder, rate-limit tracker
    │   │   ├── repository/            # Repository, RepositoryLanguage, StackCategorizer, RepositoryService/Controller
    │   │   ├── issue/                 # Issue, IssueLabel, IssueService/Controller, HTML sanitizer
    │   │   ├── organization/          # Organization (GSoC), OrganizationService/Controller
    │   │   ├── discovery/             # Unified search & sync orchestration across GitHub + MySQL
    │   │   ├── difficulty/            # Explainable Easy/Medium/Hard DifficultyClassifier (Strategy)
    │   │   ├── healthscore/           # 7-factor CommunityHealthCalculator
    │   │   ├── recommendation/        # Personalized RecommendationService/Controller
    │   │   └── bookmark/              # Bookmark entity (repo & issue), BookmarkService/Controller
    │   └── resources/
    │       ├── application.yml
    │       ├── application-dev.yml
    │       ├── application-test.yml
    │       └── db/migration/          # Flyway SQL migrations (V1__..., V2__...)
    └── test/
        └── java/com/stackintel/       # Unit, MockMvc, and MySQL Testcontainers integration tests
```

---

## 3. Module Responsibilities & Low-Level Design (LLD)

### 3.1 `security` & `auth`
- **Responsibilities**: GitHub OAuth2 login, user provisioning/update, encrypted OAuth token persistence, session lifecycle, CSRF protection, and server-side logout + GitHub token revocation.
- **Core Entities**: `User`, `OAuthAccount`.
- **Auth Model**: **Server-side HttpSession (`JSESSIONID` HttpOnly, Secure in prod, SameSite=Lax) + Spring Security OAuth2 Client**.
  - Next.js frontend proxies `/api/v1/*` and `/oauth2/*` (or talks directly to backend with configured CORS + `credentials: "include"` and Cookie-to-Header CSRF token).
  - **Why Session Cookie over JWT in `localStorage`**: Prevents exposing GitHub OAuth tokens or long-lived bearer tokens to frontend JavaScript (`SEC-01`), supports immediate server-side logout/revocation, and works naturally with Spring Security OAuth2 Client.
- **Token Encryption**: `OAuthAccount.accessTokenEncrypted` is encrypted at rest using AES-256-GCM (`Encryptors.delux` / JCA `Cipher` keyed via `STACKINTEL_TOKEN_ENCRYPTION_KEY` env var). Never returned in any API DTO.

```mermaid
sequenceDiagram
    participant B as Browser
    participant FE as Next.js Frontend
    participant SS as Spring Security (OAuth2 Client)
    participant GH as GitHub OAuth
    participant DB as MySQL (users, oauth_accounts)

    B->>FE: Click "Sign in with GitHub"
    FE->>SS: GET /oauth2/authorization/github
    SS->>GH: Redirect to GitHub Authorize (state + PKCE/CSRF)
    GH-->>SS: Callback /login/oauth2/code/github?code=...
    SS->>GH: Exchange code for access_token + fetch user
    SS->>DB: Upsert User + encrypted OAuthAccount
    SS-->>B: Set HttpOnly JSESSIONID + redirect to /onboarding or /explore
    B->>FE: GET /api/v1/auth/me (with session cookie)
    FE->>SS: Validate session
    SS-->>B: UserSummaryDto (no OAuth token!)
```

### 3.2 `github` (Adapter / Facade)
- **Responsibilities**: Isolate all GitHub GraphQL v4 and REST v3 HTTP communication behind `GitHubGateway`.
- **Capabilities**:
  - Repository search (`stars`, `language`, `topic`, `q`) and repository metadata fetch.
  - Issue search (safe escaped query builder using allowlisted qualifiers), single issue detail (`bodyHTML` sanitized), and `REPO_HEALTH_QUERY`.
  - User profile analysis (`USER_PROFILE_QUERY`: top owned repos + starred repos).
  - **Token Selection**: Uses the authenticated user's decrypted OAuth token when present (5,000 req/hr per user), or falls back to an optional server `GITHUB_APP_TOKEN` for public read-only discovery when configured — avoiding `500` crashes on anonymous discovery.
  - **Resilience**: Spring `RestClient` with connect (`5s`) and read (`15s`) timeouts, `X-RateLimit-Remaining` / `rateLimit` header inspection, bounded exponential backoff only on idempotent `GET`/GraphQL reads for transient `502/503` (never retrying `401`/`403` rate-limit exhaustion blindly — translates to `429 Too Many Requests` or `503 Service Unavailable`).

```mermaid
sequenceDiagram
    participant C as DiscoveryService
    participant G as GitHubGateway
    participant RL as RateLimitGuard
    participant API as GitHub GraphQL/REST

    C->>G: searchIssues(criteria, userTokenOrAppToken)
    G->>G: Build escaped search query
    G->>RL: Check known rate-limit reset window
    alt Rate limit exhausted
        RL-->>C: Throw GitHubRateLimitException (429/503)
    else Quota available
        G->>API: POST /graphql (5s connect, 15s read timeout)
        API-->>G: Response + X-RateLimit headers
        G->>RL: Record remaining quota & reset timestamp
        G-->>C: Mapped immutable GitHub DTOs
    end
```

### 3.3 `repository` & `organization`
- **Responsibilities**:
  - `RepositoryService`: Search/filter/sort persisted repositories (`primary_language`, `repository_languages`, `stack_category`, `min_stars`, `sort=stars|health|updated`), trigger bounded GitHub repo discovery sync when DB has insufficient fresh matches, and categorize repositories (`FRONTEND`, `BACKEND`, `FULLSTACK`, `OTHER`) using deterministic rules over `primary_language`, `topics`, and description keywords (`StackCategorizer`).
  - `OrganizationService`: Manage curated GSoC organizations (`organizations` + `organization_repositories`), filterable by `gsocYear`, `category`, and search query, with linkable GitHub repos & beginner issues.

### 3.4 `issue` & `discovery`
- **Responsibilities**:
  - `DiscoveryService`: Coordinates issue search across MySQL (`issues` + `repositories` + `issue_labels`) and live GitHub sync. Fixes IssueScout's broken difficulty filter by querying/filtering against evaluated `difficulty` in MySQL and performing bounded sync when needed.
  - `IssueService`: Single issue detail retrieval (`owner/repo/number`), HTML sanitization (`OWASP Java HTML Sanitizer` on `bodyHTML` before storing/returning), and label persistence.

### 3.5 `difficulty` (Strategy Pattern)
- **Why Strategy Pattern**: Allows clean separation between deterministic rule-based classification (MVP default) and an optional future strategy (e.g., maintainer-label override or optional LLM fallback) without cluttering `IssueService`.
- **Explainable Rule Classifier (`RuleBasedDifficultyStrategy`)**:
  - Evaluates **word-boundary** (`\b...\b`) regex matches rather than `.includes()` substrings (fixing `"prefix"`/`"debug"` false positives).
  - Separates signal weights: maintainer explicit labels (`good first issue`, `first-timers-only`, `easy`, `hard`, `complex`, `architecture`), title/body complexity signals, and description length (`> 2000` adds complex signal; empty bodies do **not** receive `confidence = 1.0` `"easy"` — instead yield low confidence `"unknown"` or `"easy"` with explicit `"Minimal description; labeled beginner-friendly"` reason).
  - Persists `difficulty` (`EASY`, `MEDIUM`, `HARD`, `UNKNOWN`), `difficulty_reason` (human-readable explanation of matched signals), and `difficulty_confidence` (`0.00–1.00`).

### 3.6 `healthscore`
- **Responsibilities**: Pure domain service `CommunityHealthCalculator` computing the 7-factor 0–100 score from `GitHubRepoHealthDto` (`CONTRIBUTING.md` 15, License 10, Code of Conduct 5, Recent Commit 20, Stars 15, Issue Response Time 20, Merged PRs 15), returning `HealthDetailsDto` (now explicitly including `hasCodeOfConduct`).
- **Reliability Fix**: Throws/propagates upstream GitHub failures so failed fetches are **never** written to `repositories.health_score = 0`.

### 3.7 `bookmark`, `user`, `recommendation`
- **`BookmarkService`**: Transactional CRUD for bookmarking **both issues and repositories** (`targetType = ISSUE | REPOSITORY`), archiving/unarchiving, and batch `Set<Long>` lookup for annotating search pages. Enforces ownership (`user_id = currentUserId`) on every read/write.
- **`UserService`**: Onboarding completion, preferences (`preferredLanguages`, `preferredFrameworks`), and explicit `POST /api/v1/users/me/github-sync` re-scan (fixing IssueScout's broken re-scan).
- **`RecommendationService`**: Scores open issues from user's top languages/frameworks using the preserved 100-point rubric (language rank 50/35/20, health `0.3 * score`, difficulty bonus 10/5/0, framework/topic match +10), backed by MySQL + bounded GitHub sync.

---

## 4. Caching & Freshness Strategy (No Redis)

- **Repository Health & Metadata (`repositories`)**: Cached permanently in MySQL with `last_enriched_at`. Threshold = **48 hours**.
  - Fresh (`< 48h`): Served directly from MySQL.
  - Stale (`>= 48h`): Returned immediately (stale-while-revalidate) while a bounded `@Async` background task refreshes the repo (`stargazer_count`, `fork_count`, `primary_language`, `description`, `health_score`, and health flags atomically).
  - Missing: Computed synchronously before persisting (failing safely without writing `0`).
- **Issue Difficulty & State (`issues`)**: Cached in MySQL with `difficulty_evaluated_at` and `last_synced_at` (24-hour refresh threshold).
- **Static / Stats**: `/api/v1/stats` runs `SELECT COUNT(*) FROM repositories` (with an optional short-lived Spring `@Cacheable` / Caffeine or simple `ConcurrentMap` TTL only if metrics warrant it — YAGNI until measured).

---

## 5. Centralized Error Handling

`@RestControllerAdvice` maps exceptions to a consistent JSON contract (`ApiErrorResponse`):
```json
{
  "timestamp": "2026-12-07T11:20:00Z",
  "status": 400,
  "code": "VALIDATION_ERROR",
  "message": "Invalid request parameters",
  "path": "/api/v1/repositories",
  "fieldErrors": [
    { "field": "minStars", "message": "must be greater than or equal to 0" }
  ]
}
```
- `MethodArgumentNotValidException` / `ConstraintViolationException` -> `400`
- `AuthenticationException` -> `401`
- `AccessDeniedException` -> `403`
- `ResourceNotFoundException` -> `404`
- `GitHubRateLimitException` -> `429` (with `Retry-After` if provided by GitHub)
- `GitHubUpstreamException` -> `502` / `503`
- Unhandled `Exception` -> `500` (sanitized message, no stack traces leaked to client).
