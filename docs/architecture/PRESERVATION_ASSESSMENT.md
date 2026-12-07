# Preservation Assessment (`IssueScout → StackIntel`)

> **Phase 2 Deliverable** — Evaluates all 15 existing subsystems using the classification: `KEEP` (preserve behavior), `IMPROVE` (good foundation, requires changes), `REIMPLEMENT` (valuable business behavior, must be reimplemented in Spring Boot/MySQL), `REMOVE` (unnecessary, redundant, or harmful).

## Summary Matrix

| # | Subsystem | Primary Files | Classification | Summary Action |
|---|---|---|---|---|
| 1 | GitHub API Integration | `src/services/github.ts`, `src/app/api/issues/[id]/route.ts` | **REIMPLEMENT** | Port GraphQL/REST queries to Spring Boot `github` module with rate-limit handling, timeouts, query escaping, and app/user token support |
| 2 | Repository Discovery | `src/models/IndexedRepo.ts`, `src/app/api/stats/route.ts` | **REIMPLEMENT** | IssueScout only indexes repos passively via issue enrichment; StackIntel needs dedicated repo discovery, stack categorization, star filtering, and GSoC org support |
| 3 | Issue Discovery | `src/app/api/issues/route.ts`, `src/app/api/issues/[id]/route.ts` | **REIMPLEMENT** | Port to Spring Boot `issue` & `discovery` modules; reconnect orphaned `/issue/[id]` detail flow |
| 4 | Search & Filtering | `src/components/FilterBar.tsx`, `src/services/github.ts`, `src/app/explore/page.tsx` | **IMPROVE** (UI) / **REIMPLEMENT** (Backend) | Preserve `FilterBar` UX & label taxonomy; fix broken post-enrichment difficulty filtering and GitHub query escaping in backend |
| 5 | Sorting & Pagination | `src/app/explore/page.tsx`, `src/app/api/issues/route.ts` | **IMPROVE** (Frontend) / **REIMPLEMENT** (Backend) | Fix stale `rawIssues` closure bug on Load More; implement unified pagination/sorting in `/api/v1` |
| 6 | Difficulty Estimation | `src/services/difficulty.ts`, `src/components/DifficultyBadge.tsx` | **REIMPLEMENT** | Port explainable rule-based classifier to Java `difficulty` module with confidence/reason; make OpenAI optional/disabled by default |
| 7 | Community Health Score | `src/services/healthScore.ts`, `src/components/HealthScoreBadge.tsx` | **REIMPLEMENT** | Port 7-factor 0–100 scoring to Java `healthscore` module; fix silent failure returning `0` so failed API calls aren't cached |
| 8 | Personalized Recommendations | `src/app/api/recommendations/route.ts`, `src/app/onboarding/page.tsx`, `src/app/settings/page.tsx` | **REIMPLEMENT** | Port match-scoring algorithm to Java `recommendation` module; fix `/api/onboarding` GET short-circuit on "Re-scan GitHub" |
| 9 | Bookmarks | `src/app/api/issues/bookmark/route.ts`, `src/app/bookmarks/page.tsx`, `src/components/IssueCard.tsx` | **REIMPLEMENT** | Replace unvalidated MongoDB `Mixed` snapshot with normalized MySQL `bookmarks` referencing `issues`/`repositories`; add repository bookmarking |
| 10 | Authentication | `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`, `src/components/Header.tsx` | **REIMPLEMENT** | Move GitHub OAuth to Spring Security OAuth2 Client; stop exposing `accessToken` to client JS; encrypt persisted OAuth tokens at rest |
| 11 | Database Access | `src/lib/mongodb.ts`, `src/models/*.ts` | **REMOVE / REIMPLEMENT** | Replace Mongoose + 6 MongoDB models with Spring Data JPA + Hibernate + Flyway + MySQL 8.x |
| 12 | Caching | `CachedIssue.ts`, `IndexedRepo.ts`, `enrich/route.ts` | **REIMPLEMENT** | Consolidate into MySQL-backed repository/issue freshness metadata (`last_enriched_at`) + bounded Spring cache if needed, removing duplicated L1/L2 logic |
| 13 | Frontend API Integration | `src/app/**/page.tsx`, `src/components/*.tsx` | **KEEP** (UI) / **IMPROVE** (API client) | Preserve shadcn/ui & Tailwind layout; fix Load More closure, `DifficultyBadge` label (`GPT-4o` vs `gpt-4o-mini`), and wire `/api/v1/*` client |
| 14 | Error Handling | `src/app/api/**/route.ts`, `src/services/healthScore.ts` | **REIMPLEMENT** | Replace ad-hoc `try/catch` returning `500` or `0` with Spring `@RestControllerAdvice` + RFC 7807 / standard error DTO |
| 15 | Testing | *(none present)* | **REIMPLEMENT (Create)** | Introduce JUnit 5, Mockito, MockMvc, Testcontainers (MySQL 8.x), and frontend tests |

