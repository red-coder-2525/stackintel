# Security Audit (`IssueScout`)

> **Phase 3 Deliverable** — Evidence-based security review of the existing codebase. Only confirmed findings observed in source files are reported; no speculative CVEs are claimed.

## Dependency Audit Note
- `package.json` includes `next-auth` (`^5.0.0-beta.30` — pre-release beta), `next` (`16.1.6`), `mongoose` (`^9.2.3`), `openai` (`^6.25.0`), and `@octokit/graphql` (`^9.0.3`).
- `npm audit` could not be executed in this environment because `/opt/homebrew/Cellar/node/26.3.1/bin/node` failed to load `/opt/homebrew/opt/llhttp/lib/libllhttp.9.4.dylib`, and sandboxed commands have no network access. Running `npm audit` and OWASP Dependency-Check / Maven Enforcer is included in the migration test gates.

---

## Findings Summary

| ID | Severity | Area | Title |
|---|---|---|---|
| SEC-01 | **High** | Authentication / Token Handling | GitHub OAuth `accessToken` exposed to client-side JavaScript via NextAuth session |
| SEC-02 | **High** | Authorization / API Abuse | `POST /api/issues/enrich` is unauthenticated, unvalidated, triggers OpenAI spend, and allows cache poisoning |
| SEC-03 | **High** | XSS / HTML Injection | `dangerouslySetInnerHTML` renders `issue.bodyHTML` without client-side sanitization |
| SEC-04 | **Medium** | Input Validation / Injection | Unescaped user input interpolated into GitHub GraphQL search string |
| SEC-05 | **Medium** | Data Integrity / Injection | `POST /api/issues/bookmark` stores arbitrary unvalidated `Mixed` JSON (`issueData`) from client |
| SEC-06 | **Medium** | Input Validation | Missing validation on query/path/body parameters across multiple endpoints (`limit`, `id`, `preferences`) |
| SEC-07 | **Medium** | Rate Limiting / Abuse | No rate limiting on any API endpoint (including unauthenticated `POST /api/survey` and `POST /api/issues/enrich`) |
| SEC-08 | **Low** | Dependency Hygiene | Authentication relies on pre-release `next-auth@5.0.0-beta.30` |
| SEC-09 | **Informational** | Configuration / Error Handling | Inconsistent auth error behavior (`GET /api/issues` returns `500` when unauthenticated) & `MONGODB_URI` throws at import time |

---

## Detailed Findings

### SEC-01: GitHub OAuth `accessToken` Exposed to Client-Side JavaScript
1. **Finding ID**: `SEC-01`
2. **Severity**: High
3. **File path**: `src/lib/auth.ts` (lines 23, 64–65), `src/types/next-auth.d.ts` (lines 4–5)
4. **Description**: NextAuth's `session` callback copies `token.accessToken` onto the client-visible `session` object (`session.accessToken`).
5. **Evidence**:
   ```ts
   // src/lib/auth.ts:62-65
   async session({ session, token }) {
     if (session.user) {
       (session as { accessToken?: string }).accessToken =
         token.accessToken as string;
   ```
   Any browser client calling `useSession()` or `GET /api/auth/session` receives the user's raw GitHub OAuth token in JSON, even though the frontend never calls GitHub with that token.
6. **Impact**: Any XSS vulnerability, malicious browser extension, or client-side script inspecting `/api/auth/session` or React state can exfiltrate the user's GitHub OAuth token (`read:user`, `user:email`).
7. **Reproduction steps**: Sign in via GitHub OAuth, open browser DevTools Network tab, inspect the response of `GET /api/auth/session` — `accessToken` is present in plaintext JSON.
8. **Recommended fix**: Keep OAuth access tokens strictly server-side in the Spring Boot `oauth_accounts` table (encrypted at rest using AES-GCM / Spring Security `TextEncryptor` or equivalent) and never serialize them into session/user API responses.
9. **Verification method**: Integration test asserting `/api/v1/auth/me` (and any auth endpoint response) never contains `accessToken`, `token`, or OAuth credentials.

---

