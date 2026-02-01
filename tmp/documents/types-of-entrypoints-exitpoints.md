# Ghostfolio -- Types of Entrypoints and Exit Points

**Version:** 2.234.0

---

## 1. Entrypoint Types

Entrypoints are locations in code where external systems, users, or processes can trigger execution within an application.

---

### 1.1 REST API Controllers

The primary application entrypoint type. NestJS controllers using `@Controller()` with HTTP method decorators (`@Get`, `@Post`, `@Put`, `@Delete`, `@Patch`). All endpoints are prefixed with `/api/` and URI-versioned (default `/api/v1/`, some `/api/v2/`). 33 controller files with ~95+ endpoint methods.

**Sub-patterns:**

| Sub-pattern | Description |
|---|---|
| **Older flat module controllers** | Controllers under `apps/api/src/app/{domain}/` -- the original pattern, ~22 modules |
| **Newer grouped endpoint controllers** | Controllers under `apps/api/src/app/endpoints/{domain}/` -- migration in progress, 11 groups |
| **Version-2 endpoints** | Methods decorated with `@Version('2')` for `/api/v2/` paths (portfolio performance, Ghostfolio data provider) |
| **Version-neutral endpoints** | Methods with `@Version(VERSION_NEUTRAL)` bypassing versioning -- sitemap, OAuth callbacks, web manifest |
| **JWT-authenticated endpoints** | Standard pattern: `@UseGuards(AuthGuard('jwt'), HasPermissionGuard)` + `@HasPermission(...)` |
| **API-key-authenticated endpoints** | `@UseGuards(AuthGuard('api-key'), HasPermissionGuard)` -- Ghostfolio data provider only |
| **Public/unauthenticated endpoints** | No guards -- health check, info, public portfolio, logo proxy, benchmarks |
| **Non-JSON response endpoints** | Sitemap XML (`application/xml`), logo images (binary), web manifest |

**Code patterns:**

- Controller declarations with `@Controller('path')` and HTTP method decorators
- Guard combination: `@UseGuards(AuthGuard('jwt'), HasPermissionGuard)` with `@HasPermission(permissions.xxx)`
- `@Inject(REQUEST)` for accessing `RequestWithUser` user context
- `ValidationPipe` globally with `whitelist: true` and `forbidNonWhitelisted: true`

**Example files:**

- `apps/api/src/app/order/order.controller.ts`
- `apps/api/src/app/admin/admin.controller.ts`
- `apps/api/src/app/endpoints/benchmarks/benchmarks.controller.ts`
- `apps/api/src/app/endpoints/ai/ai.controller.ts`
- `apps/api/src/app/endpoints/data-providers/ghostfolio/ghostfolio.controller.ts`

---

### 1.2 OAuth/OIDC Browser-Redirect Callbacks

Three browser-redirect callback endpoints that receive redirects from external authentication/payment providers after user authorization. All respond with `response.redirect()`, not JSON.

| Callback | Route | Auth | External System |
|---|---|---|---|
| Google OAuth | `GET /api/auth/google/callback` | `AuthGuard('google')` | Google OAuth 2.0 |
| OIDC | `GET /api/auth/oidc/callback` | `AuthGuard('oidc')` | Configurable OIDC provider |
| Stripe Checkout | `GET /api/v1/subscription/stripe/callback` | None (unauthenticated) | Stripe Checkout |

**Code patterns:**

- `@Version(VERSION_NEUTRAL)` on OAuth callbacks (bypasses `/v1/` prefix)
- Passport guards delegate token exchange to strategy's `validate()` method
- Stripe callback verifies via `stripe.checkout.sessions.retrieve(checkoutSessionId)`
- OIDC uses custom in-memory `OidcStateStore` with 10-minute expiry

**Example files:**

- `apps/api/src/app/auth/auth.controller.ts:80-135`
- `apps/api/src/app/subscription/subscription.controller.ts:94-113`
- `apps/api/src/app/auth/google.strategy.ts`
- `apps/api/src/app/auth/oidc.strategy.ts`
- `apps/api/src/app/auth/oidc-state.store.ts`

