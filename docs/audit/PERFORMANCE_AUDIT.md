# Performance Audit (`IssueScout`)

> **Phase 3 Deliverable** — Evidence-based performance review across Database, GitHub API, Backend (Next.js Route Handlers), and Frontend.

## Findings Summary

| ID | Severity | Area | Title |
|---|---|---|---|
| PERF-01 | **High** | Frontend | Stale `rawIssues` closure in `/explore` breaks "Load More" pagination and triggers duplicate/wasted enrichment |
| PERF-02 | **High** | GitHub API / Backend | Difficulty filter (`medium`/`hard`) is ineffective and `/api/recommendations` re-runs 3+ live GitHub searches on every visit |
| PERF-03 | **High** | Backend / GitHub API | Unbounded concurrent `Promise.all` fan-out to GitHub and OpenAI (up to 100 repos/issues per request) |
| PERF-04 | **Medium** | GitHub API / Backend | `GET /api/issues/[id]` skips `CachedIssue` L1 cache and blocks on health + AI estimation |
| PERF-05 | **Medium** | Database | `IndexedRepo` stale refresh leaves repo metadata frozen and `Bookmark` duplicates full JSON snapshots |
| PERF-06 | **Medium** | Database | Unused indexes (`CachedIssue`, `IndexedRepo`, `SearchLog`) and unbounded write-only `SearchLog` growth |
| PERF-07 | **Medium** | Frontend | Unauthenticated browser call to `api.github.com` on `/` and unnecessary `/api/user/preferences` check on every home visit |
| PERF-08 | **Low** | Backend / Runtime | Fire-and-forget DB promises (`catch(() => {})`) risk dropped writes in serverless/short-lived runtimes |

---

## Detailed Findings

### PERF-01: Stale `rawIssues` Closure Breaks Pagination on `/explore`
1. **Finding ID**: `PERF-01`
2. **Severity**: High
3. **File path**: `src/app/explore/page.tsx` (lines 152–234)
4. **Description**: `fetchIssues` is memoized with `useCallback(..., [query, language, difficulty, sort, labels, showClaimed])` (missing `rawIssues`), yet when `append === true`, lines 182–184 read `rawIssues` (`const existingIds = new Set(rawIssues.map(...)); newIssueList = [...rawIssues, ...deduped];`).
5. **Evidence**: `src/app/explore/page.tsx:180-198` and dependency array at line 233 (`// eslint-disable-next-line react-hooks/exhaustive-deps`). Also `FilterBar` triggers `onSearch()` synchronously on Select changes, and `useEffect` at lines 266–270 only depends on `[searchTrigger, status]`.
6. **Impact**: Clicking "Load More" replaces previously loaded issues with only the stale initial `rawIssues` + the newly fetched page, wasting GitHub GraphQL and enrichment API calls.
7. **Reproduction steps**: Open `/explore`, load page 1 (60 issues), click "Load More" — `rawIssues` inside `fetchIssues` closure is still `[]`, so page 1 items disappear.
8. **Recommended fix**: Use functional state updates (`setRawIssues(prev => ...)`) and separate pagination append logic cleanly from filter state resets.
9. **Verification method**: Frontend integration test clicking "Load More" and asserting page 1 + page 2 items are both rendered without duplicate IDs.

---

### PERF-02: Uncached Live GitHub Fan-Out in `/api/recommendations` & Ineffective Difficulty Filter
1. **Finding ID**: `PERF-02`
2. **Severity**: High
3. **File path**: `src/app/api/recommendations/route.ts` (lines 52–67, 98–163), `src/app/api/issues/route.ts` (lines 31–44), `src/app/explore/page.tsx` (lines 272–276)
4. **Description**:
   - Every time the user opens `/explore?tab=recommended` (or refreshes), `/api/recommendations` runs up to 3 parallel `searchIssues` calls (`first: 30` each = 90 issues), then fetches `REPO_HEALTH_QUERY` for every missing repo and runs `estimateDifficulty` for every uncached issue.
   - `GET /api/issues` passes `difficulty` to `searchIssues` (which only applies `comments:0..5` for `easy` and does nothing for `medium`/`hard`) and never filters enriched results.
