# Current Architecture (`IssueScout`)

> **Phase 1 Audit Artifact** — Documents the actual implemented architecture of IssueScout as verified in `src/`. Where existing documentation (`docs/ARCHITECTURE.md`) diverges from the source code, those discrepancies are explicitly recorded.

## 1. High-Level Architecture

IssueScout is a **Next.js 16 App Router full-stack monolith** where all UI pages (`"use client"` React components) and backend API endpoints (`src/app/api/**/route.ts`) run inside the same Next.js application, backed by MongoDB via Mongoose and external calls to GitHub GraphQL/REST APIs and OpenAI.

```mermaid
flowchart LR
    Browser["Browser (React 19 Client Pages)"]
    NextAuth["NextAuth v5 (/api/auth/*)"]
    ApiRoutes["Next.js Route Handlers (/api/*)"]
    Services["Domain Services (github, healthScore, difficulty)"]
    Mongo["MongoDB (6 Mongoose Collections)"]
    GitHub["GitHub GraphQL v4 & REST"]
    OpenAI["OpenAI Chat Completions (gpt-4o-mini)"]

    Browser -->|"Session / OAuth"| NextAuth
    Browser -->|"fetch JSON"| ApiRoutes
    NextAuth -->|"OAuth & Token Revoke"| GitHub
    NextAuth -->|"Upsert User"| Mongo
    ApiRoutes --> Services
    ApiRoutes -->|"Mongoose Queries"| Mongo
    Services -->|"GraphQL (@octokit/graphql)"| GitHub
    Services -->|"Optional fallback"| OpenAI
```

## 2. Directory Structure

```text
issuescout.dev/
├── .env.example
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── components.json
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── tsconfig.json
├── docs/
│   └── ARCHITECTURE.md              # Original project documentation
└── src/
    ├── app/
    │   ├── layout.tsx               # Root layout (Geist fonts, GA, SessionProvider, TooltipProvider, Header, CookieConsent)
    │   ├── globals.css              # Tailwind v4 theme tokens & .prose styles
    │   ├── page.tsx                 # Landing page (/)
    │   ├── explore/                 # Issue search + "For You" recommendations (/explore)
    │   ├── issue/[id]/              # Issue detail view (/issue/owner__repo__number)
    │   ├── bookmarks/               # Saved & archived issues (/bookmarks)
    │   ├── onboarding/              # 2-step language & framework wizard (/onboarding)
    │   ├── settings/                # Preferences editor (/settings)
    │   ├── manifest.ts, robots.ts, sitemap.ts, opengraph-image.tsx, icon.svg
    │   └── api/
    │       ├── auth/[...nextauth]/route.ts
    │       ├── issues/route.ts
    │       ├── issues/enrich/route.ts
    │       ├── issues/[id]/route.ts
    │       ├── issues/bookmark/route.ts
    │       ├── onboarding/route.ts
    │       ├── recommendations/route.ts
    │       ├── stats/route.ts
    │       ├── survey/route.ts
    │       └── user/preferences/route.ts
    ├── components/
    │   ├── Header.tsx, FilterBar.tsx, IssueCard.tsx, IssueCardSkeleton.tsx
    │   ├── DifficultyBadge.tsx, HealthScoreBadge.tsx, IssueScoutLogo.tsx
    │   ├── SessionProvider.tsx, ThemeToggle.tsx, CookieConsent.tsx, GoogleAnalytics.tsx
    │   └── ui/                      # 16 shadcn/ui components
    ├── lib/
    │   ├── auth.ts                  # NextAuth config, JWT/session callbacks, User upsert, signOut revocation
    │   ├── mongodb.ts               # Cached Mongoose connection helper
    │   └── utils.ts                 # cn() class merging helper
    ├── models/                      # User, Bookmark, CachedIssue, IndexedRepo, SearchLog, SurveyVote
    ├── services/                    # github.ts, healthScore.ts, difficulty.ts
    └── types/                       # index.ts, next-auth.d.ts
```

## 3. Application Entry Points & Pages

Every page under `src/app/` is a `"use client"` component wrapped by `src/app/layout.tsx`:

