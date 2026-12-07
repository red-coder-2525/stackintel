# Existing API Inventory (`IssueScout`)

> **Phase 1 Audit Artifact** — Every endpoint below was inspected directly in `src/app/api/**/route.ts`.

## Summary Table

| Method | Route | Purpose | Auth Check | Consumer(s) |
|---|---|---|---|---|
| `GET`, `POST` | `/api/auth/[...nextauth]` | NextAuth v5 GitHub OAuth sign-in, callback, session, sign-out | Public / OAuth | `Header`, `page.tsx`, `explore/page.tsx`, `bookmarks/page.tsx`, `settings/page.tsx`, `SessionProvider` |
| `GET` | `/api/issues` | Search open GitHub issues + annotate user bookmark status | **None explicit** (fails `500` if no `session.accessToken`) | `src/app/explore/page.tsx` |
| `POST` | `/api/issues/enrich` | Batch-enrich up to 100 issues with repo health & difficulty | **None** | `src/app/explore/page.tsx` |
| `GET` | `/api/issues/[id]` | Fetch single issue detail (`owner__repo__number`), health & difficulty | `401` if `!session?.accessToken` | `src/app/issue/[id]/page.tsx` |
| `GET`, `POST` | `/api/issues/bookmark` | List or mutate (`add`, `remove`, `archive`, `unarchive`) bookmarks | `401` if `!session?.user?.githubId` | `src/app/bookmarks/page.tsx`, `src/components/IssueCard.tsx` |
| `GET`, `POST` | `/api/onboarding` | Detect GitHub languages/topics (`GET`) and save onboarding prefs (`POST`) | `401` (`login` + `accessToken` for GET; `githubId` for POST) | `src/app/onboarding/page.tsx`, `src/app/settings/page.tsx` (GET only) |
| `GET` | `/api/recommendations` | Return up to 60 personalized issues scored by language/health/difficulty/topics | `401` if `!session?.user?.login \|\| !session?.accessToken` | `src/app/explore/page.tsx` ("For You" tab) |
| `GET` | `/api/user/preferences` | Fetch or update user's `preferredLanguages` and `preferredFrameworks` | `401` if `!session?.user?.githubId` | `src/app/page.tsx`, `src/app/settings/page.tsx` |
| `GET` | `/api/stats` | Return count of `IndexedRepo` documents | Public (none) | `src/app/page.tsx` |
| `GET`, `POST` | `/api/survey` | Read/submit `"should-opensource"` yes/no vote | Public (none) | **None** (unused by frontend) |

---

## Detailed Endpoint Specifications

### 1. `GET / POST /api/auth/[...nextauth]`
- **Source**: `src/app/api/auth/[...nextauth]/route.ts`, `src/lib/auth.ts`
- **Purpose**: Delegates to NextAuth v5 handlers (`handlers.GET`, `handlers.POST`) for GitHub OAuth (`read:user user:email`), JWT session issuance (`/api/auth/session`), CSRF, and sign-out.
- **Database Operations**: On initial OAuth sign-in (`jwt` callback when `account && profile` are present), executes `User.findOneAndUpdate({ githubId }, { $setOnInsert: ..., $set: ... }, { upsert: true, returnDocument: "after" })`.
- **External Calls**: GitHub OAuth endpoints; on `events.signOut`, calls `DELETE https://api.github.com/applications/${GITHUB_ID}/token` with HTTP Basic Auth.

### 2. `GET /api/issues`
- **Source**: `src/app/api/issues/route.ts`
- **Authentication**: Reads `session = await auth()` and passes `session?.accessToken` to `searchIssues()`. **Does not return `401` when unauthenticated**; instead `searchIssues()` throws `Error("No GitHub token available")`, returning `500`.
- **Request Query Parameters**:
  - `q` (string, default `""`)
  - `language` (string, default `""`)
  - `difficulty` (`"easy" | "medium" | "hard" | "all"`, default `"all"` — only `"easy"` affects GitHub query via `comments:0..5`; **no post-enrichment filtering occurs**)
  - `sort` (string, default `"newest"`)
  - `after` (string | null, default `null`)
  - `limit` (integer string, default `"60"`, clamped via `Math.min(parseInt(...), 100)` — `NaN` or negative values are not guarded)
  - `labels` (comma-separated string; parsed as `.split(",").filter(Boolean) || []` — note that omitting `labels` passes `[]`, bypassing `DEFAULT_LABELS` in `searchIssues`)
  - `showClaimed` (`"true" | "false"`, default `"false"`)
- **Response (`200`)**:
  ```json
  {
    "issues": [ { "...GitHubIssueFields", "isBookmarked": true } ],
    "totalCount": 123,
    "pagination": {
      "hasNextPage": true,
      "endCursor": "cursor",
      "totalCount": 123
    }
  }
  ```
