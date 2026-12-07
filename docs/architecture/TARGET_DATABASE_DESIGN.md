# Target Relational Database Design (`MySQL 8.x`)

> **Phase 5 & Database Migration Deliverable** — Translates IssueScout's 6 MongoDB collections into a normalized MySQL 8.x relational schema managed by Flyway, expanded for StackIntel's repository discovery, stack categorization, and GSoC organization requirements.

## 1. Entity-Relationship Diagram

```mermaid
erDiagram
    users ||--o{ oauth_accounts : "has"
    users ||--|| user_preferences : "has"
    user_preferences ||--o{ user_preferred_languages : "prefers"
    user_preferences ||--o{ user_preferred_frameworks : "prefers"
    users ||--o{ bookmarks : "saves"
    repositories ||--o{ repository_languages : "uses"
    repositories ||--o{ issues : "contains"
    issues ||--o{ issue_labels : "tagged_with"
    organizations ||--o{ organization_repositories : "maintains"
    repositories ||--o{ organization_repositories : "belongs_to"
    repositories ||--o{ bookmarks : "bookmarked_as_repo"
    issues ||--o{ bookmarks : "bookmarked_as_issue"

    users {
        bigint id PK
        bigint github_id UK
        varchar login
        varchar name
        varchar email
        varchar avatar_url
        datetime created_at
        datetime updated_at
    }

    oauth_accounts {
        bigint id PK
        bigint user_id FK
        varchar provider
        varchar provider_user_id
        text access_token_encrypted
        varchar scopes
        datetime created_at
        datetime updated_at
    }

    user_preferences {
        bigint user_id PK,FK
        boolean onboarding_completed
        json detected_languages
        json detected_topics
        datetime last_github_sync_at
        datetime updated_at
    }

    user_preferred_languages {
        bigint user_id PK,FK
        varchar language_name PK
        int sort_order
    }

    user_preferred_frameworks {
        bigint user_id PK,FK
        varchar framework_name PK
        int sort_order
    }

    repositories {
        bigint id PK
        varchar github_repo_id UK
        varchar full_name UK
        varchar owner_login
        varchar name
        text description
        varchar html_url
        varchar primary_language
        varchar stack_category
        int stargazer_count
        int fork_count
        int open_issues_count
        boolean is_archived
        int health_score
        boolean has_contributing
        boolean has_license
        boolean has_code_of_conduct
        boolean recent_activity
        varchar response_time_label
        varchar community_size
        datetime last_enriched_at
        datetime created_at
        datetime updated_at
    }

    repository_languages {
        bigint repository_id PK,FK
        varchar language_name PK
        bigint byte_count
    }

    issues {
        bigint id PK
        varchar github_issue_id UK
        bigint repository_id FK
        int issue_number
        varchar title
        mediumtext body_markdown
        mediumtext body_html_sanitized
        varchar html_url
        varchar state
        varchar author_login
        varchar author_avatar_url
        int comment_count
        int reaction_count
        boolean is_assigned
        boolean has_linked_pr
        boolean is_beginner_friendly
        varchar difficulty
        varchar difficulty_reason
        decimal difficulty_confidence
        datetime difficulty_evaluated_at
        datetime github_created_at
        datetime github_updated_at
        datetime last_synced_at
    }

    issue_labels {
        bigint issue_id PK,FK
        varchar label_name PK
        varchar color_hex
    }

    organizations {
        bigint id PK
        varchar slug
        varchar name
        int gsoc_year
        varchar category
        text description
        varchar website_url
        varchar github_org_url
        boolean is_active
        datetime created_at
        datetime updated_at
    }

    organization_repositories {
        bigint organization_id PK,FK
        bigint repository_id PK,FK
    }

    bookmarks {
        bigint id PK
        bigint user_id FK
        varchar target_type
        bigint repository_id FK
        bigint issue_id FK
        boolean is_archived
        datetime saved_at
        datetime archived_at
    }
```

---

## 2. Table Definitions (`Flyway V1__init_schema.sql`)

All tables use `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci` and UTC `DATETIME(6)`.

### 2.1 `users`
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `github_id` `BIGINT UNSIGNED NOT NULL` (UNIQUE `uk_users_github_id`)
- `login` `VARCHAR(100) NOT NULL` (`idx_users_login`)
- `name` `VARCHAR(255) NOT NULL DEFAULT ''`
- `email` `VARCHAR(255) NOT NULL DEFAULT ''`
- `avatar_url` `VARCHAR(512) NOT NULL DEFAULT ''`
- `created_at`, `updated_at` `DATETIME(6) NOT NULL`
- **Deletion**: Soft/explicit account deletion cascades to `oauth_accounts`, `user_preferences`, and `bookmarks`.

### 2.2 `oauth_accounts`
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `user_id` `BIGINT UNSIGNED NOT NULL` (FK -> `users.id` `ON DELETE CASCADE`)
- `provider` `VARCHAR(32) NOT NULL` (`'GITHUB'`)
- `provider_user_id` `VARCHAR(64) NOT NULL`
- `access_token_encrypted` `TEXT NULL` (AES-256-GCM ciphertext; cleared/nulled on sign-out revocation)
- `scopes` `VARCHAR(255) NOT NULL DEFAULT ''`
- `created_at`, `updated_at` `DATETIME(6) NOT NULL`
- **Constraints**: `UNIQUE (provider, provider_user_id)`, `UNIQUE (user_id, provider)`.

### 2.3 `user_preferences`, `user_preferred_languages`, `user_preferred_frameworks`
- `user_preferences`:
  - `user_id` `BIGINT UNSIGNED NOT NULL` (PK, FK -> `users.id` `ON DELETE CASCADE`)
  - `onboarding_completed` `TINYINT(1) NOT NULL DEFAULT 0`
  - `detected_languages` `JSON NULL` (display/suggestion cache from GitHub profile scan)
  - `detected_topics` `JSON NULL` (display/suggestion cache from starred repos)
  - `last_github_sync_at` `DATETIME(6) NULL`
  - `updated_at` `DATETIME(6) NOT NULL`
