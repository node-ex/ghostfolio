# Software Patterns Report -- Ghostfolio

**Version:** 2.234.0

## Overview

- **Total patterns identified:** 57
- **Architectural styles:** 7
- **Architectural patterns (backend):** 14
- **Architectural patterns (frontend):** 13
- **Enterprise integration patterns:** 13
- **Design patterns (well-known GoF):** 5
- **Custom patterns:** 12
- **Cross-component patterns:** 11
- **Anti-patterns / inconsistencies observed:** 7
- **Components analysed:** api (NestJS backend), client (Angular frontend), common (shared library), ui (Angular component library)

---

## Architectural Styles

### 1. Nx Monorepo

- **Scope:** System-wide
- **Description:** Single-repository, multi-project workspace managed by Nx 22.4.1. Two deployable applications (`apps/api`, `apps/client`) and two shared libraries (`libs/common`, `libs/ui`) following the standard Nx convention where applications are thin entry points and libraries carry reusable logic.
- **Evidence:** `nx.json` configures build orchestration, caching, affected commands, and generator defaults. `tsconfig.base.json` defines path aliases (`@ghostfolio/api/*`, `@ghostfolio/client/*`, `@ghostfolio/common/*`, `@ghostfolio/ui/*`). Strictly unidirectional dependency graph: `api -> common`, `client -> common`, `client -> ui -> common`.
- **Components:** api, client, common, ui
- **Trade-offs observed:** Strong code sharing via `common` library enables consistent types and validation across the stack. However, the Nx module boundary enforcement uses wildcard tags (`sourceTag: '*'`), relying on convention rather than tooling to maintain dependency direction.

### 2. Client-Server Separation

- **Scope:** System-wide
- **Description:** Strict separation of Angular SPA frontend and NestJS API backend as independently buildable projects communicating exclusively via HTTP REST. In development, the Angular dev server proxies API requests. In production, the NestJS server serves the pre-built Angular client as static files.
- **Evidence:** `apps/client/proxy.conf.json` proxies `/api` and `/assets` to `http://0.0.0.0:3333`. `ServeStaticModule.forRoot()` in `app.module.ts:107-130` serves the compiled Angular client. The multi-stage `Dockerfile` builds both apps independently in the builder stage.
- **Components:** api, client
- **Trade-offs observed:** Single-container deployment simplifies operations but means the API server doubles as a static file server. No reverse proxy layer (Nginx/Caddy) for request routing or compression.

### 3. Modular Monolith (Backend)

- **Scope:** Per-component: api
- **Description:** The NestJS backend is organized as a modular monolith — a single deployable application composed of 33+ cohesive, self-contained domain modules. Each module encapsulates its own controller, service, and dependencies via NestJS's `@Module()` decorator. The application deploys as a single Node.js process.
- **Evidence:** `AppModule` imports 35+ domain modules (`app.module.ts:59-141`). Two organizational patterns coexist: 22 flat domain modules under `app/` and 11 newer grouped modules under `app/endpoints/` (migration in progress). Docker entrypoint runs `exec node main` — single process deployment.
- **Components:** api
- **Trade-offs observed:** Module boundaries are explicit via NestJS's import/export system, but some modules re-register cross-domain services as local providers (e.g., `AccountBalanceService` in `OrderModule`) rather than importing the owning module, creating tighter coupling. The dual organization pattern (flat vs. grouped endpoints) creates navigational inconsistency.

### 4. Single-Page Application (Frontend)

- **Scope:** Per-component: client
- **Description:** Angular SPA with client-side routing, universal lazy loading, and a 100% standalone component architecture (zero NgModules for application code). Pre-bootstrap data fetch provides ambient configuration before Angular initializes.
- **Evidence:** `bootstrapApplication(GfAppComponent, {...})` in `main.ts:61`. All 20 top-level routes use `loadChildren()`/`loadComponent()` in `app.routes.ts`. Zero `@NgModule` decorators in `apps/client/`.
- **Components:** client
- **Trade-offs observed:** Pre-bootstrap `fetch('/api/v1/info')` stored on `window.info` is effective but bypasses Angular's `APP_INITIALIZER` mechanism, making it less discoverable and harder to test.

### 5. REST API Architecture

- **Scope:** Per-component: api
- **Description:** URI-versioned RESTful API with resource-oriented endpoints, global prefix, strict input validation, and multi-strategy authentication. 33 controllers expose ~95+ endpoint methods.
- **Evidence:** `app.enableVersioning({ defaultVersion: '1', type: VersioningType.URI })` at `main.ts:43-46`. Global prefix `api` at `main.ts:47-55`. Global `ValidationPipe` with whitelist and forbidNonWhitelisted at `main.ts:56-62`. CORS enabled at `main.ts:42`.
- **Components:** api
- **Trade-offs observed:** No Swagger/OpenAPI documentation — the API is documented manually in README.md. No middleware-level rate limiting (`@nestjs/throttler` is absent).

### 6. Progressive Web Application (Frontend)

- **Scope:** Per-component: client
- **Description:** The Angular frontend is a PWA with service worker registration (production-only), offline caching via two asset groups (prefetch for core resources, lazy for assets), and mobile-first design with Ionic Angular integration.
- **Evidence:** `ServiceWorkerModule.register('ngsw-worker.js', { enabled: environment.production })` at `main.ts:75-78`. `ngsw-config.json` defines `app` (prefetch) and `assets` (lazy) asset groups. Ionic Angular (`provideIonicAngular()`) at bootstrap.
- **Components:** client
- **Trade-offs observed:** No `SwUpdate` or `SwPush` — caching only, no update notifications or push notifications. The PWA is lightweight but does not take advantage of advanced service worker features.

### 7. Containerized Three-Tier Deployment

- **Scope:** System-wide (infrastructure)
- **Description:** Three-container Docker Compose stack: Ghostfolio application (API + static client), PostgreSQL 15, and Redis. Multi-stage Docker build for both `linux/amd64`, `linux/arm/v7`, and `linux/arm64`. Security hardened with capability dropping and non-root execution.
- **Evidence:** `docker/docker-compose.yml` defines three services with health checks, `cap_drop: ALL`, and `no-new-privileges`. Multi-stage `Dockerfile` compiles in builder stage, copies to runtime stage running as `node` user. `entrypoint.sh` runs `prisma migrate deploy` → `prisma db seed` → `exec node main`.
- **Components:** api, client (infrastructure)
- **Trade-offs observed:** Single application container serves both API and static files without a reverse proxy. The startup sequence runs database migrations synchronously, which can be slow on large migration sets.

---

## Architectural Patterns

### Backend Patterns

#### 1. Two-Tier Layering (Controller → Service → Prisma)

- **Scope:** Per-component: api
- **Well-known name:** Simplified Layered Architecture (intentionally without Repository abstraction)
- **Problem solved:** Separates HTTP concerns (request parsing, validation, guards) from business logic and data access
- **Implementation:** Controllers handle HTTP-level concerns and delegate to services. Services contain all business logic and call `PrismaService` directly. No repository abstraction exists — a search for `*repository*` and `*repo*` returned zero matches.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Controller | `apps/api/src/app/order/order.controller.ts` | HTTP concerns, guard composition, delegation |
  | Service | `apps/api/src/app/order/order.service.ts` | Business logic + direct Prisma queries |
  | Data access | `apps/api/src/services/prisma/prisma.service.ts` | Thin `PrismaClient` wrapper, no abstraction |

- **Variations:** None — the pattern is uniform across all 33 controllers
- **Usage frequency:** Ubiquitous
- **Components:** api

#### 2. Declarative Permission Guard (Decorator + Guard + Centralized Permission Set)