**Note:** There are no true webhook receivers (no server-to-server push handlers, no HMAC signature verification for incoming webhooks).

---

### 1.3 Scheduled Cron Jobs

Five cron jobs defined via `@Cron()` decorators from `@nestjs/schedule`, all in a single service class. These fire on a time-based schedule.

| Schedule | Purpose | Condition |
|---|---|---|
| Every hour at random minute | Gather 7 days of market data | `PROPERTY_IS_DATA_GATHERING_ENABLED` |
| Every 12 hours | Reload exchange rate currencies | None |
| Every day at 5 PM | Tweet Fear & Greed Index | `ENABLE_FEATURE_SUBSCRIPTION` |
| Every day at midnight | Reset user analytics | `ENABLE_FEATURE_SUBSCRIPTION` |
| Every Sunday at noon | Refresh stale asset profiles (>60 days) | `PROPERTY_IS_DATA_GATHERING_ENABLED` |

**Code patterns:**

- `@Cron(CronExpression.XXX)` or `@Cron('custom expression')`
- Random minute computed once at class load time to prevent thundering herd
- Some jobs gated by runtime feature flags or database properties

**Example files:**

- `apps/api/src/services/cron/cron.service.ts:32-69`
- `apps/api/src/services/cron/cron.module.ts`

---

### 1.4 Bull Queue Job Processors

Two Redis-backed Bull queue processors that consume asynchronous jobs. These execute when jobs are enqueued by producer services.

| Queue | Processor | Job Types |
|---|---|---|
| `DATA_GATHERING_QUEUE` | `DataGatheringProcessor` | `GATHER_ASSET_PROFILE`, `GATHER_HISTORICAL_MARKET_DATA` |
| `PORTFOLIO_SNAPSHOT_COMPUTATION_QUEUE` | `PortfolioSnapshotProcessor` | `PORTFOLIO` |

**Code patterns:**

- `@Processor(QUEUE_NAME)` on class, `@Process({ name, concurrency })` on methods
- Rate limiting: data gathering queue limited to 1 job per 4 seconds
- Configurable concurrency via environment variables
- Exponential backoff retry (12 attempts starting at 1 minute) for data gathering
- `AssetProfileDelistedError` handling -- marks profile inactive, discards job

**Example files:**

- `apps/api/src/services/queues/data-gathering/data-gathering.processor.ts`
- `apps/api/src/services/queues/portfolio-snapshot/portfolio-snapshot.processor.ts`
- `apps/api/src/services/queues/data-gathering/data-gathering.module.ts`

---

### 1.5 In-Process Domain Event Listeners

Two event listener classes using `@OnEvent()` from `@nestjs/event-emitter`. These react to domain events emitted synchronously within the same process.

| Event | Listener | Action |
|---|---|---|
| `portfolio.changed` | `PortfolioChangedListener` | Invalidates Redis-cached portfolio snapshots for the user |
| `assetProfile.changed` | `AssetProfileChangedListener` | Detects new currencies, initializes exchange rates, triggers data gathering |

**Code patterns:**

- `@OnEvent(EventName.getName())` decorator
- Listeners registered via `EventsModule` providers
- `EventEmitterModule.forRoot()` in root AppModule

**Example files:**

- `apps/api/src/events/portfolio-changed.listener.ts`
- `apps/api/src/events/asset-profile-changed.listener.ts`
- `apps/api/src/events/events.module.ts`

---

### 1.6 NestJS Application Bootstrap

The API server bootstrap in `main.ts` using `NestFactory.create()` with Express adapter. Configures CORS, URI versioning, global prefix, validation pipe, body parser, Helmet CSP, and starts listening.

**Code patterns:**

- Double `NestFactory.create()` pattern: first to read `ConfigService` for log levels, second with those levels applied
- `app.enableVersioning({ defaultVersion: '1', type: VersioningType.URI })`
- `app.setGlobalPrefix('api', { exclude: ['sitemap.xml', ...languageRoutes] })`
- `app.useGlobalPipes(new ValidationPipe(...))`
- `ServeStaticModule.forRoot()` for serving pre-built Angular client

