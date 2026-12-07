# Migration Implementation Status (`IssueScout → StackIntel`)

> Tracks incremental migration progress. Updated at the end of every implemented feature.

## Current Phase
- **Completed**: Phase 1 (Repository Audit), Phase 2 (Preservation Assessment), Phase 3 (Security & Performance Audits), Phase 4 (Complexity Assessment), Phase 5 (Target Architecture, Relational MySQL Schema, ADRs, Target API Spec), Phase 6 (Migration Plan & Test Strategy).
- **Next Gate**: User review and approval of the architecture, relational database schema, and migration plan before beginning Phase 7 (Step 1: Backend Project Foundation).

## Feature Checklist

| Step | Feature | Status | Notes |
|---|---|---|---|
| 1 | Backend project foundation (`backend/`, Maven, Java 21, Spring Boot 3.x) | Pending Review | Not started |
| 2 | MySQL 8.x & Flyway schema (`V1__init_schema.sql`) | Pending Review | Not started |
| 3 | Common exception handling, validation & response envelopes | Pending Review | Not started |
| 4 | User, OAuth2 GitHub authentication & preferences | Pending Review | Not started |
| 5 | GitHub integration adapter (`GitHubGateway`) | Pending Review | Not started |
| 6 | Community health score calculator | Pending Review | Not started |
| 7 | Repository discovery & stack categorization | Pending Review | Not started |
| 8 | Issue discovery, detail & HTML sanitization | Pending Review | Not started |
| 9 | Explainable Easy/Medium/Hard difficulty classifier | Pending Review | Not started |
| 10 | Unified search, filtering, sorting & pagination | Pending Review | Not started |
| 11 | GSoC organizations discovery | Pending Review | Not started |
| 12 | Normalized bookmarks (repositories & issues) | Pending Review | Not started |
| 13 | Personalized recommendations | Pending Review | Not started |
| 14 | Frontend `/api/v1` integration & StackIntel views | Pending Review | Not started |
| 15 | End-to-end & MySQL `EXPLAIN ANALYZE` verification | Pending Review | Not started |
| 16 | Removal of legacy Next.js backend, NextAuth & MongoDB | Pending Review | Not started |
