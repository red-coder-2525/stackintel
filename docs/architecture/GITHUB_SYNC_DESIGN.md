# GitHub Synchronization Design (`StackIntel`)

> **Pre-Implementation Finalization Deliverable** — Defines how StackIntel synchronizes repositories, issues, health scores, GSoC org links, and user profiles with GitHub while keeping ordinary read requests completely independent of external API calls.

## 1. Core Architectural Rule: Read / Sync Isolation

1. **Ordinary Read Requests Never Call GitHub**:
   - `GET /api/v1/repositories`, `GET /api/v1/repositories/{owner}/{repo}`, `GET /api/v1/issues`, `GET /api/v1/issues/{owner}/{repo}/{number}`, `GET /api/v1/organizations`, `GET /api/v1/recommendations`, `GET /api/v1/bookmarks`, and `GET /api/v1/stats` read **only from MySQL**.
   - If a requested repository or issue has not been enriched yet or is stale (`> 48h` / `> 24h`), the endpoint returns the persisted MySQL record immediately along with freshness metadata (`enrichmentStatus`, `isStale`, `lastEnrichedAt`) and **enqueues** an asynchronous sync job (subject to cooldowns) without blocking the HTTP response.
2. **Who Calls GitHub**:
   - Background `GitHubSyncScheduler` + `GitHubSyncWorker` (bounded `ThreadPoolTaskExecutor`), using `sync_jobs` in MySQL.
   - Explicit user-triggered profile scan (`POST /api/v1/users/me/github-sync`, subject to 5-minute cooldown per user) using the user's decrypted OAuth token.

---

## 2. Synchronization Lifecycle & State Machine (`sync_jobs`)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Enqueue (new or cooldown elapsed)
    PENDING --> RUNNING : Claim lease (locked_until = now + 5m)
    RUNNING --> SUCCEEDED : GitHub sync + MySQL commit
    RUNNING --> FAILED : Permanent error (401/404/422) or max attempts
    RUNNING --> PENDING : Transient error (retry with backoff) OR lease expired on restart
    FAILED --> PENDING : Cooldown elapsed (manual/scheduled re-queue)
    SUCCEEDED --> PENDING : Stale threshold reached (24h/48h)
