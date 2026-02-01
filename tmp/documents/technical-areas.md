# Ghostfolio -- Technical Areas and Cross-Cutting Concerns

**Version:** 2.234.0

---

## Table of Contents

- [Section 1: General Concerns](#section-1-general-concerns)
  - [G1: Frameworks / Meta Frameworks](#g1-frameworks--meta-frameworks)
  - [G2: Environment Variables / Secrets](#g2-environment-variables--secrets)
  - [G3: Communication](#g3-communication)
  - [G4: Data Validation](#g4-data-validation)
  - [G5: Data Serialization](#g5-data-serialization)
  - [G6: Data Mapping](#g6-data-mapping)
  - [G7: Data Synchronization](#g7-data-synchronization)
  - [G8: Data Backup](#g8-data-backup)
  - [G9: i18n/l10n](#g9-i18nl10n)
  - [G10: User Analytics](#g10-user-analytics)
  - [G11: Error Tracking](#g11-error-tracking)
  - [G12: Error Handling](#g12-error-handling)
  - [G13: Telemetry](#g13-telemetry)
  - [G14: Logging](#g14-logging)
  - [G15: Security](#g15-security)
  - [G16: Notifications](#g16-notifications)
  - [G17: Dependency Management](#g17-dependency-management)
  - [G18: Configuration](#g18-configuration)
  - [G19: Event Management](#g19-event-management)
  - [G20: Concurrency](#g20-concurrency)
  - [G21: Parallelism](#g21-parallelism)
  - [G22: Documentation](#g22-documentation)
  - [G23: Datetime Management](#g23-datetime-management)
  - [G24: File Upload](#g24-file-upload)
  - [G25: File Download](#g25-file-download)
  - [G26: Feature Flags](#g26-feature-flags)
  - [G27: Other Technical Concerns (General)](#g27-other-technical-concerns-general)
- [Section 2: Frontend Concerns](#section-2-frontend-concerns)
  - [F1: Client-Side Routing](#f1-client-side-routing)
  - [F2: Styling Architecture](#f2-styling-architecture)
  - [F3: State Management](#f3-state-management)
  - [F4: Form Management](#f4-form-management)
  - [F5: Fonts](#f5-fonts)
  - [F6: Icon Libraries](#f6-icon-libraries)
  - [F7: Animations/Transitions](#f7-animationstransitions)
  - [F8: Graphics (2D/3D)](#f8-graphics-2d3d)
  - [F9: Image Management](#f9-image-management)
  - [F10: SEO](#f10-seo)
  - [F11: Printing](#f11-printing)
  - [F12: Accessibility (a11y)](#f12-accessibility-a11y)
  - [F13: Other Technical Concerns (Frontend)](#f13-other-technical-concerns-frontend)
- [Section 3: Backend Concerns](#section-3-backend-concerns)
  - [B1: Entrypoints](#b1-entrypoints)
  - [B2: Middleware](#b2-middleware)
  - [B3: Request Management](#b3-request-management)
  - [B4: Request Routing](#b4-request-routing)
  - [B5: Response Management](#b5-response-management)
  - [B6: Public API Management](#b6-public-api-management)
  - [B7: Caching](#b7-caching)
  - [B8: Application Lifecycle](#b8-application-lifecycle)
  - [B9: DX Tools](#b9-dx-tools)
  - [B10: Persistence](#b10-persistence)
  - [B11: Search](#b11-search)
  - [B12: Scheduling](#b12-scheduling)
  - [B13: Queues/Jobs](#b13-queuesjobs)
  - [B14: Multi-tenancy](#b14-multi-tenancy)
  - [B15: Health Checks](#b15-health-checks)
  - [B16: Data Streaming](#b16-data-streaming)
  - [B17: Other Technical Concerns (Backend)](#b17-other-technical-concerns-backend)
- [Summary](#summary)

---


## Section 1: General Concerns

---

### G1: Frameworks / Meta Frameworks

**Purpose:** Monorepo orchestration with Nx, NestJS backend framework on Express, and Angular frontend SPA framework. No meta-framework layer (no Next.js, Nuxt, Analog).

**Implementation:**

- **Nx 22.4.1** -- monorepo build orchestrator. Manages builds, serves, lint, test, caching for 4 projects. Parallelism set to 1. Configured in `nx.json`. Generators for `@nx/angular`, `@nx/nest`, `@schematics/angular`.
- **NestJS 11.1.8 on Express** -- backend REST API framework. Double `NestFactory.create()` pattern (first to read config, second with log levels). Root module imports 34+ feature modules. Build via `@nx/webpack:webpack` with `compiler: "tsc"`, target `node`. Key ecosystem: `@nestjs/config`, `@nestjs/passport`, `@nestjs/jwt`, `@nestjs/bull`, `@nestjs/schedule`, `@nestjs/event-emitter`, `@nestjs/serve-static`, `@nestjs/cache-manager`. ORM: Prisma 6.19.0.
- **Angular 21.1.1** -- frontend SPA framework. Standalone `bootstrapApplication()` pattern (no NgModule bootstrap). Pre-bootstrap `fetch('/api/v1/info')` stores response on `window.info`. Build via `@nx/angular:browser-esbuild`. UI: Angular Material 21.1.1, Ionic Angular 8.7.8, Chart.js 4.5.1, Bootstrap 4.6.2 (utilities only). i18n: 13 locales via XLF files.
- **Build-time environment files** use file replacements for dev/prod configurations.

**Location:**

- `nx.json` -- Nx workspace configuration
- `package.json` -- dependencies, scripts, version (2.234.0)
- `apps/api/project.json` -- API build config (webpack, node target)
- `apps/client/project.json` -- Client build config (esbuild, 13 locale configs)
- `apps/api/src/main.ts` -- NestJS bootstrap (CORS, versioning, validation pipe, Helmet CSP)
- `apps/api/src/app/app.module.ts` -- root NestJS module (34+ imports)
- `apps/client/src/main.ts` -- Angular standalone bootstrap with pre-fetch
- `apps/api/src/environments/` -- backend environment files (dev/prod)
- `apps/client/src/environments/` -- frontend environment files (dev/prod)

---

### G2: Environment Variables / Secrets

**Purpose:** Strongly-typed, validated environment configuration system for the backend. Frontend relies on compile-time file replacements and pre-bootstrap API call.

**Implementation:**

- **`ConfigurationService`** uses `envalid` library (v8.1.1) with `cleanEnv(process.env, {...})` to validate and coerce **59 environment variables** at startup with typed validators (`str()`, `num()`, `bool()`, `json()`, `host()`, `port()`, `url()`). Provides typed `get<K>(key)` method.
- **`@nestjs/config` ConfigModule** registered in `app.module.ts` but `ConfigService` used in only 2 places: `main.ts` (LOG_LEVELS) and `PrismaService` (Prisma query logging).
- **Direct `process.env` access** in 10 files for module configuration where DI is not yet available (Bull Redis config, Passport strategies, queue processors).
- **Env files:** `.env.dev` (4 placeholders), `.env.example` (production template). Both use `dotenv-expand` for `DATABASE_URL` composition.
- **Variable categories (59 total):** Required secrets (2), API keys (8), feature flags (9), infrastructure (7), data config (5), cache (2), processor concurrency (4), OAuth/OIDC (9), Google Sheets (3), Stripe (1), Twitter (4), import/display limits (2).
- **Conditional requirements** via envalid `requiredWhen` (e.g., OIDC vars required when `ENABLE_FEATURE_AUTH_OIDC=true`).
- **No vault integration** -- secrets from env vars or DB `Property` table.

**Location:**

- `apps/api/src/services/configuration/configuration.service.ts` -- primary config service (59 vars)
- `apps/api/src/services/configuration/configuration.module.ts` -- NestJS module
- `apps/api/src/services/interfaces/environment.interface.ts` -- typed interface
- `.env.dev` / `.env.example` -- env templates

---

### G3: Communication

**Purpose:** REST-based inter-system communication. Backend exposes versioned REST API, external providers called via native `fetch()` or SDKs, async work via Bull queues, in-process events for cross-module coupling. No WebSockets, GraphQL, gRPC, or SSE.

**Implementation:**

- **API Versioning:** URI versioning (`/api/v1/` default, `/api/v2/` explicit, `VERSION_NEUTRAL` for OAuth callbacks/sitemap).
- **Frontend-to-Backend:** Angular `HttpClient` via centralized `DataService` (~60+ methods) and `AdminService`. Two interceptors: `AuthInterceptor` (JWT + impersonation), `HttpResponseInterceptor` (401/403/429/500). Dev proxy routes `/api/*` and `/assets/*` to backend.
- **Backend External HTTP:** Native `fetch()` with `AbortSignal.timeout()` in 11 files. No axios, no HttpModule, no shared wrapper.
- **Third-Party SDK Clients (6):** Yahoo Finance (`yahoo-finance2`), Alpha Vantage (`alphavantage`), Google Sheets (`google-spreadsheet`), Stripe (`stripe`), Twitter/X (`twitter-api-v2`), OpenRouter AI (`@openrouter/ai-sdk-provider` + `ai`).
- **Data Provider Strategy Pattern:** Abstract `DataProviderInterface` with 9 concrete implementations injected via factory provider.
- **Bull Queue on Redis:** 2 queues -- `DATA_GATHERING_QUEUE` (rate-limited 1/4s, 3 priority levels, 12-attempt exponential backoff) and `PORTFOLIO_SNAPSHOT_COMPUTATION_QUEUE` (background + synchronous modes).
- **Redis Application Cache:** `@keyv/redis` via `createKeyv()` with `@nestjs/cache-manager`. Cache keys: `portfolio-snapshot-{userId}`, `quote-{dataSource}-{symbol}`, `benchmarks`, `statistics`.
- **In-Process Domain Events:** `@nestjs/event-emitter` with 2 event types (`portfolio.changed`, `assetProfile.changed`), 12 emit sites across 4 services.

**Location:**

- `apps/api/src/main.ts:43-55` -- API versioning + global prefix
- `libs/ui/src/lib/services/data.service.ts` -- centralized Angular HttpClient
- `apps/api/src/services/data-provider/` -- 9 provider implementations
- `apps/api/src/services/queues/` -- Bull queue modules
- `apps/api/src/app/redis-cache/` -- Redis cache module + service
- `apps/api/src/events/` -- domain event system

---

### G4: Data Validation

**Purpose:** Validates all incoming data at the API boundary using decorator-based validation, with frontend reuse via DTO bridge.

**Implementation:**

- **Global `ValidationPipe`** in `main.ts` with `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`.
- **24 DTO classes** in `libs/common/src/lib/dtos/` with `class-validator` decorators (`@IsString`, `@IsNumber`, `@IsBoolean`, `@IsEnum`, `@IsArray`, `@IsOptional`, `@IsISO8601`, `@IsUrl`, `@ValidateNested`, etc.).
- **4 additional endpoint-specific DTOs** in `apps/api/src/`.
- **2 custom validator constraints:** `IsAfter1970Constraint` and `IsExtendedCurrencyConstraint` (`@IsCurrencyCode()`).
- **Frontend DTO reuse** via `validateObjectForForm()` utility -- instantiates DTOs with `plainToInstance`, runs `validate()`, maps errors to Angular `FormControl` state. Used in 8 dialog components.
- **Input sanitization** via `@Transform` decorators that trim whitespace on string fields.
- No `@UsePipes` per-route overrides. Validation is entirely application-level (no DB check constraints).

**Location:**

- `apps/api/src/main.ts:56-62` -- global ValidationPipe
- `libs/common/src/lib/dtos/` -- 24 DTO classes
- `libs/common/src/lib/validators/is-currency-code.ts` -- custom validator
- `libs/common/src/lib/validator-constraints/is-after-1970.ts` -- custom constraint
- `libs/common/src/lib/utils/form.util.ts` -- frontend validation bridge

---

### G5: Data Serialization

**Purpose:** Converts data between runtime representations and transport/storage formats. JSON for Redis/API/config, `Big.js` for precise financial arithmetic, hex encoding for data source obfuscation.

**Implementation:**

- **`class-transformer`** used selectively for 2 model classes (`PortfolioSnapshot`, `TimelinePosition`) with `@Transform(transformToBig)` / `@Type(() => Big)` decorators for `Big.js` field deserialization from Redis cache.
- **Custom transform functions** in `libs/common/src/lib/class-transformer.ts`: `transformToBig`, `transformToMapOfBig`.
- **`plainToClass` deserialization** in portfolio calculator for Redis cache → typed objects with `Big` instances.
- **JSON.parse/stringify** for Redis cache, Property table values, deep cloning.
- **Data source hex encoding/decoding** (`encodeDataSource`/`decodeDataSource`) for subscription obfuscation.
- `@Exclude`/`@Expose` decorators not used anywhere. Response shaping is manual. `Big.js` values implicitly convert to numbers/strings in controller responses.

**Location:**

- `libs/common/src/lib/class-transformer.ts` -- custom Big.js transform functions
- `libs/common/src/lib/models/portfolio-snapshot.ts` -- PortfolioSnapshot with @Transform/@Type
- `libs/common/src/lib/models/timeline-position.ts` -- TimelinePosition with 15+ Big fields
- `libs/common/src/lib/helper.ts:100-105,133-138` -- encodeDataSource/decodeDataSource
- `apps/api/src/services/property/property.service.ts:30-35` -- JSON.parse for Property values

---

### G6: Data Mapping

**Purpose:** Transforms data between layers (Prisma → API response, external provider → internal interface, DTO → Prisma input). No dedicated mapper library; all mapping is manual.

**Implementation:**

- **Manual destructuring + object literal construction** -- dominant pattern in controllers and services.
- **Spread-and-override pattern** in `SymbolProfileService.enhanceSymbolProfiles()` with override merging.
- **NestJS Interceptor-based response transformation** -- 3 data-transforming interceptors: `TransformDataSourceInResponseInterceptor` (encode dataSource to hex), `TransformDataSourceInRequestInterceptor` (decode hex), `RedactValuesInResponseInterceptor` (nullify financial values for restricted views).
- **`nullifyValuesInObject`/`redactAttributes`** -- utility functions for subscription-gating and recursive deep-object attribute replacement.
- **Data provider response mapping** -- each provider maps external API responses to internal interfaces.
- **Prisma JSON field double-casting** (`as unknown as`) for JSON column types.
- **Angular display pipe** `GfSymbolPipe` for symbol formatting.

**Location:**

- `apps/api/src/app/export/export.service.ts` -- entity-to-export-response mapping
- `apps/api/src/services/symbol-profile/symbol-profile.service.ts:185-312` -- enhanceSymbolProfiles
- `apps/api/src/helper/object.helper.ts` -- nullifyValuesInObject, redactAttributes
- `apps/api/src/interceptors/` -- 4 HTTP interceptors
- `libs/common/src/lib/pipes/symbol.pipe.ts` -- Angular display pipe

---

### G7: Data Synchronization

**Purpose:** Limited synchronization mechanisms: demo user account sync, exchange rate periodic sync, and cron-driven market data gathering. No cross-system replication or reconciliation.

**Implementation:**

- **Demo User Sync:** Admin-triggered (`GET /api/v1/admin/demo-user/sync`). Copies orders tagged with `TAG_ID_DEMO` into demo user's account with new UUIDs. Delete+create without transaction wrapping.
- **Exchange Rate Sync:** `ExchangeRateDataService.initialize()` at app startup and on currency config changes. `loadCurrencies()` runs every 12 hours via cron. Direct, inverse, and indirect (via USD) conversion. Derived currency factors for GBp, ILA, ZAc.
- **Market Data Gathering:** Hourly cron gathers 7 days of data; weekly cron refreshes stale profiles (>60 days). All via Bull queue jobs with priority stratification.

**Location:**

- `apps/api/src/services/demo/demo.service.ts` -- demo user sync logic
- `apps/api/src/services/exchange-rate-data/exchange-rate-data.service.ts:138-221` -- initialize() and loadCurrencies()
- `apps/api/src/services/cron/cron.service.ts` -- 5 scheduled jobs

---

### G8: Data Backup

**NOT IDENTIFIED.** No dedicated data backup mechanism exists. No `pg_dump`, no scheduled backup, no snapshot/archive functionality. Docker volumes provide persistence but no backup scripts. The Export Service (`GET /api/v1/export`) provides user-level data export as JSON but is not a system-level backup.

---

### G9: i18n/l10n

**Purpose:** Comprehensive multi-language support spanning 13 locales across frontend and backend.

**Implementation:**

- **Supported locales (13):** Catalan (ca), German (de), English (en, source), Spanish (es), French (fr), Italian (it), Korean (ko), Dutch (nl), Polish (pl), Portuguese (pt), Turkish (tr), Ukrainian (uk), Chinese (zh).
- **Frontend:** Angular i18n with `$localize` tagged templates (889 `i18n` attributes across 96 HTML files, 33 `$localize` calls in TS). Build-time locale compilation produces separate outputs per locale. 13 XLF files in `apps/client/src/locales/`. Automated extraction via `ng-extract-i18n-merge` with GitHub Actions auto-PR.
- **Route path localization:** Public routes use `$localize` with custom IDs for SEO-friendly localized URLs.
- **Backend `I18nService`:** Reads XLF files with `cheerio` in XML mode. Provides `getTranslation({ id, languageCode, placeholders })`. Consumers: `HtmlTemplateMiddleware` (SEO meta tags), `SitemapService` (multi-language sitemap), 16 X-Ray analysis rules.
- **No runtime language switching** -- locale change requires navigating to different URL prefix (different pre-compiled build).

**Location:**

- `libs/common/src/lib/config.ts:73,189-203` -- language constants
- `apps/client/project.json:7-58` -- i18n locale definitions
- `apps/client/src/locales/` -- 13 XLF translation files
- `libs/common/src/lib/routes/routes.ts` -- localized route definitions
- `apps/api/src/services/i18n/i18n.service.ts` -- server-side translation service
- `.github/workflows/extract-locales.yml` -- automated locale extraction

---

### G10: User Analytics

**Purpose:** Homegrown server-side analytics for per-user API request tracking, engagement computation, and platform statistics. No third-party analytics integration.

**Implementation:**

- **Per-request tracking:** JWT strategy upserts `Analytics` record on every authenticated request (country from timezone header, activity count increment, last request timestamp). Gated by `ENABLE_FEATURE_SUBSCRIPTION`.
- **API key strategy** performs same upsert without country tracking.
- **Engagement computation:** Admin user listing computes `engagement = activityCount / daysSinceRegistration`.
- **Subscription interstitial:** `activityCount` drives frequency of upgrade prompts for Basic subscribers (escalating thresholds).
- **Community statistics:** Docker Hub pulls, GitHub stargazers/contributors, Slack users, Better Stack uptime. Redis-cached.
- **Daily analytics reset:** Cron resets `dataProviderGhostfolioDailyRequests` for active users.
- **Prisma model:** `Analytics` with `activityCount`, `country`, `dataProviderGhostfolioDailyRequests`, `lastRequestAt`.

**Location:**

- `apps/api/src/app/auth/jwt.strategy.ts:48-56` -- per-request analytics upsert
- `apps/api/src/app/admin/admin.service.ts:906-911` -- engagement computation
- `apps/api/src/app/info/info.service.ts:253-297` -- community statistics
- `prisma/schema.prisma:68-79` -- Analytics model

---

### G11: Error Tracking

**NOT IDENTIFIED.** No external error tracking or crash reporting service. Confirmed absent: Sentry, Bugsnag, DataDog, New Relic, Elastic APM, Rollbar, LogRocket, Raygun. Backend uses `Logger.error()`/`Logger.warn()` (53 occurrences, 20 files) to stdout/stderr only. Frontend uses `console.error()`/`console.warn()` (17 occurrences, 10 files) to browser console only. No log shipping or aggregation.

---

### G12: Error Handling

**Purpose:** Distributed error handling with per-controller backend exceptions and frontend HTTP interceptor for user notifications.

**Implementation:**

- **Backend:**
  - **Global ValidationPipe** -- automatic DTO validation, returns 400 for invalid/unknown properties.
  - **Per-controller HttpException throws** -- 87 occurrences across 29 files using `http-status-codes` library.
  - **HasPermissionGuard** -- throws 403 for unauthorized access. Applied to virtually all authenticated endpoints.
  - **Authentication strategies** -- JWT catches all errors, re-throws 429 for inactive users, 401 otherwise.
  - **Service-level try/catch** with `Logger.error()` for non-fatal errors (data providers, external APIs).
  - **No global exception filter** -- no `@Catch()`, no `useGlobalFilters`. NestJS default exception layer handles uncaught exceptions.
- **Frontend:**
  - **`HttpResponseInterceptor`** -- per-status-code handling: 401 (redirect to login/WebAuthn), 403 (snackbar), 429 (rate limit snackbar), 500 (generic error with reload). Snackbar deduplication.
  - **Component-level `console.error()`** in subscribe error callbacks (17 occurrences).
  - **No custom Angular `ErrorHandler`** -- default handler logs to console.

**Location:**

- `apps/api/src/main.ts:56-62` -- global ValidationPipe
- `apps/api/src/guards/has-permission.guard.ts` -- permission guard
- `apps/client/src/app/core/http-response.interceptor.ts` -- frontend error interceptor

---

### G13: Telemetry

**NOT IDENTIFIED.** No telemetry, distributed tracing, or APM system. Confirmed absent: OpenTelemetry, Sentry, DataDog, New Relic, Elastic APM. The `PerformanceLoggingInterceptor` outputs to NestJS Logger only, not to any external telemetry system.

---

### G14: Logging

**Purpose:** Runtime diagnostic logging with configurable log levels via NestJS built-in Logger.

**Implementation:**

- **NestJS built-in `Logger`** from `@nestjs/common`. No third-party logging library (no Winston, Pino, Bunyan, Morgan).
- **Log level configuration:** `LOG_LEVELS` env var (JSON array string). Production defaults: `['error', 'log', 'warn']`. Development: `['debug', 'error', 'log', 'verbose', 'warn']`.
- **`PerformanceLoggingInterceptor`** -- measures HTTP request handler duration. `@LogPerformance` method decorator for non-HTTP performance tracking. Used in 13 methods on ROAI portfolio calculator.
- **Prisma SQL query logging** -- enabled at debug/verbose levels.
- **107 total `Logger.*` calls** across 40 API files. No `console.log` in backend.
- **No structured/JSON logging**, no audit logging, no request logging middleware.

**Location:**

- `apps/api/src/main.ts:26-39` -- bootstrap log config
- `apps/api/src/interceptors/performance-logging/` -- performance logging interceptor, service, module
- `apps/api/src/services/prisma/prisma.service.ts` -- Prisma query logging

---

### G15: Security

**Purpose:** Multi-layered security covering authentication (5 strategies), authorization (RBAC with 65+ permissions), transport security (Helmet, CORS), cryptographic operations, input validation, and data obfuscation.

**Implementation:**

- **Authentication (5 strategies):** JWT (`passport-jwt`, 180-day expiry), API Key (`passport-headerapikey`, PBKDF2-hashed), Google OAuth 2.0 (`passport-google-oauth20`), OIDC (`passport-openidconnect`), WebAuthn/FIDO2 (`@simplewebauthn/server`).
- **Authorization:** 65 permissions across 4 roles (ADMIN: 36, USER: 25, DEMO: 5, INACTIVE: 0). Dynamic permission computation based on provider, subscription tier, read-only mode, dev mode. 63 `@HasPermission` usages across 20 controllers.
- **Transport security:** CORS enabled globally (all origins). Helmet CSP applied only when `ENABLE_FEATURE_SUBSCRIPTION=true` (SaaS mode).
- **Input validation:** Global `ValidationPipe` with `class-validator` (24 DTOs).
- **Cryptographic operations:** Node.js `node:crypto` -- HMAC-SHA512 (access tokens), PBKDF2-SHA256 (API keys, empty salt), SHA-256 (cache keys), randomBytes (tokens), randomUUID (IDs).
- **Response data protection:** 3 interceptors for data source obfuscation, value redaction, performance logging.
- **Not present:** No rate limiting middleware (`@nestjs/throttler`), no CSRF, no XSS sanitization, no IP blocking, no brute-force protection.

**Location:**

- `apps/api/src/app/auth/` -- 5 authentication strategies
- `apps/api/src/guards/has-permission.guard.ts` -- permission guard
- `apps/api/src/decorators/has-permission.decorator.ts` -- permission decorator
- `libs/common/src/lib/permissions.ts` -- 65+ permission definitions
- `apps/api/src/main.ts:42,56-86` -- Helmet, CORS, ValidationPipe

---

### G16: Notifications

**Purpose:** Frontend-only notification system. No backend notifications (no email, SMS, push). Dialog-based alerts, snackbar toasts, and admin system messages.

**Implementation:**

- **Dialog notifications:** `NotificationService` wrapping `MatDialog` with 3 dialog types (alert, confirm, prompt). Used across 24 components.
- **Snackbar messages:** `MatSnackBar` in 12 frontend files (22 call sites). Key: `HttpResponseInterceptor` maps status codes to snackbar messages.
- **System messages:** Admin-configurable via `PROPERTY_SYSTEM_MESSAGE` in DB Property table. Feature-gated. Delivered as part of user profile response (polled, not pushed).

**Location:**

- `libs/ui/src/lib/notifications/` -- NotificationService, dialog components
- `apps/client/src/app/core/http-response.interceptor.ts` -- HTTP error → snackbar
- `apps/client/src/app/app.component.ts:214-233` -- system message display

---

### G17: Dependency Management

**Purpose:** NestJS Module System (backend) and Angular DI (frontend) as sole dependency management mechanisms. No custom IoC container.

**Implementation:**

- **Backend:** 59 `@Module()` declarations, 76 `@Injectable()` services. Standard module pattern (dominant). 5 factory providers (`useFactory`) for DataProviderInterfaces, DataEnhancers, OidcStrategy, RedisCacheModule, GhostfolioModule. `@Inject()` with string tokens for provider arrays and REQUEST. Framework `.forRoot()`/`.registerAsync()` for Bull, Config, EventEmitter, Schedule, ServeStatic, JWT, Cache.
- **Frontend:** 10 `providedIn: 'root'` services. No `inject()` function usage. Multi-providers for HTTP interceptors. `UserService` extends `ObservableStore` for state.

**Location:**

- `apps/api/src/app/app.module.ts` -- root NestJS module (38+ imports)
- `apps/api/src/services/data-provider/data-provider.module.ts` -- factory provider example
- `apps/api/src/app/portfolio/calculator/portfolio-calculator.factory.ts` -- manual factory

---

### G18: Configuration

**Purpose:** Two-tier configuration: static environment variables (read at startup) and dynamic runtime configuration via DB Property table.

**Implementation:**

- **Layer 1: `ConfigurationService`** wrapping `envalid.cleanEnv()` with 60 typed environment variables. 143 call sites across 43 backend files.
- **Layer 2: `PropertyService`** -- `Property` Prisma model (key/value). 19 defined property keys for runtime config (API keys, benchmarks, coupons, data gathering toggle, read-only mode, user signup, Stripe config, system messages). 35 call sites across 17 files.
- **Layer 3: Shared constants** in `libs/common/src/lib/config.ts` -- DEFAULT_CURRENCY (USD), DEFAULT_HOST, DEFAULT_PORT, cache TTLs, queue names, priorities, page sizes.
- **Layer 4: `@nestjs/config` ConfigModule** -- minimal usage (LOG_LEVELS in `main.ts` and `PrismaService` only).

**Location:**

- `apps/api/src/services/configuration/configuration.service.ts` -- env var config (60 vars)
- `apps/api/src/services/property/property.service.ts` -- runtime DB config (19 keys)
- `libs/common/src/lib/config.ts` -- shared constants + PROPERTY_* key constants
- `prisma/schema.prisma:173-176` -- Property model

---

### G19: Event Management

**Purpose:** Lightweight, synchronous, in-process publish/subscribe for decoupling domain mutations from side effects (cache invalidation, exchange rate initialization, data gathering triggers).

**Implementation:**

- **Library:** `@nestjs/event-emitter` (wraps `eventemitter2`). Registered via `EventEmitterModule.forRoot()`.
- **2 event types:**
  - `PortfolioChangedEvent` (`portfolio.changed`) -- listener removes Redis-cached portfolio snapshots.
  - `AssetProfileChangedEvent` (`assetProfile.changed`) -- listener detects new currencies, initializes exchange rates, triggers data gathering.
- **12 total emit sites** across 4 producers: `OrderService` (6), `AccountService` (3), `AccountBalanceService` (2), `UserService` (1).
- **Emission is synchronous** (`emit()`, not `emitAsync()`).

**Location:**

- `apps/api/src/events/` -- events module, event classes, listener classes
- `apps/api/src/app/order/order.service.ts` -- 6 emit sites
- `apps/api/src/app/account/account.service.ts` -- 3 emit sites
- `apps/api/src/app/account-balance/account-balance.service.ts` -- 2 emit sites
- `apps/api/src/app/user/user.service.ts:696` -- 1 emit site

---

### G20: Concurrency

**Purpose:** Data integrity during concurrent mutations, API rate limit protection, and duplicate job prevention. No explicit application-level locking.

**Implementation:**

- **Prisma transactions:** Interactive `$transaction(async (prisma) => {...})` for atomic market data replacement. Batched `$transaction([...promises])` for bulk upserts. One `$queryRawUnsafe` for raw SQL. No `SELECT FOR UPDATE` or isolation level overrides.
- **Bull queue rate limiting:** Data gathering queue limited to 1 job per 4 seconds.
- **Job deduplication:** Deterministic `jobId` based on symbol+date prevents duplicate processing.
- **Retry with exponential backoff:** 12 attempts starting at 1 minute for data gathering jobs.
- **Synchronous wait:** `job.finished()` blocks HTTP request until background worker completes on cache miss.
- **Not present:** No mutex, semaphore, distributed lock, optimistic locking, or advisory locks.

**Location:**

- `apps/api/src/services/market-data/market-data.service.ts:145-187,231-262` -- transactions
- `apps/api/src/services/queues/data-gathering/data-gathering.module.ts:21-24` -- rate limiter
- `libs/common/src/lib/config.ts:101-130` -- job options with retry

---

### G21: Parallelism

**Purpose:** Concurrent background job processing within a single Node.js process and parallel async I/O. No multi-process, multi-thread, or cluster-mode parallelism.

**Implementation:**

- **Bull queue processor concurrency:** Configurable via env vars, all default to 1. Event-loop-level concurrency (async job interleaving), not OS thread parallelism.
- **`Promise.all`/`Promise.allSettled`:** ~25+ usages for parallel async operations (data provider fetching, benchmark computations, data aggregation). 1 `Promise.allSettled` for resilient parallel quote fetching.
- **Single Node.js process.** Confirmed absent: `worker_threads`, `cluster`, `child_process`, `Worker()`.

**Location:**

- `libs/common/src/lib/config.ts:76-78` -- default concurrency constants
- `apps/api/src/services/queues/data-gathering/data-gathering.processor.ts` -- concurrency declarations
- `apps/api/src/services/data-provider/data-provider.service.ts` -- Promise.all examples

---

### G22: Documentation

**Purpose:** Manual markdown documentation and Storybook for UI components. No auto-generated API documentation.

**Implementation:**

- **No Swagger/OpenAPI** -- deliberately absent. Zero matches for `@nestjs/swagger`, `SwaggerModule`, `@ApiProperty`.
- **Markdown files:** `README.md` (project + public API), `DEVELOPMENT.md` (setup), `CHANGELOG.md` (changelog), `SECURITY.md` (vulnerability reporting).
- **Storybook 10.1.10** -- 21 UI component stories in `libs/ui/.storybook/`.
- **JSDoc/TSDoc minimal** -- ~52 `/**` blocks across 25 files (out of hundreds). Code relies on TypeScript types and naming.
- **Frontend API page** at `/api` -- interactive explorer for Ghostfolio Data Provider API (not auto-generated).

**Location:**

- `README.md`, `DEVELOPMENT.md`, `CHANGELOG.md`, `SECURITY.md`
- `libs/ui/.storybook/` -- Storybook configuration
- `apps/client/src/app/pages/api/` -- API explorer page

---

### G23: Datetime Management

**Purpose:** Date operations across the application using a single library with UTC-first strategy.

**Implementation:**

- **Primary library: `date-fns` v4.1.0** -- 68 import occurrences across 67 files (backend, frontend, shared). Supporting: `@date-fns/utc` v2.1.1, `chartjs-adapter-date-fns` v3.0.0.
- **No other date libraries** (no dayjs, moment, luxon).
- **Central date constants:** `DATE_FORMAT = 'yyyy-MM-dd'`, `DATE_FORMAT_MONTHLY`, `DATE_FORMAT_YEARLY`.
- **UTC normalization functions:** `getStartOfUtcDate`, `getToday`, `getUtc`, `getYesterday`, `resetHours` -- all use `Date.UTC()`.
- **Locale-aware formatting:** `getDateFormatString(aLocale)` using `Intl.DateTimeFormat`. 12 locale objects imported from `date-fns/locale`.
- **Angular Material date adapter:** `CustomDateAdapter extends NativeDateAdapter` with locale-aware format/parse. Week starts Monday.
- **Date range calculations:** `getIntervalFromDateRange()` converts codes (`1d`, `mtd`, `wtd`, `ytd`, `1y`, `5y`, `max`) to start/end intervals.
- **UTC-first strategy** -- no timezone library (`date-fns-tz`), operates in UTC on both backend and frontend.

**Location:**

- `libs/common/src/lib/helper.ts` -- core date utilities
- `libs/common/src/lib/calculation-helper.ts` -- date range intervals
- `apps/client/src/app/adapter/custom-date-adapter.ts` -- Angular Material adapter

---

### G24: File Upload

**Purpose:** Client-side-only file handling for portfolio import. No server-side file upload processing.

**Implementation:**

- **No backend file upload.** Confirmed absent: `@UploadedFile`, `FileInterceptor`, Multer, diskStorage. No multipart form data handling.
- **Browser-side flow:** `<input type="file">` via `document.createElement('input')` accepts JSON/CSV. `FileReader.readAsText()` reads files entirely in-browser. JSON parsed with `JSON.parse()`, CSV parsed by `ImportActivitiesService`.
- **Drag-and-drop:** `GfFileDropDirective` with `@HostListener('drop')` captures `event.dataTransfer.files`.
- **Server submission:** After client-side parsing, structured JSON data (not the file) is sent to `POST /api/v1/import`.

**Location:**

- `apps/client/src/app/pages/portfolio/activities/import-activities-dialog/import-activities-dialog.component.ts` -- import dialog with FileReader
- `apps/client/src/app/directives/file-drop/file-drop.directive.ts` -- drag-and-drop directive
- `apps/api/src/app/import/import.service.ts` -- server-side import (receives parsed JSON)

---

### G25: File Download

**Purpose:** Client-side file download via Blob API for portfolio JSON export and ICS calendar export. No server-side download endpoints.

**Implementation:**

- **`downloadAsFile()` helper** in `libs/common/src/lib/helper.ts:108-131` -- creates `Blob`, generates object URL via `URL.createObjectURL()`, triggers download via dynamically created `<a>` element.
- **JSON export flow:** Frontend calls `GET /api/v1/export`, receives JSON response, calls `downloadAsFile({ content, format: 'json' })`.
- **ICS export flow:** `IcsService` converts draft activities to VCALENDAR format, calls `downloadAsFile({ format: 'string', contentType: 'text/calendar' })`.
- **No server-side download endpoints** (no `Content-Disposition`, no `StreamableFile`, no binary streaming). No CSV export (JSON only).

**Location:**

- `libs/common/src/lib/helper.ts:108-131` -- downloadAsFile helper
- `apps/client/src/app/services/ics/ics.service.ts` -- ICS calendar generation
- `apps/api/src/app/export/export.controller.ts` -- backend export endpoint (returns JSON)

---

### G26: Feature Flags

**Purpose:** Controls feature availability via environment-variable flags, DB properties, user settings, and subscription-tier permission stripping. No third-party feature flag service, A/B testing, or gradual rollout.

**Implementation:**

- **Environment-variable flags (9):** `ENABLE_FEATURE_AUTH_GOOGLE`, `_OIDC`, `_AUTH_TOKEN`, `_FEAR_AND_GREED_INDEX`, `_GATHER_NEW_EXCHANGE_RATES`, `_READ_ONLY_MODE`, `_STATISTICS`, `_SUBSCRIPTION`, `_SYSTEM_MESSAGE`. Translated to global permissions in `InfoService` for frontend consumption.
- **Runtime DB properties:** `PROPERTY_IS_DATA_GATHERING_ENABLED`, `PROPERTY_IS_READ_ONLY_MODE`, `PROPERTY_IS_USER_SIGNUP_ENABLED`.
- **Per-user experimental features:** `isExperimentalFeatures` boolean in `UserSettings`. Used in 7 locations (1 backend placeholder, 6 frontend toggles).
- **Subscription-tier permission stripping:** Basic subscribers lose 8 permissions; Premium gain 4. Read-only mode strips all create/delete/update permissions.

**Location:**

- `apps/api/src/services/configuration/configuration.service.ts:43-51` -- ENABLE_FEATURE_* definitions
- `apps/api/src/app/info/info.service.ts:52-98` -- flags → global permissions
- `apps/api/src/app/user/user.service.ts:415-493` -- dynamic permission computation
- `libs/common/src/lib/permissions.ts` -- 65+ permission definitions

---

### G27: Other Technical Concerns (General)

#### Testing

**Jest 30.2.0** with `ts-jest`. Root `jest.config.ts` delegates to Nx. Coverage concentrated in portfolio calculator specs; minimal elsewhere. Commands: `npm test`, `npm run test:api`, `npm run test:common`, `npm run affected:test`.

#### Build/Bundling

**Nx 22.4.1** orchestrates builds. Backend: Webpack via `@nx/webpack`. Frontend: esbuild via `@nx/angular:browser-esbuild`. Post-build: `replace.build.mjs` replaces `{BUILD_TIMESTAMP}` placeholder. Bundle analysis: `webpack-bundle-analyzer`.

#### CI/CD

3 GitHub Actions workflows: (1) **Build code** (PR lint/format/test/build), (2) **Docker image CD** (multi-arch build on tag push), (3) **Extract locales** (auto-PR on push to main).

#### Network Resilience

Bull queue exponential backoff retry (12 attempts, 1 min start). Queue rate limiting (1/4s). HTTP timeout via `AbortSignal.timeout()`. No circuit breaker pattern.

#### ID Generation

`crypto.randomUUID()` from `node:crypto` in 3 backend services. Database uses Prisma's `@default(uuid())`.

#### Pagination

Offset-based using Prisma `skip`/`take`. `DEFAULT_PAGE_SIZE = 50`. Total count via `prisma.order.count()`. Dynamic sort column/direction. No cursor-based pagination.

#### Payment Processing

Stripe (`stripe` NPM package). Checkout session creation, callback verification, coupon redemption. No webhooks (callback-based).

#### Code Quality

ESLint 9.35.0 (flat config), Prettier 3.8.1 (import sorting), Husky 9.1.7 (pre-commit: affected lint + format check), EditorConfig.

#### Data Compression

**Not identified.** No gzip/brotli compression middleware in NestJS. No `compression` package. Relies on reverse proxy (if present) for compression.


---

## Section 2: Frontend Concerns

---

### F1: Client-Side Routing

**Purpose:** SPA routing with lazy loading, single auth guard, and centralized route definitions.

**Implementation:**

- **Angular Router** with 21 top-level route groups, all using `loadChildren()`/`loadComponent()` for lazy loading.
- **37 route definition files** (`*.routes.ts`). Root routes in `apps/client/src/app/app.routes.ts`.
- **Single class-based `AuthGuard`** implementing `canActivate`. Handles authentication checks, UTM redirects, view mode routing (ZEN/DEFAULT), language mismatch correction, public vs. private access.
- **`PageTitleStrategy`** extends Angular's `TitleStrategy` for dynamic page titles.
- **Centralized route definitions** in `libs/common/src/lib/routes/routes.ts` with `$localize` for localized paths.
- **`ModulePreloadService`** (custom `PreloadingStrategy`) exists but is currently unused.
- **No functional guards**, no `CanDeactivate`, `CanMatch`, `CanLoad`, or route resolvers.

**Location:**

- `apps/client/src/app/app.routes.ts` -- root route definitions
- `apps/client/src/app/core/auth.guard.ts:15-109` -- single AuthGuard
- `libs/common/src/lib/routes/routes.ts` -- centralized route definitions with i18n

---

### F2: Styling Architecture

**Purpose:** Angular Material M2 theming with Bootstrap utilities, Open Color palette, and CSS custom properties for dark/light theme support.

**Implementation:**

- **Angular Material 21.1.1** -- M2 theming (not M3). Custom theme defined via `mat.define-theme()` with primary (`$mat-teal`), tertiary (`$mat-blue`), and density `-2`.
- **Bootstrap 4.6.2** -- selective SCSS imports (reboot, grid, utilities) for utility classes only. No Bootstrap JS.
- **Open Color** v1.9.1 -- CSS color palette for supplementary colors.
- **CSS custom properties** for dark/light theme: `--dark-background`, `--dark-background-card`, `--dark-border`, `--light-*` variants. Theme toggle via `prefers-color-scheme` media query and user setting.
- **`ionViewWillEnter` lifecycle** used in some page components for Ionic integration.

**Location:**

- `apps/client/src/styles/` -- global SCSS (theme definitions, Bootstrap imports)
- `apps/client/src/app/app.component.scss` -- app-level styles with CSS custom properties

---

### F3: State Management

**Purpose:** Minimal, lightweight state management using `ObservableStore` for user state only. No NgRx/NGXS/Signals.

**Implementation:**

- **`@codewithdan/observable-store` v2.2.15** -- used exclusively by `UserService` for reactive user state. Single store instance.
- **`BehaviorSubject` pattern** in `UserService` for `stateChanged` observable.
- **`Subject`-based unsubscribe pattern** -- components use `private unsubscribeSubject = new Subject()` with `takeUntil()` in subscriptions and `ngOnDestroy()` calling `this.unsubscribeSubject.next()`.
- **Fetch-on-navigate pattern** -- most components fetch data in `ngOnInit()`/`ngOnChanges()` rather than maintaining global state.
- **No Angular Signals adoption** despite Angular 21.

**Location:**

- `apps/client/src/app/services/user/user.service.ts` -- ObservableStore-based user state

---

### F4: Form Management

**Purpose:** Angular Reactive Forms for complex forms with DTO validation bridge for consistent frontend/backend validation.

**Implementation:**

- **Angular Reactive Forms** (`FormBuilder`, `FormGroup`, `FormControl`) -- dominant pattern across all dialog and page forms.
- **DTO validation bridge** via `validateObjectForForm()` -- instantiates DTO classes with `plainToInstance`, runs `class-validator`'s `validate()`, maps errors to form control error state. Used in 8 dialog components.
- **Custom `AbstractMatFormField`** implementations for Angular Material custom form fields.
- **Minimal `ngModel` usage** -- a few toggle/checkbox bindings only.
- **No standalone form library** (no Formly, ngx-formly, etc.).

**Location:**

- `libs/common/src/lib/utils/form.util.ts` -- validateObjectForForm bridge
- Dialog components across `apps/client/src/app/components/` and `apps/client/src/app/pages/`

---

### F5: Fonts

**Purpose:** Self-hosted Inter font family for consistent typography without external font loading.

**Implementation:**

- **Inter font family** -- self-hosted woff2 files in `apps/client/src/assets/fonts/`.
- **`font-display: swap`** for non-blocking font loading.
- **No external font loading** (no Google Fonts CDN, no Adobe Fonts).
- Font face definitions in global SCSS styles.

**Location:**

- `apps/client/src/assets/fonts/` -- Inter woff2 files
- `apps/client/src/styles/` -- @font-face declarations

---

### F6: Icon Libraries

**Purpose:** Ionicons as exclusive icon library. No Material Icons.

**Implementation:**

- **Ionicons** via `@ionic/angular/standalone` -- sole icon library in the project.
- **No Material Icons** -- confirmed absent despite using Angular Material.
- Icons used as `<ion-icon>` elements throughout components.

**Location:**

- Component templates across `apps/client/` and `libs/ui/`

---

### F7: Animations/Transitions

**Purpose:** Minimal animation usage combining Angular Animations, CountUp.js, Chart.js animations, CSS transitions, and skeleton loading.

**Implementation:**

- **Angular Animations** (`@angular/animations`) -- used in 1 component only (minimal adoption).
- **CountUp.js** (`countup.js`) -- animated number counter for portfolio performance display.
- **Chart.js built-in animations** -- default chart animations in all Chart.js components.
- **CSS transitions** -- used sparingly for theme changes and interactive states.
- **ngx-skeleton-loader** -- skeleton loading placeholders while data loads.

**Location:**

- `apps/client/src/app/components/portfolio-performance/` -- CountUp.js usage
- `libs/ui/src/lib/` -- Chart.js components with animations
- Various components with `ngx-skeleton-loader`

---

### F8: Graphics (2D/3D)

**Purpose:** Chart.js-based data visualization with 6 chart components, treemap, annotations, and world map. No 3D graphics.

**Implementation:**

- **Chart.js 4.5.1** -- primary charting library. 6 chart components in `libs/ui/`:
  - Line chart (portfolio performance, benchmark comparison)
  - Treemap chart (`chartjs-chart-treemap`) for holdings visualization
  - Portfolio proportion chart (pie/donut) for allocation breakdown
  - Investment chart for timeline
  - World map chart using `svgmap` for geographic allocation
  - Fear & Greed chart
- **Plugins:** `chartjs-plugin-annotation` (reference lines), `chartjs-plugin-datalabels` (value labels).
- **No 3D graphics** -- no Three.js, WebGL, or Canvas 3D.

**Location:**

- `libs/ui/src/lib/line-chart/` -- line chart component
- `libs/ui/src/lib/treemap-chart/` -- treemap chart
- `libs/ui/src/lib/portfolio-proportion-chart/` -- proportion chart
- `libs/ui/src/lib/world-map-chart/` -- world map (svgMap)

---

### F9: Image Management

**Purpose:** Minimal image management. Entity logos proxied through backend, static assets, no optimization pipeline.

**Implementation:**

- **Entity logo proxy** -- `LogoService` on backend fetches company favicons via Google Favicon Service (`t0.gstatic.com`). Frontend displays via `<gf-entity-logo>` component.
- **Static assets** in `apps/client/src/assets/images/` -- screenshots, social preview, video preview.
- **No `NgOptimizedImage`** directive, no lazy loading, no `srcset`/responsive images, no CDN.

**Location:**

- `apps/api/src/app/logo/logo.service.ts` -- favicon proxy
- `libs/ui/src/lib/entity-logo/` -- logo display component
- `apps/client/src/assets/images/` -- static images

---

### F10: SEO

**Purpose:** Server-side SEO via middleware-injected meta tags, OpenGraph, Twitter Cards, and dynamic sitemap. No SSR/SSG.

**Implementation:**

- **`HtmlTemplateMiddleware`** -- intercepts non-API requests, reads `index.html`, injects dynamic `<meta>` tags (OG title, description, image, Twitter Cards) based on URL path. Static mapping of blog post paths to SEO metadata.
- **Dynamic sitemap** -- `SitemapService` generates XML sitemap with blog posts, public routes, and personal finance tools across all 13 locales.
- **`robots.txt`** -- static file allowing crawlers.
- **No SSR/SSG** -- no Angular Universal, no pre-rendering. SEO relies entirely on middleware meta tag injection.

**Location:**

- `apps/api/src/middlewares/html-template.middleware.ts` -- SEO meta tag injection
- `apps/api/src/app/endpoints/sitemap/sitemap.service.ts` -- multi-language sitemap
- `apps/client/src/robots.txt` -- robots file

---

### F11: Printing

**NOT IDENTIFIED.** No print-specific stylesheets, `@media print` rules, or print functionality found in the codebase.

---

### F12: Accessibility (a11y)

**Purpose:** Moderate accessibility via Angular Material built-in features, CDK a11y utilities, and ARIA attributes.

**Implementation:**

- **Angular Material built-in a11y** -- Material components provide default ARIA attributes, keyboard navigation, focus management.
- **CDK a11y:** `FocusMonitor` and `FocusKeyManager` used for focus management in custom components.
- **ARIA attributes** -- `aria-label`, `role` attributes on interactive elements.
- **Concern:** `<meta name="viewport" content="user-scalable=no">` prevents pinch-to-zoom, which is an accessibility issue for vision-impaired users.
- **No dedicated a11y testing** (no axe-core, pa11y, or Lighthouse CI for accessibility).

**Location:**

- Component templates across `apps/client/` and `libs/ui/`
- Angular Material components provide built-in a11y features

---

### F13: Other Technical Concerns (Frontend)

#### Browser Storage

- **`localStorage`** via `SettingsStorageService` for "stay signed in" preference.
- **`sessionStorage`** not used directly. Token storage via `TokenStorageService` (wraps both local and session storage based on user preference).
- **No IndexedDB** usage.

#### PWA/Service Worker

- Angular service worker (`ngsw-worker.js`). Two asset groups: `app` (prefetch) and `assets` (lazy). No `SwUpdate`/`SwPush` -- caching only, no push notifications or update prompts.
- Config: `apps/client/ngsw-config.json`.

#### Drag-and-Drop

- `GfFileDropDirective` (`[gfFileDrop]`) for file drop handling in import flow.

#### Keyboard Shortcuts

- `@HostListener('window:keydown')` in header component for global hotkeys.
- `@HostListener('document:keydown')` for navigation in assistant component.

#### Clipboard

- Programmatic clipboard access for copying access tokens, API keys, and share URLs.

#### Deep Linking

- URL query parameters (`dataSource`, `holdingDetailDialog`, `symbol`) trigger `HoldingDetailDialog` from `AppComponent.route.queryParams` subscription.

#### File Export

- Covered under G25 (File Download).

#### Theme Detection

- `window.matchMedia('(prefers-color-scheme: dark)').addListener(...)` for OS theme detection and reactive theme switching.


---

## Section 3: Backend Concerns

---

### B1: Entrypoints

**Purpose:** All mechanisms by which external systems, users, or processes can trigger execution within the backend.

**Implementation:**

- **33 REST API controllers** with **113 endpoint handler methods** across `apps/api/src/app/` (older flat modules) and `apps/api/src/app/endpoints/` (newer grouped endpoints).
- **5 cron jobs** via `@nestjs/schedule` in `CronService` -- hourly market data (random minute), 12-hourly exchange rates, daily tweet, daily analytics reset, weekly asset profile refresh.
- **2 Bull queue processors** -- `DataGatheringProcessor` (2 job types: GATHER_ASSET_PROFILE, GATHER_HISTORICAL_MARKET_DATA) and `PortfolioSnapshotProcessor` (1 job type: PORTFOLIO).
- **2 domain event listeners** -- `PortfolioChangedListener` (cache invalidation), `AssetProfileChangedListener` (exchange rate init + data gathering).
- **NestJS bootstrap** in `main.ts` with double-create pattern.
- **3 lifecycle hooks:** `PrismaService` (OnModuleInit/OnModuleDestroy), `DataProviderService` (OnModuleInit), `AppController` (constructor init).
- **Docker entrypoint:** `docker/entrypoint.sh` (migrate → seed → node main).
- **Prisma seed script:** `prisma/seed.mts` (creates 2 default tags).
- **Static file serving** with `HtmlTemplateMiddleware` for SEO meta tags.

**Location:**

- `apps/api/src/app/` and `apps/api/src/app/endpoints/` -- controllers
- `apps/api/src/services/cron/cron.service.ts` -- cron jobs
- `apps/api/src/services/queues/` -- queue processors
- `apps/api/src/events/` -- event listeners
- `apps/api/src/main.ts` -- bootstrap

---

### B2: Middleware

**Purpose:** Request/response interception, validation, security, and transformation via NestJS interceptors, guards, decorators, and Express middleware.

**Implementation:**

- **4 NestJS interceptors:** `TransformDataSourceInRequestInterceptor` (decode hex dataSource), `TransformDataSourceInResponseInterceptor` (encode dataSource), `RedactValuesInResponseInterceptor` (nullify financial values), `PerformanceLoggingInterceptor` (timing).
- **1 custom guard:** `HasPermissionGuard` reads `@HasPermission` metadata, checks `hasPermission(user.permissions, required)`, throws 403.
- **1 custom decorator:** `@HasPermission(permission)` sets metadata.
- **1 Express middleware:** `HtmlTemplateMiddleware` for SEO meta tag injection into `index.html`.
- **Global `ValidationPipe`** with whitelist + forbidNonWhitelisted.
- **Helmet CSP** (conditional on subscription feature).

**Location:**

- `apps/api/src/interceptors/` -- 4 interceptors
- `apps/api/src/guards/has-permission.guard.ts` -- permission guard
- `apps/api/src/decorators/has-permission.decorator.ts` -- permission decorator
- `apps/api/src/middlewares/html-template.middleware.ts` -- SEO middleware

---

### B3: Request Management

**Purpose:** HTTP request parsing, parameter extraction, and request context management.

**Implementation:**

- **Body parsing:** Express body parser with 10mb limit for JSON bodies.
- **Parameter extraction:** `@Body()`, `@Query()`, `@Param()`, `@Headers()` decorators (~210 usages across controllers).
- **Request context:** `@Inject(REQUEST)` with `RequestWithUser` type for accessing authenticated user data (27 usage sites).
- **Impersonation header:** `HEADER_KEY_IMPERSONATION` header enables admin impersonation of other users.
- **Timezone header:** `HEADER_KEY_TIMEZONE` header for geo-locating users by timezone.

**Location:**

- `apps/api/src/main.ts` -- body parser configuration
- All controller files under `apps/api/src/app/`

---

### B4: Request Routing

**Purpose:** URI-based API versioning, route organization, and static file serving.

**Implementation:**

- **URI versioning:** `app.enableVersioning({ defaultVersion: '1', type: VersioningType.URI })`. Default `/api/v1/`, explicit `@Version('2')` for 6 endpoints, `VERSION_NEUTRAL` for 4 endpoints.
- **33 controller routes** registered via `@Controller('path')` decorators.
- **Global prefix:** `app.setGlobalPrefix('api', { exclude: ['sitemap.xml', ...languageRoutes] })`.
- **`ServeStaticModule`** serves pre-built Angular client and Storybook as static files.
- **Dual endpoint organization:** Older flat modules under `app/` + newer grouped `app/endpoints/` (migration in progress).

**Location:**

- `apps/api/src/main.ts:43-55` -- versioning + prefix
- `apps/api/src/app/app.module.ts:107-134` -- ServeStaticModule

---

### B5: Response Management

**Purpose:** Response transformation via interceptors for data source obfuscation, value redaction, and performance logging.

**Implementation:**

- **`TransformDataSourceInResponseInterceptor`** -- post-processes all responses to encode `dataSource` enum values to hex strings for subscription obfuscation.
- **`RedactValuesInResponseInterceptor`** -- nullifies sensitive financial values (balance, fee, quantity, etc.) for restricted/impersonated views. Uses `redactAttributes` for recursive deep-object attribute replacement.
- **`PerformanceLoggingInterceptor`** -- logs handler execution time via `Logger.debug()`.
- **No response compression middleware** (no gzip/brotli at application level).
- **No global response transformer** -- individual controllers construct response objects manually.

**Location:**

- `apps/api/src/interceptors/transform-data-source-in-response/` -- data source encoding
- `apps/api/src/interceptors/redact-values-in-response/` -- value redaction
- `apps/api/src/interceptors/performance-logging/` -- timing

---

### B6: Public API Management

**Purpose:** External API exposure without Swagger/OpenAPI, with API-key authentication and application-level rate limiting for the Ghostfolio Data Provider.

**Implementation:**

- **No Swagger/OpenAPI** -- API documented manually in README.md with curl examples and parameter tables.
- **API key authentication** for Ghostfolio Data Provider API endpoints only. PBKDF2-hashed keys stored in DB.
- **Application-level rate limiting** via daily request counter (`dataProviderGhostfolioDailyRequests` in Analytics model). Not middleware-based rate limiting.
- **No `@nestjs/throttler`** or request-level rate limiting for regular endpoints.

**Location:**

- `apps/api/src/app/endpoints/data-providers/ghostfolio/ghostfolio.controller.ts` -- API-key-authenticated endpoints
- `apps/api/src/services/api-key/api-key.service.ts` -- API key hashing/verification

---

### B7: Caching

**Purpose:** Redis-based application cache with stale-while-revalidate pattern for portfolio snapshots and benchmarks.

**Implementation:**

- **Redis via `@keyv/redis`** through NestJS `CacheManager`. `CacheModule.registerAsync()` with `createKeyv()` Redis store.
- **`RedisCacheService`** provides typed `get/set/remove/reset` operations with TTL support.
- **5 cache key patterns:** `portfolio-snapshot-{userId}[-{filtersHash}]`, `quote-{dataSource}-{symbol}`, `benchmarks`, `statistics`, `health-{key}`.
- **Stale-while-revalidate** for portfolio snapshots: cached with infinite TTL but embedded expiration timestamp. On expiry, serves stale data while enqueuing background recomputation.
- **Benchmark caching:** Cached with `CACHE_TTL_INFINITE` and embedded TTL-based expiration.
- **Cache invalidation:** `PortfolioChangedListener` removes user's portfolio snapshots on domain events.
- **Health check:** RedisCacheService includes write/read/timeout verification.

**Location:**

- `apps/api/src/app/redis-cache/redis-cache.module.ts` -- cache module
- `apps/api/src/app/redis-cache/redis-cache.service.ts` -- cache service
- `apps/api/src/services/data-provider/data-provider.service.ts:425-530` -- quote caching
- `apps/api/src/services/benchmark/benchmark.service.ts` -- benchmark caching

---

### B8: Application Lifecycle

**Purpose:** Application startup initialization and database connection management via NestJS lifecycle hooks.

**Implementation:**

- **`PrismaService`** implements `OnModuleInit` (`$connect()`) and `OnModuleDestroy` (`$disconnect()`).
- **`DataProviderService`** implements `OnModuleInit` -- loads data source mapping from DB Property table.
- **`AppController`** constructor -- eagerly initializes exchange rate data.
- **No graceful shutdown** beyond Prisma `$disconnect()`. No explicit shutdown hooks for Redis or Bull queues.

**Location:**

- `apps/api/src/services/prisma/prisma.service.ts:36-44` -- DB connect/disconnect
- `apps/api/src/services/data-provider/data-provider.service.ts:52` -- OnModuleInit
- `apps/api/src/app/app.controller.ts:10-11` -- constructor init

---

### B9: DX Tools

**Purpose:** Developer experience tooling for debugging, database management, and code quality.

**Implementation:**

- **VS Code debug configurations** -- `Debug API` launch config for NestJS debugging via `npm run watch:server`.
- **Prisma Studio** -- database GUI via `npm run database:gui` on port 5555.
- **Husky 9.1.7** -- pre-commit hook running affected lint + format check.
- **npm scripts** -- comprehensive script set for build, serve, test, lint, format, database operations.
- **No NestJS REPL** -- no `createApplicationContext()` for interactive server exploration.

**Location:**

- `.vscode/` -- VS Code workspace settings and debug configurations
- `.husky/pre-commit` -- git hooks
- `package.json` -- npm scripts

---

### B10: Persistence

**Purpose:** PostgreSQL relational database via Prisma ORM with no repository abstraction.

**Implementation:**

- **Prisma 6.19.0** with PostgreSQL 15. **15 models, 10 enums, ~107 migrations.**
- **Data access pattern:** Controller → Service → Prisma (direct). No repository abstraction layer.
- **Standard CRUD:** `findMany`, `findFirst`, `findUnique`, `create`, `createMany`, `update`, `upsert`, `delete`, `deleteMany`, `count`.
- **Relation loading:** `include:` for eager loading, `select:` for partial fields.
- **Aggregate operations:** `groupBy` with `_count`, `aggregate`.
- **1 raw SQL usage:** `$queryRawUnsafe` in `DataProviderService` for market data granularity query.
- **2 transaction patterns:** Interactive `$transaction(async (prisma) => {...})` for atomic replace; batched `$transaction([...promises])` for bulk upserts.
- **Property model** as key-value runtime config store.

**Location:**

- `prisma/schema.prisma` -- database schema (15 models, 10 enums)
- `prisma/migrations/` -- ~107 migration files
- `prisma/seed.mts` -- database seeding
- `apps/api/src/services/prisma/prisma.service.ts` -- PrismaService

---

### B11: Search

**Purpose:** Symbol search via data provider delegation and database prefix filtering. No external search engine.

**Implementation:**

- **Data provider symbol search** -- `DataProviderService` delegates search queries to configured data providers, aggregates results.
- **Prisma `startsWith` filtering** -- case-insensitive prefix matching on `id`, `isin`, `name`, `symbol` fields for in-database symbol/order search.
- **No external search engine** -- no Elasticsearch, Algolia, MeiliSearch, or full-text search. No PostgreSQL `tsvector` or `LIKE` patterns.

**Location:**

- `apps/api/src/services/data-provider/data-provider.service.ts` -- search orchestration
- `apps/api/src/app/symbol/symbol.controller.ts` -- search endpoint
- `apps/api/src/app/order/order.service.ts:591-612` -- in-database search

---

### B12: Scheduling

**Purpose:** Cron-based scheduling for periodic background tasks.

**Implementation:**

- **`@nestjs/schedule` 6.0.1** with `ScheduleModule.forRoot()` and `@Cron()` decorators.
- **5 cron jobs** in `CronService`:
  1. **Hourly (random minute):** Gather 7 days of market data (if enabled).
  2. **Every 12 hours:** Reload exchange rate currencies.
  3. **Daily at 5 PM:** Tweet Fear & Greed Index (if subscriptions enabled).
  4. **Daily at midnight:** Reset user analytics counters (if subscriptions enabled).
  5. **Sundays at noon:** Refresh stale asset profiles (>60 days old).
- **Anti-thundering-herd:** Random minute computed once at class load: `new Date().getMinutes()`.

**Location:**

- `apps/api/src/services/cron/cron.service.ts` -- all 5 cron jobs
- `apps/api/src/services/cron/cron.module.ts` -- cron module

---

### B13: Queues/Jobs

**Purpose:** Asynchronous job processing via Redis-backed Bull queues for market data gathering and portfolio computation.

**Implementation:**

- **2 Bull queues** via `@nestjs/bull`:
  - **`DATA_GATHERING_QUEUE`:** Rate-limited (1/4s), 3 priority levels (HIGH/MEDIUM/LOW), 12-attempt exponential backoff (1 min start). Job types: `GATHER_ASSET_PROFILE`, `GATHER_HISTORICAL_MARKET_DATA`. Job deduplication via deterministic `jobId`.
  - **`PORTFOLIO_SNAPSHOT_COMPUTATION_QUEUE`:** Background (LOW priority, fire-and-forget) and synchronous (HIGH priority, `job.finished()` await) modes.
- **Producer services:** `DataGatheringService` and `PortfolioSnapshotService` wrap queue operations.
- **Admin job management:** List, delete, and promote (execute) jobs via admin endpoints. Filter by status.
- **Delisted asset handling:** `AssetProfileDelistedError` marks profile inactive and discards job.

**Location:**

- `apps/api/src/services/queues/data-gathering/` -- data gathering queue (processor, service, module)
- `apps/api/src/services/queues/portfolio-snapshot/` -- portfolio snapshot queue
- `libs/common/src/lib/config.ts:57-130` -- queue names, priorities, job options
- `apps/api/src/app/admin/queue/` -- admin queue management

---

### B14: Multi-tenancy

**NOT APPLICABLE.** Ghostfolio is a single-tenant application. All users share the same database and schema. User isolation is via `userId` foreign keys on data models, not separate schemas or databases.

---

### B15: Health Checks

**Purpose:** Application health monitoring for database, Redis, and data providers.

**Implementation:**

- **Custom health endpoints** (not using `@nestjs/terminus`):
  - `GET /api/v1/health` -- checks PostgreSQL (Prisma) and Redis (cache write/read/timeout). Returns 200 or 503.
  - `GET /api/v1/health/data-provider/:dataSource` -- per-provider health check.
  - `GET /api/v1/health/data-enhancer/:name` -- per-enhancer health check.
- **Docker health checks** on all 3 containers (app, postgres, redis) in `docker-compose.yml`.
- **No `/readiness` or `/liveness` differentiation** -- single health endpoint serves both purposes.

**Location:**

- `apps/api/src/app/health/health.controller.ts` -- health endpoints
- `apps/api/src/app/health/health.service.ts` -- health check logic
- `docker/docker-compose.yml` -- Docker health checks

---

### B16: Data Streaming

**NOT IDENTIFIED.** No server-sent events (`@Sse`), WebSocket gateways, GraphQL subscriptions, or streaming response patterns. All data transfer is request/response-based REST.

---

### B17: Other Technical Concerns (Backend)

#### Database Seeding

`prisma/seed.mts` creates 2 default tags (`EMERGENCY_FUND`, `EXCLUDE_FROM_ANALYSIS`) via `createMany({ skipDuplicates: true })`.

#### Soft Delete

Only `SymbolProfile` has an `isActive` boolean flag functioning as soft delete. All other models use hard delete (`deleteMany`, `delete`).

#### Static File Serving

`ServeStaticModule.forRoot()` with 2 registrations: (1) Angular client from `dist/apps/client`, (2) Storybook. `HtmlTemplateMiddleware` intercepts HTML requests for SEO meta tag injection.

#### Data Masking/Redaction

`RedactValuesInResponseInterceptor` nullifies financial values for impersonated/restricted views. `TransformDataSourceInResponseInterceptor` obfuscates data source identifiers.

#### Rate Limiting

No middleware-based rate limiting (`@nestjs/throttler` absent). Only application-level daily request counter for Ghostfolio Data Provider API and Bull queue rate limiter (1 job/4s).

#### Performance Logging

`PerformanceLoggingInterceptor` and `@LogPerformance` decorator log execution time via `Logger.debug()`.

#### Session Management

No server-side sessions. Authentication is stateless JWT (180-day expiry) with no refresh token mechanism.


---

## Summary

### Classification Counts

| Section | Identified | Not Identified | Not Applicable | Total |
|---|---|---|---|---|
| **Section 1: General Concerns (G1-G27)** | 24 | 3 | 0 | 27 |
| **Section 2: Frontend Concerns (F1-F13)** | 12 | 1 | 0 | 13 |
| **Section 3: Backend Concerns (B1-B17)** | 15 | 1 | 1 | 17 |
| **Total** | **51** | **5** | **1** | **57** |

### Not Identified

| ID | Area | Notes |
|---|---|---|
| G8 | Data Backup | No backup mechanism; export is user-level only |
| G11 | Error Tracking | No external error reporting service |
| G13 | Telemetry | No APM, distributed tracing, or observability pipeline |
| F11 | Printing | No print stylesheets or print functionality |
| B16 | Data Streaming | No SSE, WebSocket, or streaming patterns |

**Note:** G27 sub-item "Data Compression" is also not identified (no compression middleware), but G27 as a whole is classified as Identified since it covers multiple sub-topics.

### Not Applicable

| ID | Area | Notes |
|---|---|---|
| B14 | Multi-tenancy | Single-tenant application; user isolation via foreign keys only |

### Detailed Identification per Section

#### Section 1: General Concerns

| ID | Area | Status |
|---|---|---|
| G1 | Frameworks / Meta Frameworks | Identified |
| G2 | Environment Variables / Secrets | Identified |
| G3 | Communication | Identified |
| G4 | Data Validation | Identified |
| G5 | Data Serialization | Identified |
| G6 | Data Mapping | Identified |
| G7 | Data Synchronization | Identified |
| G8 | Data Backup | **Not Identified** |
| G9 | i18n/l10n | Identified |
| G10 | User Analytics | Identified |
| G11 | Error Tracking | **Not Identified** |
| G12 | Error Handling | Identified |
| G13 | Telemetry | **Not Identified** |
| G14 | Logging | Identified |
| G15 | Security | Identified |
| G16 | Notifications | Identified |
| G17 | Dependency Management | Identified |
| G18 | Configuration | Identified |
| G19 | Event Management | Identified |
| G20 | Concurrency | Identified |
| G21 | Parallelism | Identified |
| G22 | Documentation | Identified |
| G23 | Datetime Management | Identified |
| G24 | File Upload | Identified |
| G25 | File Download | Identified |
| G26 | Feature Flags | Identified |
| G27 | Other Technical Concerns | Identified |

#### Section 2: Frontend Concerns

| ID | Area | Status |
|---|---|---|
| F1 | Client-Side Routing | Identified |
| F2 | Styling Architecture | Identified |
| F3 | State Management | Identified |
| F4 | Form Management | Identified |
| F5 | Fonts | Identified |
| F6 | Icon Libraries | Identified |
| F7 | Animations/Transitions | Identified |
| F8 | Graphics (2D/3D) | Identified |
| F9 | Image Management | Identified |
| F10 | SEO | Identified |
| F11 | Printing | **Not Identified** |
| F12 | Accessibility (a11y) | Identified |
| F13 | Other Technical Concerns | Identified |

#### Section 3: Backend Concerns

| ID | Area | Status |
|---|---|---|
| B1 | Entrypoints | Identified |
| B2 | Middleware | Identified |
| B3 | Request Management | Identified |
| B4 | Request Routing | Identified |
| B5 | Response Management | Identified |
| B6 | Public API Management | Identified |
| B7 | Caching | Identified |
| B8 | Application Lifecycle | Identified |
| B9 | DX Tools | Identified |
| B10 | Persistence | Identified |
| B11 | Search | Identified |
| B12 | Scheduling | Identified |
| B13 | Queues/Jobs | Identified |
| B14 | Multi-tenancy | **Not Applicable** |
| B15 | Health Checks | Identified |
| B16 | Data Streaming | **Not Identified** |
| B17 | Other Technical Concerns | Identified |