**Example files:**

- `apps/api/src/main.ts:23-123`
- `apps/api/src/app/app.module.ts`

---

### 1.7 NestJS Module Lifecycle Hooks

Services implementing `OnModuleInit` and `OnModuleDestroy` for initialization and cleanup during application startup/shutdown.

| Service | Hook | Purpose |
|---|---|---|
| `PrismaService` | `onModuleInit` / `onModuleDestroy` | Database connect/disconnect |
| `DataProviderService` | `onModuleInit` | Load data source mapping from DB Property table |
| `AppController` | Constructor | Initialize exchange rate data |

**Code patterns:**

- `implements OnModuleInit, OnModuleDestroy`
- `$connect()` / `$disconnect()` for Prisma
- Constructor-time eager initialization in `AppController`

**Example files:**

- `apps/api/src/services/prisma/prisma.service.ts:36-44`
- `apps/api/src/services/data-provider/data-provider.service.ts:52`
- `apps/api/src/app/app.controller.ts:10-11`

---

### 1.8 Docker Container Entrypoint

Shell script entrypoint that sequentially runs database migrations, seeds the database, and starts the Node.js server.

**Code patterns:**

- `npx prisma migrate deploy` -> `npx prisma db seed` -> `exec node main`
- `CMD [ "/ghostfolio/entrypoint.sh" ]` in Dockerfile

**Example files:**

- `docker/entrypoint.sh`
- `Dockerfile:66`

---

### 1.9 Prisma Database Seed Script

Standalone TypeScript file (`.mts`) that creates initial data (two default tags) using a direct `PrismaClient` instance, invoked by `prisma db seed`.

**Code patterns:**

- `new PrismaClient()` (standalone, not via NestJS DI)
- `prisma.tag.createMany({ data: [...], skipDuplicates: true })`

**Example files:**

- `prisma/seed.mts`
- `.config/prisma.ts`

---

### 1.10 Static File Serving with HTML Template Middleware

NestJS serves the pre-built Angular client as static files via `@nestjs/serve-static`. A middleware intercepts non-API, non-file requests to inject dynamic SEO meta tags into `index.html`.

**Code patterns:**

- `ServeStaticModule.forRoot({ exclude: [...], rootPath: join(__dirname, '..', 'client') })`
- `HtmlTemplateMiddleware` applied to `*wildcard` routes
- Static mapping of blog post paths to SEO metadata

**Example files:**

- `apps/api/src/app/app.module.ts:107-134`
- `apps/api/src/middlewares/html-template.middleware.ts`

---

### 1.11 Angular Client Bootstrap

Async IIFE that fetches `/api/v1/info` before Angular bootstraps via `bootstrapApplication()`. The response is stored on `window.info` for global access.

**Code patterns:**

- `await fetch('/api/v1/info')` before any Angular initialization
- `bootstrapApplication(GfAppComponent, { providers: [...] })`
- Service worker registration (production only)
- No `APP_INITIALIZER` tokens -- pre-bootstrap fetch instead

**Example files:**

- `apps/client/src/main.ts:43-107`

---

### 1.12 Angular Route Definitions

37 route definition files (`*.routes.ts`) using two lazy loading mechanisms: `loadChildren` for route groups and `loadComponent` for leaf components. Route paths centrally defined in `libs/common/src/lib/routes/routes.ts` with i18n support via `$localize`.

**Code patterns:**

- `loadChildren: () => import('./path').then(m => m.routes)`
- `loadComponent: () => import('./path').then(c => c.Component)`
- Single `AuthGuard` applied to nearly all routes
- Parameterized routes (`:id`), wildcard catch-all (`**`)
- `ModulePreloadService` (custom `PreloadingStrategy`, currently unused)

**Example files:**

- `apps/client/src/app/app.routes.ts`
- `apps/client/src/app/pages/portfolio/portfolio-page.routes.ts`
- `libs/common/src/lib/routes/routes.ts`

---

### 1.13 Angular Route Guard