```

### `sync_jobs` Table Contract
- `id` (`BIGINT UNSIGNED` PK)
- `job_type` (`ENUM('REPO_DISCOVERY', 'ISSUE_SYNC', 'REPO_ENRICH', 'USER_PROFILE', 'GSOC_SYNC')`)
- `target_key` (`VARCHAR(255)` — e.g., `lang:Java|stack:BACKEND`, `repo:spring-projects/spring-boot`, `user:42`)
- `status` (`ENUM('PENDING', 'RUNNING', 'SUCCEEDED', 'FAILED')`)
- `locked_until` (`DATETIME(6) NULL`)
- `attempt_count` (`INT UNSIGNED NOT NULL DEFAULT 0`)
- `next_retry_at` (`DATETIME(6) NULL`)
- `last_error` (`VARCHAR(500) NULL`)
- `started_at`, `finished_at`, `created_at`, `updated_at` (`DATETIME(6)`)
- **Deduplication Invariant**: `UNIQUE KEY uk_sync_jobs_type_key (job_type, target_key)` guarantees at most one job record per logical target. Enqueueing uses `INSERT ... ON DUPLICATE KEY UPDATE` only if the existing job is `SUCCEEDED` or `FAILED` and its cooldown has elapsed (never resetting an active `PENDING` or `RUNNING` job).

---

## 3. Cooldowns, Concurrency & Rate-Limit Governance

| Resource / Job Type | Staleness / Refresh Window | Minimum Cooldown Between Syncs | Token Used |
|---|---|---|---|
| `REPO_ENRICH` (health + repo metadata) | `48 hours` (`repositories.last_enriched_at`) | `1 hour` (even on explicit retry) | Server `GITHUB_APP_TOKEN` |
| `ISSUE_SYNC` (open issues per repo/query) | `24 hours` (`issues.last_synced_at`) | `15 minutes` | Server `GITHUB_APP_TOKEN` |
| `REPO_DISCOVERY` (curated language/stack seeds) | `24 hours` | `1 hour` | Server `GITHUB_APP_TOKEN` |
| `GSOC_SYNC` (GSoC org repo metadata) | `7 days` | `6 hours` | Server `GITHUB_APP_TOKEN` |
| `USER_PROFILE` (`POST /api/v1/users/me/github-sync`) | On demand | `5 minutes` (`user_preferences.last_github_sync_at`) | User's decrypted OAuth token |

### Concurrency & Resilience Controls
- **No Redis / Kafka / RabbitMQ**: Coordination relies strictly on MySQL atomic conditional `UPDATE` (`WHERE id = ? AND status = 'PENDING' AND (next_retry_at IS NULL OR next_retry_at <= NOW()) AND (locked_until IS NULL OR locked_until < NOW())`).
- **Bounded Executor**: `ThreadPoolTaskExecutor` configured with `corePoolSize = 2`, `maxPoolSize = 4`, `queueCapacity = 50`. Scheduler polls at fixed delay (e.g. `30s`) and claims at most `batchSize = 5` due jobs per tick.
- **HTTP Client Timeouts**: Spring `RestClient` with `5s` connect timeout, `15s` read timeout.
- **Rate-Limit Handling**:
  - `GitHubRateLimitTracker` inspects `X-RateLimit-Remaining` and `X-RateLimit-Reset` (and GraphQL `rateLimit { remaining resetAt }`).
  - If remaining quota `< 50` (for app token) or GitHub responds `403`/`429` with rate-limit headers, `GitHubGateway` throws `GitHubRateLimitException(resetAt)`.
  - Worker sets `status = 'PENDING'`, `next_retry_at = resetAt`, `locked_until = NULL` — **does not increment failure burn or busy-retry**.
- **Retry & Exponential Backoff**:
  - Transient errors (`502`, `503`, `504`, socket timeout): retry with exponential backoff + jitter (`30s`, `2m`, `10m`), max `3` attempts; after 3 failures transition to `FAILED` with `last_error`.
  - Non-retryable errors (`401`, `403` bad credentials, `404` repo deleted/private, `422`): transition immediately to `FAILED` (`attempt_count` capped), mark repo/issue metadata appropriately without retrying.

---

## 4. Restart Recovery & Data Integrity Rules

1. **Crash / Restart Recovery**:
   - On `ApplicationReadyEvent` (and during each scheduler sweep), run:
     ```sql
     UPDATE sync_jobs
     SET status = CASE WHEN attempt_count < 3 THEN 'PENDING' ELSE 'FAILED' END,
         locked_until = NULL,
         last_error = COALESCE(last_error, 'Lease expired after restart')
     WHERE status = 'RUNNING' AND locked_until < NOW();
     ```
   - Ensures interrupted jobs never stay permanently wedged in `RUNNING`.
2. **Never Clobber Valid Data on Sync Failure**:
   - If `REPO_ENRICH` fails on a previously enriched repository (`enrichment_status = 'COMPLETE'` and `health_score IS NOT NULL`), the worker updates **only** `last_sync_attempt_at` and `last_sync_error`, preserving the valid `health_score`, `stargazer_count`, and health flags.
   - If the repository was never enriched (`health_score IS NULL`), `health_score` stays `NULL` and `enrichment_status` transitions to `FAILED` — never storing `0` for a failed call (`SEC-02`).
3. **Deleted/Closed Upstream Resources**:
   - When an issue closes on GitHub, sync sets `issues.state = 'CLOSED'` (never hard-deletes rows referenced by `bookmarks`).
   - When a repository is archived on GitHub, sync sets `repositories.is_archived = 1`.