5. **Evidence**: `recommendations/route.ts:54-65` calls `searchIssues` without any per-user or per-language result caching; `explore/page.tsx` returns raw issues unfiltered by `difficulty`.
6. **Impact**: High latency (several seconds on cold repos/issues) and heavy GitHub GraphQL rate-limit consumption per user visit; wasted API calls when users filter by `medium` or `hard` and receive unrelated `easy` issues.
7. **Recommended fix**: Persist discovered repositories and issues in MySQL with periodic/on-demand sync and serve filtered/paginated queries (including `difficulty` and `stars`) directly from MySQL first, supplemented by bounded GitHub sync.
8. **Verification method**: Measure latency and GitHub API call count on repeated `/api/v1/recommendations` and `/api/v1/issues?difficulty=medium` requests (verify 0 redundant GitHub calls when DB cache is warm).

---

### PERF-03: Unbounded `Promise.all` Concurrency Against GitHub & OpenAI
1. **Finding ID**: `PERF-03`
2. **Severity**: High
3. **File path**: `src/app/api/issues/enrich/route.ts` (lines 85, 133, 156), `src/app/api/recommendations/route.ts` (lines 100, 136, 152)
4. **Description**: When enriching up to 100 issues (or 90 in recommendations), the handler fires `Promise.all` simultaneously across *all* missing repositories (`REPO_HEALTH_QUERY`) and *all* uncached issues (`estimateDifficulty` -> OpenAI `gpt-4o-mini`).
5. **Evidence**: `enrich/route.ts:43` caps at 100 issues; `missingRepos.map(...)` and `uncachedIssueIds.map(...)` run with zero concurrency limit, zero timeout, and zero retry/backoff.
6. **Impact**: A cold search returning 60 issues from 50 distinct repos triggers 50 simultaneous GitHub GraphQL requests + up to 60 simultaneous OpenAI requests, risking GitHub secondary rate limits (`403`/`429`), OpenAI 429s, and slow tail latency.
7. **Recommended fix**: Cap concurrency with a bounded executor / rate-limiter, configure HTTP client timeouts, and avoid OpenAI calls in the synchronous request path (use deterministic rule-based classification).
8. **Verification method**: Load/integration test with mocked delayed GitHub responses verifying bounded concurrency and configured timeouts.

---

### PERF-04: `GET /api/issues/[id]` Bypasses `CachedIssue` L1 Cache and Blocks on Refresh
1. **Finding ID**: `PERF-04`
2. **Severity**: Medium
3. **File path**: `src/app/api/issues/[id]/route.ts` (lines 128–170)
4. **Description**: Unlike `enrich/route.ts`, `GET /api/issues/[id]` never checks `CachedIssue` (always runs `estimateDifficulty`, potentially calling OpenAI synchronously) and performs a **blocking** `calculateHealthScore()` whenever `IndexedRepo` is older than 48h instead of returning stale-while-revalidate.
5. **Evidence**: `src/app/api/issues/[id]/route.ts:133-170`.
6. **Impact**: Unnecessary OpenAI/GitHub latency on issue detail loads and redundant difficulty re-computation.
7. **Recommended fix**: Route issue detail enrichment through the unified `IssueService` / `HealthScoreService` / `DifficultyService` backed by MySQL `issues` and `repositories`.
8. **Verification method**: Integration test verifying issue detail reads persisted difficulty and health score without re-invoking GitHub when fresh.

---

### PERF-05: Stale Repository Metadata & Duplicate Bookmark Snapshots in MongoDB
1. **Finding ID**: `PERF-05`
2. **Severity**: Medium
3. **File path**: `src/app/api/issues/enrich/route.ts` (lines 138–145), `src/app/api/recommendations/route.ts` (lines 141–144), `src/models/Bookmark.ts` (line 15)
4. **Description**:
   - Stale refresh of `IndexedRepo` updates only `healthScore`, `healthDetails`, and `lastEnrichedAt` — leaving `stargazerCount`, `forkCount`, `primaryLanguage`, and `description` frozen from initial insert.
   - `Bookmark` embeds an entire `EnrichedIssue` JSON snapshot per user bookmark (`Bookmark.issueData`).
   - `GET /api/issues` queries all `Bookmark` documents for a user (`Bookmark.find({ userId }, { issueId: 1 })`) even when only checking up to 60 returned issues (`$in: issueIds` is not used).