---

## Detailed Subsystem Assessments

### 1. GitHub API Integration — **REIMPLEMENT**
- **Files**: `src/services/github.ts` (`searchIssues`, `fetchRepoHealth`, `fetchUserProfile`), `src/app/api/issues/[id]/route.ts` (`ISSUE_QUERY`).
- **Evidence**: Uses `@octokit/graphql` with three well-structured GraphQL queries (`SEARCH_ISSUES_QUERY`, `REPO_HEALTH_QUERY`, `USER_PROFILE_QUERY`) plus an inline `ISSUE_QUERY` in `[id]/route.ts`.
- **Problems Found**:
  - Direct string interpolation of `query`, `language`, and `labels` into GitHub's search string without sanitization/escaping (`src/services/github.ts:207-220`).
  - No timeouts, retry/backoff, or `X-RateLimit-*` / GraphQL `rateLimit` tracking.
  - Requires a user OAuth token for every search; anonymous discovery fails with `500`.
  - `ISSUE_QUERY` lives inside a route handler instead of `github.ts`.
- **Recommended Action**: Reimplement inside `com.stackintel.github` using a dedicated GitHub client adapter (`RestClient`/`WebClient`) with timeouts, rate-limit awareness, query builder escaping, and separation between user-scoped and server-configured tokens.
- **Migration Impact**: High — foundational integration for repos, issues, health scores, and profile detection.

### 2. Repository Discovery — **REIMPLEMENT**
- **Files**: `src/models/IndexedRepo.ts`, `src/app/api/stats/route.ts`.
- **Evidence**: Currently, repositories are only persisted as a side effect of enriching issues (`IndexedRepo`). There is no `/api/repositories` search endpoint, no stack categorization (frontend/backend/full-stack), no star-range filter/sort, and no GSoC organization tracking.
- **Recommended Action**: Build first-class `repository` and `organization` modules in Spring Boot backed by MySQL `repositories`, `repository_languages`, and `organizations` tables, while migrating the useful metadata fields from `IndexedRepo` (`fullName`, `stargazerCount`, `forkCount`, `primaryLanguage`, `description`, `healthScore`).
- **Migration Impact**: High — core StackIntel product expansion.

### 3. Issue Discovery — **REIMPLEMENT**
- **Files**: `src/app/api/issues/route.ts`, `src/app/api/issues/[id]/route.ts`, `src/app/issue/[id]/page.tsx`.
- **Evidence**: `GET /api/issues` cleanly separates fast search from async enrichment. `GET /api/issues/[id]` fetches rich detail (`bodyHTML`, `participants`, `timelineItems`), though `IssueCard` never links to `/issue/[id]`.
- **Problems Found**: `limit` param lacks lower-bound/NaN validation (`parseInt` -> `NaN` if invalid); omitting `labels` passes `[]` instead of `DEFAULT_LABELS`; `[id]/route.ts` does not validate `Number.isInteger(number)` or sanitize `bodyHTML`.
- **Recommended Action**: Reimplement under `/api/v1/issues` and `/api/v1/issues/{id}` with Bean Validation, HTML sanitization before rendering `bodyHTML`, and link `IssueCard` to the detail page.
- **Migration Impact**: High.

