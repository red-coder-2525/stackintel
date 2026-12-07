# MongoDB Implementation Audit (`IssueScout`)

> **Database Migration Phase — Section 1 Deliverable** — Exhaustive audit of every Mongoose model, connection setup, query, write, index, TTL, and cross-collection reference in the existing codebase.

## 1. Connection & Configuration

- **File**: `src/lib/mongodb.ts`
- **Driver / ODM**: `mongoose` (`^9.2.3`)
- **Env Var**: `MONGODB_URI` (throws at module import time if undefined)
- **Pooling / Lifecycle**: Stores `{ conn, promise }` in `global.mongooseCache` to prevent connection proliferation during Next.js HMR; calls `mongoose.connect(MONGODB_URI!, { bufferCommands: false })`.
- **Database Migrations**: None (schema changes rely on Mongoose runtime definitions and automatic `ensureIndex` behavior).

---

## 2. Collection-by-Collection Audit

### 2.1 `users` (`src/models/User.ts`)
- **Fields**:
  - `githubId: String` (`required: true, unique: true`)
  - `login: String` (`required: true`)
  - `name: String` (`default: ""`)
  - `avatarUrl: String` (`default: ""`)
  - `email: String` (`default: ""`)
  - `languages: [String]` (auto-detected from GitHub)
  - `frameworks: [String]` (**dead field** — never populated or read anywhere)
  - `topics: [String]` (auto-detected from starred repos)
  - `preferredLanguages: [String]` (user-curated)
  - `preferredFrameworks: [String]` (user-curated)
  - `onboardingCompleted: Boolean` (`default: false`)
  - `createdAt`, `updatedAt` (`timestamps: true`)
- **Indexes**: `{ githubId: 1 }` (`unique: true`).
- **Queries & Writes**:
  - `src/lib/auth.ts:32`: `User.findOneAndUpdate({ githubId }, { $setOnInsert: ..., $set: ... }, { upsert: true, returnDocument: "after" })` on OAuth sign-in.
  - `src/app/api/onboarding/route.ts:21,45,95`: `findOne({ githubId })`, `findOneAndUpdate({ githubId }, { languages, topics })`, `findOneAndUpdate({ githubId }, { preferredLanguages, preferredFrameworks, onboardingCompleted: true })`.
  - `src/app/api/user/preferences/route.ts:18,55`: `findOne({ githubId })`, `findOneAndUpdate({ githubId }, { preferredLanguages, preferredFrameworks })`.
  - `src/app/api/recommendations/route.ts:25`: `findOne({ githubId })`.
- **Aggregation Pipelines**: None.
- **Relational Mapping Notes**: Splits cleanly into `users`, `oauth_accounts` (to isolate encrypted GitHub OAuth credentials & tokens), and `user_preferences` (or normalized `user_preferred_languages` / `user_preferred_frameworks`).

### 2.2 `bookmarks` (`src/models/Bookmark.ts`)
- **Fields**:
  - `userId: String` (`required: true`) — logical ref to `User.githubId` (no DB FK)
  - `issueId: String` (`required: true`) — GitHub GraphQL Node ID
  - `issueData: Schema.Types.Mixed` (`required: true`) — embedded client-submitted `EnrichedIssue` JSON snapshot
  - `archived: Boolean` (`default: false`)
  - `savedAt: Date` (`default: Date.now`)
  - `archivedAt: Date | null` (`default: null`)
- **Indexes**:
  - `{ userId: 1, archived: 1 }`
  - `{ userId: 1, issueId: 1 }` (`unique: true`)
