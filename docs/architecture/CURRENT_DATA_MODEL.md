# Current Data Model (`IssueScout`)

> **Phase 1 Audit Artifact** — Inspected directly from Mongoose schemas in `src/models/*.ts` and their read/write sites in `src/`.

## 1. Overview of MongoDB Collections

IssueScout uses 6 Mongoose models backed by MongoDB (connected via `src/lib/mongodb.ts`):

| Model | Collection (Mongoose default) | Purpose | Retention / TTL | Relationships (Logical, No DB FKs) |
|---|---|---|---|---|
| `User` | `users` | Authenticated GitHub user profile & preferences | Permanent | Keyed by `githubId`; referenced logically by `Bookmark.userId` & `SearchLog.userId` |
| `Bookmark` | `bookmarks` | Per-user saved & archived issue snapshots | Permanent | `userId` -> `User.githubId`; `issueId` -> GitHub GraphQL Node ID |
| `CachedIssue` | `cachedissues` | L1 difficulty classification cache | **24h TTL** (`expires: 86400` on `cachedAt`) | `issueId` -> GitHub GraphQL Node ID; `repoFullName` -> `IndexedRepo.fullName` |
| `IndexedRepo` | `indexedrepos` | L2 repository health score & metadata cache | Permanent (app-level stale check at **48h** on `lastEnrichedAt`) | Keyed by `fullName` (`owner/name`) |
| `SearchLog` | `searchlogs` | Write-only search analytics log | Permanent | `userId` -> `User.githubId` (nullable) |
| `SurveyVote` | `surveyvotes` | Landing page survey votes (unused in UI) | Permanent | Standalone |

> **Schema Design Note**: MongoDB has no enforced foreign key constraints. Cross-collection integrity (`Bookmark.userId` -> `User.githubId`, `CachedIssue.repoFullName` -> `IndexedRepo.fullName`) is purely convention-based.

---

## 2. Collection Schemas & Indexes

### 2.1 `User` (`src/models/User.ts`)

| Field | Mongoose Type | Constraints / Default | Notes |
|---|---|---|---|
| `githubId` | `String` | `required: true, unique: true` | Stringified GitHub numeric user ID |
| `login` | `String` | `required: true` | GitHub username |
| `name` | `String` | `default: ""` | Display name |
| `avatarUrl` | `String` | `default: ""` | GitHub avatar URL |
| `email` | `String` | `default: ""` | Primary email from OAuth profile |
| `languages` | `[String]` | `[]` | Auto-detected from GitHub profile via `fetchUserProfile` |
| `frameworks` | `[String]` | `[]` | **Unused** — initialized on insert, never written or read anywhere in `src/` |
| `topics` | `[String]` | `[]` | Auto-detected starred repo topics via `fetchUserProfile` |
| `preferredLanguages` | `[String]` | `[]` | User-curated in `/onboarding` & `/settings` |
| `preferredFrameworks` | `[String]` | `[]` | User-curated in `/onboarding` & `/settings` |
| `onboardingCompleted` | `Boolean` | `default: false` | Set to `true` in `POST /api/onboarding` |
| `createdAt`, `updatedAt` | `Date` | `timestamps: true` | Auto-managed by Mongoose |

- **Indexes**: Unique index on `{ githubId: 1 }`.

### 2.2 `Bookmark` (`src/models/Bookmark.ts`)

| Field | Mongoose Type | Constraints / Default | Notes |
|---|---|---|---|
| `userId` | `String` | `required: true` | Stores `User.githubId` |
| `issueId` | `String` | `required: true` | GitHub GraphQL Node ID (`Issue.id`) |
| `issueData` | `Schema.Types.Mixed` | `required: true` | **Full embedded snapshot** of `EnrichedIssue` sent from client |
| `archived` | `Boolean` | `default: false` | Active vs archived tab flag |
| `savedAt` | `Date` | `default: Date.now` | Timestamp when bookmarked/reactivated |
| `archivedAt` | `Date \| null` | `default: null` | Timestamp when archived |

