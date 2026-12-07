# MySQL 8.x Indexing Strategy (`StackIntel`)

> **Database Migration Phase — Section 3 Deliverable** — Indexes are derived strictly from StackIntel's actual query, filter, sort, join, and pagination patterns rather than indexing every column blindly.

## 1. Query Pattern Inventory

| Query ID | Business Operation | Target Table(s) | WHERE / JOIN Predicates | ORDER BY / Pagination |
|---|---|---|---|---|
| **Q1** | Auth user lookup by GitHub ID | `oauth_accounts`, `users` | `provider = 'GITHUB' AND provider_user_id = ?` | Single row |
| **Q2** | Discover repositories (filter + star sort) | `repositories`, `repository_languages` | `is_archived = 0`, optional `primary_language = ?`, `stack_category = ?`, `stargazer_count >= ?`, optional language join | `stargazer_count DESC, id DESC` (or `health_score DESC, id DESC`), `LIMIT/OFFSET` or keyset |
| **Q3** | Lookup repository by GitHub external ID or `full_name` | `repositories` | `github_repo_id = ?` or `full_name = ?` | Single row (upsert sync) |
| **Q4** | Lookup repositories needing stale refresh | `repositories` | `last_enriched_at IS NULL OR last_enriched_at < ?` | `LIMIT N` |
| **Q5** | Discover issues (filter + pagination) | `issues`, `repositories`, `issue_labels` | `issues.state = 'OPEN'`, optional `difficulty = ?`, `is_beginner_friendly = 1`, `is_assigned = 0`, `has_linked_pr = 0`, `repositories.primary_language = ?`, `issue_labels.label_name IN (...)` | `github_created_at DESC, id DESC` (or `comment_count DESC`, `reaction_count DESC`) |
| **Q6** | Fetch issues belonging to a repository | `issues` | `repository_id = ? AND state = 'OPEN'` | `github_created_at DESC` |
| **Q7** | Lookup issue by GitHub external ID or `(repository_id, issue_number)` | `issues` | `github_issue_id = ?` or `(repository_id = ? AND issue_number = ?)` | Single row |
| **Q8** | Discover GSoC organizations by year / category | `organizations`, `organization_repositories` | `gsoc_year = ?` (and optional `is_active = 1`, `category = ?`) | `name ASC` |
| **Q9** | List user bookmarks (active or archived) | `bookmarks`, `issues`, `repositories` | `user_id = ? AND is_archived = ?` (optional `target_type = ?`) | `saved_at DESC` |
| **Q10** | Annotate bookmark flags on a page of issues/repos | `bookmarks` | `user_id = ? AND issue_id IN (...)` or `user_id = ? AND repository_id IN (...)` | Point/IN lookup |
| **Q11** | Load user preferences & language tags | `user_preferences`, `user_preferred_languages`, `user_preferred_frameworks` | `user_id = ?` | Single user |

---

## 2. Index Definitions & Rationale (InnoDB)

InnoDB clusters table rows by the `PRIMARY KEY` (`BIGINT AUTO_INCREMENT` or UUID — we use `BIGINT UNSIGNED AUTO_INCREMENT` for compact secondary indexes, since InnoDB appends the PK to every secondary index!).

### 2.1 `users`
- `PRIMARY KEY (id)`
- `UNIQUE KEY uk_users_github_id (github_id)` — Supports direct lookup by immutable GitHub numeric ID and prevents duplicate user records.
- `KEY idx_users_login (login)` — Fast profile/username lookup; low write overhead (updated only on login/sync).

### 2.2 `oauth_accounts`
- `PRIMARY KEY (id)`
- `UNIQUE KEY uk_oauth_provider_user (provider, provider_user_id)` — Serves **Q1**; guarantees 1-to-1 binding between a GitHub account and an internal `users.id`.
- `UNIQUE KEY uk_oauth_user_provider (user_id, provider)` — Enforces one GitHub link per user and serves FK lookups on sign-out token revocation.

### 2.3 `repositories`
- `PRIMARY KEY (id)`
- `UNIQUE KEY uk_repositories_github_id (github_repo_id)` — Serves **Q3**; GitHub numeric/node ID remains stable even if a repo is renamed/transferred.
- `UNIQUE KEY uk_repositories_full_name (full_name)` — Serves **Q3** (`owner/name` lookups from `/api/v1/issues/{owner}/{repo}/{number}` and URL slugs).
- `KEY idx_repositories_discovery_stars (is_archived, primary_language, stack_category, stargazer_count DESC, id DESC)`:
  - **Rationale (Leftmost Prefix)**: Serves **Q2** when filtering by `is_archived = 0` + `primary_language` + `stack_category` and sorting by `stargazer_count DESC`.
  - **Column Order**: Equality predicates first (`is_archived`, `primary_language`, `stack_category`), then range/sort column (`stargazer_count DESC`, tie-breaker `id DESC`) so InnoDB avoids `filesort` for language + stack + star-sorted pages.
- `KEY idx_repositories_stars_only (is_archived, stargazer_count DESC, id DESC)`:
  - **Rationale**: When users browse "All Languages" and "All Stacks" sorted by stars (**Q2** without language/stack equality predicates), `idx_repositories_discovery_stars` cannot avoid a scan/filesort because `primary_language` and `stack_category` are skipped. This narrow 3-column index eliminates `filesort` on the default discovery landing view.
- `KEY idx_repositories_health (is_archived, health_score DESC, stargazer_count DESC)`:
  - **Rationale**: Supports sorting repositories by Community Health Score.
- `KEY idx_repositories_stale (last_enriched_at)`:
  - **Rationale**: Serves **Q4** batch staleness checks without scanning the table.
