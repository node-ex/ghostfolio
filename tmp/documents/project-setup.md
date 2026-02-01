# Ghostfolio -- Software Project Report

**Version:** 2.234.0
**Repository:** Nx monorepo (TypeScript)
**License:** AGPLv3

---

## 1. Applications

### API (Backend)

| Property | Value |
|---|---|
| Root | `apps/api/` |
| Language | TypeScript |
| Runtime | Node.js >=22.18.0 (`.nvmrc`: v22) |
| Framework | NestJS 11.1.8 (on Express) |
| ORM | Prisma 6.19.0 |
| Package manager | npm |
| Bundler | Webpack (via `@nx/webpack`) |
| Dockerfile | `Dockerfile` (multi-stage, `node:22-slim`) |

**Purpose:** RESTful API backend for wealth management. Handles portfolio tracking, activity management, market data gathering, authentication, subscription management, and serves the Angular frontend as static files via `@nestjs/serve-static`.

### Client (Frontend)

| Property | Value |
|---|---|
| Root | `apps/client/` |
| Language | TypeScript + SCSS |
| Runtime | Node.js (shared with API) |
| Framework | Angular 21.1.1 |
| UI libraries | Angular Material 21.1.1, Ionic Angular 8.7.8, Chart.js 4.5.1 |
| Package manager | npm (shared root `package.json`) |
| Bundler | esbuild (via `@nx/angular:browser-esbuild`) |
| i18n | 13 locales (XLF format) |

**Purpose:** Progressive Web App (PWA) for portfolio visualization, activity tracking, account management, and data-driven investment decision making. Mobile-first design with standalone components and lazy-loaded routes.

---

## 2. First-Party Libraries

### `common` (`@ghostfolio/common`)

| Property | Value |
|---|---|
| Root | `libs/common/` |
| Language | TypeScript (framework-agnostic) |
| ~163 source files | |

**Purpose:** Shared kernel -- configuration constants, 24 DTOs (with class-validator), 60+ interfaces, 20+ types, helper functions, permissions system (4 roles, 65+ permissions), route definitions, and calculation utilities. Used by both apps and the UI library.

### `ui` (`@ghostfolio/ui`)

| Property | Value |
|---|---|
| Root | `libs/ui/` |
| Language | TypeScript + Angular |
| Prefix | `gf-` |
| Components | 35+ standalone components |
| Storybook | v10.1.10 (port 4400) |

**Purpose:** Shared Angular component library -- reusable widgets (tables, charts, dialogs, filters, indicators), the centralized `DataService` HTTP client, `AdminService`, and i18n translation utilities. Used only by the client app.

**Dependency graph:**
```
api ──────→ common
client ───→ common
client ───→ ui ──→ common
```

---

## 3. Architecture Patterns

### Backend (NestJS)

- **Architecture:** Modular monolith -- 22+ domain modules under `app/` plus newer `endpoints/` grouping
- **Data access:** Controller → Service → Prisma (no repository abstraction). 15 Prisma models, 10 enums
- **API design:** RESTful with URI versioning (`/api/v1/`, `/api/v2/`)
- **Auth:** Multi-strategy via Passport -- JWT (primary), Google OAuth, OIDC, API keys, WebAuthn. Decorator-based permission checks (`@HasPermission`)
- **Background jobs:** Bull queues on Redis -- `data-gathering` (rate-limited 1 job/4s) and `portfolio-snapshot-computation`
- **Cron:** `@nestjs/schedule` -- hourly data gathering, 12-hourly exchange rates, weekly asset profile refresh, daily analytics reset, daily Twitter posts
- **Events:** `@nestjs/event-emitter` -- `PortfolioChangedEvent` (cache invalidation), `AssetProfileChangedEvent` (data re-gathering)
- **Data providers:** Strategy pattern with abstract `DataProviderInterface` and 9 concrete implementations injected via factory provider
- **Portfolio calculators:** Abstract base class + factory -- MWR, ROAI, ROI, TWR strategies
- **Interceptors:** Data source obfuscation (encode/decode), value redaction (subscription-gated), performance logging
- **Error handling:** Per-controller `HttpException` throws, global `ValidationPipe` (whitelist + forbidNonWhitelisted)

### Frontend (Angular)

- **Architecture:** Page-based SPA with lazy loading -- 21 page groups, all routes use `loadChildren()`/`loadComponent()`
- **Components:** Standalone with `ChangeDetectionStrategy.OnPush`, `Subject`-based unsubscribe pattern
- **State management:** `ObservableStore` (lightweight) -- only `UserService` uses it; no NgRx/NGXS
- **HTTP layer:** Centralized `DataService` in `libs/ui/` for all API calls
- **Auth guard:** Promise-based, handles redirects by view mode (ZEN/DEFAULT)
- **Error handling:** `HttpResponseInterceptor` -- per-status-code handling (401→login, 403→snackbar, 429→rate limit, 500→generic)
- **Bootstrap:** Standalone `bootstrapApplication()` -- fetches `/api/v1/info` before Angular init, stores on `window.info`

---

## 4. Third-Party Systems and Remote Services

### Financial Data Providers (accessed by API only)