### SEC-02: Unauthenticated `POST /api/issues/enrich` Enables Cost Abuse and Cache Poisoning
1. **Finding ID**: `SEC-02`
2. **Severity**: High
3. **File path**: `src/app/api/issues/enrich/route.ts` (lines 34–188), `src/services/healthScore.ts` (lines 109–123)
4. **Description**: `POST /api/issues/enrich` checks `await auth()` only to read an optional `userToken` and does **not** return `401` when unauthenticated. Additionally, it does not validate `repoFullName`, `id`, `title`, or `body`.
5. **Evidence**:
   - `enrich/route.ts:45-46` reads `session?.accessToken` with no `if (!session)` guard.
   - `enrich/route.ts:87-111` calls `calculateHealthScore(owner, name, undefined)` for missing repos. When `userToken` is `undefined`, `fetchRepoHealth` throws `"No GitHub token available"`, which `healthScore.ts:109-123` catches and turns into `{ score: 0, ... }`. `enrich/route.ts:96-111` then upserts `healthScore: 0` permanently into `IndexedRepo`!
   - `enrich/route.ts:156-165` runs `estimateDifficulty()` (which invokes `openai.chat.completions.create` with `gpt-4o-mini`) for up to 100 uncached arbitrary `id`s per request.
6. **Impact**:
   - **Cache poisoning**: Unauthenticated attacker can permanently store `healthScore: 0` in `IndexedRepo` for arbitrary `owner/repo` pairs (e.g., `facebook/react`).
   - **Financial/quota DoS**: Unauthenticated attacker can send batches of 100 crafted issues with random IDs and trigger repeated OpenAI API calls.
7. **Reproduction steps**: `curl -X POST http://localhost:3000/api/issues/enrich -H "Content-Type: application/json" -d '{"issues":[{"id":"poison-1","title":"Refactor security","body":"Complex","labels":[],"repoFullName":"facebook/react","language":"TypeScript"}]}'` without cookies.
8. **Recommended fix**: Require authentication (or restrict enrichment to server-verified issues fetched by the backend), validate all DTO fields with Bean Validation, never accept client-supplied arbitrary repo metadata for persistence, and never cache failed health score computations.
9. **Verification method**: MockMvc security tests verifying `401 Unauthorized` for unauthenticated calls and verifying failed GitHub calls do not write `health_score = 0` rows to MySQL.

---

### SEC-03: Unsanitized `bodyHTML` Rendered via `dangerouslySetInnerHTML`
1. **Finding ID**: `SEC-03`
2. **Severity**: High
3. **File path**: `src/app/issue/[id]/page.tsx` (line 235), `src/app/api/issues/[id]/route.ts` (line 19)
4. **Description**: Issue detail page passes `issue.bodyHTML` returned from `/api/issues/[id]` directly into React's `dangerouslySetInnerHTML`.
5. **Evidence**:
   ```tsx
   // src/app/issue/[id]/page.tsx:232-236
   {issue.bodyHTML ? (
     <div
       className="prose prose-sm max-w-none dark:prose-invert"
       dangerouslySetInnerHTML={{ __html: issue.bodyHTML }}
     />
   ```
6. **Impact**: While GitHub sanitizes `bodyHTML` server-side before returning it via GraphQL, relying exclusively on an upstream third-party HTML string without local sanitization violates defense-in-depth; if upstream markup or a proxy/MITM alters `bodyHTML`, stored/reflected XSS could execute in the application's origin (and currently access `session.accessToken` per `SEC-01`).
7. **Reproduction steps**: Inspect `src/app/issue/[id]/page.tsx:235` — no DOMPurify or server-side HTML sanitizer is applied.
8. **Recommended fix**: Sanitize HTML server-side (e.g., OWASP Java HTML Sanitizer) or render sanitized Markdown/DOMPurify output on the frontend with strict allowlisted tags/attributes (`rel="noopener noreferrer"` on links).
9. **Verification method**: Unit tests verifying `<script>`, `onerror=`, and `javascript:` URIs are stripped before rendering/returning issue HTML.

---

