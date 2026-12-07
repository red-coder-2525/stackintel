# Architecture Decision Records (`DECISIONS.md`)

> **Phase 5 & Pre-Implementation Finalization Deliverable** — Documents significant architectural, security, synchronization, and database trade-offs for `IssueScout → StackIntel`.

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
- **Selected Approach**: Option 2 — Server-managed session cookie (in-memory for single-node MVP; Spring Session JDBC if horizontal scaling is needed later).
- **Reason & Trade-offs**: GitHub OAuth `access_token` stays encrypted at rest in `oauth_accounts` and never leaves the server; sign-out immediately invalidates the session and revokes the GitHub token. Trade-off is requiring CSRF token handling (`CookieCsrfTokenRepository`) and CORS `allowCredentials(true)` (or same-origin Next.js proxy).

## ADR-003: Single Authoritative MySQL 8.x Database (No Redis, No MongoDB)
- **Context**: IssueScout uses MongoDB for user data, embedded bookmark snapshots, 24h `CachedIssue` TTL, and 48h `IndexedRepo` cache.
- **Problem**: Whether to introduce Redis alongside MySQL for caching.
- **Selected Approach**: Use **MySQL 8.x alone** managed by Flyway (`spring.jpa.hibernate.ddl-auto=validate`). Store repository/issue freshness metadata directly on `repositories` and `issues`.
- **Reason & Trade-offs**: Eliminates dual-database synchronization bugs, removes operational complexity (Redis), and supports SQL filtering/sorting/pagination across repositories, stars, stack categories, and difficulty in one ACID store.

## ADR-004: Rule-Based Explainable Difficulty Classifier as Default (Defer OpenAI)
- **Context**: IssueScout uses a keyword heuristic plus `gpt-4o-mini` fallback via `openai` SDK.
- **Problem**: `gpt-4o-mini` adds external latency, API cost risk, and non-determinism, while `DifficultyBadge` mislabeled it `"Analyzed by GPT-4o"`.
- **Selected Approach**: Implement a deterministic, word-boundary-aware rule-based `DifficultyClassifier` (Strategy pattern) returning `difficulty`, `difficulty_reason`, and `difficulty_confidence`. Keep OpenAI optional behind a disabled-by-default feature flag/strategy.
- **Reason & Trade-offs**: Zero API cost, instant classification, deterministic tests, and transparent explanations for users. Slightly lower nuance on ambiguous unlabelled issues, acceptable for MVP.

## ADR-005: Normalized Bookmarks Referencing `repositories` and `issues`
- **Context**: IssueScout stores unvalidated `Mixed` JSON blobs in `Bookmark.issueData` (`SEC-05`).
- **Selected Approach**: `bookmarks` table references `users.id` and either `repositories.id` or `issues.id` (enforced via `CHECK` constraint and nullable-column unique indexes).
- **Reason & Trade-offs**: Prevents forged URLs/scores, eliminates duplicated JSON snapshots, and naturally supports both repository and issue bookmarks required by StackIntel.

## ADR-006: Remove Dead/Out-of-Scope Features (`SurveyVote`, Write-Only `SearchLog`)
- **Context**: `SurveyVote` has no UI consumer; `SearchLog` is write-only with 4 indexes.
- **Selected Approach**: Drop `SurveyVote` and omit `SearchLog` database persistence (use structured application logging instead).
- **Reason & Trade-offs**: Reduces schema clutter, write amplification, and maintenance surface in alignment with YAGNI.

---

## ADR-007: Canonical OAuth Identity Ownership & AES-256-GCM Token Encryption
- **Context**: Initial schema draft duplicated GitHub identity on both `users.github_id` and `oauth_accounts.provider_user_id` with mismatched types (`BIGINT` vs `VARCHAR(64)`).
- **Problem**: Define single-source-of-truth identity ownership and cryptographic protection for persisted OAuth tokens.
- **Alternatives Considered**:
  1. Keep `github_id` on `users` and treat `oauth_accounts` as secondary token storage.
  2. **Canonical internal `users.id` with `oauth_accounts` owning `(provider, provider_user_id)`**.