| Route | Component File | Auth Behavior in UI | Backend APIs Called |
|---|---|---|---|
| `/` | `src/app/page.tsx` | Optional; if signed in, checks `/api/user/preferences` and redirects to `/onboarding` when `onboardingCompleted === false` | `GET /api/user/preferences`, `GET /api/stats`, external `https://api.github.com/repos/turazashvili/issuescout.dev` |
| `/explore` | `src/app/explore/page.tsx` | Requires session in UI (renders GitHub Sign-In prompt if `!session`) | `GET /api/issues`, `POST /api/issues/enrich`, `GET /api/recommendations` |
| `/issue/[id]` | `src/app/issue/[id]/page.tsx` | No client session guard; relies on `401` from `/api/issues/[id]` | `GET /api/issues/[id]` |
| `/bookmarks` | `src/app/bookmarks/page.tsx` | Requires session in UI | `GET /api/issues/bookmark?status=active\|archived`, `POST /api/issues/bookmark` (via `IssueCard`) |
| `/onboarding` | `src/app/onboarding/page.tsx` | Redirects to `/` if `status === "unauthenticated"`; redirects to `/explore?tab=recommended` if already onboarded | `GET /api/onboarding`, `POST /api/onboarding` |
| `/settings` | `src/app/settings/page.tsx` | Requires session in UI | `GET /api/user/preferences`, `PUT /api/user/preferences`, `GET /api/onboarding` ("Re-scan GitHub") |

## 4. Core Request Lifecycles

### 4.1 Authentication & User Provisioning (`src/lib/auth.ts`)
1. User initiates GitHub OAuth via NextAuth (`scopes: "read:user user:email"`, `issuer: "https://github.com/login/oauth"`).
2. On OAuth callback, NextAuth's `jwt` callback receives `account` and `profile`, copies `access_token`, `githubId`, `login`, `avatarUrl` into the encrypted NextAuth JWT cookie, and upserts `User` in MongoDB (`$setOnInsert` initializes empty preference arrays and `onboardingCompleted: false`).
3. NextAuth's `session` callback exposes `user.{githubId, login, avatarUrl, onboardingCompleted}` **and** `session.accessToken` to `useSession()` and server `auth()` callers.
4. On sign-out (`events.signOut`), server calls GitHub's `DELETE https://api.github.com/applications/${GITHUB_ID}/token` with HTTP Basic Auth (`GITHUB_ID:GITHUB_SECRET`) to revoke `token.accessToken`, while `Header.tsx` clears `__Host-authjs.csrf-token` and `__Secure-authjs.callback-url` cookies before calling `signOut()`.

### 4.2 Progressive Issue Search & Enrichment (`/explore`)
```mermaid
sequenceDiagram
    participant U as Browser (/explore)
    participant S as GET /api/issues
    participant E as POST /api/issues/enrich
    participant G as GitHub GraphQL
    participant M as MongoDB
    participant O as OpenAI (gpt-4o-mini)

    U->>S: GET /api/issues?q=...&language=...&labels=...
    S->>G: searchIssues() single GraphQL query
    G-->>S: Raw GitHubIssue[] + pageInfo
    S->>M: SearchLog.create() (fire-and-forget)
    S->>M: Bookmark.find({ userId })
    S-->>U: issues[] with isBookmarked (no health/difficulty)
    Note over U: Renders IssueCard with badge skeletons

    U->>E: POST /api/issues/enrich (up to 100 issues)
    E->>M: Bulk lookup CachedIssue (L1) & IndexedRepo (L2)
    alt Missing repo in IndexedRepo
        E->>G: calculateHealthScore() -> RepoHealth GraphQL
        E->>M: Upsert IndexedRepo (fire-and-forget)
    end
    alt Stale repo (> 48h) and userToken present
        E-->>G: Background refresh IndexedRepo (fire-and-forget)
    end
    alt Issue missing from CachedIssue
        E->>E: ruleBasedEstimation()
        opt confidence <= 0.8 and OPENAI_API_KEY set
            E->>O: gpt-4o-mini classification
        end
        E->>M: Upsert CachedIssue (fire-and-forget)
    end
    E-->>U: enrichments[] merged into state
```

### 4.3 Personalized Recommendations (`/api/recommendations`)
1. Authenticates session (`login` + `accessToken`).
2. Loads `User` by `githubId`. If `onboardingCompleted && preferredLanguages.length > 0`, takes up to 5 `preferredLanguages` and `preferredFrameworks`; otherwise calls `fetchUserProfile(login, accessToken)` (GitHub GraphQL for top 20 owned repos + 30 starred repos).
3. Runs `searchIssues("", lang, 30)` in parallel (`Promise.all`) for the top 3 languages.
4. Runs the same L1 (`CachedIssue`) + L2 (`IndexedRepo`, blocking for missing, fire-and-forget for `>48h` stale) + `estimateDifficulty` enrichment pipeline inline (duplicated from `/api/issues/enrich`).
5. Computes a 0–100 `matchScore`:
   - Language rank: 1st = `50`, 2nd = `35`, 3rd = `20`
   - Health contribution: `Math.round(healthScore * 0.3)` (0–30)
   - Difficulty bonus: `easy = 10`, `medium = 5`, `hard = 0`
   - Framework/topic bonus: `+10` if `repository.description` (lowercased) contains any item in `allTopics`
   - Clamped at `100`