- **Database Operations**:
  - Fire-and-forget `SearchLog.create(...)`
  - `Bookmark.find({ userId: session.user.githubId }, { issueId: 1 })` when signed in
- **External API Calls**: Single `SEARCH_ISSUES_QUERY` GitHub GraphQL call.
- **Error Responses**: `500 { "error": "Failed to fetch issues" }` on any thrown error.
- **Frontend Consumer**: `src/app/explore/page.tsx`.

### 3. `POST /api/issues/enrich`
- **Source**: `src/app/api/issues/enrich/route.ts`
- **Authentication**: Reads `session = await auth()` to obtain optional `userToken`. **No `401` guard.**
- **Request Body**:
  ```json
  {
    "issues": [
      {
        "id": "string",
        "title": "string",
        "body": "string",
        "labels": ["string"],
        "repoFullName": "owner/name",
        "language": "string",
        "stargazerCount": 0,
        "forkCount": 0,
        "description": "string"
      }
    ]
  }
  ```
  Truncates input array with `.slice(0, 100)`. No field-level validation.
- **Response (`200`)**:
  - Empty input: `{ "enrichments": [] }`
  - Otherwise:
    ```json
    {
      "enrichments": [
        {
          "issueId": "string",
          "healthScore": 85,
          "healthDetails": {
            "score": 85,
            "hasContributing": true,
            "hasLicense": true,
            "recentActivity": true,
            "starCount": 1200,
            "communitySize": "large",
            "responseTime": "< 24 hours"
          },
          "difficulty": "easy",
          "difficultyReason": "string",
          "difficultyUsedAI": false
        }
      ]
    }
    ```
- **Database Operations**:
  - `CachedIssue.find({ issueId: { $in: issueIds } })`
  - `IndexedRepo.find({ fullName: { $in: uniqueRepoNames } })`
  - Fire-and-forget `IndexedRepo.findOneAndUpdate(..., { upsert: true })` for missing repos
  - Fire-and-forget background `IndexedRepo.findOneAndUpdate(...)` for stale repos (`> 48h`, only when `userToken` exists)
  - Fire-and-forget `CachedIssue.findOneAndUpdate(..., { upsert: true })` for uncached issues
- **External API Calls**:
  - GitHub GraphQL `REPO_HEALTH_QUERY` via `calculateHealthScore()` for missing or stale repos
  - OpenAI `gpt-4o-mini` via `estimateDifficulty()` when rule-based `confidence <= 0.8`
- **Error Responses**: `500 { "error": "Failed to enrich issues" }`.
- **Frontend Consumer**: `src/app/explore/page.tsx`.

