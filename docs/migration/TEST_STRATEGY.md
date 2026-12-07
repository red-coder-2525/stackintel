# Test Strategy (`StackIntel`)

> **Phase 6 Deliverable** — Defines backend, database, security, and frontend verification gates. No feature is complete until its tests pass against real MySQL behavior.

## 1. Backend Testing (`backend/src/test/java/com/stackintel/`)

| Layer | Tools | Scope & Requirements |
|---|---|---|
| **Unit Tests** | JUnit 5, Mockito, AssertJ | Pure business logic: `RuleBasedDifficultyStrategy`, `CommunityHealthCalculator`, `StackCategorizer`, `RecommendationService` scoring, GitHub query escaping, HTML sanitization. |
| **Web / API Slice & Security Tests** | Spring Boot Test, `MockMvc`, `spring-security-test` | Request validation (`400`), auth guards (`401`), ownership/IDOR checks (`403`/`404`), CSRF enforcement, `ApiErrorResponse` format, and verifying `/api/v1/auth/me` never leaks `accessToken`. |
| **External Integration Tests** | WireMock / `MockWebServer` | `GitHubGateway` GraphQL/REST parsing, connect/read timeouts, `401` invalid token, `403`/`429` rate limit translation, `502`/`503` transient failures. |
| **Database & Migration Tests** | **Testcontainers (`mysql:8.x`)**, `@DataJpaTest` / `@SpringBootTest` | Flyway clean migration (`V1`, `V2`, ...), `hibernate.ddl-auto=validate`, unique constraints (`uk_users_github_id`, `uk_repositories_github_id`, `uk_bookmarks_user_issue`), `CHECK` constraints, cascade deletes, pagination, and `EXPLAIN` / `EXPLAIN ANALYZE` index verification. **H2 is NOT used as a substitute for MySQL compatibility.** |

## 2. Frontend Testing

> Note: The existing repository has zero automated tests and no test runner in `package.json`. During Step 14, we will introduce **Vitest + React Testing Library** (or Playwright for E2E where appropriate) after approval, and fix the `node` / `libllhttp` runtime issue in the local environment if needed.

Required frontend test coverage:
- API client integration & error normalization
- Loading states (skeletons), empty states, and error states
- Authentication states (signed-out vs signed-in vs onboarding redirect)
- Filter, stack-category, difficulty, star-sort, and "Load More" pagination behavior (verifying no lost pages)
- Bookmark & archive toggles for repositories and issues

## 3. Security Regression Checklist

Every PR/step must verify:
- [ ] No OAuth token serialized in any API JSON response (`SEC-01`)
- [ ] No unauthenticated mutation or expensive external fan-out (`SEC-02`)
- [ ] All `bodyHTML` sanitized before storage/render (`SEC-03`)
- [ ] Search terms/labels/languages sanitized/validated before GitHub query construction (`SEC-04`)
- [ ] Bookmarks reference server-verified IDs scoped to `currentUser.id` (`SEC-05`)
- [ ] All query/path/body DTOs validated via Jakarta Bean Validation (`SEC-06`)

## 4. Quality Gate Commands (Target)

```bash
# Backend unit + MySQL Testcontainers integration suite
cd backend && ./mvnw test

# Frontend lint, typecheck, and build
npm run lint && npm run build
```