Single class-based `AuthGuard` implementing `canActivate`. Handles authentication checks, UTM redirects, view mode routing (ZEN/DEFAULT), language mismatch correction, and public vs. private route access.

**Code patterns:**

- `canActivate(route: ActivatedRouteSnapshot)` returning `Promise<boolean>`
- Fetches user via `UserService.get()`
- No `CanDeactivate`, `CanMatch`, `CanLoad`, or functional guards

**Example files:**

- `apps/client/src/app/core/auth.guard.ts:15-109`

---

### 1.14 Angular HTTP Interceptors

Two HTTP interceptors registered as multi-providers at bootstrap. These intercept all outgoing/incoming HTTP traffic between the frontend and backend.

| Interceptor | Purpose |
|---|---|
| `AuthInterceptor` | Attaches JWT Bearer token and impersonation headers to requests |
| `HttpResponseInterceptor` | Per-status-code error handling (401->login, 403->snackbar, 429->rate limit, 500->generic) |

**Example files:**

- `apps/client/src/app/core/auth.interceptor.ts`
- `apps/client/src/app/core/http-response.interceptor.ts`

---

### 1.15 Frontend DOM Event Listeners

Angular `@HostListener` decorators for keyboard events, drag-drop handling, and focus management. Also `window.matchMedia()` for theme detection.

**Code patterns:**

- `@HostListener('window:keydown', ['$event'])` for hotkeys
- `@HostListener('document:keydown', ['$event'])` for navigation
- `@HostListener('drop', ['$event'])` for file drop (via `gfFileDrop` directive)
- `window.matchMedia('(prefers-color-scheme: dark)').addListener(...)` for theme reactivity

**Example files:**

- `apps/client/src/app/components/header/header.component.ts:74`
- `libs/ui/src/lib/assistant/assistant.component.ts:89`
- `apps/client/src/app/directives/file-drop/file-drop.directive.ts`
- `apps/client/src/app/app.component.ts:261`

---

### 1.16 Frontend Timers

Timer-based execution triggers in the Angular frontend. Used sparingly for UI delays and input debouncing.

| Pattern | Usage | Count |
|---|---|---|
| `setTimeout()` | Deferred UI updates (zero-delay change detection, 300ms page reloads) | ~11 |
| `interval()` (RxJS) | 5-second countdown timer on subscription interstitial skip button | 1 |
| `debounceTime()` (RxJS) | Search/autocomplete input throttling (300-500ms) | ~8 |

**Example files:**

- `apps/client/src/app/components/subscription-interstitial-dialog/subscription-interstitial-dialog.component.ts:69`
- `libs/ui/src/lib/assistant/assistant.component.ts:220`

---

### 1.17 Frontend Query Parameter Deep-Link Trigger

`AppComponent` subscribes to `route.queryParams` and opens a `HoldingDetailDialog` when specific query parameters (`dataSource`, `holdingDetailDialog`, `symbol`) are present. Enables deep-linking to holding detail views via URL.

**Example files:**

- `apps/client/src/app/app.component.ts:91-104`

---

### 1.18 Service Worker (PWA)

Angular service worker (`ngsw-worker.js`) registered at bootstrap for PWA offline caching. Two asset groups: `app` (prefetch) and `assets` (lazy). No `SwUpdate` or `SwPush` -- caching only, no push notifications or update prompts.

**Example files:**

- `apps/client/ngsw-config.json`
- `apps/client/src/main.ts:75-78`

---

### 1.19 Build-Time Post-Processing Script

Standalone `.mjs` script run with `node` after production build. Replaces `{BUILD_TIMESTAMP}` placeholder in compiled client bundle with actual build time.

**Example files:**

- `replace.build.mjs`

---

## 2. Exit Point Types

Exit points are locations in code where the application initiates communication with external systems or resources.

---

### 2.1 Native `fetch()` -- Financial Data Provider REST Calls

The dominant backend HTTP pattern. Uses Node.js built-in `fetch()` with `AbortSignal.timeout()` for request timeouts. Each data provider service calls `fetch()` directly -- no shared HTTP wrapper.