- **Scope:** Per-component: api (permissions shared cross-component via common)
- **Well-known name:** Attribute-Based Access Control (ABAC) via Metadata
- **Problem solved:** Decouples permission checking from controller logic. Each endpoint declares its required permission as metadata; a generic guard reads the metadata and checks against the user's dynamically-computed permission set.
- **Implementation:** Three participants: (1) `@HasPermission(permission)` decorator attaches permission string via `SetMetadata`, (2) `HasPermissionGuard` reads metadata via `Reflector` and checks `hasPermission(user.permissions, required)`, (3) centralized `permissions` constant with 65+ named permissions mapped to 4 roles.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Decorator | `apps/api/src/decorators/has-permission.decorator.ts` | Metadata attachment |
  | Guard | `apps/api/src/guards/has-permission.guard.ts:14-38` | Permission verification |
  | Permission registry | `libs/common/src/lib/permissions.ts` | 65+ permissions, 4 roles |

- **Variations:** None
- **Usage frequency:** Ubiquitous — 63 occurrences across 20 controllers
- **Components:** api, common

#### 3. Interceptor Pipeline (Data Source Obfuscation + Value Redaction)

- **Scope:** Per-component: api
- **Well-known name:** Chain of Responsibility / Pipeline Filter
- **Problem solved:** Cross-cutting response/request transformations without polluting business logic: data source obfuscation for subscription enforcement, monetary value redaction for restricted views, and performance timing.
- **Implementation:** Four composable interceptors applied per-endpoint via stacked `@UseInterceptors()` decorators. A single endpoint can have up to 3 interceptors.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Request decoder | `apps/api/src/interceptors/transform-data-source-in-request/` | Decodes obfuscated data sources |
  | Response encoder | `apps/api/src/interceptors/transform-data-source-in-response/` | Hex-encodes data source names |
  | Value redactor | `apps/api/src/interceptors/redact-values-in-response/` | Nullifies financial values for restricted views |
  | Performance timer | `apps/api/src/interceptors/performance-logging/` | Dual-mode: interceptor + method decorator |

- **Variations:** `@LogPerformance` method decorator repackages the interceptor concept for non-HTTP service methods
- **Usage frequency:** Common — 50 `@UseInterceptors` usages across 14 controllers
- **Components:** api

#### 4. Data Provider Facade + Strategy + Factory Provider

- **Scope:** Per-component: api
- **Well-known name:** Facade + Strategy + Factory
- **Problem solved:** Hides the complexity of 9 different financial data providers behind a single unified service. Callers request data by `DataSource` enum; the facade routes to the correct provider. Providers are interchangeable and configurable at runtime via DB-stored mapping.
- **Implementation:** Three participants: (1) `DataProviderInterface` defines the strategy contract with 8 methods, (2) `DataProviderModule` factory provider assembles 9 implementations into an injectable array, (3) `DataProviderService` facade routes requests via `getDataProvider()` with runtime DB-stored mapping support. Same pattern applied for 3 data enhancers.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Strategy interface | `apps/api/src/services/data-provider/interfaces/data-provider.interface.ts` | 8-method contract |
  | Factory provider | `apps/api/src/services/data-provider/data-provider.module.ts:46-80` | Assembles 9 providers as array |
  | Facade | `apps/api/src/services/data-provider/data-provider.service.ts:39-158` | Routing, caching, aggregation |
  | Concrete strategies | `yahoo-finance.service.ts`, `coingecko.service.ts`, etc. (9 total) | Provider implementations |

- **Variations:** Data Enhancers use the same pattern with `DataEnhancerInterface` and 3 implementations
- **Usage frequency:** Ubiquitous — all market data flows through this facade
- **Components:** api

#### 5. Portfolio Calculator — Template Method + Factory

- **Scope:** Per-component: api
- **Well-known name:** Template Method (GoF) + Factory (GoF)
- **Problem solved:** Common framework for portfolio performance computation with 4 interchangeable calculation strategies (MWR, ROAI, ROI, TWR) that vary only in the core calculation logic.
- **Implementation:** Abstract base class `PortfolioCalculator` (~1200 lines) with 3 abstract methods. `PortfolioCalculatorFactory` (injectable service) creates the correct concrete calculator via `switch` on `PerformanceCalculationType`. Calculators are ephemeral objects (not DI-managed singletons).
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Abstract template | `apps/api/src/app/portfolio/calculator/portfolio-calculator.ts:61-100` | Base with 3 abstract methods (lines 173, 645, 818) |
  | Factory | `apps/api/src/app/portfolio/calculator/portfolio-calculator.factory.ts:22-107` | `switch` on calculation type |
  | Concrete strategies | `calculator/roai/`, `calculator/mwr/`, `calculator/roi/`, `calculator/twr/` | 4 implementations |

- **Variations:** None
- **Usage frequency:** Common — every portfolio performance, holdings, and dividend calculation
- **Components:** api

#### 6. X-Ray Rules — Template Method + Strategy (Second Application)

- **Scope:** Per-component: api
- **Well-known name:** Template Method (GoF) + Strategy (GoF)
- **Problem solved:** Pluggable portfolio risk analysis rules with a common evaluation framework. Each rule implements its own evaluation logic, category, configuration, and thresholds.
- **Implementation:** Abstract base class `Rule<T extends RuleSettings>` with 5 abstract methods. 16 concrete rule implementations across 8 risk categories (account cluster, asset class cluster, currency cluster, economic market, regional market, fees, emergency fund, liquidity).
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Abstract rule | `apps/api/src/models/rule.ts:16-82` | 5 abstract methods |
  | Concrete rules | `apps/api/src/models/rules/` (16 files) | Risk category implementations |

- **Variations:** Each rule has configurable thresholds via user settings
- **Usage frequency:** Occasional — X-Ray portfolio analysis feature only
- **Components:** api

#### 7. In-Process Domain Events (Observer)

- **Scope:** Per-component: api
- **Well-known name:** Observer / Domain Events
- **Problem solved:** Decouples command-side services (order, account, user mutations) from side-effect handling (cache invalidation, exchange rate initialization, data gathering). Prevents circular dependencies between services.
- **Implementation:** 2 event types (`PortfolioChangedEvent`, `AssetProfileChangedEvent`) as simple POJOs with `static getName()`. 4 producer services emit via `EventEmitter2.emit()` (12 total emit sites). 2 listeners decorated with `@OnEvent()`.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Events | `apps/api/src/events/portfolio-changed.event.ts` | POJO event classes |
  | Emitters | `order.service.ts` (6), `account.service.ts` (3), `account-balance.service.ts` (2), `user.service.ts` (1) | 12 emission sites |
  | Listeners | `apps/api/src/events/portfolio-changed.listener.ts`, `asset-profile-changed.listener.ts` | Side-effect handlers |

- **Variations:** Emission is synchronous (not async). Events serve as an anti-corruption boundary preventing circular service dependencies.
- **Usage frequency:** Common — 12 emission sites across core mutation flows
- **Components:** api

#### 8. Queue/Worker (Producer-Consumer with Priority)

- **Scope:** Per-component: api
- **Well-known name:** Producer-Consumer with Priority Queues
- **Problem solved:** Offloads slow, rate-limited operations to background workers with priority stratification, deduplication, retry with exponential backoff, and both fire-and-forget and synchronous-wait modes.
- **Implementation:** 2 Redis-backed Bull queues: `DATA_GATHERING_QUEUE` (rate-limited 1/4s, 3 priority levels) and `PORTFOLIO_SNAPSHOT_COMPUTATION_QUEUE` (background + synchronous modes). Producer services (`DataGatheringService`, `PortfolioSnapshotService`) wrap enqueue logic.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Producers | `apps/api/src/services/queues/data-gathering/data-gathering.service.ts` | Priority-stratified enqueue |
  | Consumers | `apps/api/src/services/queues/data-gathering/data-gathering.processor.ts` | Decorated `@Processor` + `@Process` |
  | Configuration | `libs/common/src/lib/config.ts:101-119` | Retry, backoff, dedup, rate limit settings |

- **Variations:** Portfolio snapshot queue supports dual mode: LOW priority fire-and-forget (background) and HIGH priority with `job.finished()` await (synchronous)
- **Usage frequency:** Common — hourly cron + on-demand admin/user triggers
- **Components:** api

