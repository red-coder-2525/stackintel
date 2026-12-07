# Test Strategy (`StackIntel`)

> **Phase 6 & Pre-Implementation Source of Truth** — Defines backend, database, security, sync, and frontend verification gates. No feature is complete until its tests pass against real MySQL behavior.

## 1. Backend Testing (`backend/src/test/java/com/stackintel/`)

| Layer | Tools | Scope & Requirements |
|---|---|---|
| **Unit Tests** | JUnit 5, Mockito, AssertJ | Pure domain & security logic: `AesGcmTokenEncryptor` (96-bit IV uniqueness, AAD tampering rejection, key-version rotation), `RuleBasedDifficultyStrategy`, `CommunityHealthCalculator`, `StackCategorizer`, `RecommendationService` scoring, `GitHubSearchQueryBuilder` qualifier escaping, OWASP HTML sanitizer XSS payloads. |
| **Web / API Slice & Security Tests** | Spring Boot Test, `MockMvc`, `spring-security-test` | Request validation (`400` on invalid `page`/`size`/`sort`/`minStars`/slugs), auth guards (`401`), bookmark ownership/IDOR (`404`), CSRF enforcement (`403` without token), cooldown `429` on `/users/me/github-sync`, `ApiErrorResponse` format, and asserting `/api/v1/auth/me` never leaks tokens (`SEC-01`). |
| **External Integration & Sync Tests** | WireMock / `MockWebServer` | `GitHubGateway` GraphQL/REST parsing, `5s`/`15s` timeouts, `401` invalid token, `403`/`429` rate-limit pause (`next_retry_at`), `502`/`503` backoff, and confirming failed syncs preserve existing `health_score` without writing `0`. |
| **Database, Sync & Migration Tests** | **Testcontainers (`mysql:8.x`)**, `@DataJpaTest` / `@SpringBootTest` | Flyway clean migration (`V1`, `V2`, ...), `hibernate.ddl-auto=validate`, unique constraints (`uk_oauth_provider_user`, `uk_repositories_github_id`, `uk_bookmarks_user_repo`, `uk_bookmarks_user_issue`), `chk_bookmarks_target` CHECK constraint rejection, FK delete cascades, `sync_jobs` atomic lease claim & restart lease recovery, deterministic `, id DESC` pagination, and `EXPLAIN` / `EXPLAIN ANALYZE` index verification. **H2 is NOT used as a substitute for MySQL compatibility.** |

## 2. Frontend Testing

> Note: The existing repository has zero automated tests and no test runner in `package.json`. During Step 14, after approval, we will add **Vitest + React Testing Library** (and resolve the local Homebrew `node` / `libllhttp.9.4.dylib` issue if needed).

Required frontend test coverage:
- API client integration, CSRF header injection, & error normalization
- Loading states (skeletons), empty states, stale/pending enrichment badges, and error states
- Authentication states (signed-out vs signed-in vs onboarding redirect)
- Filter, stack-category, difficulty, star-sort, and "Load More" pagination behavior (verifying no lost pages)
- Bookmark & archive toggles for repositories and issues

## 3. Security & Architecture Regression Checklist

Every PR/step must verify:
- [ ] Ordinary `GET` endpoints perform zero synchronous GitHub API calls
- [ ] No OAuth token serialized in any API JSON response or log (`SEC-01`)
- [ ] OAuth tokens encrypted with AES-256-GCM + fresh 96-bit IV + AAD (`provider:providerUserId`)
- [ ] `sync_jobs` prevents duplicate concurrent syncs and recovers expired `RUNNING` leases on restart
- [ ] Failed enrichment never overwrites valid persisted `health_score` or stores `0` (`SEC-02`)
- [ ] All `bodyHTML` sanitized before storage/render (`SEC-03`)
- [ ] Search terms/labels/languages validated/escaped before GitHub query construction (`SEC-04`)
- [ ] Bookmarks enforce `CHECK` constraint, `user_id` ownership, and server-verified IDs (`SEC-05`)
- [ ] Pagination validates `page >= 0`, `size 1..50`, allowlisted `sort`, and applies `, id DESC` (`SEC-06`)

## 4. Quality Gate Commands (Target)

```bash
# Backend unit + MySQL Testcontainers integration suite
cd backend && ./mvnw test

# Frontend lint, typecheck, and build
npm run lint && npm run build
```
