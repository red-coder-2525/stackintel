# Entity-Relationship Diagram (`StackIntel MySQL 8.x`)

> **Source-of-Truth Visual Schema** — Reflects finalized Decisions 1–6 (canonical `oauth_accounts` identity, normalized `bookmarks`, `sync_jobs` lease table, and explicit freshness/completeness states).

```mermaid
erDiagram
    users ||--o{ oauth_accounts : "linked_to"
    users ||--|| user_preferences : "configures"
    user_preferences ||--o{ user_preferred_languages : "prefers"
    user_preferences ||--o{ user_preferred_frameworks : "prefers"
    users ||--o{ bookmarks : "owns"

    repositories ||--o{ repository_languages : "uses"
    repositories ||--o{ issues : "contains"
    issues ||--o{ issue_labels : "tagged_with"

    organizations ||--o{ organization_repositories : "maintains"
    repositories ||--o{ organization_repositories : "belongs_to"

    repositories ||--o{ bookmarks : "repo_bookmark"
    issues ||--o{ bookmarks : "issue_bookmark"

    users {
        bigint id PK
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
        smallint token_key_version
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
        enum stack_category
        int stargazer_count
        int fork_count
        int open_issues_count
        boolean is_archived
        tinyint health_score
        enum enrichment_status
        boolean has_contributing
        boolean has_license
        boolean has_code_of_conduct
        boolean recent_activity
        varchar response_time_label
        enum community_size
        datetime last_enriched_at
        datetime last_sync_attempt_at
        varchar last_sync_error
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
        enum state
        varchar author_login
        varchar author_avatar_url
        int comment_count
        int reaction_count
        boolean is_assigned
        boolean has_linked_pr
        boolean is_beginner_friendly
        enum difficulty
        enum difficulty_status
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
        char color_hex
    }

    organizations {
        bigint id PK
        varchar slug
        varchar name
        smallint gsoc_year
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
        enum target_type
        bigint repository_id FK
        bigint issue_id FK
        boolean is_archived
        datetime saved_at
        datetime archived_at
    }

    sync_jobs {
        bigint id PK
        enum job_type
        varchar target_key
        enum status
        datetime locked_until
        int attempt_count
        datetime next_retry_at
        varchar last_error
        datetime started_at
        datetime finished_at
        datetime created_at
        datetime updated_at
    }
```
