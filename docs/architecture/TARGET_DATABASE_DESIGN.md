# Target Relational Database Design (`MySQL 8.x`)

> **Phase 5 & Database Migration Source of Truth** — Normalized MySQL 8.x relational schema managed by Flyway (`hibernate.ddl-auto=validate`). Visual ER diagram is maintained in [ERD.md](file:///Users/pratik/Desktop/issuescout.dev/docs/architecture/ERD.md).

## 1. Schema Overview (13 InnoDB Tables)

All tables use `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci` and UTC `DATETIME(6)`.

| Domain | Tables |
|---|---|
| **Identity & Preferences** | `users`, `oauth_accounts`, `user_preferences`, `user_preferred_languages`, `user_preferred_frameworks` |
| **Discovery & Enrichment** | `repositories`, `repository_languages`, `issues`, `issue_labels` |
| **GSoC Organizations** | `organizations`, `organization_repositories` |
| **User Actions** | `bookmarks` |
| **Background Sync** | `sync_jobs` |

---

## 2. Table Definitions (`Flyway V1__init_schema.sql`)

### 2.1 `users` (Internal Identity)
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `login` `VARCHAR(100) NOT NULL` (`idx_users_login`)
- `name` `VARCHAR(255) NOT NULL DEFAULT ''`
- `email` `VARCHAR(255) NOT NULL DEFAULT ''`
- `avatar_url` `VARCHAR(512) NOT NULL DEFAULT ''`
- `created_at`, `updated_at` `DATETIME(6) NOT NULL`
- **Design Note (Decision 1)**: External GitHub numeric ID is **not** duplicated on `users`; `oauth_accounts` owns `(provider, provider_user_id)` as the single source of truth.
- **Deletion**: Account deletion cascades to `oauth_accounts`, `user_preferences`, and `bookmarks`.

### 2.2 `oauth_accounts` (External Provider Binding & Encrypted Tokens)
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `user_id` `BIGINT UNSIGNED NOT NULL` (FK -> `users.id` `ON DELETE CASCADE`)
- `provider` `VARCHAR(32) NOT NULL` (`'GITHUB'`)
- `provider_user_id` `VARCHAR(64) NOT NULL` (GitHub immutable numeric user ID string)
- `access_token_encrypted` `TEXT NULL` (`v{keyVersion}:{base64(iv || ciphertext || tag)}` AES-256-GCM; `NULL` after sign-out revocation)
- `token_key_version` `SMALLINT UNSIGNED NOT NULL DEFAULT 1`
- `scopes` `VARCHAR(255) NOT NULL DEFAULT ''`
- `created_at`, `updated_at` `DATETIME(6) NOT NULL`
- **Constraints**:
  - `UNIQUE KEY uk_oauth_provider_user (provider, provider_user_id)`
  - `UNIQUE KEY uk_oauth_user_provider (user_id, provider)`

### 2.3 `user_preferences`, `user_preferred_languages`, `user_preferred_frameworks`
- `user_preferences`:
  - `user_id` `BIGINT UNSIGNED NOT NULL` (PK, FK -> `users.id` `ON DELETE CASCADE`)
  - `onboarding_completed` `TINYINT(1) NOT NULL DEFAULT 0`
  - `detected_languages` `JSON NULL` (display suggestions from GitHub scan)
  - `detected_topics` `JSON NULL` (display suggestions from starred repos)
  - `last_github_sync_at` `DATETIME(6) NULL` (enforces 5-minute manual re-scan cooldown)
  - `updated_at` `DATETIME(6) NOT NULL`
- `user_preferred_languages`:
  - `(user_id, language_name)` composite PK, FK -> `user_preferences.user_id` `ON DELETE CASCADE`, `sort_order INT NOT NULL DEFAULT 0`.
- `user_preferred_frameworks`:
  - `(user_id, framework_name)` composite PK, FK -> `user_preferences.user_id` `ON DELETE CASCADE`, `sort_order INT NOT NULL DEFAULT 0`.

### 2.4 `repositories`
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `github_repo_id` `VARCHAR(128) NOT NULL` (`UNIQUE uk_repositories_github_id`)
- `full_name` `VARCHAR(255) NOT NULL` (`UNIQUE uk_repositories_full_name`, `owner/name`)
- `owner_login` `VARCHAR(100) NOT NULL`
- `name` `VARCHAR(150) NOT NULL`
- `description` `TEXT NULL`
- `html_url` `VARCHAR(512) NOT NULL`
- `primary_language` `VARCHAR(64) NOT NULL DEFAULT ''`
- `stack_category` `ENUM('FRONTEND', 'BACKEND', 'FULLSTACK', 'OTHER') NOT NULL DEFAULT 'OTHER'`
- `stargazer_count` `INT UNSIGNED NOT NULL DEFAULT 0`
- `fork_count` `INT UNSIGNED NOT NULL DEFAULT 0`
- `open_issues_count` `INT UNSIGNED NOT NULL DEFAULT 0`
- `is_archived` `TINYINT(1) NOT NULL DEFAULT 0`
- `health_score` `TINYINT UNSIGNED NULL` (`NULL` = not yet evaluated; `0..100` = valid evaluated score)
- `enrichment_status` `ENUM('PENDING', 'COMPLETE', 'PARTIAL', 'FAILED') NOT NULL DEFAULT 'PENDING'`
- `has_contributing` `TINYINT(1) NOT NULL DEFAULT 0`
- `has_license` `TINYINT(1) NOT NULL DEFAULT 0`
- `has_code_of_conduct` `TINYINT(1) NOT NULL DEFAULT 0`
- `recent_activity` `TINYINT(1) NOT NULL DEFAULT 0`
- `response_time_label` `VARCHAR(32) NOT NULL DEFAULT 'unknown'`
- `community_size` `ENUM('SMALL', 'MEDIUM', 'LARGE', 'UNKNOWN') NOT NULL DEFAULT 'UNKNOWN'`
- `last_enriched_at` `DATETIME(6) NULL` (48h stale threshold)
- `last_sync_attempt_at` `DATETIME(6) NULL`
- `last_sync_error` `VARCHAR(500) NULL`
- `created_at`, `updated_at` `DATETIME(6) NOT NULL`

### 2.5 `repository_languages`
- `repository_id` `BIGINT UNSIGNED NOT NULL` (FK -> `repositories.id` `ON DELETE CASCADE`)
- `language_name` `VARCHAR(64) NOT NULL`
- `byte_count` `BIGINT UNSIGNED NOT NULL DEFAULT 0`
- **PK**: `(repository_id, language_name)`

### 2.6 `issues`
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `github_issue_id` `VARCHAR(128) NOT NULL` (`UNIQUE uk_issues_github_id`)
- `repository_id` `BIGINT UNSIGNED NOT NULL` (FK -> `repositories.id` `ON DELETE CASCADE`)
- `issue_number` `INT UNSIGNED NOT NULL`
- `title` `VARCHAR(500) NOT NULL`
- `body_markdown` `MEDIUMTEXT NULL`
- `body_html_sanitized` `MEDIUMTEXT NULL`
- `html_url` `VARCHAR(512) NOT NULL`
- `state` `ENUM('OPEN', 'CLOSED') NOT NULL DEFAULT 'OPEN'`
- `author_login` `VARCHAR(100) NOT NULL DEFAULT ''`
- `author_avatar_url` `VARCHAR(512) NOT NULL DEFAULT ''`
- `comment_count` `INT UNSIGNED NOT NULL DEFAULT 0`
- `reaction_count` `INT UNSIGNED NOT NULL DEFAULT 0`
- `is_assigned` `TINYINT(1) NOT NULL DEFAULT 0`
- `has_linked_pr` `TINYINT(1) NOT NULL DEFAULT 0`
- `is_beginner_friendly` `TINYINT(1) NOT NULL DEFAULT 0`
- `difficulty` `ENUM('EASY', 'MEDIUM', 'HARD', 'UNKNOWN') NOT NULL DEFAULT 'UNKNOWN'`
- `difficulty_status` `ENUM('PENDING', 'COMPLETE', 'FAILED') NOT NULL DEFAULT 'PENDING'`
- `difficulty_reason` `VARCHAR(500) NOT NULL DEFAULT ''`
- `difficulty_confidence` `DECIMAL(3,2) NOT NULL DEFAULT 0.00`
- `difficulty_evaluated_at` `DATETIME(6) NULL`
- `github_created_at`, `github_updated_at`, `last_synced_at` `DATETIME(6) NOT NULL`
- **Unique**: `uk_issues_repo_number (repository_id, issue_number)`

### 2.7 `issue_labels`
- `issue_id` `BIGINT UNSIGNED NOT NULL` (FK -> `issues.id` `ON DELETE CASCADE`)
- `label_name` `VARCHAR(100) NOT NULL`
- `color_hex` `CHAR(6) NOT NULL DEFAULT '6b7280'`
- **PK**: `(issue_id, label_name)`

### 2.8 `organizations` & `organization_repositories`
- `organizations`:
  - `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
  - `slug` `VARCHAR(120) NOT NULL`
  - `name` `VARCHAR(200) NOT NULL`
  - `gsoc_year` `SMALLINT UNSIGNED NOT NULL`
  - `category` `VARCHAR(100) NOT NULL DEFAULT ''`
  - `description` `TEXT NULL`
  - `website_url` `VARCHAR(512) NOT NULL DEFAULT ''`
  - `github_org_url` `VARCHAR(512) NOT NULL DEFAULT ''`
  - `is_active` `TINYINT(1) NOT NULL DEFAULT 1`
  - `created_at`, `updated_at` `DATETIME(6) NOT NULL`
  - **Unique**: `uk_orgs_slug_year (slug, gsoc_year)`
- `organization_repositories`:
  - `(organization_id, repository_id)` composite PK, FKs with `ON DELETE CASCADE`.

### 2.9 `bookmarks`
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `user_id` `BIGINT UNSIGNED NOT NULL` (FK -> `users.id` `ON DELETE CASCADE`)
- `target_type` `ENUM('REPOSITORY', 'ISSUE') NOT NULL`
- `repository_id` `BIGINT UNSIGNED NULL` (FK -> `repositories.id` `ON DELETE CASCADE`)
- `issue_id` `BIGINT UNSIGNED NULL` (FK -> `issues.id` `ON DELETE CASCADE`)
- `is_archived` `TINYINT(1) NOT NULL DEFAULT 0`
- `saved_at` `DATETIME(6) NOT NULL`
- `archived_at` `DATETIME(6) NULL`
- **Integrity Constraints (Decision 2)**:
  - `CONSTRAINT chk_bookmarks_target CHECK ((target_type = 'REPOSITORY' AND repository_id IS NOT NULL AND issue_id IS NULL) OR (target_type = 'ISSUE' AND issue_id IS NOT NULL AND repository_id IS NULL))`
  - `UNIQUE KEY uk_bookmarks_user_repo (user_id, repository_id)` (MySQL InnoDB permits multiple `(user_id, NULL)` rows so issue bookmarks never collide)
  - `UNIQUE KEY uk_bookmarks_user_issue (user_id, issue_id)`
- **Deletion Policy**: Routine GitHub sync updates `issues.state = 'CLOSED'` and `repositories.is_archived = 1` rather than hard-deleting records, so user bookmarks remain intact unless explicitly removed by the user or an administrative cleanup cascade.

### 2.10 `sync_jobs`
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `job_type` `ENUM('REPO_DISCOVERY', 'ISSUE_SYNC', 'REPO_ENRICH', 'USER_PROFILE', 'GSOC_SYNC') NOT NULL`
- `target_key` `VARCHAR(255) NOT NULL`
- `status` `ENUM('PENDING', 'RUNNING', 'SUCCEEDED', 'FAILED') NOT NULL DEFAULT 'PENDING'`
- `locked_until` `DATETIME(6) NULL`
- `attempt_count` `INT UNSIGNED NOT NULL DEFAULT 0`
- `next_retry_at` `DATETIME(6) NULL`
- `last_error` `VARCHAR(500) NULL`
- `started_at`, `finished_at` `DATETIME(6) NULL`
- `created_at`, `updated_at` `DATETIME(6) NOT NULL`
- **Unique**: `uk_sync_jobs_type_key (job_type, target_key)`

---

## 3. MongoDB → MySQL Data Migration & Preservation Plan

| Source Collection | Target Table(s) | Transformation / Mapping | Disposable? |
|---|---|---|---|
| `users` | `users`, `oauth_accounts`, `user_preferences`, `user_preferred_languages`, `user_preferred_frameworks` | Create `users` row (`login`, `name`, `email`, `avatar_url`); create `oauth_accounts` (`provider='GITHUB'`, `provider_user_id=githubId`, `access_token_encrypted=NULL`); map `languages`/`topics` -> `detected_*` JSON; map `preferredLanguages`/`preferredFrameworks` -> normalized rows | **Preserve if prod data exists** |
| `indexedrepos` | `repositories` | Map `fullName` -> `full_name`, `healthScore` + `healthDetails.*` -> typed columns, `enrichment_status='COMPLETE'`, `lastEnrichedAt` -> `last_enriched_at`; backfill `github_repo_id` via `GSOC/REPO_ENRICH` sync | **Optional preserve** |
| `cachedissues` | `issues` (partial) | Skip (24h TTL cache re-hydrates on demand) or seed `difficulty*` columns if matching issues are imported | **Disposable (24h TTL)** |
| `bookmarks` | `repositories`, `issues`, `issue_labels`, `bookmarks` | Resolve `userId` via `oauth_accounts(provider='GITHUB', provider_user_id=userId)`; upsert `repositories` and `issues` from `issueData`; insert `bookmarks(target_type='ISSUE', user_id, issue_id, is_archived, saved_at, archived_at)` | **Preserve if prod data exists** |
| `searchlogs` | *(None)* | Replaced by structured application logs | **Disposable** |
| `surveyvotes` | *(None)* | Removed feature | **Disposable** |

### Clean Initialization Rule
In this workspace, no MongoDB instance or `.env.local` exists (fresh development baseline). MySQL will be initialized cleanly via Flyway (`V1__init_schema.sql`, `V2__seed_gsoc_organizations.sql`). Any existing production MongoDB collections must never be dropped without explicit user approval and verified row-count/FK checks.