- **Queries & Writes**:
  - `src/app/api/issues/route.ts:64`: `Bookmark.find({ userId }, { issueId: 1 })` (loads *all* user bookmark IDs instead of filtering by current page's IDs).
  - `src/app/api/issues/bookmark/route.ts:28,43,47,54,93`:
    - `add`: `findOneAndUpdate({ userId, issueId }, { userId, issueId, issueData, archived: false, savedAt: new Date(), archivedAt: null }, { upsert: true })`
    - `remove`: `deleteOne({ userId, issueId })`
    - `archive`: `findOneAndUpdate({ userId, issueId }, { archived: true, archivedAt: new Date() })`
    - `unarchive`: `findOneAndUpdate({ userId, issueId }, { archived: false, archivedAt: null })`
    - `GET`: `Bookmark.find(query).sort({ savedAt: -1 })` (filters by `{ userId }` or `{ userId, archived: false|true }`).
- **Aggregation Pipelines**: None.
- **Deficiencies**: Trusts unvalidated client `issueData` JSON blob; duplicates issue & repo data; cannot query or update saved issues when GitHub state changes; lacks repository-level bookmarking required by StackIntel.

### 2.3 `cachedissues` (`src/models/CachedIssue.ts`)
- **Fields**:
  - `issueId: String` (`required: true, unique: true`) — GitHub GraphQL Node ID
  - `difficulty: String` (`enum: ["easy", "medium", "hard", "unknown"]`, `default: "unknown"`)
  - `difficultyReason: String` (`default: ""`)
  - `difficultyUsedAI: Boolean` (`default: false`)
  - `repoFullName: String` (`default: ""`) — logical ref to `IndexedRepo.fullName`
  - `language: String` (`default: ""`)
  - `cachedAt: Date` (`default: Date.now, expires: 86400`)
- **Indexes**:
  - `{ issueId: 1 }` (`unique: true`)
  - `{ cachedAt: 1 }` (`expireAfterSeconds: 86400` TTL index)
  - `{ repoFullName: 1 }` (**unused** by any query)
  - `{ language: 1 }` (**unused** by any query)
- **Queries & Writes**:
  - `src/app/api/issues/enrich/route.ts:52,174`: `CachedIssue.find({ issueId: { $in: issueIds } })`; fire-and-forget `findOneAndUpdate({ issueId }, ..., { upsert: true })`.
  - `src/app/api/recommendations/route.ts:70,168`: Same bulk read + fire-and-forget upsert.
  - Note: `GET /api/issues/[id]` does **not** read or write `CachedIssue`.
- **Relational Mapping Notes**: Folded directly into the authoritative `issues` table (`difficulty`, `difficulty_reason`, `difficulty_confidence`, `difficulty_evaluated_at`) rather than maintaining a separate ephemeral cache table.

### 2.4 `indexedrepos` (`src/models/IndexedRepo.ts`)
- **Fields**:
  - `fullName: String` (`required: true, unique: true`) — `owner/name`
  - `owner: String` (`required: true`)
  - `name: String` (`required: true`)
  - `healthScore: Number` (`default: 0`)
  - `healthDetails: Schema.Types.Mixed` (`default: {}`) — `{ score, hasContributing, hasLicense, recentActivity, starCount, communitySize, responseTime }`
  - `stargazerCount: Number` (`default: 0`)
  - `forkCount: Number` (`default: 0`)
  - `primaryLanguage: String` (`default: ""`)
  - `description: String` (`default: ""`)
  - `lastEnrichedAt: Date` (`default: Date.now`)
  - `createdAt`, `updatedAt` (`timestamps: true`)
- **Indexes**:
  - `{ fullName: 1 }` (`unique: true`)
  - `{ primaryLanguage: 1, healthScore: -1 }` (**unused** by any query)
  - `{ lastEnrichedAt: 1 }` (**unused** by any query)
- **Queries & Writes**:
  - `src/app/api/issues/enrich/route.ts:57,96,138`: Bulk `find({ fullName: { $in: uniqueRepoNames } })`, upsert on missing, partial update (`healthScore`, `healthDetails`, `lastEnrichedAt` only) on `>48h` stale refresh.
  - `src/app/api/recommendations/route.ts:75,108,141`: Identical pattern.
  - `src/app/api/issues/[id]/route.ts:131,144`: `findOne({ fullName })` + upsert if missing/stale.
  - `src/app/api/stats/route.ts:9`: `IndexedRepo.countDocuments()`.
- **Deficiencies**: Uses `fullName` instead of immutable GitHub `databaseId`/node ID (breaks on repo rename); `healthDetails` is untyped `Mixed`; stale refresh omits star/fork/language/description updates; failed health calculation (`score: 0`) can be persisted.
- **Relational Mapping Notes**: Evolves into `repositories` + `repository_languages` with explicit typed health columns (`health_score`, `has_contributing`, `has_license`, `has_code_of_conduct`, `recent_activity`, `response_time_label`, `community_size`, `last_enriched_at`).

### 2.5 `searchlogs` (`src/models/SearchLog.ts`)
- **Fields**: `userId`, `userLogin`, `query`, `programmingLanguage`, `difficulty`, `sort`, `resultCount`, `timestamp`.
- **Indexes**: `{ timestamp: -1 }`, `{ userId: 1, timestamp: -1 }`, `{ programmingLanguage: 1 }`, `{ query: "text" }`.
- **Queries & Writes**: Only `SearchLog.create(...)` in `src/app/api/issues/route.ts:50`. **Never read anywhere.**
- **Migration Decision**: Do not migrate as a database table (replace with structured application logging).

### 2.6 `surveyvotes` (`src/models/SurveyVote.ts`)
- **Fields**: `question` (indexed), `vote` (`"yes" | "no"`), `createdAt`, `updatedAt`.
- **Queries & Writes**: `SurveyVote.countDocuments` and `SurveyVote.create` in `src/app/api/survey/route.ts` (**unused by UI**).
- **Migration Decision**: Drop; not part of StackIntel.

---

## 3. Data Retention & Migration Decision

- **Live Production Data Check**: This workspace contains only the cloned open-source repository and `.env.example` (no `.env.local`, no local MongoDB dump, no MongoDB URI configured).
- **Retention Strategy**:
  - `users`, `user_preferences`, and `bookmarks` represent user-owned state that **must** be preserved if migrating an existing MongoDB deployment (e.g., production Atlas export).
  - `cachedissues` (24h TTL) and `indexedrepos` (48h stale cache) can be re-hydrated from GitHub, though importing `indexedrepos` is helpful to preserve initial `reposIndexed` counts and avoid cold-start GitHub rate spikes.
  - `searchlogs` and `surveyvotes` are disposable / out of scope and should **not** be migrated.
- **Execution Rule**: Do not drop or modify any existing MongoDB data automatically; document the ETL mapping (`TARGET_DATABASE_DESIGN.md` & `MIGRATION_PLAN.md`) and initialize MySQL cleanly via Flyway.