**Code patterns:**

- `fetch(url, { headers, signal: AbortSignal.timeout(configuredTimeout) }).then(res => res.json())`
- Query parameters via `URLSearchParams`
- Error handling catches `AbortError`/`TimeoutError` specifically
- API keys passed via headers or query parameters per provider convention

**Target systems:** CoinGecko, EOD Historical Data, Financial Modeling Prep, Ghostfolio Data Provider, RapidAPI

**Example files:**

- `apps/api/src/services/data-provider/coingecko/coingecko.service.ts:68`
- `apps/api/src/services/data-provider/eod-historical-data/eod-historical-data.service.ts:110`
- `apps/api/src/services/data-provider/financial-modeling-prep/financial-modeling-prep.service.ts:94`
- `apps/api/src/services/data-provider/ghostfolio/ghostfolio.service.ts:55`
- `apps/api/src/services/data-provider/rapid-api/rapid-api.service.ts:145`

---

### 2.2 Native `fetch()` -- Data Enhancer REST Calls

Same `fetch()` pattern used by data enhancer services to augment asset profiles with additional metadata (FIGI identifiers, ETF holdings, sector/country allocations).

**Target systems:** OpenFIGI (POST), Trackinsight

**Example files:**

- `apps/api/src/services/data-provider/data-enhancer/openfigi/openfigi.service.ts:45`
- `apps/api/src/services/data-provider/data-enhancer/trackinsight/trackinsight.service.ts:63`

---

### 2.3 Native `fetch()` -- Web Scraper (Manual Data Provider)

Unique `fetch()` variant that scrapes arbitrary user-configured URLs. URL and selector stored per-symbol in the database (`scraperConfiguration`). Supports HTML scraping (via `cheerio`) and JSON extraction (via `jsonpath`).

**Target systems:** User-configured arbitrary external URLs

**Example files:**

- `apps/api/src/services/data-provider/manual/manual.service.ts:279`

---

### 2.4 Native `fetch()` -- Statistics and Infrastructure Calls

`fetch()` calls for community statistics, favicon proxying, and uptime monitoring.

**Target systems:** Docker Hub API, GitHub (API + HTML scraping), Better Stack uptime, Google Favicon Service

**Example files:**

- `apps/api/src/app/info/info.service.ts:154-306`
- `apps/api/src/app/logo/logo.service.ts:46`

---

### 2.5 Third-Party SDK Clients

NPM libraries that internally manage their own HTTP connections. The application instantiates SDK client objects and calls their methods.

| SDK | Library | Target System |
|---|---|---|
| Yahoo Finance | `yahoo-finance2` | Yahoo Finance APIs |
| Alpha Vantage | `alphavantage` | Alpha Vantage API |
| Google Sheets | `google-spreadsheet` | Google Sheets API |
| Stripe | `stripe` | Stripe Payments API |
| Twitter/X | `twitter-api-v2` | Twitter/X API |
| OpenRouter AI | `@openrouter/ai-sdk-provider` + `ai` | OpenRouter LLM API |

**Code patterns:**

- SDK client instantiation in constructor or service initialization
- Method calls on SDK objects (e.g., `this.yahooFinance.quote()`, `this.stripe.checkout.sessions.create()`)
- SDK-managed timeouts (no `AbortSignal.timeout()`)

**Example files:**

- `apps/api/src/services/data-provider/yahoo-finance/yahoo-finance.service.ts:44`
- `apps/api/src/app/subscription/subscription.service.ts:35`
- `apps/api/src/services/twitter-bot/twitter-bot.service.ts:26`
- `apps/api/src/app/endpoints/ai/ai.service.ts:52`
- `apps/api/src/services/data-provider/google-sheets/google-sheets.service.ts:201`

---

### 2.6 Passport OAuth/OIDC Outgoing Requests

Passport strategies that make outgoing HTTP requests as part of OAuth/OIDC flows (token exchange, user info retrieval, OIDC discovery).

| Strategy | Library | Target System |
|---|---|---|
| Google OAuth | `passport-google-oauth20` | Google OAuth 2.0 endpoints |
| OIDC | `passport-openidconnect` | Configurable OIDC provider |