5. **Impact**: Increasing storage duplication in `bookmarks`, stale repository star counts, and scanning all user bookmarks on every search page.
6. **Recommended fix**: Normalize `repositories`, `issues`, and `bookmarks` in MySQL; query bookmark flags only for the page's issue IDs (`WHERE user_id = ? AND issue_id IN (...)`).
7. **Verification method**: SQL query inspection (`EXPLAIN`) showing index range scan on `(user_id, issue_id)`.

---

### PERF-06: Unused Database Indexes & Write-Only `SearchLog` Overhead
1. **Finding ID**: `PERF-06`
2. **Severity**: Medium
3. **File path**: `src/models/CachedIssue.ts` (lines 32–33), `src/models/IndexedRepo.ts` (lines 36–38), `src/models/SearchLog.ts` (lines 25–29), `src/app/api/issues/route.ts` (lines 50–59)
4. **Description**:
   - `CachedIssue` maintains indexes on `repoFullName` and `language` that are never queried.
   - `IndexedRepo` maintains `{ primaryLanguage: 1, healthScore: -1 }` and `{ lastEnrichedAt: 1 }` that are never queried.
   - `SearchLog` writes a document on every search and maintains 4 indexes (including a full-text index on `query`) with no read path and no TTL.
5. **Impact**: Wasted write amplification, index storage, and unbounded collection growth.
6. **Recommended fix**: Remove write-only `SearchLog` persistence (use structured logs) and derive MySQL indexes strictly from verified query plans (`docs/database/INDEXING_STRATEGY.md`).
7. **Verification method**: Review Flyway schema against `INDEXING_STRATEGY.md` and inspect `EXPLAIN` plans.

---

### PERF-07: Extra Client-Side Network Requests on Landing Page (`/`)
1. **Finding ID**: `PERF-07`
2. **Severity**: Medium
3. **File path**: `src/app/page.tsx` (lines 73–92, 124–129)
4. **Description**:
   - On `/`, every authenticated visitor triggers `GET /api/user/preferences` just to check `onboardingCompleted === false`, even though `session.user.onboardingCompleted` is already attached in `auth.ts` (though stale mid-session).
   - Every visitor (even anonymous) triggers a browser-side `fetch("https://api.github.com/repos/turazashvili/issuescout.dev")`, consuming the visitor's 60 req/hr unauthenticated GitHub IP rate limit.
5. **Impact**: Extra client waterfall on initial landing page render and potential 403 rate-limit failures for shared IPs.
6. **Recommended fix**: Serve site/repo stats from backend `/api/v1/stats` (cached) and return `onboardingCompleted` from a single `/api/v1/auth/me` call.
7. **Verification method**: Inspect network waterfall on `/` after migration.

---

### PERF-08: Unawaited Fire-and-Forget DB Writes Silently Swallow Failures
1. **Finding ID**: `PERF-08`
2. **Severity**: Low
3. **File path**: `src/app/api/issues/enrich/route.ts` (lines 111, 150, 186), `src/app/api/recommendations/route.ts` (lines 123, 147, 180), `src/app/api/issues/[id]/route.ts` (line 159)
4. **Description**: Cache writes (`IndexedRepo.findOneAndUpdate(...).catch(() => {})`, `CachedIssue.findOneAndUpdate(...).catch(() => {})`) are not awaited and silently discard errors.
5. **Impact**: In serverless deployments (e.g., Vercel), unawaited promises can be terminated once the HTTP response returns, resulting in silent cache misses and wasted GitHub/OpenAI calls on subsequent requests.
6. **Recommended fix**: Persist synchronous results inside properly bounded Spring `@Transactional` methods, and use a configured `@Async` task executor with structured error logging for background stale refreshes.
7. **Verification method**: Integration tests confirming cache writes complete and errors are logged cleanly.