#### 9. Dual Configuration (Static Environment + Dynamic DB Properties)

- **Scope:** Per-component: api
- **Well-known name:** Two-Tier Configuration
- **Problem solved:** Separates immutable deployment-time configuration from runtime-mutable admin configuration.
- **Implementation:** `ConfigurationService` validates ~60 environment variables at startup via `envalid`. `PropertyService` wraps a Prisma `Property` key-value table with typed accessors for ~20 runtime config keys. The two tiers are complementary: infrastructure concerns vs. business/admin concerns.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Static config | `apps/api/src/services/configuration/configuration.service.ts:18-116` | `envalid` validation, ~60 env vars |
  | Dynamic config | `apps/api/src/services/property/property.service.ts:11-61` | DB Property table, ~20 keys |

- **Variations:** None
- **Usage frequency:** Ubiquitous — `ConfigurationService` in ~30 consumers; `PropertyService` in ~15 consumers
- **Components:** api

#### 10. Factory Provider for Collection Injection

- **Scope:** Per-component: api
- **Well-known name:** Factory Provider
- **Problem solved:** Assembles collections of strategy implementations into injectable arrays under named tokens, enabling the Strategy/Facade patterns.
- **Implementation:** NestJS `useFactory` providers in 5 locations: `DataProviderModule` (9 providers), `GhostfolioModule` (8 providers), `DataEnhancerModule` (3 enhancers), `AuthModule` (conditional OIDC strategy), `RedisCacheModule` (cache configuration).
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Collection factory | `data-provider.module.ts:46-80` | Assembles 9 providers as array |
  | Enhancer factory | `data-enhancer.module.ts:31-36` | Assembles 3 enhancers as array |
  | Conditional factory | `auth.module.ts:42-118` | OIDC strategy: created or null based on feature flag |

- **Variations:** Auth factory returns `null` when feature is disabled (conditional instantiation)
- **Usage frequency:** Occasional — 5 factories, but underpin the most architecturally significant subsystems
- **Components:** api

#### 11. Passport Auth Strategy Pattern

- **Scope:** Per-component: api
- **Well-known name:** Strategy Pattern (via Passport.js)
- **Problem solved:** Multiple authentication mechanisms (JWT, Google OAuth, OIDC, API key) through a uniform guard interface.
- **Implementation:** 4 strategies extending `PassportStrategy()` mixin. JWT strategy adds analytics upsert on every request. OIDC strategy is conditionally constructed via factory provider. Controllers select strategies via `@UseGuards(AuthGuard('jwt'))`.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | JWT | `apps/api/src/app/auth/jwt.strategy.ts:18-85` | Primary auth with analytics |
  | Google OAuth | `apps/api/src/app/auth/google.strategy.ts:12-47` | OAuth 2.0 flow |
  | OIDC | `apps/api/src/app/auth/auth.module.ts:42-117` | Conditional via factory |
  | API key | `apps/api/src/services/api-key/api-key.service.ts` | PBKDF2-hashed verification |

- **Variations:** JWT strategy upserts analytics on every request (project-specific extension)
- **Usage frequency:** Ubiquitous — JWT on every authenticated request
- **Components:** api

#### 12. HTML Template Middleware (SEO Meta Injection)

- **Scope:** Per-component: api
- **Well-known name:** Middleware-based Template Interpolation
- **Problem solved:** Injects route-specific SEO metadata into the SPA's `index.html` for social media crawlers and search engines.
- **Implementation:** Express middleware with static URL-to-metadata mapping, multi-locale `index.html` loading via `readFileSync`, and placeholder interpolation.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Middleware | `apps/api/src/middlewares/html-template.middleware.ts` | URL matching + template interpolation |

- **Variations:** None
- **Usage frequency:** Rare in code (single middleware), but fires on every non-API page request
- **Components:** api

#### 13. Scheduled Tasks with Runtime Feature Guards

- **Scope:** Per-component: api
- **Well-known name:** Cron + Feature Guard
- **Problem solved:** Periodic background operations that must be individually toggleable without redeployment.
- **Implementation:** `CronService` with 5 `@Cron()` decorated methods. Each checks runtime conditions (DB properties or env feature flags) before executing. Random minute offset prevents thundering herd.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Cron service | `apps/api/src/services/cron/cron.service.ts:19-70` | 5 jobs with runtime guards |

- **Variations:** None
- **Usage frequency:** Common — 5 jobs running continuously
- **Components:** api

#### 14. Modular Encapsulation

- **Scope:** Per-component: api
- **Well-known name:** Module Pattern
- **Problem solved:** Controls dependency visibility across domain areas via explicit import/export declarations.
- **Implementation:** Each `@Module()` declares controllers, providers, imports (other modules), and exports (services made available to importers). Interceptor modules are imported as first-class dependencies rather than registered globally.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Domain module | `apps/api/src/app/order/order.module.ts:21-40` | 12 imports, exports OrderService |
  | Endpoint module | `apps/api/src/app/endpoints/watchlist/watchlist.module.ts:16-31` | 9 imports, no exports |

- **Variations:** Some modules re-register cross-domain services as local providers instead of importing the owning module
- **Usage frequency:** Ubiquitous — every feature area
- **Components:** api

### Frontend Patterns

#### 1. Module-Free Standalone Component Architecture

- **Scope:** Per-component: client, ui
- **Well-known name:** Standalone Components
- **Problem solved:** Eliminates `NgModule` overhead, making dependencies explicit per-component and enabling fine-grained lazy loading.
- **Implementation:** Zero `@NgModule` decorators in `apps/client/`. 110 components in client and 39 in ui all use standalone mode. Root bootstraps via `bootstrapApplication()`.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Root component | `apps/client/src/app/app.component.ts:46` | Standalone with explicit imports |
  | Page components | `apps/client/src/app/pages/home/home-page.component.ts:31` | Each declares its imports |

- **Variations:** One legacy `@NgModule` remains in `libs/ui/src/lib/notifications/notification.module.ts`
- **Usage frequency:** Ubiquitous — 149/149 components
- **Components:** client, ui

#### 2. Smart/Presentational Component Split

- **Scope:** Cross-component: client, ui
- **Well-known name:** Container/Presentational Pattern
- **Problem solved:** Separates data-fetching logic from rendering logic, improving reusability and testability.
- **Implementation:** Presentational components in `libs/ui/` accept data via `@Input()` and emit events via `@Output()` with no service injections. Smart components in `apps/client/src/app/components/` inject services and pass data down. The split is enforced by Nx library boundary — `libs/ui/` cannot import from `apps/client/`.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Presentational | `libs/ui/src/lib/activities-table/activities-table.component.ts:99-131` | 18 inputs, 12 outputs, zero services |
  | Smart container | `apps/client/src/app/components/home-holdings/home-holdings.component.ts:76-80` | Injects DataService, UserService |

- **Variations:** None — structurally enforced by the Nx boundary
- **Usage frequency:** Ubiquitous — all 39 `libs/ui/` components are presentational; all ~30 `apps/client/` components are smart
- **Components:** client, ui

#### 3. Centralized API Facade (DataService)

- **Scope:** Per-component: ui (consumed by client)
- **Well-known name:** API Facade / Service Layer
- **Problem solved:** Single access point for all backend API communication. No component ever calls `HttpClient` directly.
- **Implementation:** `DataService` (883 lines, ~66 public methods) wraps every backend endpoint into typed methods. `AdminService` (286 lines) handles admin-specific endpoints and delegates shared functionality to `DataService`. Both are `providedIn: 'root'` singletons.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | API facade | `libs/ui/src/lib/services/data.service.ts:83-87` | 883 lines, ~66 methods |
  | Admin facade | `libs/ui/src/lib/services/admin.service.ts:33-41` | Delegates to DataService |

- **Variations:** `fetchInfo()` reads from `window.info` (pre-fetched at bootstrap) — no HTTP call
- **Usage frequency:** Ubiquitous — sole HTTP gateway for the entire frontend
- **Components:** ui, client