OIDC also includes a direct `fetch()` call to `${issuer}/.well-known/openid-configuration` for endpoint discovery.

**Example files:**

- `apps/api/src/app/auth/google.strategy.ts`
- `apps/api/src/app/auth/auth.module.ts:84`

---

### 2.7 PostgreSQL via Prisma ORM

All relational database access through `PrismaService` (extends `PrismaClient`). Services inject `PrismaService` and call model methods directly -- no repository abstraction.

**Sub-patterns:**

| Sub-pattern | Description |
|---|---|
| **Standard CRUD** | `findMany`, `findFirst`, `findUnique`, `create`, `createMany`, `update`, `upsert`, `delete`, `deleteMany`, `count` |
| **Relation loading** | `include:` for eager loading related models, `select:` for partial field selection |
| **Nested writes** | `connect`, `connectOrCreate`, `disconnect`, `set` for relation management |
| **Aggregate operations** | `groupBy` with `_count`, `aggregate` with `_count`/`_min` |
| **Raw SQL** | One `$queryRawUnsafe` call with string-interpolated SQL (market data granularity query) |
| **Interactive transaction** | `$transaction(async (prisma) => {...})` for atomic multi-step operations (1 usage) |
| **Batched transaction** | `$transaction([...promises])` for batched upserts (1 usage) |
| **Key-value config store** | `Property` model used as runtime key-value store for dynamic configuration |

**Example files:**

- `apps/api/src/services/prisma/prisma.service.ts`
- `apps/api/src/services/market-data/market-data.service.ts`
- `apps/api/src/app/order/order.service.ts`
- `apps/api/src/services/data-provider/data-provider.service.ts:247-257` (raw SQL)
- `apps/api/src/services/property/property.service.ts`

---

### 2.8 Redis Application Cache

Application-level key-value cache backed by Redis via `@keyv/redis` through NestJS `CacheManager`. Provides typed get/set/delete operations with TTL support.

**Code patterns:**

- `CacheModule.registerAsync()` with `createKeyv()` Redis store
- `redisCacheService.set(key, value, ttl)` / `.get(key)` / `.remove(key)` / `.reset()`
- Cache keys: `portfolio-snapshot-{userId}`, `quote-{dataSource}-{symbol}`, `benchmarks`, `statistics`
- Portfolio snapshots cached with infinite TTL but embedded expiration timestamp

**Example files:**

- `apps/api/src/app/redis-cache/redis-cache.module.ts`
- `apps/api/src/app/redis-cache/redis-cache.service.ts`
- `apps/api/src/services/data-provider/data-provider.service.ts:425-530`

---

### 2.9 Redis Bull Job Queues (Producer Side)

Job production to two Redis-backed Bull queues with priority-based scheduling, rate limiting, and deduplication.

**Sub-patterns:**

| Pattern | Queue | Priority | Await? | Context |
|---|---|---|---|---|
| Single asset profile gather | `DATA_GATHERING_QUEUE` | HIGH | No | Order creation, admin |
| Bulk asset profile gather | `DATA_GATHERING_QUEUE` | MEDIUM/LOW | Bulk | Admin batch, weekly cron |
| Priority-stratified bulk historical data | `DATA_GATHERING_QUEUE` | HIGH/MED/LOW | Bulk | Hourly cron, admin |
| Forced single-symbol re-gather | `DATA_GATHERING_QUEUE` | HIGH | No | Admin, watchlist, event listener |
| Fire-and-forget post-import gathering | `DATA_GATHERING_QUEUE` | HIGH | No | Import, order update |
| Background portfolio re-computation | `PORTFOLIO_SNAPSHOT_COMPUTATION_QUEUE` | LOW | No | Expired cache hit |
| Synchronous portfolio computation | `PORTFOLIO_SNAPSHOT_COMPUTATION_QUEUE` | HIGH | Yes (`job.finished()`) | Cache miss |

**Code patterns:**