6. Sorts descending by `matchScore`, deduplicates by `issue.id`, and returns top 60 issues.

### 4.4 Health Score Algorithm (`src/services/healthScore.ts`)
7-factor score capped at 100, fetched via `REPO_HEALTH_QUERY`:
- `CONTRIBUTING.md` or `contributing.md` at `HEAD`: `15` pts
- License present (`licenseInfo`): `10` pts
- Code of Conduct present (`codeOfConduct`): `5` pts
- Last commit on default branch: `<30` days = `20` pts, `<90` days = `10` pts, else `0`
- Stargazer count: `>=1000` = `15`, `>=100` = `12`, `>=10` = `8`, `>=1` = `4`
- Issue response time (average `firstComment.createdAt - issue.createdAt` across up to 5 newest open issues): `<24h` = `20`, `<72h` = `15`, `<168h` = `10`, else `5`
- Merged PR total count (`pullRequests(states: MERGED).totalCount`): `>=100` = `15`, `>=50` = `12`, `>=10` = `8`, `>=1` = `4`
- Community size label: `large` (`stars>=1000 || forks>=100`), `medium` (`stars>=100 || forks>=20`), else `small`.
- On any exception (including missing token), catches error and returns `score: 0` with `"unknown"` metadata.

### 4.5 Difficulty Estimation (`src/services/difficulty.ts`)
Two-tier classifier:
1. **Rule-based (`ruleBasedEstimation`)**: Counts substring matches in lowercased `"${title} ${body} ${labels.join(' ')}"` across `easySignals` (19 terms), `mediumSignals` (13 terms), `hardSignals` (12 terms); adds `+1` hard if `body.length > 2000` or `+1` easy if `body.length < 300`; adds `+3` easy if labels include `"first-timers-only"`, `"good first issue"`, or `"beginner"`. Confidence = `maxScore / totalSignals`.
2. **OpenAI fallback**: Triggered only if `ruleBased.confidence <= 0.8` (note: condition in code is `if (ruleBased.confidence > 0.8)` return rule-based; otherwise fall back to AI) and `OPENAI_API_KEY` is configured. Calls `gpt-4o-mini` with `temperature: 0.1`, `max_tokens: 100`, `response_format: json_object`, `body.slice(0, 1500)`.

## 5. Feature Inventory & StackIntel Migration Matrix