| Service | Technology | API Key Env Var |
|---|---|---|
| Yahoo Finance | `yahoo-finance2` v3.x SDK | None (default enabled) |
| CoinGecko | REST API (`fetch`) | `API_KEY_COINGECKO_DEMO` / `_PRO` |
| Alpha Vantage | `alphavantage` v2.x SDK | `API_KEY_ALPHA_VANTAGE` |
| EOD Historical Data | REST API (`fetch`) | `API_KEY_EOD_HISTORICAL_DATA` |
| Financial Modeling Prep | REST API (`fetch`) | `API_KEY_FINANCIAL_MODELING_PREP` |
| Ghostfolio (ghostfol.io) | REST API (`fetch`) | DB property (premium) |
| Google Sheets | `google-spreadsheet` v3.x SDK | `GOOGLE_SHEETS_*` env vars |
| RapidAPI (Fear & Greed) | REST API (`fetch`) | `API_KEY_RAPID_API` |
| Manual (Web Scraper) | `fetch` + `cheerio`/`jsonpath` | Per-symbol DB config |

### Data Enhancers (accessed by API only)

| Service | Purpose |
|---|---|
| OpenFIGI | FIGI identifiers for equities (`API_KEY_OPEN_FIGI`) |
| Trackinsight | ETF country/sector allocations, holdings (no key) |
| Yahoo Finance Enhancer | Additional sector/country data, ETF holdings |

### Authentication Providers

| Service | Technology | Feature Flag |
|---|---|---|
| Google OAuth 2.0 | `passport-google-oauth20` | `ENABLE_FEATURE_AUTH_GOOGLE` |
| OIDC (generic) | `passport-openidconnect` | `ENABLE_FEATURE_AUTH_OIDC` |
| WebAuthn/FIDO2 | `@simplewebauthn/server` | Always available |

### Other External Services

| Service | Purpose | Access |
|---|---|---|
| Stripe | Subscription payments | API (backend) + JS (frontend) |
| OpenRouter | AI portfolio analysis (LLM) | API (backend), config in DB |
| Twitter/X | Automated social media posts | API (backend), cron-triggered |
| Better Stack | Uptime/SLA monitoring stats | API (backend) |
| Docker Hub API | Pull count statistics | API (backend) |
| GitHub API | Star/contributor count stats | API (backend) |
| Google Favicon (gstatic) | Logo/favicon proxy for UI | API (backend) |

**Key observations:**
- All external API calls originate from the backend only
- No server-to-server webhooks exist; callbacks are browser redirect flows (OAuth, Stripe)
- Feature flags (`ENABLE_FEATURE_*`) control most integrations
- Some API keys are stored in DB `Property` table rather than env vars (OpenRouter, Ghostfolio Data Provider)

---

## 5. Major Development Tooling

| Tool | Version | Purpose |
|---|---|---|
| **Nx** | 22.4.1 | Monorepo build orchestrator -- builds, lint, test, serve, caching, affected commands |
| **TypeScript** | 5.9.2 | Primary language with type checking (`strict: false`) |
| **ESLint** | 9.35.0 | Code linting with `@nx/enforce-module-boundaries`, `@angular-eslint`, `@typescript-eslint` |
| **Prettier** | 3.8.1 | Code formatting with import sorting (`@trivago/prettier-plugin-sort-imports`) and HTML attribute sorting |
| **Jest** | 30.2.0 | Unit testing -- concentrated coverage in portfolio calculators, minimal elsewhere |
| **Storybook** | 10.1.10 | UI component development and visual documentation (21 stories for `libs/ui/`) |
| **Prisma CLI** | 6.19.0 | Database schema management, migrations (~107 migrations), seeding, Prisma Studio GUI |
| **Husky** | 9.1.7 | Git hooks -- pre-commit runs affected lint + format check |
| **Docker / Docker Compose** | -- | Containerization (multi-stage build) and local dev services |
| **GitHub Actions** | -- | CI: lint/format/test/build on PRs; CD: multi-arch Docker image on tags; Automation: locale extraction |
| **Angular CLI** | 21.1.1 | Frontend build, serve, i18n extraction, PWA/service worker |
| **ng-extract-i18n-merge** | 3.2.1 | i18n string extraction and XLF merge for 12 target languages |
| **webpack-bundle-analyzer** | 4.10.2 | Production bundle size analysis |
| **NVM** | -- | Node.js version pinning (`.nvmrc`: v22) |
| **EditorConfig** | -- | Cross-editor coding style consistency |
| **VS Code** | -- | Shared settings, recommended extensions, debug configurations |

---

## 6. Infrastructure

### Core Runtime Services

| Service | Technology | Purpose |
|---|---|---|
| **Application server** | Node.js 22 / NestJS 11 / Express | Serves API + static Angular frontend on port 3333 |
| **PostgreSQL** | v15 (Alpine) | Primary relational database (15 models, 10 enums) |
| **Redis** | Alpine | Dual role: application cache (`@keyv/redis`) + Bull job queue backend |

### Deployment Model