- `user_preferred_languages`:
  - `(user_id, language_name)` composite PK, FK -> `user_preferences.user_id` `ON DELETE CASCADE`, `sort_order INT NOT NULL DEFAULT 0`.
- `user_preferred_frameworks`:
  - `(user_id, framework_name)` composite PK, FK -> `user_preferences.user_id` `ON DELETE CASCADE`, `sort_order INT NOT NULL DEFAULT 0`.
- **Modelling Choice**: Preferred languages/frameworks are normalized into join tables for clean validation, ordering, and future SQL matching without `JSON_TABLE`; `detected_*` remain JSON arrays because they are purely read-only profile suggestions.

### 2.4 `repositories`
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `github_repo_id` `VARCHAR(128) NOT NULL` (UNIQUE `uk_repositories_github_id` — GitHub GraphQL node ID or immutable repo ID)
- `full_name` `VARCHAR(255) NOT NULL` (UNIQUE `uk_repositories_full_name`, `owner/name`)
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
- `health_score` `TINYINT UNSIGNED NULL` (`NULL` = not yet evaluated; distinguishes unevaluated from real `0`)
- `has_contributing` `TINYINT(1) NOT NULL DEFAULT 0`
- `has_license` `TINYINT(1) NOT NULL DEFAULT 0`
- `has_code_of_conduct` `TINYINT(1) NOT NULL DEFAULT 0`
- `recent_activity` `TINYINT(1) NOT NULL DEFAULT 0`
- `response_time_label` `VARCHAR(32) NOT NULL DEFAULT 'unknown'`
- `community_size` `ENUM('SMALL', 'MEDIUM', 'LARGE', 'UNKNOWN') NOT NULL DEFAULT 'UNKNOWN'`
- `last_enriched_at` `DATETIME(6) NULL`
- `created_at`, `updated_at` `DATETIME(6) NOT NULL`

### 2.5 `repository_languages`
- `repository_id` `BIGINT UNSIGNED NOT NULL` (FK -> `repositories.id` `ON DELETE CASCADE`)
- `language_name` `VARCHAR(64) NOT NULL`
- `byte_count` `BIGINT UNSIGNED NOT NULL DEFAULT 0`
- **PK**: `(repository_id, language_name)`

### 2.6 `issues`
- `id` `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` (PK)
- `github_issue_id` `VARCHAR(128) NOT NULL` (UNIQUE `uk_issues_github_id`)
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
- `difficulty_reason` `VARCHAR(500) NOT NULL DEFAULT ''`
- `difficulty_confidence` `DECIMAL(3,2) NOT NULL DEFAULT 0.00`
- `difficulty_evaluated_at` `DATETIME(6) NULL`
- `github_created_at`, `github_updated_at`, `last_synced_at` `DATETIME(6) NOT NULL`
- **Unique**: `(repository_id, issue_number)`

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
  - **Unique**: `(slug, gsoc_year)`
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
- **Integrity Constraints**:
  - `CHECK ((target_type = 'REPOSITORY' AND repository_id IS NOT NULL AND issue_id IS NULL) OR (target_type = 'ISSUE' AND issue_id IS NOT NULL AND repository_id IS NULL))`
  - `UNIQUE (user_id, repository_id)` (MySQL allows multiple NULLs in unique index, so issue bookmarks don't collide)
  - `UNIQUE (user_id, issue_id)`

---

## 3. MongoDB → MySQL Data Migration & Preservation Plan

| Source Collection | Target Table(s) | Transformation / Mapping | Disposable? |
|---|---|---|---|
| `users` | `users`, `oauth_accounts`, `user_preferences`, `user_preferred_languages`, `user_preferred_frameworks` | Parse `githubId` -> `BIGINT`; map `languages`/`topics` -> `detected_*` JSON; map `preferredLanguages`/`preferredFrameworks` -> normalized rows; create `oauth_accounts` stub (`provider='GITHUB'`) | **Preserve if prod data exists** |
| `indexedrepos` | `repositories` | Map `fullName` -> `full_name`, `healthDetails.*` -> typed health columns, `lastEnrichedAt` -> `last_enriched_at`; backfill `github_repo_id` via GitHub sync | **Optional preserve** |
| `cachedissues` | `issues` (partial) | Can be skipped (24h TTL cache re-hydrates on demand) or used to seed `difficulty`/`difficulty_reason` if matching issues exist | **Disposable (24h TTL)** |
| `bookmarks` | `repositories`, `issues`, `issue_labels`, `bookmarks` | Extract `issueData.repository` -> upsert `repositories`, extract `issueData` -> upsert `issues` + `issue_labels`, insert `bookmarks(target_type='ISSUE', user_id, issue_id, is_archived, saved_at, archived_at)` | **Preserve if prod data exists** |
| `searchlogs` | *(None)* | Replaced by structured logs | **Disposable** |
| `surveyvotes` | *(None)* | Removed feature | **Disposable** |

### Migration Execution & Validation Protocol
1. In the current workspace, no MongoDB instance or `.env.local` exists (fresh development baseline). We initialize MySQL cleanly via Flyway (`V1__init_schema.sql`, `V2__seed_gsoc_organizations.sql`).
2. When migrating an existing Atlas database: export collections (`mongoexport`), run a one-shot idempotent Java/Python migration CLI in dry-run + execute mode, verify row counts (`users`, `bookmarks`, active vs archived counts), verify zero orphan FKs, and **never** drop MongoDB collections without explicit user sign-off.
