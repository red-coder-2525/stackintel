# MySQL 8.x Indexing Strategy (`StackIntel`)

> **Database Migration Source of Truth** — Indexes are derived strictly from verified StackIntel SQL query patterns, separated into **Mandatory Indexes** and **Candidate Indexes** requiring `EXPLAIN ANALYZE` validation on realistic seeded data in Phase 7.

## 1. Query Pattern Inventory

| Query ID | Business Operation | Target Table(s) | WHERE / JOIN Predicates | ORDER BY / Pagination |
|---|---|---|---|---|
| **Q1** | Auth user lookup by GitHub provider ID | `oauth_accounts`, `users` | `provider = 'GITHUB' AND provider_user_id = ?` | Single row |
| **Q2** | Discover repositories (filter + star/health sort) | `repositories`, `repository_languages` | `is_archived = 0`, optional `primary_language = ?`, `stack_category = ?`, `stargazer_count >= ?` | `stargazer_count DESC, id DESC` (or `health_score DESC, id DESC`), offset (`LIMIT/OFFSET`) |
| **Q3** | Lookup repository by GitHub external ID or `full_name` | `repositories` | `github_repo_id = ?` or `full_name = ?` | Single row |
| **Q4** | Lookup repositories needing stale refresh | `repositories` | `enrichment_status = 'PENDING' OR last_enriched_at < ?` | `LIMIT N` |
| **Q5** | Discover open issues (filter + sort) | `issues`, `repositories`, `issue_labels` | `issues.state = 'OPEN'`, optional `difficulty = ?`, `is_beginner_friendly = 1`, `is_assigned = 0`, `has_linked_pr = 0`, `issue_labels.label_name IN (...)` | `github_created_at DESC, id DESC` (or `comment_count DESC, id DESC`, `reaction_count DESC, id DESC`) |
| **Q6** | Fetch issues belonging to a repository | `issues` | `repository_id = ? AND state = 'OPEN'` | `github_created_at DESC, id DESC` |
| **Q7** | Lookup issue by GitHub ID or `(repository_id, issue_number)` | `issues` | `github_issue_id = ?` or `(repository_id = ? AND issue_number = ?)` | Single row |
| **Q8** | Discover GSoC organizations by year / category | `organizations`, `organization_repositories` | `gsoc_year = ?` (optional `is_active = 1`, `category = ?`) | `name ASC, id ASC` |
| **Q9** | List user bookmarks (active or archived) | `bookmarks`, `issues`, `repositories` | `user_id = ? AND is_archived = ?` (optional `target_type = ?`) | `saved_at DESC, id DESC` |
| **Q10** | Annotate bookmark flags on a page of issues/repos | `bookmarks` | `user_id = ? AND issue_id IN (...)` or `user_id = ? AND repository_id IN (...)` | Point/IN lookup |
| **Q11** | Load user preferences & language/framework tags | `user_preferences`, `user_preferred_*` | `user_id = ?` | Single user |
| **Q12** | Poll due sync jobs & recover expired leases | `sync_jobs` | `status = 'PENDING' AND (next_retry_at IS NULL OR next_retry_at <= NOW())` or `status = 'RUNNING' AND locked_until < NOW()` | `next_retry_at ASC, id ASC` |

---

## 2. Mandatory vs. Candidate Indexes

InnoDB clusters every table by its `PRIMARY KEY` (`BIGINT UNSIGNED AUTO_INCREMENT` where surrogate PKs are used) and appends the PK implicitly to every secondary index.

### 2.1 `users` & `oauth_accounts`
- **Mandatory**:
  - `users`: `PRIMARY KEY (id)`, `KEY idx_users_login (login)`
  - `oauth_accounts`: `PRIMARY KEY (id)`, `UNIQUE KEY uk_oauth_provider_user (provider, provider_user_id)` (serves **Q1**), `UNIQUE KEY uk_oauth_user_provider (user_id, provider)` (enforces 1 link per provider & indexes `user_id` FK).

### 2.2 `repositories` & `repository_languages`
- **Mandatory**:
  - `PRIMARY KEY (id)`
  - `UNIQUE KEY uk_repositories_github_id (github_repo_id)` (serves **Q3**)
  - `UNIQUE KEY uk_repositories_full_name (full_name)` (serves **Q3**)
  - `KEY idx_repositories_stars_default (is_archived, stargazer_count DESC, id DESC)` — serves default star-sorted repository discovery (**Q2** with no language/stack filter) with deterministic `, id DESC` tie-breaking.
  - `KEY idx_repositories_stale (enrichment_status, last_enriched_at)` — serves **Q4** without full table scan.
  - `repository_languages`: `PRIMARY KEY (repository_id, language_name)` (natural composite PK).
- **Candidate (Validate with `EXPLAIN ANALYZE` in Phase 7)**:
  - `KEY idx_repositories_lang_stack_stars (is_archived, primary_language, stack_category, stargazer_count DESC, id DESC)` — avoids `filesort` when both `primary_language` and `stack_category` equality predicates are active; requires verifying selectivity vs write cost against dynamic JPA `Specification` queries.
  - `KEY idx_repositories_health (is_archived, health_score DESC, id DESC)` — avoids `filesort` when sorting by Community Health Score.
  - `repository_languages`: `KEY idx_repo_langs_name (language_name, repository_id)` — covering index for multi-language repo joins.
- *Excluded as Redundant*: Standalone indexes on `is_archived` (very low cardinality), `primary_language`, or `stack_category` alone.