- *Avoided*: No redundant single-column index on `is_archived` (low cardinality) or `primary_language` (covered by leftmost prefix `(is_archived, primary_language, ...)` since queries always include `is_archived = 0`).

### 2.4 `repository_languages`
- `PRIMARY KEY (repository_id, language_name)` (natural composite PK, avoids surrogate PK overhead)
- `KEY idx_repo_langs_name (language_name, repository_id)` — Supports multi-language stack filtering (`WHERE language_name = ?`) joining back to `repositories` via covering index.

### 2.5 `issues`
- `PRIMARY KEY (id)`
- `UNIQUE KEY uk_issues_github_id (github_issue_id)` — Serves **Q7** and prevents duplicate GitHub issues.
- `UNIQUE KEY uk_issues_repo_number (repository_id, issue_number)` — Enforces natural uniqueness per repository and serves **Q6/Q7**.
- `KEY idx_issues_discovery (state, difficulty, is_beginner_friendly, is_assigned, has_linked_pr, github_created_at DESC, id DESC)`:
  - **Rationale**: Serves **Q5** (filtering open issues by difficulty, beginner flag, and unclaimed status, sorted newest-first without `filesort`).
- `KEY idx_issues_repo_state_created (repository_id, state, github_created_at DESC)`:
  - **Rationale**: Serves **Q6** (fetching open issues for a specific repository).
- *Avoided*: No standalone index on `state` or `difficulty` (low cardinality; already leftmost prefixes of `idx_issues_discovery`).

### 2.6 `issue_labels`
- `PRIMARY KEY (issue_id, label_name)` — Natural composite PK; eliminates duplicate labels per issue and enables fast `WHERE issue_id IN (...)` hydration.
- `KEY idx_issue_labels_name (label_name, issue_id)` — Serves label-filtered issue queries (`Q5` with `label_name IN (...)`).

### 2.7 `organizations` & `organization_repositories`
- `organizations`:
  - `PRIMARY KEY (id)`
  - `UNIQUE KEY uk_orgs_slug_year (slug, gsoc_year)` — Supports GSoC org discovery per program year (**Q8**) and prevents duplicates for the same year.
  - `KEY idx_orgs_year_name (gsoc_year, name)` — Serves **Q8** sorted list by year without `filesort`.
- `organization_repositories`:
  - `PRIMARY KEY (organization_id, repository_id)`
  - `KEY idx_org_repos_repo (repository_id)` — Reverse lookup from repository to GSoC organization badges.

### 2.8 `bookmarks`
- `PRIMARY KEY (id)`
- `UNIQUE KEY uk_bookmarks_user_issue (user_id, issue_id)` — Prevents duplicate issue bookmarks per user (`NULL` `issue_id` allowed for repo-only bookmarks in MySQL!).
- `UNIQUE KEY uk_bookmarks_user_repo (user_id, target_type, repository_id)` — Wait: if a user bookmarks *multiple issues* from the same repository, `(user_id, target_type, repository_id)` would collide if `repository_id` were set on issue bookmarks! **Critical check**: For `target_type = 'ISSUE'`, `repository_id` in `bookmarks` MUST be `NULL` (since the repo is reachable via `issues.repository_id`), OR we enforce separate nullable columns `(user_id, repository_id)` only when `target_type = 'REPOSITORY'` (e.g., keep `repository_id` NULL on issue bookmarks and `issue_id` NULL on repository bookmarks, plus a `CHECK` constraint!). That makes both `UNIQUE (user_id, issue_id)` and `UNIQUE (user_id, repository_id)` clean and collision-free in MySQL 8.x!
- `KEY idx_bookmarks_user_archived_saved (user_id, is_archived, saved_at DESC)` — Serves **Q9** (active/archived bookmarks sorted newest-first without `filesort`) and **Q10** (`user_id` + `issue_id`/`repository_id` covered by the unique indexes).

### 2.9 `user_preferences` / `user_preferred_languages` / `user_preferred_frameworks`
- `user_preferences`: `PRIMARY KEY (user_id)` (1:1 shared PK with `users.id`).
- `user_preferred_languages`: `PRIMARY KEY (user_id, language_name)`.
- `user_preferred_frameworks`: `PRIMARY KEY (user_id, framework_name)`.

---

## 3. Write & Storage Overhead Trade-offs

- `repositories` has 4 secondary indexes (2 unique + 3 discovery/staleness). Because repositories are synced periodically (orders of magnitude fewer writes than reads), read speedup (eliminating `filesort` on star-sorted & health-sorted pagination) outweighs minor insert/update cost.
- `issues` keeps only 2 unique + 2 secondary indexes; `difficulty` updates touch `idx_issues_discovery` in-place via InnoDB change buffering.
- Foreign key columns (`oauth_accounts.user_id`, `organization_repositories.repository_id`, `bookmarks.issue_id`, `bookmarks.repository_id`) either participate in a composite PK/unique index or have explicit indexes so parent deletes/updates never trigger full child table scans.

## 4. Verification Plan (Post-Flyway Initialization)

Once Phase 7 initializes MySQL 8.x (via Testcontainers and local MySQL):
1. Run `EXPLAIN` and `EXPLAIN ANALYZE` against representative queries for **Q2**, **Q5**, **Q8**, and **Q9** with seeded test rows.
2. Verify `type = ref` / `range`, `Using index` / `Using index condition`, and absence of `Using filesort` / `Using temporary` on primary discovery sorts (`stargazer_count DESC`, `github_created_at DESC`, `saved_at DESC`).
3. Record observed `EXPLAIN ANALYZE` plans in `docs/database/INDEXING_STRATEGY.md` as verification evidence.