- **Indexes**:
  - `{ userId: 1, archived: 1 }` (lookup user's active/archived bookmarks)
  - `{ userId: 1, issueId: 1 }` with `{ unique: true }` (prevents duplicate bookmarks per user)
- **Data Duplication**: Stores an unvalidated copy of the entire GitHub issue + repository metadata + health/difficulty scores inside `issueData` (`Mixed`). Because it is a snapshot, repository star counts, issue open/closed state, and labels become stale relative to GitHub and `IndexedRepo`.

### 2.3 `CachedIssue` (`src/models/CachedIssue.ts`)

| Field | Mongoose Type | Constraints / Default | Notes |
|---|---|---|---|
| `issueId` | `String` | `required: true, unique: true` | GitHub GraphQL Node ID |
| `difficulty` | `String` | `enum: ["easy", "medium", "hard", "unknown"]`, `default: "unknown"` | Estimated difficulty |
| `difficultyReason` | `String` | `default: ""` | Rule-based or LLM explanation |
| `difficultyUsedAI` | `Boolean` | `default: false` | Whether `gpt-4o-mini` produced the rating |
| `repoFullName` | `String` | `default: ""` | `owner/name` |
| `language` | `String` | `default: ""` | Repository primary language |
| `cachedAt` | `Date` | `default: Date.now, expires: 86400` | MongoDB TTL index (24 hours) |

- **Indexes**:
  - Unique index on `{ issueId: 1 }`
  - TTL index on `{ cachedAt: 1 }` (`expireAfterSeconds: 86400`)
  - `{ repoFullName: 1 }` (currently unused by any query)
  - `{ language: 1 }` (currently unused by any query)
- **Note**: `GET /api/issues/[id]` does not consult or populate `CachedIssue`.

### 2.4 `IndexedRepo` (`src/models/IndexedRepo.ts`)

| Field | Mongoose Type | Constraints / Default | Notes |
|---|---|---|---|
| `fullName` | `String` | `required: true, unique: true` | `owner/name` |
| `owner` | `String` | `required: true` | GitHub owner login |
| `name` | `String` | `required: true` | Repository name |
| `healthScore` | `Number` | `default: 0` | 0–100 score |
| `healthDetails` | `Schema.Types.Mixed` | `default: {}` | Embedded object `{ score, hasContributing, hasLicense, recentActivity, starCount, communitySize, responseTime }` |
| `stargazerCount` | `Number` | `default: 0` | Copied from issue payload on first insert; **not updated** on stale refresh |
| `forkCount` | `Number` | `default: 0` | Copied on first insert; **not updated** on stale refresh |
| `primaryLanguage` | `String` | `default: ""` | Copied on first insert; **not updated** on stale refresh |
| `description` | `String` | `default: ""` | Copied on first insert; **not updated** on stale refresh |
| `lastEnrichedAt` | `Date` | `default: Date.now` | Compared against 48h threshold (`48 * 60 * 60 * 1000` ms) |
| `createdAt`, `updatedAt` | `Date` | `timestamps: true` | Auto-managed by Mongoose |

- **Indexes**:
  - Unique index on `{ fullName: 1 }`
  - `{ primaryLanguage: 1, healthScore: -1 }` (currently unused by any query)
  - `{ lastEnrichedAt: 1 }` (currently unused by any query)
- **Data Inconsistency**: On stale background refresh in `/api/issues/enrich` and `/api/recommendations`, only `healthScore`, `healthDetails`, and `lastEnrichedAt` are updated; `stargazerCount`, `forkCount`, `primaryLanguage`, and `description` remain frozen at initial insert values (and `healthDetails.starCount` can diverge from `IndexedRepo.stargazerCount`).

### 2.5 `SearchLog` (`src/models/SearchLog.ts`)

| Field | Mongoose Type | Constraints / Default | Notes |
|---|---|---|---|
| `userId` | `String \| null` | `default: null` | `User.githubId` or `null` |
| `userLogin` | `String \| null` | `default: null` | Denormalized `User.login` |
| `query` | `String` | `default: ""` | Raw search string |
| `programmingLanguage` | `String` | `default: ""` | Named to avoid MongoDB text-index `language` override conflict |
| `difficulty` | `String` | `default: "all"` | Requested difficulty filter |
| `sort` | `String` | `default: "newest"` | Requested sort |
| `resultCount` | `Number` | `default: 0` | `totalCount` returned by GitHub |
| `timestamp` | `Date` | `default: Date.now` | Event timestamp |

- **Indexes**: `{ timestamp: -1 }`, `{ userId: 1, timestamp: -1 }`, `{ programmingLanguage: 1 }`, text index `{ query: "text" }`.
- **Retention**: Permanent, unbounded growth, write-only (no query endpoints read `SearchLog`).

### 2.6 `SurveyVote` (`src/models/SurveyVote.ts`)

| Field | Mongoose Type | Constraints / Default | Notes |
|---|---|---|---|
| `question` | `String` | `required: true, index: true` | Hardcoded `"should-opensource"` in API |
| `vote` | `String` | `required: true, enum: ["yes", "no"]` | Vote value |
| `createdAt`, `updatedAt` | `Date` | `timestamps: true` | Auto-managed by Mongoose |

- **Usage**: Referenced only by `src/app/api/survey/route.ts`; no UI consumer exists.
