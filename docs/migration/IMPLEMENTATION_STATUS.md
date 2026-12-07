# Migration Implementation Status (`IssueScout → StackIntel`)

> Tracks incremental migration progress. Updated at the end of every implemented feature.

## Current Phase
- **Completed**:
  - Phase 1: Repository Audit (`TECH_STACK.md`, `CURRENT_ARCHITECTURE.md`, `EXISTING_API_INVENTORY.md`, `CURRENT_DATA_MODEL.md`)
  - Phase 2 & 4: Preservation & Complexity Assessments (`PRESERVATION_ASSESSMENT.md`, `COMPLEXITY_ASSESSMENT.md`)
  - Phase 3: Security & Performance Audits (`SECURITY_AUDIT.md`, `PERFORMANCE_AUDIT.md`)
  - Database Audit & Indexing: `MONGODB_AUDIT.md`, `INDEXING_STRATEGY.md`
  - Phase 5 & 6 + Pre-Implementation Finalization: `TARGET_ARCHITECTURE.md`, `TARGET_DATABASE_DESIGN.md`, `ERD.md`, `SECURITY_ARCHITECTURE.md`, `GITHUB_SYNC_DESIGN.md`, `DECISIONS.md` (ADR-001–ADR-011), `TARGET_API_SPECIFICATION.md`, `MIGRATION_PLAN.md`, `TEST_STRATEGY.md`
- **Next Gate**: Phase 7 Readiness Review approval before starting **Step 1: Backend Project Foundation** (`backend/`).

## Feature Checklist

| Step | Feature | Status | Notes |
|---|---|---|---|
| 1 | Backend project foundation (`backend/`, Maven, Java 21, Spring Boot 3.x) | Ready for Approval | Not started |
| 2 | MySQL 8.x & Flyway schema (`V1__init_schema.sql`) | Ready for Approval | Not started |
| 3 | Common exception handling, validation & response envelopes | Ready for Approval | Not started |
| 4 | User, OAuth2 GitHub authentication, AES-GCM encryption & preferences | Ready for Approval | Not started |
| 5 | GitHub integration adapter (`GitHubGateway`) & `sync_jobs` engine | Ready for Approval | Not started |
| 6 | Community health score calculator | Ready for Approval | Not started |
| 7 | Repository discovery & stack categorization | Ready for Approval | Not started |
| 8 | Issue discovery, detail & OWASP HTML sanitization | Ready for Approval | Not started |
| 9 | Explainable Easy/Medium/Hard difficulty classifier | Ready for Approval | Not started |
| 10 | Unified search, filtering, deterministic sorting & pagination | Ready for Approval | Not started |
| 11 | GSoC organizations discovery | Ready for Approval | Not started |
| 12 | Normalized bookmarks (repositories & issues) | Ready for Approval | Not started |
| 13 | Personalized recommendations | Ready for Approval | Not started |
| 14 | Frontend `/api/v1` integration & StackIntel views | Ready for Approval | Not started |
| 15 | End-to-end & MySQL `EXPLAIN ANALYZE` verification | Ready for Approval | Not started |
| 16 | Removal of legacy Next.js backend, NextAuth & MongoDB | Ready for Approval | Not started |