### SEC-04: Unescaped User Input Interpolated into GitHub Search Query
1. **Finding ID**: `SEC-04`
2. **Severity**: Medium
3. **File path**: `src/services/github.ts` (lines 207–220), `src/app/api/issues/route.ts` (lines 12–24)
4. **Description**: `query`, `language`, and `labels` from query parameters are interpolated directly into the GitHub `searchQuery` string (`label:"${l}"`, `language:${language}`, `${query} ...`).
5. **Evidence**: `src/services/github.ts:208` uses `labels.map((l) => `"${l}"`).join(",")` and line 219 uses `language:${language}` without stripping quotes, colons, or newlines.
6. **Impact**: Crafted parameters can inject arbitrary GitHub search qualifiers (e.g., overriding `is:public` or injecting operators, or causing malformed GraphQL search syntax errors returning `500`).
7. **Reproduction steps**: Call `/api/issues?labels=bug",is:private&language=Java%20org:internal` when authenticated.
8. **Recommended fix**: Enforce allowlists for `language`, `sort`, and `labels` (or properly escape/strip GitHub qualifier characters and reject invalid values with `400 Bad Request`).
9. **Verification method**: Unit tests on `GitHubSearchQueryBuilder` verifying special characters/qualifiers are neutralized or rejected with `400`.

---

### SEC-05: Unvalidated Client Snapshot Persistence (`Bookmark.issueData`)
1. **Finding ID**: `SEC-05`
2. **Severity**: Medium
3. **File path**: `src/app/api/issues/bookmark/route.ts` (lines 13–40), `src/models/Bookmark.ts` (line 15)
4. **Description**: `POST /api/issues/bookmark` (`action: "add"`) accepts an arbitrary `issueData` JSON object from the client and stores it verbatim in `Bookmark.issueData` (`Schema.Types.Mixed`), then `GET /api/issues/bookmark` spreads `...b.issueData` into the API response.
5. **Evidence**: `bookmark/route.ts:24-39` checks only `if (!issueData)` with no schema, field, URL, or payload size validation.
6. **Impact**: Authenticated users can store oversized arbitrary JSON documents (MongoDB document bloat up to 16MB) or forged `url` / `repository.url` values (e.g., `javascript:` URLs rendered in `IssueCard` `<a href={issue.url}>` at `IssueCard.tsx:143,155,179`).
7. **Reproduction steps**: `POST /api/issues/bookmark` with `{"issueId":"x","action":"add","issueData":{"id":"x","title":"test","url":"javascript:alert(1)","labels":[],"comments":{"totalCount":0},"repository":{"nameWithOwner":"a/b","url":"javascript:alert(1)","owner":{"login":"a","avatarUrl":""},"stargazerCount":0,"forkCount":0}}}`.
8. **Recommended fix**: Never store arbitrary client blobs. Bookmark by internal/verified `repositoryId` or `issueId` resolved server-side from MySQL / GitHub, and validate external URLs (`https://github.com/...`).
9. **Verification method**: Integration test asserting bookmark creation only accepts valid IDs and never accepts arbitrary client-supplied HTML/URL/score payloads.

---

### SEC-06: Missing Input Validation Across API Endpoints
1. **Finding ID**: `SEC-06`
2. **Severity**: Medium
3. **File path**: `src/app/api/issues/route.ts` (lines 19–22), `src/app/api/issues/[id]/route.ts` (lines 82–92), `src/app/api/user/preferences/route.ts` (lines 51–60), `src/app/api/onboarding/route.ts` (lines 84–102)
4. **Description**:
   - `GET /api/issues`: `parseInt(searchParams.get("limit") || "60")` yields `NaN` for non-numeric strings (`Math.min(NaN, 100) === NaN`) and permits negative integers.
   - `GET /api/issues/[id]`: `parseInt(numberStr)` is not validated with `Number.isInteger(number) && number > 0`, and `owner`/`name` are not validated against GitHub slug rules (`[A-Za-z0-9_.-]+`).
   - `PUT /api/user/preferences`: Does not validate that `languages` and `frameworks` are arrays of bounded strings.
   - `POST /api/onboarding`: Checks `Array.isArray(...)` but imposes no element type, string length, or array size limit.