### 4. Search & Filtering — **IMPROVE (UI) / REIMPLEMENT (Backend)**
- **Files**: `src/components/FilterBar.tsx`, `src/services/github.ts`, `src/app/explore/page.tsx`.
- **Evidence**: `FilterBar` provides an intuitive UX: 16 languages, 18 labels in 4 groups (OR logic), 6 sort modes, claimed/unclaimed toggle, and URL query sync.
- **Problems Found**: Difficulty filter (`easy`/`medium`/`hard`) is broken — only `easy` adds `comments:0..5` on GitHub, and no post-enrichment filtering occurs on `/api/issues` or `/explore`.
- **Recommended Action**: Keep `FilterBar` UI and label groups; add StackIntel stack-category (`FRONTEND`/`BACKEND`/`FULLSTACK`) and star filters; implement accurate DB-backed + bounded over-fetch difficulty filtering on the backend.
- **Migration Impact**: Medium.

### 5. Sorting & Pagination — **IMPROVE (Frontend) / REIMPLEMENT (Backend)**
- **Files**: `src/app/explore/page.tsx` (`sortIssues`, `fetchIssues`), `src/app/api/issues/route.ts`.
- **Evidence**: `explore/page.tsx` mixes cursor pagination (`endCursor`) for GitHub sorts with client-side `sortIssues` for `"health-score"` (which also erroneously sorts by `b.matchScore || b.healthScore || 0` and only sorts loaded items).
- **Problems Found**: `fetchIssues` in `src/app/explore/page.tsx:180-233` closes over `rawIssues` without listing `rawIssues` in `useCallback` dependencies, causing "Load More" to drop previously fetched pages! Also `SearchFilters.sort` in `src/types/index.ts` is out of sync with `FilterBar.tsx` (missing `most-reactions` and `recently-updated`).
- **Recommended Action**: Use functional state update `setRawIssues(prev => ...)` in the frontend and standardized `PageResponse<T>` / cursor pagination in `/api/v1`.
- **Migration Impact**: Medium.

### 6. Difficulty Estimation — **REIMPLEMENT**
- **Files**: `src/services/difficulty.ts`, `src/components/DifficultyBadge.tsx`.
- **Evidence**: Keyword scoring across 19 easy, 13 medium, and 12 hard terms + body length heuristic + label overrides, returning `{ difficulty, reason, usedAI }`.
- **Problems Found**:
  - Substring `.includes()` matches partial words (e.g., `"fix"` matches `"prefix"`, `"bug"` matches `"debug"`).
  - Tie-breaking always favors `"easy"` when `easyScore === hardScore` (`easyScore >= mediumScore && easyScore >= hardScore`).
  - `if (ruleBased.confidence > 0.8)` skips AI, meaning `0.8` exact triggers OpenAI (minor mismatch with docs saying `< 0.8`).
  - When no keywords match (`totalSignals === 0`, e.g., empty body), `easyScore` gets `+1` from `bodyLength < 300`, giving `confidence = 1.0` -> classifies empty/undescribed issues as `"easy"` with 100% confidence!
  - `DifficultyBadge.tsx:99` displays `"Analyzed by GPT-4o"` even though `difficulty.ts:34` calls `"gpt-4o-mini"`.
- **Recommended Action**: Reimplement in `com.stackintel.difficulty` as an explainable, word-boundary-aware rule engine (Strategy pattern) that stores `difficulty`, `difficulty_reason`, and `difficulty_confidence`. Keep OpenAI strictly disabled by default / optional feature flag.
- **Migration Impact**: Medium.

