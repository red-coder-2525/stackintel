# Complexity & Scope Assessment (`IssueScout → StackIntel`)

> **Phase 4 Deliverable** — Identifies overengineering, duplicated logic, unused code/dependencies, and scope misalignment in the existing IssueScout codebase.

## 1. Duplicated Business Logic

### 1.1 Duplicated Enrichment & Caching Pipeline
- **What exists**: `src/app/api/issues/enrich/route.ts` (lines 50–231) and `src/app/api/recommendations/route.ts` (lines 68–222) implement nearly identical ~100-line blocks for:
  - Querying `CachedIssue` (`$in: issueIds`)
  - Querying `IndexedRepo` (`$in: uniqueRepoNames`)
  - Partitioning repos into `missingRepos` vs `staleRepos` (`48h` threshold)
  - Blocking `calculateHealthScore()` for missing repos + fire-and-forget `IndexedRepo.findOneAndUpdate`
  - Fire-and-forget refresh for stale repos
  - Parallel `estimateDifficulty()` + fire-and-forget `CachedIssue.findOneAndUpdate`
- **Why unnecessarily complex**: Two separate route handlers maintain divergent copies of the same business workflow (e.g., `enrich/route.ts` guards stale refresh with `&& userToken`, while `recommendations/route.ts` doesn't; `[id]/route.ts` implements a *third* variant that skips `CachedIssue` altogether).
- **Simpler approach**: Extract one cohesive backend service (`EnrichmentService` / `IssueService` + `HealthScoreService` + `DifficultyService`) shared across search, issue detail, and recommendations.
- **Recommendation**: **Consolidate during migration.**

### 1.2 Duplicated Language/Framework Constants in Frontend
- **What exists**: `POPULAR_LANGUAGES` and `POPULAR_FRAMEWORKS` are copy-pasted across `src/app/onboarding/page.tsx` (lines 24–84), `src/app/settings/page.tsx` (lines 26–39), and partially `src/components/FilterBar.tsx` (lines 22–39) and `src/app/page.tsx` (lines 23–32).
- **Simpler approach**: Centralize shared taxonomy/constants (or fetch supported languages/stacks from a backend metadata config if dynamic) in a single frontend module (`src/lib/constants.ts`).
- **Recommendation**: **Consolidate.**

---

## 2. Unnecessary / Unused Features & Dead Code

### 2.1 `SurveyVote` Model & `/api/survey` Endpoint
- **What exists**: `src/models/SurveyVote.ts` and `src/app/api/survey/route.ts` implement GET/POST voting for `"should-opensource"`.
- **Why unnecessary**: Zero frontend components call `/api/survey` (verified via `grep`), and it adds no value to StackIntel's repository/issue discovery mission.
- **Affected functionality**: None (already dead in UI).
- **Recommendation**: **Remove completely.**

### 2.2 Unused `User.frameworks` Field
- **What exists**: `src/models/User.ts` defines both `frameworks: string[]` (documented as auto-detected) and `preferredFrameworks: string[]`. `auth.ts` initializes `frameworks: []`, but `fetchUserProfile()` only returns `languages` and `topics` — `User.frameworks` is never populated or read.
- **Simpler approach**: Store only `detected_languages`, `detected_topics` (or normalized `user_preferences`), and user-selected stacks/frameworks.
- **Recommendation**: **Remove.**

### 2.3 Unused TypeScript Interfaces (`SearchFilters`, `UserProfile`, `SearchResult`)
- **What exists**: `src/types/index.ts` exports `SearchFilters` (with stale `sort` union missing `most-reactions` and `recently-updated`), `UserProfile`, and `SearchResult`, none of which are imported anywhere in `src/`.
- **Recommendation**: **Remove or align** with `/api/v1` DTO contracts during frontend integration.

### 2.4 Write-Only `SearchLog` Collection
- **What exists**: `src/models/SearchLog.ts` and `SearchLog.create()` in `src/app/api/issues/route.ts:50-59`, plus 4 indexes including a MongoDB text index. No endpoint or UI reads `SearchLog`.
- **Why unnecessarily complex**: Unbounded table/collection growth and 4 indexes maintained on every search write without any consumer or retention policy.
- **Simpler approach**: Use structured application logging for search telemetry; only add a `search_history` table if StackIntel adds a user-facing "Recent Searches" feature (YAGNI).
- **Recommendation**: **Remove from database schema** (replace with structured HTTP/service logging) unless user-facing search history is explicitly requested.

### 2.5 Unnecessary OpenAI Dependency for Core MVP
- **What exists**: `openai` (`^6.25.0`) dependency in `package.json` and `gpt-4o-mini` fallback in `src/services/difficulty.ts`.
- **Why questionable complexity**:
  - Adds external API latency, billing risk, non-determinism, and secret management for a 3-class (`Easy`/`Medium`/`Hard`) classification where labels + issue structure + keywords already cover most cases.
  - Current rule-based confidence calculation is flawed (empty issue bodies yield `confidence = 1.0`, while simple multi-signal issues trigger OpenAI).
- **Simpler approach**: Implement a clean, deterministic, explainable rule-based classifier in Java (`DifficultyClassifier`) as the default. Keep LLM enrichment **out of the critical path** (optional disabled-by-default strategy only if explicitly enabled later).
- **Affected functionality**: Purple AI sparkle indicator on `DifficultyBadge` becomes optional/disabled when rule-based mode is used.
- **Recommendation**: **Defer / make strictly optional** (do not include `openai` client in core MVP unless explicitly requested).

---

## 3. Over-Complex or Fragile Patterns

### 3.1 Full Enriched Issue Snapshot Embedded in `Bookmark`
- **What exists**: `Bookmark.issueData` (`Schema.Types.Mixed`) stores a client-uploaded JSON copy of the entire `EnrichedIssue` + `Repository`.
- **Why problematic**: Duplicates repository and issue state per bookmark, trusts client-submitted scores/metadata, cannot be queried relationally, and goes permanently stale.
- **Simpler approach**: Normalize `repositories`, `issues`, and `bookmarks` in MySQL so a bookmark simply links `(user_id, target_type, repository_id / issue_id, archived, saved_at)`.
- **Recommendation**: **Replace with relational model.**

### 3.2 Two-Collection Split Caching (`CachedIssue` 24h TTL + `IndexedRepo` 48h SWR)
- **What exists**: Separate `CachedIssue` (only difficulty, deleted every 24h via MongoDB TTL) and `IndexedRepo` (health score, never deleted, checked at 48h). Meanwhile `GET /api/issues` still hits GitHub live for every search, and `GET /api/issues/[id]` hits GitHub live for the issue and skips `CachedIssue`.
- **Simpler approach**: Store authoritative `repositories` and `issues` rows in MySQL with `last_synced_at` / `difficulty_evaluated_at` timestamps. Refresh stale records cleanly via a single service method.
- **Recommendation**: **Simplify into unified MySQL entities + freshness timestamps.**

### 3.3 Unused Database Indexes
- **What exists**: `CachedIssue` defines indexes on `{ repoFullName: 1 }` and `{ language: 1 }`; `IndexedRepo` defines `{ primaryLanguage: 1, healthScore: -1 }` and `{ lastEnrichedAt: 1 }`. **None** of these 4 indexes are used by any query in `src/`.
- **Recommendation**: **Do not blindly port**; define MySQL indexes strictly from verified StackIntel query patterns (`INDEXING_STRATEGY.md`).

### 3.4 Client-Side `api.github.com` Fetch on Landing Page
- **What exists**: `src/app/page.tsx:125` calls `https://api.github.com/repos/turazashvili/issuescout.dev` directly from every visitor's browser.
- **Why unnecessary**: Subject to 60 req/hr unauthenticated GitHub IP rate limits and leaks client requests to GitHub on landing page load.
- **Simpler approach**: Serve cached stats (or omit external star fetch / cache server-side) from `/api/v1/stats`.
- **Recommendation**: **Remove client-side GitHub fetch** or serve from backend cache.

### 3.5 Client-Side `document.cookie` String Manipulation on Sign-Out
- **What exists**: `src/components/Header.tsx:103-104` manually clears `__Host-authjs.csrf-token` and `__Secure-authjs.callback-url` before calling `signOut()`.
- **Simpler approach**: Let Spring Security's `POST /api/v1/auth/logout` clear the `HttpOnly` session cookie (`JSESSIONID`) and revoke tokens server-side cleanly.
- **Recommendation**: **Remove manual cookie hacks** once Spring Security auth is integrated.
