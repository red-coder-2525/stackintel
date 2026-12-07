# Existing Technology Stack (`IssueScout`)

> **Phase 1 Audit Artifact** — All entries below are verified directly against `package.json`, `tsconfig.json`, `next.config.ts`, `eslint.config.mjs`, `components.json`, `.env.example`, and `src/`.

## 1. Runtime & Language

| Layer | Technology | Configured / Observed Version | Evidence |
|---|---|---|---|
| Language | TypeScript (strict mode) | `^5` (`target: ES2017`, `strict: true`) | `package.json`, `tsconfig.json` |
| Framework | Next.js (App Router) | `16.1.6` | `package.json`, `src/app/` |
| UI Runtime | React / React DOM | `19.2.3` | `package.json` |
| Node.js Types | `@types/node` | `^20` | `package.json` |

> **Local Environment Note**: In the current workspace environment, `/opt/homebrew/Cellar/node/26.3.1/bin/node` failed to launch due to a missing dynamic library (`/opt/homebrew/opt/llhttp/lib/libllhttp.9.4.dylib`), while OpenJDK `26.0.1` and Apache Maven `3.9.16` are available.

## 2. Frontend & UI

| Capability | Library / Tool | Version | Evidence |
|---|---|---|---|
| Styling | Tailwind CSS + `@tailwindcss/postcss` | `^4` | `package.json`, `postcss.config.mjs`, `src/app/globals.css` |
| Animations | `tw-animate-css` | `^1.4.0` | `package.json`, `src/app/globals.css` |
| Component System | `shadcn` (`new-york` style, RSC enabled) + `radix-ui` | `^3.8.5` / `^1.4.3` | `components.json`, `package.json`, `src/components/ui/` (16 components) |
| Command Palette UI | `cmdk` | `^1.1.1` | `package.json`, `src/components/ui/command.tsx` |
| Class Utilities | `clsx`, `tailwind-merge`, `class-variance-authority` | `^2.1.1`, `^3.5.0`, `^0.7.1` | `package.json`, `src/lib/utils.ts` |
| Icons | `lucide-react` | `^0.575.0` | `package.json` |
| Fonts | Google Fonts (`Geist`, `Geist_Mono`) via `next/font/google` | Built-in Next.js | `src/app/layout.tsx` |
| Analytics (optional) | Google Analytics 4 (`gtag.js` via `next/script`) | Consent-gated | `src/components/GoogleAnalytics.tsx`, `src/components/CookieConsent.tsx` |

### UI Components Inventory (`src/components/ui/`)
16 shadcn/ui primitives: `avatar`, `badge`, `button`, `card`, `checkbox`, `command`, `dialog`, `dropdown-menu`, `input`, `popover`, `select`, `separator`, `sheet`, `skeleton`, `tabs`, `tooltip`.

## 3. Backend (Next.js Route Handlers)

| Capability | Technology | Version / Notes | Evidence |
|---|---|---|---|
| API Layer | Next.js App Router Route Handlers (`src/app/api/**/route.ts`) | `16.1.6` | 10 route handler files under `src/app/api/` |
| Authentication | `next-auth` (Auth.js v5 beta) with GitHub OAuth Provider | `^5.0.0-beta.30` | `package.json`, `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts` |
| Session Strategy | JWT-based NextAuth session (`jwt` + `session` callbacks) | Default for NextAuth without DB adapter | `src/lib/auth.ts` |

## 4. Database & Persistence

| Capability | Technology | Version / Notes | Evidence |
|---|---|---|---|
| Database | MongoDB (documented as MongoDB Atlas) | External via `MONGODB_URI` | `.env.example`, `src/lib/mongodb.ts` |
| ODM | `mongoose` | `^9.2.3` | `package.json`, `src/models/*.ts` (6 models) |
| Connection Management | Global `mongooseCache` singleton (`bufferCommands: false`) | — | `src/lib/mongodb.ts` |

## 5. External Integrations & API Clients

| Service | Client / Protocol | Usage | Evidence |
|---|---|---|---|
| GitHub GraphQL API v4 | `@octokit/graphql` (`^9.0.3`) | Issue search, single issue detail, repo health signals, user repos/starred repos | `src/services/github.ts`, `src/app/api/issues/[id]/route.ts` |
| GitHub REST API | Native `fetch` | Server-side token revocation on sign-out (`DELETE /applications/{id}/token`); client-side star count (`GET /repos/turazashvili/issuescout.dev`) | `src/lib/auth.ts`, `src/app/page.tsx` |
| OpenAI API | `openai` (`^6.25.0`), model `gpt-4o-mini` | Fallback issue difficulty estimation when rule-based confidence `<= 0.8` | `src/services/difficulty.ts` |

## 6. Caching Mechanisms

There is **no in-memory cache (e.g., Redis/Memcached)**; caching is implemented directly in MongoDB:
- **L1 Issue Difficulty Cache**: `CachedIssue` collection with MongoDB TTL index (`cachedAt`, `expires: 86400` / 24h).
- **L2 Repository Health Cache**: `IndexedRepo` collection (permanent, application-level stale-while-revalidate threshold of `48 * 60 * 60 * 1000` ms / 48h).

## 7. Build, Linting & Testing

| Tooling | Status | Evidence |
|---|---|---|
| Build / Dev / Start | `next build`, `next dev`, `next start` | `package.json` |
| Linter | ESLint `^9` (`eslint-config-next/core-web-vitals`, `eslint-config-next/typescript`) | `package.json`, `eslint.config.mjs` |
| Testing Framework | **None configured** (no test runner, no `*test*` or `*spec*` files in `src/`, no test script in `package.json`) | `package.json`, repository scan |
| CI/CD Workflows | **None present in repository** (`.github/` directory does not exist; `docs/ARCHITECTURE.md` mentions Vercel auto-deploy) | Repository root listing, `docs/ARCHITECTURE.md` |

## 8. Environment Variables (`.env.example`)

| Variable | Purpose | Required in Current Code |
|---|---|---|
| `GITHUB_ID` | GitHub OAuth App Client ID | Yes (for OAuth & sign-out revocation) |
| `GITHUB_SECRET` | GitHub OAuth App Client Secret | Yes (for OAuth & sign-out revocation) |
| `AUTH_SECRET` | NextAuth v5 secret | Yes (required by NextAuth) |
| `NEXTAUTH_URL` | Canonical auth base URL | Deployment-dependent |
| `MONGODB_URI` | MongoDB connection string | Yes (throws at module import in `src/lib/mongodb.ts` if missing) |
| `OPENAI_API_KEY` | OpenAI API key for `gpt-4o-mini` fallback | Optional (falls back to rule-based if unset) |
| `NEXT_PUBLIC_SITE_URL` | Used in `layout.tsx`, `sitemap.ts`, `robots.ts`, `page.tsx` JSON-LD | Optional (defaults to `http://localhost:3000`) |
| `NEXT_PUBLIC_GA_MEASUREMENT_ID` | Google Analytics 4 measurement ID | Optional (no GA scripts loaded if unset) |