#### 4. Observable Store State Management

- **Scope:** Per-component: client
- **Well-known name:** Custom (lightweight alternative to NgRx/NGXS)
- **Problem solved:** Reactive user state distribution across 35+ components without the ceremony of a full state management library.
- **Implementation:** `UserService` extends `ObservableStore<UserStoreState>` with minimal state (`{ user: User }`). Components subscribe via `userService.stateChanged.pipe(takeUntil(...))`. Only 1 store exists in the entire application.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Store | `apps/client/src/app/services/user/user.service.ts:22-36` | Extends ObservableStore |
  | State | `apps/client/src/app/services/user/user-store.state.ts` | `{ user: User }` |
  | Actions | `apps/client/src/app/services/user/user-store.actions.ts` | Initialize, GetUser, RemoveUser |

- **Variations:** No other entity uses this pattern — intentionally minimal
- **Usage frequency:** Common — 35 subscriber components, but only 1 store
- **Components:** client

#### 5. Route-Based Lazy Loading with Centralized Route Registry

- **Scope:** Cross-component: client, common
- **Well-known name:** Route-Based Code Splitting
- **Problem solved:** Minimizes initial bundle size. Centralized route registry eliminates magic strings and enables i18n-localized URL paths.
- **Implementation:** 20 top-level routes all use `loadChildren()`/`loadComponent()`. All route paths come from `libs/common/src/lib/routes/routes.ts` with `$localize` for localized path segments.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Route definitions | `apps/client/src/app/app.routes.ts:7-146` | 20 lazy routes |
  | Route registry | `libs/common/src/lib/routes/routes.ts:18-80` | Centralized with $localize |
  | Sub-routes | `apps/client/src/app/pages/portfolio/portfolio-page.routes.ts:8-42` | Nested lazy loading |

- **Variations:** None — 100% lazy loading
- **Usage frequency:** Ubiquitous — every navigable page
- **Components:** client, common

#### 6. Multi-Concern Auth Guard

- **Scope:** Per-component: client
- **Well-known name:** Rich Route Guard
- **Problem solved:** Centralizes 5 distinct concerns into a single route guard: authentication, UTM tracking, language synchronization, view mode routing, and public/private route access.
- **Implementation:** Single `AuthGuard` class with `canActivate()` returning `Promise<boolean>`. Handles authentication check, UTM source persistence, unauthenticated user redirect (iOS→demo, TWA→register), language mismatch correction, and ZEN/DEFAULT view mode enforcement.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Guard | `apps/client/src/app/core/auth.guard.ts:15-109` | 5 concerns in 1 guard |

- **Variations:** None — no composable guard chain
- **Usage frequency:** Common — applied to most routes
- **Components:** client

#### 7. Dual HTTP Interceptor Chain

- **Scope:** Per-component: client
- **Well-known name:** HTTP Interceptor Pipeline (Chain of Responsibility)
- **Problem solved:** Separates cross-cutting HTTP concerns (auth header injection, error handling) from service methods.
- **Implementation:** `AuthInterceptor` (outbound) attaches JWT, timezone, impersonation headers with a skip-interceptor escape hatch. `HttpResponseInterceptor` (inbound) handles per-status-code errors (401→redirect, 403→snackbar, 429→rate limit, 500→generic).
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Auth interceptor | `apps/client/src/app/core/auth.interceptor.ts:19-66` | Header injection |
  | Error interceptor | `apps/client/src/app/core/http-response.interceptor.ts:28-131` | Per-status handling |

- **Variations:** Skip-interceptor header (`HEADER_KEY_SKIP_INTERCEPTOR`) for pre-bootstrap fetch
- **Usage frequency:** Ubiquitous — every HTTP request/response
- **Components:** client

#### 8. Typed Dialog Component Pattern

- **Scope:** Per-component: client (with ui library chrome)
- **Well-known name:** Typed Dialog Pattern
- **Problem solved:** Consistent structure for modal dialogs with type-safe data passing, reusable header/footer chrome, and standardized file organization.
- **Implementation:** 22 dialog components. Each has: (1) `*DialogParams` interface in nested `interfaces/interfaces.ts`, (2) `MAT_DIALOG_DATA` injection for typed data, (3) optional `GfDialogHeaderComponent`/`GfDialogFooterComponent` from `libs/ui/`. Naming: `*-detail-dialog` for read views, `create-or-update-*-dialog` for CRUD.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Dialog component | `apps/client/src/app/components/holding-detail-dialog/` | MAT_DIALOG_DATA + header/footer |
  | Params interface | `holding-detail-dialog/interfaces/interfaces.ts` | Typed contract |
  | Reusable chrome | `libs/ui/src/lib/dialog-header/`, `libs/ui/src/lib/dialog-footer/` | Shared header/footer |

- **Variations:** Some dialogs use GfDialogHeader/Footer (6 and 5 respectively), others have custom layouts
- **Usage frequency:** Common — 22 dialogs, 13 with typed params interfaces
- **Components:** client, ui

#### 9. Subject-Based Deterministic Unsubscribe

- **Scope:** Cross-component: client, ui
- **Well-known name:** TakeUntil Unsubscribe Pattern
- **Problem solved:** Prevents memory leaks from orphaned RxJS subscriptions when components are destroyed.
- **Implementation:** Every subscribing component declares `private unsubscribeSubject = new Subject<void>()`, pipes all subscriptions through `.pipe(takeUntil(this.unsubscribeSubject))`, and calls `next()`/`complete()` in `ngOnDestroy()`. 553 occurrences across 89 files.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Pattern implementation | `apps/client/src/app/app.component.ts:72` | Declaration |
  | Pattern implementation | `apps/client/src/app/pages/home/home-page.component.ts:43,52` | Usage in pipe |

- **Variations:** None — uniform across all subscribing components
- **Usage frequency:** Ubiquitous — 89 out of ~149 components (60%)
- **Components:** client (73 files), ui (16 files)

#### 10. DTO Validation Bridge

- **Scope:** Cross-component: client, common
- **Well-known name:** Custom — Cross-Boundary Validation Reuse
- **Problem solved:** Reuses the same `class-validator` DTO definitions on the frontend for client-side form validation, ensuring rules stay in sync.
- **Implementation:** `validateObjectForForm()` in `libs/common/` takes an Angular `FormGroup`, DTO class, and data object. Uses `class-transformer` + `class-validator` to validate, then maps errors back to Angular form controls.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Bridge function | `libs/common/src/lib/utils/form.util.ts:1-46` | Validation bridge |
  | Consumers | 7 dialog components (activity, account, asset profile, platform, tag, access, balance) | CRUD forms |

- **Variations:** Handles `*InCustomCurrency` suffix convention for currency-related fields
- **Usage frequency:** Occasional — 7 CRUD dialog components
- **Components:** common, client

#### 11. Pre-Bootstrap Ambient Configuration

- **Scope:** Per-component: client
- **Well-known name:** Custom — Pre-Bootstrap Data Fetch
- **Problem solved:** Critical app configuration available before Angular initializes, avoiding loading states and race conditions.
- **Implementation:** Async IIFE in `main.ts` calls `fetch('/api/v1/info')` before `bootstrapApplication()`. Response stored on `window.info`. `DataService.fetchInfo()` reads synchronously from `window.info`.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Pre-fetch | `apps/client/src/main.ts:43-55` | Fetch before bootstrap |
  | Consumer | `libs/ui/src/lib/services/data.service.ts:432-436` | Sync read from window |

- **Variations:** None
- **Usage frequency:** Rare in code (1 site), ubiquitous in impact
- **Components:** client, ui

#### 12. OnPush Change Detection with Manual Trigger

- **Scope:** Cross-component: client, ui
- **Well-known name:** OnPush Change Detection
- **Problem solved:** Improves rendering performance by skipping unnecessary change detection cycles.
- **Implementation:** 35/39 (90%) of `libs/ui/` components and 38/110 (34%) of `apps/client/` components use `ChangeDetectionStrategy.OnPush`. Smart components inject `ChangeDetectorRef` and call `markForCheck()` after async data.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | UI components | `libs/ui/src/lib/activities-table/activities-table.component.ts:73` | 90% OnPush |
  | App components | `apps/client/src/app/app.component.ts:45` | 34% OnPush |