| Feature | Existing Implementation | Dependencies | Status in Codebase | Migration Decision |
|---|---|---|---|---|
| GitHub OAuth & User Upsert | NextAuth v5 + `src/lib/auth.ts` + `User` model | GitHub OAuth App, MongoDB | Implemented (exposes `accessToken` to client session) | **Reimplement** in Spring Security OAuth2 Client + MySQL (`User`, `OAuthAccount`), keep token server-side |
| Issue Discovery & Search | `GET /api/issues` + `src/services/github.ts` (`searchIssues`) | `@octokit/graphql`, user OAuth token | Implemented (requires auth token; no anonymous search) | **Reimplement** in Spring Boot `github` + `discovery` modules with app-token fallback or clear auth policy |
| Progressive Enrichment Pipeline | `POST /api/issues/enrich` | `CachedIssue`, `IndexedRepo`, `healthScore`, `difficulty` | Implemented (missing auth check; duplicates `/api/recommendations` enrichment) | **Reimplement** with unified enrichment service + auth/rate controls |
| Difficulty Estimation | `src/services/difficulty.ts` (rules + OpenAI `gpt-4o-mini`) | `openai` SDK (optional) | Implemented (subtle bugs: confidence threshold vs docs, tie-breaking, substring matching) | **Reimplement** in Java `difficulty` module as explainable rule-based classifier (OpenAI optional/deferred) |
| Difficulty Filtering | `FilterBar` + `searchIssues` (`comments:0..5` for easy) | `/api/issues`, `/explore` | **Broken / Incomplete** — docs describe over-fetch, but code never filters post-enrichment by `difficulty` | **Reimplement properly** in StackIntel (DB-backed filtering on cached/indexed issues + honest query semantics) |
| Community Health Score | `src/services/healthScore.ts` + `IndexedRepo` | GitHub GraphQL (`REPO_HEALTH_QUERY`) | Implemented (returns `0` silently on error, which can poison `IndexedRepo`) | **Reimplement** in Spring Boot `healthscore` module; do not cache failed calculations |
| Issue Detail View | `src/app/issue/[id]/page.tsx` + `GET /api/issues/[id]` | GitHub GraphQL (`ISSUE_QUERY`), `IndexedRepo` | Implemented, **orphaned** (`IssueCard` links directly to `issue.url`, never `/issue/[id]`) | **Reimplement & reconnect** in StackIntel |
| Personalized Recommendations | `GET /api/recommendations` + `/explore?tab=recommended` | `User`, `fetchUserProfile`, `searchIssues`, enrichment | Implemented (re-queries GitHub every tab visit, duplicates enrichment code) | **Reimplement** with clean modular calls in `recommendation` module |
| Onboarding & Preferences | `/onboarding`, `/settings`, `/api/onboarding`, `/api/user/preferences` | `User` model, `fetchUserProfile` | Implemented (note: `User.frameworks` field is unused) | **Reimplement** in `user` module backed by MySQL |
| Issue Bookmarks & Archive | `/bookmarks`, `/api/issues/bookmark`, `Bookmark` model | MongoDB (`Mixed` snapshot) | Implemented (works per-user; stores unvalidated JSON blob) | **Reimplement** in `bookmark` module with normalized MySQL relations + repo bookmarks (new StackIntel req) |
| Search Analytics Log | `SearchLog.create()` inside `GET /api/issues` | MongoDB | Write-only (no UI or API reads `SearchLog`) | **Evaluate / Simplify** (retain lightweight log only if needed; avoid unbounded writes) |
| Indexed Repo Stats | `GET /api/stats` (`IndexedRepo.countDocuments()`) | MongoDB | Implemented, used on `/` | **Reimplement** on MySQL `repositories` table |
| Landing Page Survey | `GET/POST /api/survey` + `SurveyVote` model | MongoDB | **Dead/Unwired** — no frontend page calls `/api/survey` | **Remove** (not part of StackIntel scope) |
| Repository Discovery, Star Sort, Stack Categorization, GSoC Orgs | — | — | **Not present** in IssueScout | **New StackIntel Capabilities** to design in Phase 5 |

## 6. Confirmed Architectural Concerns & Discrepancies

1. **Documentation vs. Implementation Drift**:
   - `docs/ARCHITECTURE.md` describes an over-fetch loop for difficulty filtering (`3 rounds x 60` for easy, `5 rounds x 60` for medium/hard) that **does not exist** in `src/app/api/issues/route.ts` or `src/app/explore/page.tsx`.
   - `docs/ARCHITECTURE.md` describes a landing page survey banner (`SurveyVote`) that **does not exist** in `src/app/page.tsx`.
   - `DifficultyBadge.tsx` tooltip text says `"Analyzed by GPT-4o"`, whereas `difficulty.ts` calls `"gpt-4o-mini"`.
   - `docs/ARCHITECTURE.md` says `POST /api/issues/enrich` and `healthScore.ts` are documented as `"body (500 chars)"` for OpenAI, whereas `difficulty.ts` actually slices `1500` chars.
2. **Broken "Load More" State Closure (`src/app/explore/page.tsx`)**:
   - `fetchIssues` uses `useCallback(..., [query, language, difficulty, sort, labels, showClaimed])` without `rawIssues` in its dependency array, yet computes `newIssueList = [...rawIssues, ...deduped]` on `append=true`. Clicking "Load More" uses a stale `rawIssues` closure (`[]` from initial load), discarding previously loaded issues.
3. **Unauthenticated & Unvalidated Enrichment Endpoint (`src/app/api/issues/enrich/route.ts`)**:
   - Has no authentication check (`401`), accepts arbitrary request payloads, runs OpenAI calls for unauthenticated callers, and can permanently persist `healthScore: 0` into `IndexedRepo` when `userToken` is missing.
4. **Duplicated Enrichment Logic**:
   - `src/app/api/issues/enrich/route.ts` and `src/app/api/recommendations/route.ts` duplicate ~100 lines of L1/L2 cache lookup, missing-repo health scoring, stale-repo background refresh, and difficulty estimation.
5. **Orphaned Issue Detail Route**:
   - `src/app/issue/[id]/page.tsx` and `GET /api/issues/[id]` have zero incoming links from `IssueCard.tsx` or any other component.
6. **Zero Automated Tests**:
   - No unit, integration, or E2E tests exist anywhere in the repository.
7. **Coupling to Per-User GitHub OAuth Token**:
   - Anonymous visitors cannot search issues at all (`searchIssues` throws `"No GitHub token available"` if `session?.accessToken` is absent), and `session.accessToken` is currently leaked into the client-visible session object.