### 2.3 `issues` & `issue_labels`
- **Mandatory**:
  - `PRIMARY KEY (id)`
  - `UNIQUE KEY uk_issues_github_id (github_issue_id)` (serves **Q7**)
  - `UNIQUE KEY uk_issues_repo_number (repository_id, issue_number)` (serves **Q6/Q7** and FK on `repository_id`)
  - `KEY idx_issues_open_created (state, github_created_at DESC, id DESC)` — serves default newest-first open issue discovery (**Q5** when `difficulty = ALL`) with deterministic `, id DESC` tie-breaker.
  - `KEY idx_issues_repo_state_created (repository_id, state, github_created_at DESC, id DESC)` — serves **Q6** (open issues for a single repository).
  - `issue_labels`: `PRIMARY KEY (issue_id, label_name)` (natural composite PK).
- **Candidate (Validate with `EXPLAIN ANALYZE` in Phase 7)**:
  - `KEY idx_issues_state_diff_created (state, difficulty, github_created_at DESC, id DESC)` — replaces the overly wide 7-column draft index; when `difficulty` is filtered explicitly (`EASY`/`MEDIUM`/`HARD`), leftmost prefix `(state, difficulty, github_created_at DESC, id DESC)` supports ordered pagination without `filesort` (whereas skipping a middle column in a 7-column index would force `filesort`).
  - `issue_labels`: `KEY idx_issue_labels_name (label_name, issue_id)` — covering index for `label_name IN (...)` issue filtering.
- *Excluded as Redundant*: Standalone indexes on `state` or `difficulty` (low cardinality; already leftmost prefixes).

### 2.4 `organizations` & `organization_repositories`
- **Mandatory**:
  - `organizations`: `PRIMARY KEY (id)`, `UNIQUE KEY uk_orgs_slug_year (slug, gsoc_year)`, `KEY idx_orgs_year_name (gsoc_year, name, id)` (serves **Q8**).
  - `organization_repositories`: `PRIMARY KEY (organization_id, repository_id)`, `KEY idx_org_repos_repo (repository_id)` (FK index for reverse repo -> GSoC org lookup & delete cascades).

### 2.5 `bookmarks`
- **Mandatory**:
  - `PRIMARY KEY (id)`
  - `UNIQUE KEY uk_bookmarks_user_repo (user_id, repository_id)` — prevents duplicate repo bookmarks; MySQL InnoDB permits multiple `(user_id, NULL)` rows for issue bookmarks.
  - `UNIQUE KEY uk_bookmarks_user_issue (user_id, issue_id)` — prevents duplicate issue bookmarks; permits multiple `(user_id, NULL)` rows for repo bookmarks.
  - `KEY idx_bookmarks_user_archived_saved (user_id, is_archived, saved_at DESC, id DESC)` — serves **Q9** (active/archived list sorted newest-first with deterministic `, id DESC`) and **Q10** (`user_id` prefix + unique indexes).
  - `KEY idx_bookmarks_repo (repository_id)` and `KEY idx_bookmarks_issue (issue_id)` — explicit FK indexes so parent cascades or reverse checks never trigger full scans on `bookmarks`.

### 2.6 `user_preferences` & `sync_jobs`
- **Mandatory**:
  - `user_preferences`: `PRIMARY KEY (user_id)`
  - `user_preferred_languages`: `PRIMARY KEY (user_id, language_name)`
  - `user_preferred_frameworks`: `PRIMARY KEY (user_id, framework_name)`
  - `sync_jobs`: `PRIMARY KEY (id)`, `UNIQUE KEY uk_sync_jobs_type_key (job_type, target_key)`, `KEY idx_sync_jobs_poll (status, next_retry_at, locked_until)` (serves **Q12** polling & expired-lease recovery).

---

## 3. Foreign Key Index Verification

Every FK column in the schema is indexed either as the leading column of a PK/unique index or via an explicit secondary index:
- `oauth_accounts.user_id` -> `uk_oauth_user_provider`
- `user_preferences.user_id`, `user_preferred_*.user_id`, `repository_languages.repository_id`, `issue_labels.issue_id`, `organization_repositories.organization_id` -> leading column of `PRIMARY KEY`
- `issues.repository_id` -> `uk_issues_repo_number` / `idx_issues_repo_state_created`
- `organization_repositories.repository_id` -> `idx_org_repos_repo`
- `bookmarks.user_id` -> `uk_bookmarks_user_repo` / `idx_bookmarks_user_archived_saved`
- `bookmarks.repository_id` -> `idx_bookmarks_repo`
- `bookmarks.issue_id` -> `idx_bookmarks_issue`

---

## 4. Verification Protocol (No Claims Without Measurement)

No query-plan speedup is claimed at the design stage. During Phase 7 (against MySQL 8.x in Testcontainers / local MySQL):
1. Seed representative multi-thousand-row datasets for `repositories`, `issues`, `issue_labels`, `organizations`, and `bookmarks`.
2. Execute `EXPLAIN` and `EXPLAIN ANALYZE` on **Q2**, **Q5**, **Q6**, **Q8**, **Q9**, and **Q12**.
3. Confirm whether candidate indexes (`idx_repositories_lang_stack_stars`, `idx_repositories_health`, `idx_issues_state_diff_created`) are actually chosen by the MySQL optimizer and drop any unused or counterproductive candidate index in an explicit Flyway migration.