- **Variations:** UI library has near-complete adoption; app-level components are partially adopted
- **Usage frequency:** Common to ubiquitous — 73/149 total components (49%)
- **Components:** client (34%), ui (90%)

#### 13. Custom Page Title Strategy

- **Scope:** Per-component: client
- **Well-known name:** Custom TitleStrategy
- **Problem solved:** Consistent browser tab titles in format `{Page Title} – Ghostfolio` with default fallback.
- **Implementation:** `PageTitleStrategy` extends Angular's `TitleStrategy`. Registered as provider replacing default at bootstrap. Route titles reference the centralized route registry.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Strategy | `apps/client/src/app/services/page-title.strategy.ts:1-26` | Custom title formatting |
  | Registration | `apps/client/src/main.ts:102-104` | Provider replacement |

- **Variations:** None
- **Usage frequency:** Ubiquitous — every route navigation
- **Components:** client

---

## Enterprise Integration Patterns

### 1. Anti-Corruption Layer (ACL)

- **Scope:** Per-component: api
- **Well-known name:** Anti-Corruption Layer (DDD/Evans)
- **Problem solved:** Prevents internal domain model from corruption by external data formats and naming conventions
- **Implementation:** Each of the 9 data provider services translates external API responses into Ghostfolio's internal types. Translation is implicit — each provider's methods contain the ACL logic. Examples: Yahoo's `quoteType` strings mapped to Prisma enums, CoinGecko's Unix timestamps to ISO strings, Trackinsight's country/sector names to canonical forms.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Yahoo ACL | `apps/api/src/services/data-provider/yahoo-finance/yahoo-finance.service.ts` | Symbol, market state, asset class, sector mapping |
  | CoinGecko ACL | `apps/api/src/services/data-provider/coingecko/coingecko.service.ts` | Timestamp, structure flattening |
  | Trackinsight ACL | `apps/api/src/services/data-provider/data-enhancer/trackinsight/trackinsight.service.ts:14-23` | Country/sector name normalization |

- **External systems involved:** All 9 data providers
- **Usage frequency:** Every external data provider call
- **Components:** api

### 2. Content Enricher

- **Scope:** Per-component: api
- **Well-known name:** Content Enricher (Hohpe/Woolf)
- **Problem solved:** Base asset profiles from primary providers lack additional metadata (identifiers, sector allocations, holdings). Enrichers augment records with data from secondary sources.
- **Implementation:** Pipeline in `DataGatheringService.gatherAssetProfiles()`: primary provider fetches base profile, then all registered `DataEnhancerInterface` implementations sequentially enhance it. Enrichers have guard clauses (skip when not applicable) and fill-only semantics (only populate empty fields).
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Pipeline orchestrator | `apps/api/src/services/queues/data-gathering/data-gathering.service.ts:154-269` | Sequential enrichment loop |
  | OpenFIGI enricher | `apps/api/src/services/data-provider/data-enhancer/openfigi/openfigi.service.ts:60-74` | FIGI identifiers |
  | Trackinsight enricher | `apps/api/src/services/data-provider/data-enhancer/trackinsight/trackinsight.service.ts:97-167` | Countries, holdings, sectors |
  | Yahoo enricher | `apps/api/src/services/data-provider/data-enhancer/yahoo-finance/yahoo-finance.service.ts:89-270` | Sectors, countries, ETF holdings |

- **External systems involved:** OpenFIGI API, Trackinsight API, Yahoo Finance
- **Usage frequency:** Every asset profile data gathering job
- **Components:** api

### 3. Competing Consumers

- **Scope:** Per-component: api
- **Well-known name:** Competing Consumers (Hohpe/Woolf)
- **Problem solved:** Concurrent queue processing for increased throughput
- **Implementation:** Both Bull queue processors support configurable concurrency via environment variables (defaulting to 1). Constants in `libs/common/src/lib/config.ts:76-78`. Infrastructure for multi-consumer is in place, but defaults favour single-consumer to respect external API rate limits.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Data gathering | `apps/api/src/services/queues/data-gathering/data-gathering.processor.ts:42-49,94-101` | Configurable concurrency |
  | Portfolio snapshot | `apps/api/src/services/queues/portfolio-snapshot/portfolio-snapshot.processor.ts:32-39` | Configurable concurrency |

- **External systems involved:** Redis (Bull queue backend)
- **Usage frequency:** Continuous
- **Components:** api

### 4. Retry with Exponential Backoff

- **Scope:** Per-component: api
- **Well-known name:** Retry Pattern (Resilience patterns)
- **Problem solved:** Transient failures in external service calls should not permanently fail a job
- **Implementation:** Both job types configured with 12 retry attempts and exponential backoff starting at 1 minute (total window ~34 hours). `removeOnComplete: true`. Domain-aware exception: `AssetProfileDelistedError` triggers `job.discard()` instead of retry.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Configuration | `libs/common/src/lib/config.ts:101-119` | 12 attempts, exponential, 1m base |
  | Domain exception | `data-gathering.processor.ts:66-83,178-194` | Discard on delisted assets |

- **External systems involved:** All financial data providers (via queue)
- **Usage frequency:** Every failed data gathering job
- **Components:** api, common

### 5. Timeout

- **Scope:** Per-component: api
- **Well-known name:** Timeout Pattern (Nygard)
- **Problem solved:** Prevents the application from hanging on slow or unresponsive external services
- **Implementation:** Every external HTTP call uses `AbortSignal.timeout()` with configurable `REQUEST_TIMEOUT` (default 3 seconds). Error handling catches `AbortError`/`TimeoutError` by name. Some methods accept override timeout (e.g., health checks use 30s). 37 occurrences across 11 files.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Configuration | `apps/api/src/services/configuration/configuration.service.ts:101` | Default 3s |
  | Usage | `coingecko.service.ts`, `financial-modeling-prep.service.ts` (12 occurrences), etc. | 37 total sites |

- **External systems involved:** All HTTP-based external systems (12 services)
- **Usage frequency:** Every external HTTP request
- **Components:** api

### 6. Dead Letter Channel (Partial)

- **Scope:** Per-component: api
- **Well-known name:** Dead Letter Channel (Hohpe/Woolf) — partial implementation
- **Problem solved:** Messages that cannot be processed should be isolated to prevent queue blocking
- **Implementation:** `AssetProfileDelistedError` triggers immediate `job.discard()` + asset deactivation (`isActive: false`). All other errors retry via exponential backoff; after exhaustion, jobs accumulate as "failed" in the queue (viewable by admin). No formal dead letter queue.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Domain discard | `data-gathering.processor.ts:66-83,178-194` | Immediate discard for known-unrecoverable |
  | Admin management | `apps/api/src/app/admin/queue/` | View/delete/re-execute failed jobs |

- **External systems involved:** Financial data providers (indirectly)
- **Usage frequency:** Per failed data gathering job
- **Components:** api

### 7. Polling Consumer

- **Scope:** Per-component: api
- **Well-known name:** Polling Consumer (Hohpe/Woolf)
- **Problem solved:** External data sources do not push updates; the application must actively poll
- **Implementation:** 5 cron jobs in `CronService`: hourly market data (random minute, 3-tier priority), 12-hourly exchange rates, daily tweet, daily analytics reset, weekly stale profile refresh. Guard clauses check runtime feature flags.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Cron service | `apps/api/src/services/cron/cron.service.ts:32-69` | 5 scheduled jobs |

- **External systems involved:** All data providers, Twitter/X API
- **Usage frequency:** 24+/day for hourly; weekly for stale profiles
- **Components:** api

### 8. Data Transfer Object / Canonical Data Model

