# Target Architecture (`StackIntel`)

> **Phase 5 & Pre-Implementation Source of Truth** — Defines the target **Java 21 / Spring Boot 3.x / MySQL 8.x Modular Monolith** architecture paired with the existing **Next.js / React / TypeScript / Tailwind / shadcn/ui** frontend.
>
> Detailed specifications live in [SECURITY_ARCHITECTURE.md](file:///Users/pratik/Desktop/issuescout.dev/docs/architecture/SECURITY_ARCHITECTURE.md), [GITHUB_SYNC_DESIGN.md](file:///Users/pratik/Desktop/issuescout.dev/docs/architecture/GITHUB_SYNC_DESIGN.md), [TARGET_DATABASE_DESIGN.md](file:///Users/pratik/Desktop/issuescout.dev/docs/architecture/TARGET_DATABASE_DESIGN.md), and [ERD.md](file:///Users/pratik/Desktop/issuescout.dev/docs/architecture/ERD.md).

## 1. System Overview & Architectural Style

StackIntel evolves IssueScout into a **modular monolith** backend (`backend/`) exposing a versioned REST API (`/api/v1`) backed by a single **MySQL 8.x** relational database, consumed by the existing Next.js frontend.

```mermaid
flowchart TB
    Browser["Browser (Next.js App Router + React 19 + shadcn/ui)"]
    Backend["Spring Boot 3.x Modular Monolith (/api/v1)"]
    Security["Spring Security (OAuth2 Client + HttpSession + CSRF)"]
    Modules["Domain Modules: auth, user, repository, issue, organization, discovery, difficulty, healthscore, recommendation, bookmark"]
    SyncWorker["GitHubSyncScheduler & Bounded Worker (sync_jobs)"]
    GitHubModule["GitHub Integration Adapter (RestClient / GraphQL + REST)"]
    MySQL[("MySQL 8.x (Flyway + InnoDB)")]
    GitHubAPI["GitHub GraphQL v4 & REST v3"]

    Browser -->|"HTTPS JSON + Session Cookie"| Backend
    Backend --> Security
    Security --> Modules
    Modules -->|"Read / Write (Ordinary GETs stay here)"| MySQL
    SyncWorker -->|"Claim Leases & Persist"| MySQL
    SyncWorker --> GitHubModule
    Modules -.->|"Explicit Profile Sync Only"| GitHubModule
    GitHubModule -->|"Bounded Retries & Rate-Limit Guard"| GitHubAPI
```

### Explicit Non-Goals (Not Introduced)
- Microservices, Kafka, RabbitMQ, Kubernetes, Redis, Elasticsearch, GraphQL server for our own API, event-driven architecture, multiple databases, or speculative generic CRUD frameworks.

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
    │   │   ├── security/              # SecurityFilterChain, OAuth2 handlers, AesGcmTokenEncryptor, CurrentUser
    │   │   ├── common/
    │   │   │   ├── exception/         # Domain exceptions + @RestControllerAdvice
    │   │   │   ├── response/          # ApiErrorResponse, PageResponse<T>
    │   │   │   └── validation/        # Custom Bean Validation annotations
    │   │   ├── auth/                  # AuthController (/api/v1/auth/me, /logout), AuthService
    │   │   ├── user/                  # User, OAuthAccount, UserPreference, UserController, UserService
    │   │   ├── github/                # GitHubGateway adapter, GraphQL/REST DTOs, query escaper, rate-limit guard
    │   │   ├── sync/                  # SyncJob entity, MySQL lease scheduler, bounded worker, startup recovery
    │   │   ├── repository/            # Repository, RepositoryLanguage, StackCategorizer, RepositoryService/Controller
    │   │   ├── issue/                 # Issue, IssueLabel, IssueService/Controller, OWASP HTML sanitizer
    │   │   ├── organization/          # Organization (GSoC), OrganizationService/Controller
    │   │   ├── discovery/             # Unified MySQL search/filter/sort specifications + stale enqueueing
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
        └── java/com/stackintel/       # Unit, MockMvc, WireMock, and MySQL Testcontainers integration tests
```

---

## 3. Module Responsibilities & Design Summary

### 3.1 `security` & `auth`
- Canonical user identity is `users.id`; external GitHub identity (`provider='GITHUB'`, `provider_user_id`) is owned uniquely by `oauth_accounts`.
- Server-managed `HttpSession` (`JSESSIONID` `HttpOnly`, `SameSite=Lax`, `Secure` in prod) + SPA CSRF (`CookieCsrfTokenRepository`).
- GitHub OAuth `access_token` is encrypted with AES-256-GCM (random 96-bit IV, 128-bit tag, AAD bound to `provider:providerUserId`, versioned key rotation) and never serialized to frontend DTOs or logs.
- See [SECURITY_ARCHITECTURE.md](file:///Users/pratik/Desktop/issuescout.dev/docs/architecture/SECURITY_ARCHITECTURE.md).

### 3.2 `github` & `sync`
- Ordinary `GET` discovery endpoints read **exclusively from MySQL** — zero synchronous GitHub API calls on read paths.
- Background `GitHubSyncScheduler` + `SyncJob` lease table (`PENDING -> RUNNING -> SUCCEEDED | FAILED`) coordinates repository discovery, repository enrichment, issue sync, and GSoC repo sync with cooldowns, bounded `ThreadPoolTaskExecutor`, `5s`/`15s` timeouts, rate-limit pause, exponential backoff, and crash/restart lease recovery.
- Only `POST /api/v1/users/me/github-sync` (authenticated, 5-minute cooldown) calls GitHub synchronously using the user's decrypted OAuth token to refresh `detected_languages` and `detected_topics`.
- See [GITHUB_SYNC_DESIGN.md](file:///Users/pratik/Desktop/issuescout.dev/docs/architecture/GITHUB_SYNC_DESIGN.md).

### 3.3 `repository`, `issue`, `organization`, `discovery`
- `RepositoryService`: Filters/sorts persisted repositories (`primary_language`, `repository_languages`, `stack_category`, `min_stars`, `min_health`, `gsocOnly`, `sort=stars|health|updated`) with deterministic `, id DESC` tie-breaking; categorizes stack (`FRONTEND`, `BACKEND`, `FULLSTACK`, `OTHER`) via `StackCategorizer`.
- `IssueService` & `DiscoveryService`: Filters/sorts open issues (`language`, `stack`, `difficulty`, `beginnerOnly`, `labels`, `showClaimed`, `minStars`) in MySQL, sanitizes `bodyHTML` via OWASP Java HTML Sanitizer during sync, and enqueues async refresh jobs for stale records without blocking HTTP responses.
- `OrganizationService`: Serves seeded/synced GSoC organizations (`gsocYear`, `category`, `q`) and participating repositories.

### 3.4 `difficulty` & `healthscore`
- `RuleBasedDifficultyStrategy` classifies `EASY`/`MEDIUM`/`HARD`/`UNKNOWN` deterministically with word-boundary regexes, storing `difficulty`, `difficulty_status`, `difficulty_reason`, and `difficulty_confidence`.
- `CommunityHealthCalculator` computes the 7-factor 0–100 score (`CONTRIBUTING.md` 15, License 10, Code of Conduct 5, Recent Commit 20, Stars 15, Response Time 20, Merged PRs 15). Failed calculations throw/record `enrichment_status = 'FAILED'` without overwriting valid prior scores or storing `0` (`SEC-02`).

### 3.5 `bookmark`, `user`, `recommendation`
- `BookmarkService`: Unified bookmarks for both `REPOSITORY` and `ISSUE` targets (`CHECK` + nullable unique constraints), enforcing `user_id = currentUser.id` ownership.
- `RecommendationService`: Scores persisted open issues matching `user_preferred_languages` and `user_preferred_frameworks` using the 100-point rubric (`50/35/20` language rank, `0.3 * healthScore`, `10/5/0` difficulty, `+10` framework/topic match) with zero synchronous GitHub calls.

---

## 4. Data Freshness, Pagination & Error Handling

- **Freshness**: Repositories (`48h` stale window) and issues (`24h` stale window) expose `healthStatus` / `difficultyStatus` (`PENDING`, `COMPLETE`, `PARTIAL`, `FAILED`), `lastEnrichedAt`, and `isStale` so incomplete/failed indexing is represented transparently.
- **Pagination**: Offset pagination (`page >= 0`, `size 1..50`, default `20`) with deterministic `, id DESC` tie-breaking, strict `400` validation on bad params/sorts, and keyset-ready indexes for future cursor migration.
- **Error Handling**: Centralized `@RestControllerAdvice` returning `ApiErrorResponse` (`timestamp`, `status`, `code`, `message`, `path`, `fieldErrors`) with no stack trace leakage.