- `this.queue.add(name, data, opts)` for single jobs
- `this.queue.addBulk(jobs)` for bulk enqueue
- `jobId` for deduplication
- Producer wrapped in service classes (`DataGatheringService`, `PortfolioSnapshotService`)

**Example files:**

- `apps/api/src/services/queues/data-gathering/data-gathering.service.ts`
- `apps/api/src/services/queues/portfolio-snapshot/portfolio-snapshot.service.ts`
- `apps/api/src/app/portfolio/calculator/portfolio-calculator.ts:1134-1151`

---

### 2.10 In-Process Domain Event Emission

Synchronous event emission via `EventEmitter2.emit()`. Two event types, emitted from 4 services across 11 total emit sites.

| Event | Payload | Emit Sites | Triggered By |
|---|---|---|---|
| `portfolio.changed` | `{ userId }` | 11 | Order/account/balance CRUD, user settings change |
| `assetProfile.changed` | `{ dataSource, symbol, currency }` | 1 | Order creation |

**Code patterns:**

- `this.eventEmitter.emit(EventName.getName(), new EventInstance({...}))`
- Synchronous (not `emitAsync`)
- Chain: EventEmitter -> Listener -> Redis cache invalidation / Bull queue job

**Example files:**

- `apps/api/src/app/order/order.service.ts:91,235,244,270,318,896`
- `apps/api/src/app/account/account.service.ts:115,132,241`
- `apps/api/src/app/account-balance/account-balance.service.ts:70,87`
- `apps/api/src/app/user/user.service.ts:696`

---

### 2.11 Angular `HttpClient` to Backend API

Frontend-only exit point. Angular `HttpClient` used exclusively through centralized service classes (`DataService`, `AdminService`) for all communication with the Ghostfolio backend API. Not external service calls.

**Code patterns:**

- `this.http.get<Type>('/api/v1/endpoint', { params })`
- Centralized in `DataService` (~60 methods) and `AdminService`
- One raw `fetch('/api/v1/info')` at pre-bootstrap

**Example files:**

- `libs/ui/src/lib/services/data.service.ts`
- `libs/ui/src/lib/services/admin.service.ts`
- `apps/client/src/main.ts:44`

---

### 2.12 Local File System I/O (Read-Only)

Backend reads from the local filesystem for loading bundled static assets. All use `readFileSync`/`readdirSync` at startup or per-request for template interpolation. No file writes.

| Purpose | Function | File |
|---|---|---|
| XLF translation files | `readdirSync` + `readFileSync` | `apps/api/src/services/i18n/i18n.service.ts` |
| `index.html` templates | `readFileSync` | `apps/api/src/middlewares/html-template.middleware.ts` |
| `sitemap.xml` | `readFileSync` | `apps/api/src/app/endpoints/sitemap/sitemap.controller.ts` |
| `site.webmanifest` | `readFileSync` | `apps/api/src/app/endpoints/assets/assets.controller.ts` |

---

### 2.13 Local Node.js Crypto Operations

All cryptographic operations use Node.js built-in `node:crypto` module. No external KMS or signing services.

| Operation | Function | Purpose |
|---|---|---|
| `createHmac('sha512', salt)` | Password hashing | User authentication |
| `pbkdf2Sync(key, '', 100000, 64, 'sha256')` | API key hashing | API key verification |
| `createHash('sha256')` | Cache key hashing | Redis key generation |
| `randomBytes(length)` | Random string generation | Token generation |
| `randomUUID()` | UUID generation | Demo user creation |

**Example files:**

- `apps/api/src/app/user/user.service.ts:53,79`
- `apps/api/src/services/api-key/api-key.service.ts:6,44`
- `apps/api/src/app/redis-cache/redis-cache.service.ts:9,63`

---

## 3. Types NOT Present

The following entrypoint and exit point types were explicitly searched for and confirmed absent:

### Entrypoints not present