- **Single Docker image** containing both API and pre-built client
- **3-container stack:** ghostfolio app + postgres + redis (Docker Compose)
- **Multi-arch:** `linux/amd64`, `linux/arm/v7`, `linux/arm64`
- **Startup sequence:** Prisma migrate → seed → `node main` (via `entrypoint.sh`)
- **No reverse proxy** (NestJS serves directly; no Nginx/Caddy/PM2)
- **Security hardening:** `cap_drop: ALL`, `no-new-privileges`, non-root `node` user
- **Health checks** on all three containers
- **PWA service worker** for client-side offline caching

### Configuration

- **Required env vars:** `ACCESS_TOKEN_SALT`, `DATABASE_URL`, `JWT_SECRET_KEY`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`
- **Feature flags:** `ENABLE_FEATURE_SUBSCRIPTION`, `ENABLE_FEATURE_AUTH_GOOGLE`, `ENABLE_FEATURE_AUTH_OIDC`, `ENABLE_FEATURE_AUTH_TOKEN`, `ENABLE_FEATURE_FEAR_AND_GREED_INDEX`
- **DB-stored runtime config:** OpenRouter API key/model, Stripe config, BetterUptime monitor ID, demo user ID (via `Property` table)

---

## 7. Folder Structure

```
ghostfolio/                          # Nx monorepo root
├── apps/
│   ├── api/                         # NestJS backend application
│   │   └── src/
│   │       ├── app/                 # Domain modules (22+ feature modules)
│   │       │   ├── endpoints/       # Newer-style grouped API endpoints (11 groups)
│   │       │   ├── portfolio/       # Portfolio domain (calculator/ with 4 strategies)
│   │       │   ├── auth/            # Auth strategies (JWT, Google, OIDC, WebAuthn)
│   │       │   └── ...             # access, account, admin, order, user, etc.
│   │       ├── services/            # Cross-cutting services (20+ modules)
│   │       │   ├── data-provider/   # 9 providers + 3 data enhancers
│   │       │   ├── queues/          # Bull job queues (data-gathering, portfolio-snapshot)
│   │       │   ├── cron/            # Scheduled tasks
│   │       │   └── ...             # config, crypto, exchange-rate, prisma, twitter-bot
│   │       ├── decorators/          # Custom NestJS decorators
│   │       ├── events/              # Domain events
│   │       ├── guards/              # Auth/permission guards
│   │       ├── interceptors/        # HTTP interceptors (4 types)
│   │       ├── middlewares/         # Express middleware
│   │       └── models/              # Domain models + 8 portfolio analysis rules
│   └── client/                      # Angular frontend application
│       └── src/
│           ├── app/
│           │   ├── pages/           # 21 page-level route components (lazy-loaded)
│           │   ├── components/      # ~30 shared smart components
│           │   ├── core/            # Guards, interceptors, language service
│           │   ├── services/        # App-level services (user, caching, tokens)
│           │   └── ...
│           ├── assets/              # Static resources (fonts, icons, images)
│           ├── locales/             # 13 XLF translation files
│           └── styles/              # Global SCSS
├── libs/
│   ├── common/                      # Shared types/interfaces/DTOs/helpers
│   │   └── src/lib/
│   │       ├── dtos/                # 24 DTOs with class-validator
│   │       ├── interfaces/          # 60+ interfaces (with responses/)
│   │       ├── types/               # 20+ type aliases
│   │       ├── models/              # Domain models
│   │       ├── routes/              # Route definitions
│   │       └── ...                 # config, helpers, permissions, validators
│   └── ui/                          # Shared Angular UI components
│       ├── src/lib/                 # 35+ gf-prefixed standalone components
│       │   ├── services/            # DataService (centralized API client), AdminService
│       │   └── ...                 # charts, tables, dialogs, indicators
│       └── .storybook/              # Storybook configuration
├── prisma/                          # Database schema + migrations (~107) + seed
├── docker/                          # Docker Compose files (prod, build, dev) + entrypoint
├── .github/                         # CI workflows (3) + issue template + funding
├── test/                            # Import test fixtures (ok/not-ok CSV/JSON)
├── tools/                           # Build tooling config (tsconfig.tools.json)
├── .config/                         # Prisma adapter config
├── .vscode/                         # VS Code workspace settings
├── .husky/                          # Git hooks (pre-commit)
└── [config files]                   # nx.json, package.json, tsconfig.base.json,
                                     # Dockerfile, .nvmrc, .prettierrc, eslint.config.cjs,
                                     # jest.config.ts, .env.dev, .env.example, etc.
```

### Key patterns

- **Nx convention:** `apps/` for deployable apps, `libs/` for shared code
- **Kebab-case** universally for directory names
- **Dialog nesting:** Dialog components nested inside parent component directories
- **Interfaces subdirectory:** Type contracts in dedicated `interfaces/` subfolders
- **Dual endpoint organization:** Older flat modules under `app/` + newer grouped `app/endpoints/` (migration in progress)
- **Blog as Angular components:** Blog posts live as page components under `pages/blog/YYYY/MM/slug/`
- **Prisma at root:** Database schema is a shared concern, not scoped to `apps/api/`
- **Max depth:** 5 levels (blog pages); typical depth 1-3 levels