- **Scope:** Cross-component: api, common, client
- **Well-known name:** DTO (Fowler) / Canonical Data Model (Hohpe/Woolf)
- **Problem solved:** Standardized contract between API consumers and backend with boundary validation
- **Implementation:** 25 DTO classes in `libs/common/` with `class-validator` decorators. Global `ValidationPipe` enforces on backend. Frontend uses DTOs as TypeScript types for payload construction.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | DTOs | `libs/common/src/lib/dtos/` (25 files) | class-validator decorated |
  | Enforcement | `apps/api/src/main.ts:56-62` | Global ValidationPipe |

- **External systems involved:** Frontend/API boundary
- **Usage frequency:** Every API request with body
- **Components:** common, api, client

### 9. Messaging Gateway / Scatter-Gather

- **Scope:** Per-component: api
- **Well-known name:** Messaging Gateway + Scatter-Gather (Hohpe/Woolf)
- **Problem solved:** Unified access to multiple data providers with result aggregation
- **Implementation:** `DataProviderService` as gateway with `getDataProvider()` routing. `search()` method implements Scatter-Gather: scatters query to all providers via `Promise.all()`, gathers and concatenates results. `getQuotes()` includes Cache-Aside (check Redis, fetch uncached, store).
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Gateway/Scatter-Gather | `apps/api/src/services/data-provider/data-provider.service.ts:135-158,612-689` | Routing + parallel search |
  | Cache-Aside | `data-provider.service.ts:389-609` | Redis caching for quotes |

- **External systems involved:** All 9 data providers
- **Usage frequency:** Every data access request
- **Components:** api

### 10. Rate Limiting / Throttling (4-Level)

- **Scope:** Per-component: api
- **Well-known name:** Rate Limiter (Nygard)
- **Problem solved:** Prevents overwhelming external APIs and controls inbound API usage
- **Implementation:** 4 levels: (1) Bull queue limiter — 1 job/4s (`data-gathering.module.ts:20-24`), (2) Priority scheduling — HIGH/MEDIUM/LOW (`config.ts:58-68`), (3) Daily request counter for Ghostfolio Data Provider API (`ghostfolio.controller.ts:52`), (4) Per-provider request chunking (`getMaxNumberOfSymbolsPerRequest()`).
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Queue limiter | `data-gathering.module.ts:20-24` | 1 job per 4 seconds |
  | Priority scheduling | `data-gathering.service.ts:67-86` | 3-tier priority |
  | API counter | `ghostfolio.controller.ts:52` | Daily request limit |
  | Request chunking | `data-provider.service.ts:485-499` | Per-provider chunk size |

- **External systems involved:** All data providers + API consumers
- **Usage frequency:** Continuous
- **Components:** api

### 11. Event Message / Observer

- **Scope:** Per-component: api
- **Well-known name:** Event Message (Hohpe/Woolf) / Observer (GoF)
- **Problem solved:** Decoupled side effects from domain mutations
- **Implementation:** `EventEmitter2` with `@OnEvent()` decorators. 2 event types, 12 emit sites, 2 listeners. Synchronous emission. Listeners trigger cache invalidation and data gathering.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Events | `apps/api/src/events/` | 2 event classes |
  | Emitters | `order.service.ts` (6), `account.service.ts` (3), `account-balance.service.ts` (2), `user.service.ts` (1) | 12 sites |
  | Listeners | `portfolio-changed.listener.ts`, `asset-profile-changed.listener.ts` | 2 listeners |

- **External systems involved:** Redis (cache invalidation)
- **Usage frequency:** Every portfolio mutation
- **Components:** api

### 12. Cache-Aside with Stale-While-Revalidate

- **Scope:** Per-component: api
- **Well-known name:** Cache-Aside (Lazy Loading) with Stale-While-Revalidate
- **Problem solved:** Expensive portfolio computations should not block user requests; cached data must eventually refresh
- **Implementation:** Redis cache with `CACHE_TTL_INFINITE` and embedded expiration timestamp. Cache hit with expired data: serve stale, enqueue LOW-priority background recomputation. Cache miss: enqueue HIGH-priority computation, await `job.finished()`. Cache invalidation via `PortfolioChangedEvent` listener.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Cache logic | `apps/api/src/app/portfolio/calculator/portfolio-calculator.ts:1100-1174` | Dual-mode cache |
  | Processor | `apps/api/src/services/queues/portfolio-snapshot/portfolio-snapshot.processor.ts:40-112` | Computation + caching |

- **External systems involved:** Redis, Bull queue
- **Usage frequency:** Every portfolio detail/performance request
- **Components:** api

### 13. Wire Tap (Analytics)

- **Scope:** Per-component: api
- **Well-known name:** Wire Tap (Hohpe/Woolf)
- **Problem solved:** Inspecting request flow for analytics without altering business logic
- **Implementation:** JWT and API-key Passport strategies upsert per-request analytics (country, activity count, timestamp) as a side effect of authentication. Performance logging in `DataProviderService` logs timing metrics.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Auth analytics | `apps/api/src/app/auth/jwt.strategy.ts:48-56` | Per-request upsert |
  | Performance logging | `data-provider.service.ts:600-607` | Timing metrics |

- **External systems involved:** PostgreSQL (analytics table)
- **Usage frequency:** Every authenticated request
- **Components:** api

---

## Design Patterns

### Well-Known (GoF)

#### 1. Adapter

- **Category:** Structural
- **Scope:** Per-component: api, client
- **Problem solved:** Third-party SDK interfaces use proprietary formats incompatible with internal contracts
- **Implementation:** Each data provider service wraps an external SDK or API and translates between external formats and the `DataProviderInterface` contract. Angular's `CustomDateAdapter` extends `NativeDateAdapter` for locale-aware date handling.
- **Key participants:**

  | Role | Example File(s) | Line(s) | Description |
  |------|-----------------|---------|-------------|
  | Yahoo adapter | `apps/api/src/services/data-provider/yahoo-finance/yahoo-finance.service.ts` | 43-383 | Wraps yahoo-finance2 SDK |
  | Date adapter | `apps/client/src/app/adapter/custom-date-adapter.ts` | 1-45 | Extends NativeDateAdapter |

- **Instances found:** 10 (9 provider adapters + 1 Angular date adapter)
- **Components:** api, client

#### 2. GoF Decorator (Method-Level)

- **Category:** Behavioural
- **Scope:** Per-component: api
- **Problem solved:** Cross-cutting performance measurement on specific methods without modifying business logic
- **Implementation:** `@LogPerformance` is a TypeScript method decorator that wraps `descriptor.value` with timing logic, handling both sync and async methods. Creates a new `PerformanceLoggingService` inside the wrapper.
- **Key participants:**

  | Role | Example File(s) | Line(s) | Description |
  |------|-----------------|---------|-------------|
  | Decorator | `apps/api/src/interceptors/performance-logging/performance-logging.interceptor.ts` | 39-80 | Method wrapping |
  | Consumers | `portfolio-calculator.ts:177,926,1092`, `current-rate.service.ts:33`, `order.service.ts:748`, `account-balance.service.ts:133`, `exchange-rate-data.service.ts:53` | | 7 decorated methods |

- **Instances found:** 7
- **Components:** api

#### 3. Facade

- **Category:** Structural
- **Scope:** Per-component: api
- **Problem solved:** Simplifies complex multi-service orchestration into single unified methods
- **Implementation:** `ExportService` orchestrates 4 underlying services (Account, Order, MarketData, Tag) into a single `export()` method. `ImpersonationService` encapsulates access-grant verification logic.
- **Key participants:**

  | Role | Example File(s) | Line(s) | Description |
  |------|-----------------|---------|-------------|
  | Export facade | `apps/api/src/app/export/export.service.ts` | 1-258 | Orchestrates 4 services |
  | Impersonation facade | `apps/api/src/services/impersonation/impersonation.service.ts` | 1-50 | Access grant verification |

- **Instances found:** 2
- **Components:** api

#### 4. Proxy (Remote Proxy)