| Type | Search Result |
|---|---|
| GraphQL resolvers | No `*.resolver.ts`, `@nestjs/graphql`, `.graphql` files |
| WebSocket gateways | No `@WebSocketGateway`, `@SubscribeMessage`, `socket.io` |
| Server-Sent Events | No `@Sse`, `text/event-stream` |
| gRPC methods | No `@GrpcMethod` |
| NestJS microservice patterns | No `@MessagePattern`, `@EventPattern`, `ClientProxy` |
| Swagger/OpenAPI | No `@nestjs/swagger`, `SwaggerModule` |
| Custom CLI commands | No `commander`, `yargs`, `oclif`, `NestFactory.createApplicationContext()` |
| Webhook receivers | No HMAC verification, no server-to-server push handlers |
| Route resolvers (Angular) | No `Resolve` interface, no `resolve:` in route definitions |
| Web Workers | No `new Worker()`, `worker_threads` |
| Push notifications | No `SwPush`, `webpush`, FCM |
| Polling intervals | No `setInterval` or periodic data refresh |

### Exit points not present

| Type | Search Result |
|---|---|
| Email/SMS services | No nodemailer, SendGrid, SES, Twilio |
| Cloud storage | No S3, GCS, Azure Blob |
| External logging/APM | No Sentry, DataDog, New Relic, Elastic APM |
| PDF/document generation | No PDF libraries |
| External KMS/Vault | No cloud signing services |
| Message brokers (Kafka, NATS, RabbitMQ, MQTT) | No external message broker clients |
| Redis Pub/Sub | Not used (Redis used only for caching and Bull queues) |
| Child process spawning | No `child_process`, `fork`, `spawn` |

---

## 4. Summary

### Entrypoint types (19)

| # | Type | Location |
|---|---|---|
| 1 | REST API Controllers (6 sub-patterns) | Backend |
| 2 | OAuth/OIDC Browser-Redirect Callbacks (3) | Backend |
| 3 | Scheduled Cron Jobs (5) | Backend |
| 4 | Bull Queue Job Processors (2 queues, 3 handlers) | Backend |
| 5 | In-Process Domain Event Listeners (2) | Backend |
| 6 | NestJS Application Bootstrap | Backend |
| 7 | NestJS Module Lifecycle Hooks (3) | Backend |
| 8 | Docker Container Entrypoint | Infrastructure |
| 9 | Prisma Database Seed Script | Infrastructure |
| 10 | Static File Serving with HTML Template Middleware | Backend |
| 11 | Angular Client Bootstrap (pre-fetch + bootstrapApplication) | Frontend |
| 12 | Angular Route Definitions (37 files, loadChildren/loadComponent) | Frontend |
| 13 | Angular Route Guard (single AuthGuard) | Frontend |
| 14 | Angular HTTP Interceptors (2) | Frontend |
| 15 | Frontend DOM Event Listeners (@HostListener, matchMedia) | Frontend |
| 16 | Frontend Timers (setTimeout, interval, debounceTime) | Frontend |
| 17 | Frontend Query Parameter Deep-Link Trigger | Frontend |
| 18 | Service Worker (PWA caching) | Frontend |
| 19 | Build-Time Post-Processing Script | Infrastructure |

### Exit point types (13)

| # | Type | Location |
|---|---|---|
| 1 | Native `fetch()` -- Financial Data Provider REST Calls | Backend |
| 2 | Native `fetch()` -- Data Enhancer REST Calls | Backend |
| 3 | Native `fetch()` -- Web Scraper (Manual Data Provider) | Backend |
| 4 | Native `fetch()` -- Statistics and Infrastructure Calls | Backend |
| 5 | Third-Party SDK Clients (6 SDKs) | Backend |
| 6 | Passport OAuth/OIDC Outgoing Requests | Backend |
| 7 | PostgreSQL via Prisma ORM (8 sub-patterns) | Backend |
| 8 | Redis Application Cache | Backend |
| 9 | Redis Bull Job Queues (Producer Side, 7 sub-patterns) | Backend |
| 10 | In-Process Domain Event Emission | Backend |
| 11 | Angular `HttpClient` to Backend API | Frontend |
| 12 | Local File System I/O (Read-Only) | Backend |
| 13 | Local Node.js Crypto Operations | Backend |