### 4. `GET /api/issues/[id]`
- **Source**: `src/app/api/issues/[id]/route.ts`
- **Authentication**: Requires `session?.accessToken` (`401` if missing).
- **Path Parameter**: `id` formatted as `owner__repo__number` (split on `__`).
- **Response (`200`)**:
  ```json
  {
    "issue": { "...GraphQL issue with bodyHTML, participants, timelineItems, labels, repository" },
    "healthScore": 85,
    "healthDetails": { "..." },
    "difficulty": "easy",
    "difficultyReason": "string"
  }
  ```
  (Note: `difficultyUsedAI` is omitted from this endpoint's response.)
- **Database Operations**: `IndexedRepo.findOne({ fullName })`; if missing or `lastEnrichedAt` older than 48h, computes fresh health score and fires `IndexedRepo.findOneAndUpdate(..., { upsert: true })`. Does **not** read or write `CachedIssue`.
- **External API Calls**: GitHub GraphQL `ISSUE_QUERY`; conditionally `REPO_HEALTH_QUERY`; conditionally OpenAI `gpt-4o-mini`.
- **Error Responses**:
  - `400 { "error": "Invalid issue ID format. Use owner__repo__number" }` (when `parts.length !== 3`; does not check `isNaN(number)`)
  - `401 { "error": "Authentication required" }`
  - `500 { "error": "Failed to fetch issue details" }`
- **Frontend Consumer**: `src/app/issue/[id]/page.tsx` (currently orphaned from navigation).

### 5. `GET / POST /api/issues/bookmark`
- **Source**: `src/app/api/issues/bookmark/route.ts`
- **Authentication**: Requires `session?.user?.githubId` (`401` if missing).
- **`GET` Query Parameters**: `status` (`"active" | "archived" | "all"`, default `"active"`).
- **`GET` Response (`200`)**: `{ "issues": [ { "...b.issueData", "isBookmarked": true, "isArchived": false } ] }` sorted by `savedAt: -1`.
- **`POST` Request Body**: `{ "issueId": "string", "action": "add" | "remove" | "archive" | "unarchive", "issueData"?: object }`.
- **`POST` Response (`200`)**: `{ "success": true }`.
- **Database Operations**: `Bookmark.find`, `Bookmark.findOneAndUpdate(..., { upsert: true })`, `Bookmark.deleteOne`.
- **External API Calls**: None.
- **Error Responses**: `400 { "error": "Invalid request" }` or `{ "error": "issueData required for add" }`, `401 { "error": "Unauthorized" }`, `500`.
- **Frontend Consumers**: `src/app/bookmarks/page.tsx`, `src/components/IssueCard.tsx`.

### 6. `GET / POST /api/onboarding`
- **Source**: `src/app/api/onboarding/route.ts`
- **Authentication**:
  - `GET`: Requires `session?.user?.login && session?.accessToken` (`401` if missing).
  - `POST`: Requires `session?.user?.githubId` (`401` if missing).
- **`GET` Behavior & Response (`200`)**:
  - If `existingUser?.onboardingCompleted` is true, returns cached DB `preferredLanguages`, `preferredFrameworks`, `languages`, `topics` without calling GitHub.
  - Otherwise calls `fetchUserProfile(login, accessToken)`, updates `User.languages` and `User.topics`, and returns `{ onboardingCompleted: false, detected: { languages, topics }, preferences: { languages, frameworks } }`.
- **`POST` Request Body**: `{ "languages": string[], "frameworks": string[] }` (validated only via `Array.isArray`).
- **`POST` Behavior & Response (`200`)**: Updates `User` (`preferredLanguages`, `preferredFrameworks`, `onboardingCompleted: true`), returns `{ "success": true }`.
- **Error Responses**: `400 { "error": "Invalid request body" }`, `401`, `500`.
- **Frontend Consumers**: `src/app/onboarding/page.tsx`, `src/app/settings/page.tsx` (calls `GET` for "Re-scan GitHub" — note: if `onboardingCompleted` is already `true`, `GET /api/onboarding` short-circuits and returns the stored DB values without actually re-scanning GitHub).

### 7. `GET /api/recommendations`
- **Source**: `src/app/api/recommendations/route.ts`
- **Authentication**: Requires `session?.user?.login && session?.accessToken` (`401` if missing).
- **Database Operations**: `User.findOne`, `CachedIssue.find`, `IndexedRepo.find`, `IndexedRepo.findOneAndUpdate`, `CachedIssue.findOneAndUpdate`.
- **External API Calls**:
  - Conditionally `USER_PROFILE_QUERY` if onboarding not completed or `preferredLanguages` empty
  - Parallel `SEARCH_ISSUES_QUERY` calls for up to 3 languages (`first: 30` each)
  - `REPO_HEALTH_QUERY` for missing/stale repos
  - OpenAI `gpt-4o-mini` for uncached low-confidence issues
- **Response (`200`)**: `{ "issues": EnrichedIssue[] (max 60, with matchScore), "userLanguages": string[], "userTopics": string[] }`.
- **Error Responses**: `401`, `500`.
- **Frontend Consumer**: `src/app/explore/page.tsx` ("For You" tab).

### 8. `GET / PUT /api/user/preferences`
- **Source**: `src/app/api/user/preferences/route.ts`
- **Authentication**: Requires `session?.user?.githubId` (`401` if missing).
- **`GET` Response (`200`)**: `{ onboardingCompleted, detectedLanguages, detectedTopics, preferredLanguages, preferredFrameworks }`.
- **`PUT` Request Body**: `{ "languages"?: string[], "frameworks"?: string[] }`.
- **`PUT` Response (`200`)**: `{ "success": true }`.
- **Database Operations**: `User.findOne`, `User.findOneAndUpdate`.
- **Error Responses**: `401`, `404 { "error": "User not found" }` (GET), `500`.
- **Frontend Consumers**: `src/app/page.tsx` (GET), `src/app/settings/page.tsx` (GET, PUT).

### 9. `GET /api/stats`
- **Source**: `src/app/api/stats/route.ts`
- **Authentication**: None.
- **Database Operations**: `IndexedRepo.countDocuments()`.
- **Response (`200`)**: `{ "reposIndexed": number }` (returns `0` even on DB error).
- **Frontend Consumer**: `src/app/page.tsx`.

### 10. `GET / POST /api/survey`
- **Source**: `src/app/api/survey/route.ts`
- **Authentication**: None.
- **`GET` Response (`200`)**: `{ "yes": number, "no": number }` for `question: "should-opensource"` (returns `{ yes: 0, no: 0 }` on error).
- **`POST` Request Body**: `{ "vote": "yes" | "no" }`.
- **`POST` Response (`200`)**: `{ "yes": number, "no": number }`.
- **Error Responses**: `400 { "error": "Invalid vote" }`, `500 { "error": "Failed to save vote" }`.
- **Frontend Consumer**: None found in `src/`.