- **Category:** Structural
- **Scope:** Per-component: api
- **Problem solved:** The `LogoService` proxies Google's external favicon service, hiding the external dependency and providing a consistent internal API
- **Implementation:** `getLogoByUrl()` and `getLogoByDataSourceAndSymbol()` resolve URLs, then `getBuffer()` fetches from `t0.gstatic.com/faviconV2` and returns the binary buffer + content type.
- **Key participants:**

  | Role | Example File(s) | Line(s) | Description |
  |------|-----------------|---------|-------------|
  | Proxy | `apps/api/src/app/logo/logo.service.ts` | 1-63 | Google Favicon proxy |

- **Instances found:** 1
- **Components:** api

#### 5. Service Locator / Registry

- **Category:** Creational/Structural
- **Scope:** Per-component: api; cross-component for permissions
- **Problem solved:** Runtime discovery of implementations by name/key
- **Implementation:** `DataProviderService.getDataProvider()` searches injected array by `getName()` with DB-stored mapping support. `permissions` in `libs/common/` is a typed flat registry of 65+ permission strings with role-to-subset mapping via `getPermissions()`.
- **Key participants:**

  | Role | Example File(s) | Line(s) | Description |
  |------|-----------------|---------|-------------|
  | Provider locator | `data-provider.service.ts` | 135-155 | Runtime provider discovery |
  | Permission registry | `libs/common/src/lib/permissions.ts` | 5-154 | 65+ permissions, 4 role mappings |

- **Instances found:** 2
- **Components:** api, common

### Custom Patterns

#### 1. Data Source Obfuscation (Paired Encode/Decode)

- **Scope:** Cross-component: api, common
- **Problem solved:** Prevents non-premium API clients from seeing actual data source names
- **Convention:** Symmetric hex encoding on outgoing responses and decoding on incoming requests via paired interceptors. `encodeDataSource()` converts `DataSource` enum to hex string; `decodeDataSource()` reverses it. Excludes `GHOSTFOLIO` and `MANUAL` from encoding.
- **Implementation:** `helper.ts:100-138` provides encode/decode. `TransformDataSourceInResponseInterceptor` pre-computes an `encodedDataSourceMap` at constructor time and uses `redactAttributes()` for deep replacement. `TransformDataSourceInRequestInterceptor` decodes values in body/params/query.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Encode/decode | `libs/common/src/lib/helper.ts:100-138` | Hex encoding/decoding |
  | Response encoder | `apps/api/src/interceptors/transform-data-source-in-response/` | Deep attribute replacement |
  | Request decoder | `apps/api/src/interceptors/transform-data-source-in-request/` | Body/params/query decoding |

- **Closest well-known pattern:** GoF Proxy (with encoding aspect of Adapter)
- **Usage frequency:** Common — 50 `@UseInterceptors` usages across 14 controllers
- **Components:** api, common

#### 2. Deep Recursive Attribute Redaction

- **Scope:** Per-component: api
- **Problem solved:** Sensitive financial values must be nullified across arbitrarily nested response objects for restricted views
- **Convention:** `redactAttributes()` in `object.helper.ts` recursively traverses any object graph and replaces specified attribute values using a flexible value mapping system (wildcard `'*'` or specific value-to-value).
- **Implementation:** Deep clone on first run. Recursive traversal of properties, arrays, and nested objects. Consumed by 2 interceptors.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Utility | `apps/api/src/helper/object.helper.ts:45-101` | Recursive traversal + replacement |
  | Value redaction | `redact-values-in-response.interceptor.ts:46-67` | 17 financial attributes nullified |
  | Data source encoding | `transform-data-source-in-response.interceptor.ts:61-69` | Deep source name replacement |

- **Closest well-known pattern:** Visitor (traversal), but with mutation semantics
- **Usage frequency:** Common — used in 2 interceptors affecting most API responses
- **Components:** api

#### 3. Permission Composition (Additive/Subtractive Modification)

- **Scope:** Cross-component: api, common
- **Problem solved:** Permissions need dynamic adjustment per request based on auth provider, subscription tier, feature flags, experimental features, read-only mode, and demo status
- **Convention:** Start with role-based baseline from `getPermissions(role)`. Apply additive (`push()`) and subtractive (`without()`) modifications in a defined order: provider → experimental features → subscription tier → admin-only → read-only mode.
- **Implementation:** `UserService` at lines 408-515 computes per-user permissions. `InfoService` at lines 50-122 computes global platform permissions.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Per-user composition | `apps/api/src/app/user/user.service.ts:408-515` | 7-step composition chain |
  | Global composition | `apps/api/src/app/info/info.service.ts:50-122` | Feature-flag-based |

- **Closest well-known pattern:** Builder (sequential construction), but with set-theoretic operations
- **Usage frequency:** Common — computed per authenticated request
- **Components:** api, common

#### 4. Typed Configuration Service

- **Scope:** Per-component: api
- **Problem solved:** Environment variables are untyped strings; need type-safe, validated, immutable access
- **Convention:** Constructor-time validation of all env vars via `envalid` schema. Type-safe `get<K>(key): Environment[K]` accessor. Conditional requirements (e.g., OIDC fields required only when OIDC is enabled).
- **Implementation:** `ConfigurationService` wraps `cleanEnv()` at construction with typed validators: `str()`, `bool()`, `num()`, `port()`, `host()`, `url()`, `json()`.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Service | `apps/api/src/services/configuration/configuration.service.ts:18-116` | envalid validation, ~60 vars |

- **Closest well-known pattern:** None — custom strongly-typed env config
- **Usage frequency:** Ubiquitous — ~30+ consumers
- **Components:** api

#### 5. Key-Value Store for Runtime Configuration

- **Scope:** Per-component: api
- **Problem solved:** Some configuration cannot be known at startup and must be changeable by admins at runtime
- **Convention:** `PropertyService` wraps the Prisma `Property` model as a typed key-value store with `getByKey<T>()`, `put()`, `delete()`, and JSON auto-parsing.
- **Implementation:** 20+ property keys defined as `PROPERTY_*` constants in `config.ts:143-161`.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Service | `apps/api/src/services/property/property.service.ts:11-61` | DB-backed KV store |
  | Key definitions | `libs/common/src/lib/config.ts:143-161` | 20+ PROPERTY_* constants |

- **Closest well-known pattern:** Registry Pattern (key-value variant)
- **Usage frequency:** Common — ~15 consumer sites
- **Components:** api, common

#### 6. Dialog Params Interface Convention

- **Scope:** Per-component: client
- **Problem solved:** Type-safe data passing to Angular Material dialogs
- **Convention:** Each dialog component has a co-located `interfaces/interfaces.ts` file exporting a `*DialogParams` interface. Naming: `{ComponentName}DialogParams`.
- **Implementation:** `@Inject(MAT_DIALOG_DATA)` with the typed interface.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Interface | `holding-detail-dialog/interfaces/interfaces.ts` | Typed dialog data contract |
  | Consumers | 21 dialog components | Co-located interfaces |

- **Closest well-known pattern:** DTO / Data Container
- **Usage frequency:** Common — 21 dialogs
- **Components:** client

#### 7. Custom Domain Error Hierarchy

- **Scope:** Per-component: api
- **Problem solved:** Different failure modes require distinct error handling (e.g., delisted vs. invalid assets)
- **Convention:** Custom error classes extending `Error` for domain-specific failure discrimination in `catch` blocks.
- **Implementation:** `AssetProfileDelistedError` (triggers discard + deactivation), `AssetProfileInvalidError` (triggers retry).
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Delisted error | `apps/api/src/services/data-provider/errors/asset-profile-delisted.error.ts` | Immediate discard |
  | Invalid error | `apps/api/src/services/data-provider/errors/asset-profile-invalid.error.ts` | Retry-eligible |

- **Closest well-known pattern:** Exception hierarchy
- **Usage frequency:** Occasional — 2 error classes
- **Components:** api

#### 8. Centralized Filter Building

