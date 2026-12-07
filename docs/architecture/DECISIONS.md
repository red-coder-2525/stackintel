# Architecture Decision Records (`DECISIONS.md`)

> **Phase 5 Deliverable** — Documents significant architectural, security, and database trade-offs for `IssueScout → StackIntel`.

---

## ADR-001: Modular Monolith in Java 21 + Spring Boot 3.x
- **Context**: IssueScout currently couples Next.js UI and backend Route Handlers in Node/TypeScript with Mongoose. StackIntel requires a maintainable Java 21 / Spring Boot 3.x backend with relational MySQL persistence.
- **Problem**: Choosing the right backend structure without introducing distributed complexity.
- **Alternatives Considered**:
  1. Separate microservices (`auth-service`, `github-sync-service`, `discovery-service`).
  2. Layered technical packages only (`controllers/`, `services/`, `repositories/`).
  3. **Modular monolith** organized by business capability (`auth`, `user`, `github`, `repository`, `issue`, `organization`, `discovery`, `difficulty`, `healthscore`, `recommendation`, `bookmark`).
- **Selected Approach**: Option 3 — Modular monolith.
- **Reason & Trade-offs**: Keeps deployment, transactions, and local development simple (single Maven artifact, single MySQL schema) while enforcing clear domain boundaries. Requires discipline to avoid cross-module entity leakage (enforced via DTOs and service interfaces).

## ADR-002: Session-Based Auth (`HttpSession` + Spring OAuth2 Client) over Client-Exposed JWT
- **Context**: IssueScout's NextAuth config exposes `session.accessToken` to browser JavaScript (`SEC-01`) and stores immutable claims in a stateless JWT.
- **Problem**: How should the Next.js frontend authenticate against Spring Boot while protecting GitHub OAuth tokens?
- **Alternatives Considered**:
  1. Issue custom JWTs to browser `localStorage`.
  2. **Spring Security OAuth2 Client with `HttpOnly` session cookie (`JSESSIONID`) + CSRF protection**.
- **Selected Approach**: Option 2 — Server-managed session cookie (backed by MySQL or in-memory during single-node MVP; Spring Session JDBC if multi-instance horizontal scaling is later needed).
- **Reason & Trade-offs**: GitHub OAuth `access_token` stays encrypted at rest in `oauth_accounts` and never leaves the server; sign-out immediately invalidates the session and revokes the GitHub token. Trade-off is requiring CSRF token handling (`CookieCsrfTokenRepository`) and CORS `allowCredentials(true)` (or same-origin Next.js rewrite proxy).

## ADR-003: Single Authoritative MySQL 8.x Database (No Redis, No MongoDB)
- **Context**: IssueScout uses MongoDB for user data, embedded bookmark snapshots, 24h `CachedIssue` TTL, and 48h `IndexedRepo` cache.
- **Problem**: Whether to introduce Redis alongside MySQL for caching.
- **Selected Approach**: Use **MySQL 8.x alone** managed by Flyway (`spring.jpa.hibernate.ddl-auto=validate`). Store repository/issue freshness timestamps (`last_enriched_at`, `difficulty_evaluated_at`) directly on `repositories` and `issues`.
- **Reason & Trade-offs**: Eliminates dual-database synchronization bugs, removes operational complexity (Redis), and supports SQL filtering/sorting/pagination across repositories, stars, stack categories, and difficulty in one ACID store. If hot read traffic later bottlenecks MySQL, an in-process Caffeine cache or Redis can be added with measured justification.

## ADR-004: Rule-Based Explainable Difficulty Classifier as Default (Defer OpenAI)
- **Context**: IssueScout uses a keyword heuristic plus `gpt-4o-mini` fallback via `openai` SDK.
- **Problem**: `gpt-4o-mini` adds external latency, API cost risk, and non-determinism, while `DifficultyBadge` mislabeled it `"Analyzed by GPT-4o"`.
- **Selected Approach**: Implement a deterministic, word-boundary-aware rule-based `DifficultyClassifier` (Strategy pattern) returning `difficulty`, `difficulty_reason`, and `difficulty_confidence`. Keep OpenAI optional behind a disabled-by-default feature flag/strategy.
- **Reason & Trade-offs**: Zero API cost, instant classification, deterministic tests, and transparent explanations for users. Slightly lower nuance on ambiguous unlabelled issues, acceptable for MVP.

## ADR-005: Normalized Bookmarks Referencing `repositories` and `issues`
- **Context**: IssueScout stores unvalidated `Mixed` JSON blobs in `Bookmark.issueData` (`SEC-05`).
- **Selected Approach**: `bookmarks` table references `users.id` and either `repositories.id` or `issues.id` (enforced via `CHECK` constraint and unique indexes).
- **Reason & Trade-offs**: Prevents forged URLs/scores, eliminates duplicated JSON snapshots, and naturally supports both repository and issue bookmarks required by StackIntel. Requires saving the referenced `Repository`/`Issue` record before creating the bookmark.

## ADR-006: Remove Dead/Out-of-Scope Features (`SurveyVote`, Write-Only `SearchLog`)
- **Context**: `SurveyVote` has no UI consumer; `SearchLog` is write-only with 4 indexes.
- **Selected Approach**: Drop `SurveyVote` and omit `SearchLog` database persistence (use structured application logging instead).
- **Reason & Trade-offs**: Reduces schema clutter, write amplification, and maintenance surface in alignment with YAGNI.