### 7. Community Health Score — **REIMPLEMENT**
- **Files**: `src/services/healthScore.ts`, `src/components/HealthScoreBadge.tsx`.
- **Evidence**: 7-factor weighted rubric (15 + 10 + 5 + 20 + 15 + 20 + 15 = 100 pts) using objective GitHub signals.
- **Problems Found**:
  - `catch` block returns `{ score: 0, ... }` indistinguishable from a real score of 0, causing `enrich/route.ts` to cache `0` in `IndexedRepo` on transient errors or missing tokens.
  - `pullRequests(states: MERGED).totalCount` awards 15 points purely for having `>= 100` lifetime merged PRs rather than a merge *rate* (`merged / (merged + closed)` or recent PR velocity), despite being labeled "PR Merge Rate" in `README.md`.
  - `issues(states: OPEN, first: 5)` only inspects *open* issues' first comment; closed/resolved issues aren't sampled, and bot comments count as fast maintainer responses.
  - `codeOfConduct` contributes 5 points to `score` but is omitted from `HealthDetails` DTO (`src/types/index.ts:62-70`).
- **Recommended Action**: Preserve the 7-factor rubric in `com.stackintel.healthscore` with explicit `hasCodeOfConduct` in the DTO, throw/propagate transient GitHub errors instead of caching `0`, and document exact signal semantics.
- **Migration Impact**: Medium.

### 8. Personalized Recommendations — **REIMPLEMENT**
- **Files**: `src/app/api/recommendations/route.ts`, `src/app/onboarding/page.tsx`, `src/app/settings/page.tsx`.
- **Evidence**: Clear 100-point `matchScore` formula combining language priority (50/35/20), `healthScore * 0.3`, difficulty bonus (10/5/0), and topic/framework substring match (+10).
- **Problems Found**:
  - Duplicates the entire L1/L2 enrichment pipeline from `enrich/route.ts`.
  - Runs 3 live GitHub searches + repo health queries on every visit to the "For You" tab.
  - `settings/page.tsx:85` calls `GET /api/onboarding` to "Re-scan GitHub", but `onboarding/route.ts:24` returns early when `onboardingCompleted === true`, so re-scanning never actually queries GitHub!
  - `User.frameworks` field in `User.ts:28` is dead code.
- **Recommended Action**: Reimplement cleanly in `com.stackintel.recommendation` reusing shared `IssueService`/`RepositoryService`/`HealthScoreService`, and add a dedicated `POST /api/v1/users/me/github-sync` endpoint for explicit re-scanning.
- **Migration Impact**: Medium.

### 9. Bookmarks — **REIMPLEMENT**
- **Files**: `src/app/api/issues/bookmark/route.ts`, `src/app/bookmarks/page.tsx`, `src/components/IssueCard.tsx`.
- **Evidence**: Supports active & archived tabs per `githubId` with unique `(userId, issueId)` constraint.
- **Problems Found**: Stores raw unvalidated client JSON (`issueData: Mixed`) in MongoDB, which goes stale and trusts client-supplied `healthScore`/`difficulty`. Does not support bookmarking repositories (a StackIntel requirement).
- **Recommended Action**: Normalize into MySQL `bookmarks` referencing `users`, `repositories`, and/or `issues` so saved items stay linked to authoritative records (with optional lightweight fallback display fields if an issue is later closed/removed).
- **Migration Impact**: High.

### 10. Authentication — **REIMPLEMENT**
- **Files**: `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`, `src/components/Header.tsx`.
- **Evidence**: GitHub OAuth flow works end-to-end with user upsert and sign-out token revocation.
- **Problems Found**: Exposes raw `session.accessToken` to client JavaScript (`src/lib/auth.ts:64`); uses `next-auth` v5 beta (`5.0.0-beta.30`); `Header.tsx` hardcodes cookie-clearing strings (`__Host-authjs.csrf-token`, `__Secure-authjs.callback-url`).
- **Recommended Action**: Reimplement with Spring Security OAuth2 Client (`spring-boot-starter-oauth2-client`), server-managed `HttpSession` (or Spring Session / HttpOnly cookie) + CSRF protection, keeping GitHub tokens strictly server-side and encrypted at rest in `oauth_accounts`.
- **Migration Impact**: High.