5. **Impact**: Unexpected runtime exceptions (`500`), malformed GraphQL queries, or oversized arrays stored on `User`.
6. **Reproduction steps**: Request `GET /api/issues?limit=-5` or `GET /api/issues/a__b__notanumber` or `PUT /api/user/preferences` with `{"languages": "not-an-array"}`.
7. **Recommended fix**: Use Jakarta Bean Validation (`@NotBlank`, `@Pattern`, `@Min`, `@Max`, `@Size`) on all Spring Boot request DTOs and controller parameters.
8. **Verification method**: MockMvc validation tests confirming `400 Bad Request` with structured field error responses.

---

### SEC-07: Absence of Rate Limiting on Public & Expensive Endpoints
1. **Finding ID**: `SEC-07`
2. **Severity**: Medium
3. **File path**: All routes under `src/app/api/`, especially `src/app/api/survey/route.ts`, `src/app/api/issues/enrich/route.ts`, `src/app/api/recommendations/route.ts`
4. **Description**: No rate limiting exists anywhere in Next.js API routes. `POST /api/survey` accepts unlimited unauthenticated writes; `POST /api/issues/enrich` triggers OpenAI/GitHub calls without throttling; `GET /api/recommendations` fires 3+ GitHub GraphQL searches per call.
5. **Impact**: Database growth abuse, OpenAI billing spikes, and upstream GitHub rate-limit exhaustion.
6. **Reproduction steps**: Send repeated requests in a loop to `POST /api/survey` or `POST /api/issues/enrich`.
7. **Recommended fix**: Require authentication on mutation/expensive endpoints, add per-user/per-IP request throttling (or bounded caching + concurrency limits), and remove `/api/survey`.
8. **Verification method**: Automated tests verifying rate-limit/auth enforcement (`401`/`429`).

---

### SEC-08: Pre-Release Authentication Dependency (`next-auth@5.0.0-beta.30`)
1. **Finding ID**: `SEC-08`
2. **Severity**: Low
3. **File path**: `package.json` (line 19), `src/lib/auth.ts`
4. **Description**: Production authentication relies on a beta release of Auth.js / NextAuth v5 (`5.0.0-beta.30`), and `Header.tsx:103-104` manually clears hardcoded cookie names (`__Host-authjs.csrf-token`, `__Secure-authjs.callback-url`) on sign-out.
5. **Impact**: Potential breaking changes or unpatched issues in pre-release auth middleware, plus fragile cookie-name assumptions across HTTP/HTTPS environments.
6. **Recommended fix**: Replace NextAuth backend responsibilities with stable Spring Security 6.x OAuth2 Client (`spring-boot-starter-oauth2-client`).
7. **Verification method**: Spring Security OAuth2 + logout integration tests verifying session invalidation and cookie clearing.

---

### SEC-09: Unauthenticated `GET /api/issues` Returns `500` & Eager Env Crash
1. **Finding ID**: `SEC-09`
2. **Severity**: Informational
3. **File path**: `src/app/api/issues/route.ts` (lines 27–44), `src/services/github.ts` (line 186), `src/lib/mongodb.ts` (lines 5–7)
4. **Description**:
   - `GET /api/issues` lacks an explicit `401` guard when `session?.accessToken` is missing, causing `searchIssues()` to throw and return `500`.
   - `src/lib/mongodb.ts` throws at module evaluation time if `MONGODB_URI` is unset.
   - Positive notes observed: `Bookmark`, `onboarding`, `recommendations`, and `user/preferences` properly scope queries to `session.user.githubId` (preventing IDOR across users), and `auth.ts` revokes the GitHub token server-side on sign-out.
5. **Recommended fix**: Return explicit `401` (or use server GitHub token for public read-only discovery if allowed by product policy) and fail fast via Spring Boot `@ConfigurationProperties` validation at startup.
6. **Verification method**: MockMvc test asserting proper `401` (or public `200` if unauthenticated discovery is enabled) and Spring startup config tests.