- **Scope:** Cross-component: ui, client
- **Problem solved:** Portfolio data filtering across many UI components needs consistent query parameter serialization
- **Convention:** `DataService.buildFiltersAsQueryParams()` translates a `Filter[]` array into `HttpParams`, handling 9 filter types with consistent serialization.
- **Implementation:** Groups filters by type, handles single-value and multi-value filters differently.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Builder | `libs/ui/src/lib/services/data.service.ts:89-170` | 9 filter types |

- **Closest well-known pattern:** Builder (query construction)
- **Usage frequency:** Common — ~11 call sites
- **Components:** ui, client

#### 9. Shared Config Constants Module

- **Scope:** Cross-component: api, client, common, ui
- **Problem solved:** Centralizes all magic values (queue names, defaults, property keys, headers) in one location
- **Convention:** Single `config.ts` file in `@ghostfolio/common` with 50+ exported constants grouped by domain.
- **Implementation:** Queue infrastructure, defaults, property keys, headers, domain mappings, precision thresholds, and well-known IDs.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Constants | `libs/common/src/lib/config.ts` | 211 lines, 50+ constants |

- **Closest well-known pattern:** Registry (read-only)
- **Usage frequency:** Ubiquitous — ~80+ consumers
- **Components:** api, client, common, ui

#### 10. Singleton with Lifecycle Hooks (PrismaService)

- **Scope:** Per-component: api
- **Problem solved:** Database connection must be shared as a single instance with controlled connect/disconnect lifecycle
- **Convention:** Extend `PrismaClient` and implement `OnModuleInit`/`OnModuleDestroy` for lifecycle management.
- **Implementation:** `PrismaService` calls `$connect()` on init and `$disconnect()` on destroy.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Service | `apps/api/src/services/prisma/prisma.service.ts:1-47` | Lifecycle-managed PrismaClient |

- **Closest well-known pattern:** Singleton (GoF) with Resource Management
- **Usage frequency:** Ubiquitous — ~25+ consumer services
- **Components:** api

#### 11. In-Memory State Store with TTL Cleanup

- **Scope:** Per-component: api
- **Problem solved:** OIDC state must survive between authorization redirect and callback without server-side sessions
- **Convention:** `Map<string, {..., timestamp}>` with automatic TTL-based cleanup and one-time-use verification.
- **Implementation:** `OidcStateStore` with `store()`, `verify()`, `cleanup()` methods. 10-minute TTL. Conforms to `passport-openidconnect` `SessionStore` interface via duck typing.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Store | `apps/api/src/app/auth/oidc-state.store.ts:1-114` | Map with TTL cleanup |

- **Closest well-known pattern:** Cache with TTL / Ephemeral Store
- **Usage frequency:** Rare — OIDC authentication only
- **Components:** api

#### 12. Observable State Store (Frontend)

- **Scope:** Per-component: client
- **Problem solved:** Reactive user state without full state management library overhead
- **Convention:** Single `ObservableStore` for `UserService` only. Components subscribe via `stateChanged.pipe(takeUntil(...))`.
- **Implementation:** `UserService` extends `ObservableStore<UserStoreState>` with 3 actions and cache-first fetching.
- **Key participants:**

  | Role | Example File(s) | Description |
  |------|-----------------|-------------|
  | Store | `apps/client/src/app/services/user/user.service.ts:22-36` | Only store in the app |

- **Closest well-known pattern:** Observer (reactive state variant)
- **Usage frequency:** Common — 35 subscriber components
- **Components:** client

---

## Cross-Component Patterns

Patterns shared or enforced across multiple components.

| Pattern | Category | Components | Enforcement Mechanism |
|---------|----------|------------|----------------------|
| Shared Type System (93 interfaces) | Structural | api, client, common, ui | TypeScript compiler |
| Prisma Enum Re-Export Bridge | Structural | api, common → client, ui | Convention (40 files in common import @prisma/client) |
| Shared Route Definitions | Structural | api, client, common, ui | Convention + $localize polyfill for dual-environment |
| Shared DTOs (25 classes) | Validation | api, common, client | NestJS ValidationPipe + TypeScript compiler |
| Nx Module Boundary Enforcement | Build | api, client, common, ui | ESLint rule (permissive wildcards), convention |
| Shared Helper Functions (38+) | Utility | api, client, common, ui | Convention |
| Shared Permissions System (65+) | Security | api, client, common, ui | TypeScript `as const`, shared `hasPermission()` |
| Shared Config Constants (50+) | Configuration | api, client, common, ui | Convention |
| API Response Interface Pattern (39 interfaces) | Contract | api, client, common, ui | TypeScript compiler |
| Monorepo Build Conventions | Build | api, client, common, ui | Nx orchestrator (`dependsOn`, caching, affected) |
| Consistent Naming Conventions | Convention | api, client, common, ui | Convention, `gf-` prefix in project.json |

---

## Pattern Density by Component

| Component | Arch. Styles | Arch. Patterns | Integration Patterns | Design Patterns | Custom Patterns | Total |
|-----------|-------------|----------------|---------------------|-----------------|-----------------|-------|
| api (backend) | 5 | 14 | 13 | 5 | 8 | 45 |
| client (frontend) | 3 | 13 | 1 | 1 | 5 | 23 |
| common (shared) | 1 | 0 | 1 | 1 | 4 | 7 |
| ui (component lib) | 1 | 2 | 0 | 0 | 1 | 4 |
| Cross-component | 1 | 2 | 1 | 0 | 2 | 6 |

Note: Patterns appearing in multiple components are counted in each component they participate in for the per-component rows, and separately in the Cross-component row for patterns that are inherently cross-boundary.

---

## Anti-Patterns and Inconsistencies (Observed)

These were naturally discovered during pattern exploration and are documented as observations.

| Observation | Location | Impact | Suggestion |
|-------------|----------|--------|------------|
| Dual endpoint organization (flat modules + grouped `endpoints/`) | `apps/api/src/app/` vs `apps/api/src/app/endpoints/` | Navigation inconsistency; developers must check both locations for a domain area | Complete the migration to the grouped `endpoints/` pattern |
| Cross-domain service re-registration | e.g., `AccountBalanceService` in `OrderModule.providers` | Tight coupling between modules; service instances may not be shared singletons | Import the owning module instead, or extract shared services into a dedicated cross-cutting module |
| Permissive Nx module boundary enforcement | `eslint.config.cjs`: wildcard tags, `allowCircularSelfDependency: true` | Dependency direction maintained by convention only; no lint-time enforcement | Add meaningful tags and strict `depConstraints` (e.g., `api` cannot depend on `client` or `ui`) |
| OnPush adoption gap | `libs/ui/`: 90%, `apps/client/`: 34% | Inconsistent change detection performance optimization | Adopt OnPush uniformly or document the intentional split |
| Multi-concern guard | `apps/client/src/app/core/auth.guard.ts` — 5 concerns in 1 guard | Difficult to test, modify, or reuse individual concerns | Consider decomposing into composable functional guards (Angular 14+) |
| Pre-bootstrap `window.info` pattern | `apps/client/src/main.ts:43-55` | Global mutable state; bypasses Angular DI; harder to test | Migrate to `APP_INITIALIZER` with injectable token |
| No repository abstraction | All 33 services call PrismaService directly | Business logic tightly coupled to Prisma query API; harder to unit test services in isolation | Intentional trade-off for simplicity; document as an architectural decision record |

---

## Notes

- All file paths are relative to the project root (`/home/propolis/Workspaces/code/aa_codebase-exploration/ghostfolio/`)
- Pattern identification focused on **deliberate, project-specific applications** beyond minimal framework usage
- Patterns were verified through concrete code evidence (file reads, searches, structure exploration)
- The `@ghostfolio/common` library serves as the **shared kernel** — the single source of truth for domain vocabulary, validation contracts, permissions, configuration, and utility functions
- The project exhibits a pragmatic approach to patterns: preferring simplicity (no repository layer, minimal state management) over abstraction, while applying sophisticated patterns where complexity warrants it (data provider strategy/facade, portfolio calculator template method, multi-level rate limiting)