### 11. Database Access — **REMOVE / REIMPLEMENT**
- **Files**: `src/lib/mongodb.ts`, `src/models/*.ts`.
- **Evidence**: 6 Mongoose models (`User`, `Bookmark`, `CachedIssue`, `IndexedRepo`, `SearchLog`, `SurveyVote`).
- **Recommended Action**: Replace completely with MySQL 8.x, Flyway migrations, and Spring Data JPA (`User`, `OAuthAccount`, `UserPreference`, `Repository`, `RepositoryLanguage`, `Issue`, `IssueLabel`, `Organization`, `Bookmark`, and optionally `SearchHistory`). Drop `SurveyVote` and `CachedIssue` (folded into `issues`).
- **Migration Impact**: High.

### 12. Caching — **REIMPLEMENT**
- **Files**: `src/models/CachedIssue.ts`, `src/models/IndexedRepo.ts`, `src/app/api/issues/enrich/route.ts`.
- **Evidence**: Good conceptual design (L1 issue difficulty 24h freshness, L2 repo health 48h stale-while-revalidate).
- **Problems Found**: Implemented via duplicated code across two routes; fire-and-forget DB writes ignore errors silently (`catch(() => {})`) and omit `stargazerCount`/`forkCount`/`primaryLanguage`/`description` updates during stale refresh; serverless/async fire-and-forget promises risk truncation on short-lived runtimes.
- **Recommended Action**: Unify freshness metadata (`last_enriched_at`, `difficulty_updated_at`) in MySQL `repositories` and `issues` tables, and use Spring `@Async` (with bounded executor) or explicit scheduled/on-demand refresh rather than ad-hoc unawaited promises.
- **Migration Impact**: Medium.

### 13. Frontend API Integration — **KEEP (UI) / IMPROVE (Integration)**
- **Files**: `src/components/*.tsx`, `src/app/**/page.tsx`.
- **Evidence**: Clean Tailwind v4 + shadcn/ui components (`IssueCard`, `FilterBar`, `DifficultyBadge`, `HealthScoreBadge`, `Header`, `ThemeToggle`, `IssueCardSkeleton`).
- **Problems Found**: Stale closure in `explore/page.tsx`, orphaned `issue/[id]/page.tsx`, `useSession()` dependency tied to NextAuth, landing page calling `api.github.com` unauthenticated from the browser.
- **Recommended Action**: Keep UI components and design system; introduce a typed `/api/v1` frontend API client layer and expand navigation/pages for StackIntel repository discovery & GSoC organizations.
- **Migration Impact**: Medium–High (incremental per feature).

### 14. Error Handling — **REIMPLEMENT**
- **Files**: All `src/app/api/**/route.ts`, `src/services/healthScore.ts`.
- **Evidence**: Every route repeats `try { ... } catch (error) { console.error(...); return NextResponse.json({ error: "..." }, { status: 500 }); }`.
- **Problems Found**: Swallows upstream 401/403/404/429 (GitHub rate limit) errors into generic `500`s, or silently converts them into `score: 0` (`healthScore.ts`) or `reposIndexed: 0` (`stats/route.ts`).
- **Recommended Action**: Implement centralized `@RestControllerAdvice` returning consistent error payloads (`timestamp`, `status`, `code`, `message`, `path`, `fieldErrors`) and proper HTTP status codes (`400`, `401`, `403`, `404`, `429`, `502`, `503`).
- **Migration Impact**: Low–Medium (foundational in Spring Boot).

### 15. Testing — **REIMPLEMENT (Create from Scratch)**
- **Files**: None exist.
- **Recommended Action**: Establish JUnit 5 + Mockito + MockMvc + Testcontainers (MySQL 8.x) for backend, and Vitest/React Testing Library (or Playwright) for frontend integration states.
- **Migration Impact**: High (required quality gate for every migrated feature).