- **Selected Approach**: Option 2 — `users.id` is the sole internal identity key; `oauth_accounts` owns external provider binding via `UNIQUE (provider, provider_user_id)` and `UNIQUE (user_id, provider)`.
- **Encryption & Key Management**:
  - `oauth_accounts.access_token_encrypted` stores `v{version}:{base64(12-byte-IV || ciphertext || 16-byte-GCM-tag)}` encrypted with `AES/GCM/NoPadding` (256-bit key) using `AAD = "{provider}:{providerUserId}"`.
  - Key material loaded from `STACKINTEL_TOKEN_ENCRYPTION_KEY` (and optional `STACKINTEL_TOKEN_ENCRYPTION_PREVIOUS_KEY` for rotation), validated at startup.
- **Trade-offs**: Joining `oauth_accounts` on login/sync adds one indexed lookup; gains clean multi-provider extensibility, eliminates split-brain identity state, and enables zero-downtime key rotation.

## ADR-008: MySQL-Isolated Read Paths & Database-Backed Synchronization (`sync_jobs`)
- **Context**: Early drafts allowed `GET /api/v1/issues` and `GET /api/v1/repositories` to trigger live GitHub calls when DB matches were sparse.
- **Problem**: Synchronous GitHub calls on ordinary `GET` endpoints couple user-facing latency and availability to GitHub rate limits and network jitter, while lacking duplicate-sync protection or restart recovery.
- **Alternatives Considered**:
  1. Synchronous fallback to GitHub inside `GET` controllers.
  2. External broker (RabbitMQ/Kafka) + Redis distributed locks.
  3. **Pure MySQL reads for ordinary `GET` requests + MySQL-backed `sync_jobs` lease table + Spring `@Scheduled` & bounded `ThreadPoolTaskExecutor`**.
- **Selected Approach**: Option 3.
- **Reason & Trade-offs**: Keeps all ordinary read requests fast, deterministic, and independent of external API availability, while preventing duplicate concurrent syncs (`UNIQUE (job_type, target_key)` + `locked_until` lease) and recovering crashed `RUNNING` jobs after restart without adding Redis or a message broker. Trade-off: newly searched obscure topics/repos not yet in MySQL are queued for background sync (or synced via explicit `POST /api/v1/sync/*` / onboarding scan) rather than appearing synchronously on the first millisecond.

## ADR-009: Explicit Freshness & Enrichment Status State Machine
- **Context**: IssueScout stored `healthScore: 0` when GitHub calls failed (`SEC-02`), making failed calculations indistinguishable from valid `0` scores and overwriting cached scores.
- **Selected Approach**: Separate `enrichment_status` (`PENDING`, `COMPLETE`, `PARTIAL`, `FAILED`) and `difficulty_status` (`PENDING`, `COMPLETE`, `FAILED`) from nullable/valid metric values (`health_score`, `difficulty`), and record `last_enriched_at`, `last_sync_attempt_at`, and `last_sync_error`.
- **Reason & Trade-offs**: Stale-while-revalidate serves valid prior data (`isStale: true`) while refreshing asynchronously; failed refreshes record error metadata without clobbering previously valid metrics.

## ADR-010: Deterministic Offset Pagination with Keyset Migration Path
- **Context**: Pagination contract needed strict validation bounds, tie-breaking, and a future path past deep-offset degradation.
- **Selected Approach**: Standardize 0-based `page` (`>= 0`), `size` (`1..50`, default `20`), strict `400 Bad Request` on invalid parameters/sort keys, deterministic secondary sort `, id DESC` on every query, and composite indexes ordered `(filter_cols..., sort_col DESC, id DESC)`.
- **Reason & Trade-offs**: Simple total-count UX for MVP (`totalElements`, `totalPages`, `hasNext`) while keeping schema/indexes ready for future `nextCursor` keyset pagination if high-page traversal becomes common.

## ADR-011: Evidence-Driven Mandatory vs. Candidate MySQL Indexes
- **Context**: Early schema included wide 7-column composite indexes (`idx_issues_discovery`) where optional filters in the middle of the index prevent leftmost-prefix sort optimization.
- **Selected Approach**: Separate **mandatory** indexes (PKs, unique invariants, FK columns, default discovery sorts) from **candidate** composite indexes (`EXPLAIN ANALYZE` verification required in Phase 7 before finalizing).
- **Reason & Trade-offs**: Avoids premature write amplification and unused indexes while ensuring core discovery queries and FK cascades stay fast.
