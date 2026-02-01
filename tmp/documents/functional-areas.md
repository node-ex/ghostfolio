# Ghostfolio -- Functional Areas

**Version:** 2.234.0

---

## API Application (Backend -- NestJS)

---

### 1. Authentication

**Description:** Multi-strategy authentication system supporting five distinct authentication mechanisms. Handles user identity verification, token issuance, and session management across security token, JWT, API key, Google OAuth, OIDC, and WebAuthn/FIDO2 flows.

**Features:**

| Feature | Description |
|---|---|
| Security token login | Hash-based authentication via user security token (POST body or deprecated GET parameter). Returns JWT. |
| JWT bearer authentication | Primary auth mechanism. 180-day token expiry. Extracted from `Authorization: Bearer` header on every request. |
| API key authentication | PBKDF2-hashed API key authentication via custom header. Premium-only. Single key per user with generation and revocation. |
| Google OAuth 2.0 | Browser-redirect OAuth flow with Google. Auto-creates users on first login if signup is enabled. |
| OpenID Connect (OIDC) | Generic OIDC provider support with discovery endpoint, custom in-memory state store (10-min expiry), and configurable endpoint overrides. |
| WebAuthn/FIDO2 | Passwordless authentication with device registration (attestation) and verification. Device management (list, delete). |
| Analytics tracking | Both JWT and API-key strategies upsert per-request analytics (country, activity count, last request timestamp). |
| Inactive user blocking | Users with INACTIVE role receive 429 responses when subscription feature is enabled. |
| Dynamic permission computation | Permissions computed per-request based on role, provider, subscription type, experimental features, and read-only mode. |

**Location:**

- `apps/api/src/app/auth/` -- controllers, strategies (JWT, Google, OIDC, API-key), WebAuthn service, OIDC state store
- `apps/api/src/app/auth-device/` -- WebAuthn device CRUD
- `apps/api/src/app/endpoints/api-keys/` -- API key generation endpoint
- `apps/api/src/services/api-key/` -- API key hashing and verification
- `libs/common/src/lib/permissions.ts` -- permission definitions (4 roles, 65+ permissions)

---

### 2. User Management

**Description:** User lifecycle management including registration, profile management, settings, role assignment, and account deletion. Handles first-user ADMIN assignment, subscription interstitial logic, and per-user settings with defaults.

**Features:**

| Feature | Description |
|---|---|
| User registration | New user signup with automatic ADMIN role for the first user. Gated by `isUserSignupEnabled` property. |
| User profile retrieval | Returns user data with accounts, permissions, subscription, tags, settings, access list, activity count, and X-Ray rules. |
| User settings management | Upsert user settings (base currency, date range, performance calculation type, view mode, annual interest rate, savings rate, etc.). Emits `PortfolioChangedEvent` on base currency change. |
| Access token rotation | Users can regenerate their own access token (requires current token verification). Admins can rotate any user's token. |
| User deletion | Self-deletion (requires access token confirmation) and admin deletion. Cascades to all related data. |
| Default settings injection | Automatic defaults: base currency (USD), performance calculation (ROAI), view mode (DEFAULT), annual interest rate (5%), safe withdrawal rate (4%). |
| Subscription interstitial | For Basic subscribers, computes a frequency-based interstitial trigger based on activity count and registration age. |
| Analytics reset | Cron-triggered daily reset of `dataProviderGhostfolioDailyRequests` for recently active users. |

**Location:**

- `apps/api/src/app/user/` -- controller, service
- `libs/common/src/lib/permissions.ts` -- role-based permission sets

---

### 3. Portfolio Management

**Description:** Core domain of the application. Computes portfolio performance, holdings, dividends, investments, and risk analysis using multiple calculation strategies (MWR, ROAI, ROI, TWR). Supports filtering, impersonation, subscription-gated data, and restricted-view normalization.

**Features:**

| Feature | Description |
|---|---|
| Portfolio details | Full portfolio view with accounts, holdings, markets (developed/emerging), platforms, and summary. Supports filters by accounts, asset classes, data source, symbol, tags, and date range. |
| Portfolio performance | Historical performance chart and summary metrics (gross/net, with/without currency effect). V2 endpoint with percentage conversion for restricted/ZEN views. |
| Portfolio holdings | List of all current holdings with filters by accounts, asset classes, holding type, search query, symbol, and tags. |
| Holding detail | Single holding detail with performance metrics, country/sector allocation, historical chart data, and tags. |
| Dividend tracking | Dividend history grouped by optional time grouping (month/year). |
| Investment timeline | Cumulative investment timeline with savings rate streak tracking (current and longest). |
| X-Ray report | Static risk analysis with 16 configurable rules across 8 risk categories: account cluster risk, asset class cluster risk, currency cluster risk, economic market cluster risk, regional market cluster risk, fees, emergency fund, and liquidity. |
| Holding tags management | Bulk-update tags on all orders for a given holding. |
| Portfolio calculator strategies | Abstract calculator with 4 concrete strategies: MWR (Money-Weighted Return), ROAI (Return on Average Investment), ROI (Return on Investment), TWR (Time-Weighted Return). |
| Portfolio snapshots | Redis-cached portfolio snapshots with embedded expiration. Background recomputation via Bull queue when cache expires. Synchronous computation on cache miss. |
| Cash position tracking | Synthetic cash holding positions generated from account balance history. |
| Emergency fund calculation | Value of holdings tagged as emergency fund, computed in base currency. |
| Benchmark comparison | Performance comparison against selected market benchmarks with currency-adjusted percentage changes. |
| Subscription gating | Basic subscribers receive nullified/restricted data for certain portfolio metrics and features. |
| Impersonation support | Admins can view any user's portfolio via impersonation headers. |

**Location:**

- `apps/api/src/app/portfolio/` -- controller, service
- `apps/api/src/app/portfolio/calculator/` -- abstract base + 4 strategy implementations (MWR, ROAI, ROI, TWR)
- `apps/api/src/app/endpoints/benchmarks/` -- benchmark CRUD and comparison
- `apps/api/src/models/rules/` -- 16 analysis rules in 8 categories
- `apps/api/src/services/queues/portfolio-snapshot/` -- background computation queue

---

### 4. Activity Management

**Description:** CRUD operations for financial activities (transactions) including buy, sell, dividend, fee, interest, and liability types. Handles draft detection, tag management, account balance updates, and background data gathering triggers.

**Features:**

| Feature | Description |
|---|---|
| Create activity | Create orders with custom currency handling, symbol profile connect-or-create, auto-draft detection for future dates, optional account balance adjustment, and background data gathering trigger. |
| Update activity | Update orders with tag replacement logic, symbol profile metadata updates for MANUAL sources, and data gathering trigger. |
| Delete activity | Single and bulk delete with orphaned symbol profile cleanup. |
| List activities | Paginated, sortable, filterable activity listing with support for accounts, asset classes, data source, date range, symbol, tags, and search query. |
| Activity detail | Single activity retrieval with ownership/impersonation verification. |
| Tag assignment | Bulk tag assignment across all orders for a specific holding. |
| Cash order generation | Synthetic BUY/SELL activities representing cash position changes from account balance history. |
| Activity statistics | Aggregate order count and earliest activity date per currency. |
| Event emission | `PortfolioChangedEvent` on any mutation. `AssetProfileChangedEvent` on order creation for new assets. |

**Location:**

- `apps/api/src/app/order/` -- controller, service

---

### 5. Account Management

**Description:** Management of investment accounts (brokerage accounts, banks) with balance tracking, platform associations, and multi-account portfolio support.

**Features:**

| Feature | Description |
|---|---|
| Account CRUD | Create, read, update, and delete investment accounts. Delete requires zero activities. |
| Account balance tracking | Account balance snapshots with date-based upsert. Automatic balance initialization on account creation. |
| Balance transfer | Transfer balance between two accounts with validation (ownership, sufficient funds, different accounts). |
| Balance history | Historical balance timeline with values converted to user's base currency. |
| Cash details | Total cash balance across all accounts in base currency, with account and exclusion filters. |
| Platform association | Connect/disconnect accounts to/from investment platforms. |
| Account aggregations | Account listing with portfolio value calculations and aggregated statistics. |
| Account balance auto-update | Automatic balance adjustment on activity creation (deducts for BUY/FEE, adds for SELL/DIVIDEND/INTEREST). |

**Location:**

- `apps/api/src/app/account/` -- controller, service
- `apps/api/src/app/account-balance/` -- controller, service

---

### 6. Import and Export

**Description:** Data portability features for importing activities, accounts, asset profiles, and tags from external sources, and exporting the full portfolio for backup or migration.

**Features:**

| Feature | Description |
|---|---|
| Activity import | Bulk import of activities with validation, duplicate detection, data source verification, and subscription tier enforcement. Supports dry-run preview mode. |
| Account import with ID mapping | Creates new accounts and maps old IDs to new IDs for activity references. |
| Asset profile import | Imports custom/MANUAL asset profiles with symbol remapping for profiles belonging to other users. |
| Tag import with ID mapping | Creates user-owned tags and maps old tag IDs to new tag IDs. |
| Dividend import preview | Fetches dividends for a holding to prepare a dividend import, using historical quantity data to compute per-dividend values. |
| Portfolio export | Exports accounts (with balances), custom asset profiles (with market data), platforms, tags, activities, and user settings. Supports filtering by activity IDs, accounts, asset classes, symbol, and tags. |
| Import limit enforcement | `MAX_ACTIVITIES_TO_IMPORT` limit, bypassed for Premium subscribers. |
| Background data gathering | Triggers symbol data gathering at HIGH priority for all newly imported symbols. |

**Location:**

- `apps/api/src/app/import/` -- controller, service
- `apps/api/src/app/export/` -- controller, service

---

### 7. Market Data and Data Providers

**Description:** Multi-provider market data acquisition, storage, and management system. Supports 9 data providers, 3 data enhancers, and a configurable web scraper for custom data sources.

**Features:**

| Feature | Description |
|---|---|
| Multi-provider data aggregation | Strategy pattern with 9 concrete providers (Yahoo Finance, CoinGecko, Alpha Vantage, EOD Historical Data, Financial Modeling Prep, Ghostfolio, Google Sheets, RapidAPI, Manual/web scraper). |
| Data enhancers | 3 enhancer services: OpenFIGI (FIGI identifiers), Trackinsight (ETF allocations/holdings), Yahoo Finance (sector/country data, ETF holdings). |
| Symbol search/lookup | Cross-provider symbol search with result aggregation, currency validation, and premium info gating. |
| Current quotes | Live quote fetching with Redis caching (configurable TTL), intraday market data persistence, and premium provider gating. |
| Historical market data | Historical price retrieval via raw SQL with granularity filtering. Direct provider queries for raw data. |
| Asset profile management | Admin CRUD for asset profiles with metadata (class, sub-class, countries, sectors, holdings, scraper config, ISIN, FIGI). Symbol/data source migration support. |
| Market data administration | Paginated, filtered, sorted admin listing with preset filters (Benchmarks, Currencies, ETFs without Countries/Sectors). Test scraper configuration. |
| Bulk market data update | Admin and user-level bulk upsert of historical market data with dual permission model (admin vs. own profiles). |
| Exchange rate management | Currency pair discovery from accounts and symbol profiles. Historical and current rate loading. Direct, inverse, and indirect (via base currency) conversion. Derived currency factor support. |
| Data provider health checks | Per-provider and per-enhancer health endpoints. |
| Web scraper | Configurable web scraping for arbitrary URLs with cheerio (HTML) and jsonpath (JSON) extraction. Per-symbol DB-stored configuration. |
| Ghostfolio Data Provider API | Premium API-key-authenticated endpoints for asset profiles, dividends, historical data, quotes, and search. Rate-limited by daily request counter. Multi-provider aggregation with derived currency computation. |

**Location:**

- `apps/api/src/services/data-provider/` -- abstract interface, 9 provider implementations, 3 enhancer implementations
- `apps/api/src/app/symbol/` -- symbol search and quote endpoints
- `apps/api/src/app/exchange-rate/` -- exchange rate lookup endpoint
- `apps/api/src/services/exchange-rate-data/` -- exchange rate data service
- `apps/api/src/services/market-data/` -- market data persistence
- `apps/api/src/app/endpoints/market-data/` -- market data endpoints (admin + user)
- `apps/api/src/app/endpoints/data-providers/ghostfolio/` -- Ghostfolio Data Provider API
- `apps/api/src/app/admin/` -- admin market data management (within admin controller)

---

### 8. Background Job Processing

**Description:** Asynchronous job processing via Redis-backed Bull queues for market data gathering and portfolio snapshot computation. Includes scheduled cron jobs for periodic tasks.

**Features:**

| Feature | Description |
|---|---|
| Data gathering queue | Rate-limited (1 job/4s) queue with priority stratification (HIGH/MEDIUM/LOW). Job types: `GATHER_ASSET_PROFILE` and `GATHER_HISTORICAL_MARKET_DATA`. Exponential backoff retry (12 attempts). |
| Portfolio snapshot queue | Background and synchronous portfolio computation. LOW priority for background re-computation on cache expiry, HIGH priority with `job.finished()` await for cache misses. |
| 7-day market data gathering | Hourly cron: gathers currencies (HIGH), subscriber symbols (MEDIUM), non-subscriber symbols (LOW). Random minute offset to prevent thundering herd. |
| Full historical data gathering | Admin-triggered: gathers all symbols with full date range at LOW priority. |
| Asset profile refresh | Weekly cron (Sundays): refreshes stale profiles (>60 days since last update) at LOW priority. |
| Exchange rate reload | 12-hourly cron: reloads exchange rate currencies from data providers. |
| Job management | Admin endpoints for listing, deleting, and promoting (executing) jobs. Filter by status. |
| Delisted asset handling | `AssetProfileDelistedError` marks profile inactive and discards the job. |
| Analytics reset | Daily cron: resets user daily API request counters. |

**Location:**

- `apps/api/src/services/queues/data-gathering/` -- processor, service, module
- `apps/api/src/services/queues/portfolio-snapshot/` -- processor, service
- `apps/api/src/services/cron/` -- cron service with 5 scheduled jobs
- `apps/api/src/app/admin/queue/` -- admin queue management controller

---

### 9. Access and Sharing

**Description:** Portfolio access sharing system allowing users to grant read access to their portfolio data, either publicly or to specific users. Supports permission-controlled access with alias labeling.

**Features:**

| Feature | Description |
|---|---|
| Access grant CRUD | Create, read, update, and delete access grants with alias and permission settings. |
| Public access | Public (unauthenticated) portfolio sharing via access ID. |
| Private access | User-to-user portfolio sharing with grantee association. |
| Public portfolio view | Unauthenticated endpoint returning portfolio performance, holdings with allocation percentages, and optionally recent activities. Premium-gated detail levels. |
| Impersonation | Admin impersonation of any user. Access-grant-based impersonation for grantees. Public access impersonation for unauthenticated viewers. |
| Subscription gating | Access creation/update blocked for Basic subscribers when subscription feature is enabled. |

**Location:**

- `apps/api/src/app/access/` -- controller, service
- `apps/api/src/app/endpoints/public/` -- public portfolio endpoint
- `apps/api/src/services/impersonation/` -- impersonation validation service

---

### 10. Administration

**Description:** Platform administration panel for managing users, settings, market data, job queues, and platform-wide configuration. Admin-only operations for system management.

**Features:**

| Feature | Description |
|---|---|
| Admin dashboard | Platform statistics: activity count, user count, data provider status, version info. |
| User management | Paginated user listing with analytics (engagement, country, subscription, API requests). User detail view. Access token rotation. User deletion. |
| Platform settings | Property-based configuration: data gathering toggle, read-only mode, user signup, system messages, coupon management. Cascading side effects (read-only disables signup; currency changes reinitialize exchange rates). |
| Market data management | Paginated asset profile listing with filtering and presets. Add, edit, delete asset profiles. Trigger data gathering per-symbol or globally. Test scraper configurations. |
| Data provider status | Health monitoring for all configured data providers and enhancers. |
| Cache management | Full Redis cache flush endpoint. |
| Demo user sync | Copies template activities to the demo user account, resetting it to a known state. |

**Location:**

- `apps/api/src/app/admin/` -- admin controller, admin service
- `apps/api/src/app/admin/queue/` -- queue management controller
- `apps/api/src/app/cache/` -- cache flush controller
- `apps/api/src/services/demo/` -- demo user sync service

---

### 11. Subscription and Payments

**Description:** Premium subscription management via Stripe payments with coupon support, subscription tier detection, and feature gating.

**Features:**

| Feature | Description |
|---|---|
| Stripe checkout | Create Stripe Checkout sessions with locale, metadata, and optional discount codes. |
| Stripe callback | Verify completed Stripe checkout sessions and create subscription records. |
| Coupon redemption | Validate and redeem coupons from the DB property table. Creates subscription with coupon duration at zero price. |
| Subscription tier detection | Determines Basic/Premium status from subscription records. Calculates offer keys based on creation date tiers (default, renewal, early-bird by year). |
| Duration extension | Subscriptions can have extra duration beyond the base offer. |
| Feature gating | Subscription type controls permissions: Premium gains `createApiKey`, `enableDataProviderGhostfolio`, `readMarketDataOfMarkets`, `reportDataGlitch`. Basic loses `accessHoldingsChart`, `createAccess`, `createWatchlistItem`, `readAiPrompt`, and more. |

**Location:**

- `apps/api/src/app/subscription/` -- controller, service

---

### 12. AI Portfolio Analysis

**Description:** AI-powered portfolio analysis using OpenRouter LLM integration. Generates structured prompts for portfolio evaluation.

**Features:**

| Feature | Description |
|---|---|
| Portfolio prompt generation | Generates a markdown table of holdings (name, symbol, currency, asset class, sub-class, allocation percentage) for direct pasting into AI chats. |
| Structured analysis prompt | Full analysis prompt with sections: Overview, Risk Assessment, Advantages, Disadvantages, Target Group, Optimization Ideas, Conclusion. Language-aware for localized responses. |
| OpenRouter text generation | Internal capability for AI text generation via `@openrouter/ai-sdk-provider` (API key and model from DB). Not exposed via endpoint. |

**Location:**

- `apps/api/src/app/endpoints/ai/` -- controller, service

---

### 13. Platform Management

**Description:** Management of investment platform entities (brokers, exchanges) that accounts are associated with.

**Features:**

| Feature | Description |
|---|---|
| Platform CRUD | Admin-level create, read, update, and delete of platform entities. |
| Platform listing with account counts | Admin endpoint returning platforms with their associated account counts. |
| User-facing platform listing | Read-only platform list sorted by name for non-admin users. |

**Location:**

- `apps/api/src/app/platform/` -- admin controller, service
- `apps/api/src/app/endpoints/platforms/` -- user-facing controller

---

### 14. Tag Management

**Description:** User-defined and system tags for categorizing activities and enabling filtered views and analysis rules.

**Features:**

| Feature | Description |
|---|---|
| Tag CRUD | Create, read, update, and delete tags. User-scoped creation (own tags) and admin creation (any user). |
| Tag activity count | Tags returned with their associated activity count. |
| System tags | Pre-seeded tags: `EMERGENCY_FUND` and `EXCLUDE_FROM_ANALYSIS` (created by DB seed). |

**Location:**

- `apps/api/src/app/endpoints/tags/` -- controller
- `apps/api/src/services/tag/` -- tag persistence service
- `prisma/seed.mts` -- tag seeding

---

### 15. Watchlist

**Description:** Asset tracking without transactions. Users can monitor symbols of interest with enriched market data.

**Features:**

| Feature | Description |
|---|---|
| Watchlist CRUD | Add and remove symbols from the user's watchlist. |
| Enriched watchlist data | Each item includes: asset profile name, live quotes, all-time high data, performance percentage, market condition indicator, and 50d/200d trend indicators. |
| Auto-create asset profiles | Automatically fetches and creates symbol profiles for newly watched assets. |
| Data gathering trigger | Triggers background data gathering when adding a new watchlist item. |

**Location:**

- `apps/api/src/app/endpoints/watchlist/` -- controller, service

---

### 16. Application Info and Health

**Description:** Application metadata, configuration exposure, and health monitoring for the platform.

**Features:**

| Feature | Description |
|---|---|
| Application info | Public endpoint returning benchmarks, base currency, currencies, demo auth token, global permissions, subscription offer, feature flags, and statistics. |
| Community statistics | Docker Hub pulls, GitHub stargazers/contributors, Slack community users, uptime (via Better Stack). Redis-cached. |
| Health check | Overall health (DB + Redis), per-data-provider health, per-data-enhancer health. Returns 200/503. |
| Logo proxy | Serves company favicons via Google Favicon service. Lookup by asset data source/symbol or direct URL. |
| Sitemap generation | Dynamic XML sitemap with blog posts, public routes, and personal finance tools. Multi-language URL support. |
| Web manifest | PWA web manifest serving with language code and root URL interpolation. |

**Location:**

- `apps/api/src/app/info/` -- controller, service
- `apps/api/src/app/health/` -- controller, service
- `apps/api/src/app/logo/` -- controller, service
- `apps/api/src/app/endpoints/sitemap/` -- controller, service
- `apps/api/src/app/endpoints/assets/` -- web manifest controller

---

### 17. Social Media Automation

**Description:** Automated social media posting for market sentiment updates.

**Features:**

| Feature | Description |
|---|---|
| Fear & Greed tweet | Daily automated tweet with current Fear & Greed Index value, emoji, text description, and benchmark ATH comparison. Skips weekends. |

**Location:**

- `apps/api/src/services/twitter-bot/` -- Twitter bot service

---

### 18. Internationalization (Backend)

**Description:** Server-side internationalization support for translated content and localized route paths.

**Features:**

| Feature | Description |
|---|---|
| XLF translation loading | Reads XLF translation files for server-side string localization. |
| Route path translation | Translates URL path segments for sitemap generation across 13 supported locales. |
| SEO meta tag injection | HTML template middleware injects dynamic SEO meta tags for blog posts and pages. |

**Location:**

- `apps/api/src/services/i18n/` -- i18n service
- `apps/api/src/middlewares/html-template.middleware.ts` -- HTML template middleware

---

## Client Application (Frontend -- Angular)

---

### 19. Dashboard (Home)

**Description:** Main user-facing dashboard providing a consolidated view of portfolio performance, holdings, summary statistics, market data, and watchlist.

**Features:**

| Feature | Description |
|---|---|
| Performance overview | Line chart of historical portfolio data with animated performance counter, all-time high/low indicators. |
| Holdings view | Toggle between Active/Closed holdings. Switchable view modes: data table or treemap chart. |
| Portfolio summary | Aggregated financial KPIs: buying power, cash, total value, emergency fund, time in market. |
| Market overview | Benchmark performance indicators and Fear & Greed Index (premium-gated). 365-day historical line chart. |
| Watchlist | Tracked symbols with enriched data (trend indicators, performance, market condition). Add/remove via dialog. |
| Zen mode | Minimalist dashboard view with only Overview and Holdings tabs. Separate route (`/zen`). |

**Location:**

- `apps/client/src/app/pages/home/` -- home page and sub-routes
- `apps/client/src/app/components/home-overview/` -- performance overview component
- `apps/client/src/app/components/home-holdings/` -- holdings list/treemap
- `apps/client/src/app/components/home-summary/` -- summary card
- `apps/client/src/app/components/home-market/` -- market overview
- `apps/client/src/app/components/home-watchlist/` -- watchlist management
- `apps/client/src/app/pages/zen/` -- zen mode page

---

### 20. Portfolio Views

**Description:** Detailed portfolio analysis pages providing multiple perspectives on portfolio composition, performance, and risk.

**Features:**

| Feature | Description |
|---|---|
| Analysis page | Portfolio analysis charts and performance metrics with benchmark comparison. |
| Activities page | Transaction log with full filtering, sorting, and pagination for BUY, SELL, DIVIDEND, FEE, INTEREST, and LIABILITY activities. |
| Allocations page | Asset allocation breakdown by type, sector, region, and other dimensions. Proportion charts. |
| FIRE calculator | Financial Independence, Retire Early calculator for retirement planning projections. |
| X-Ray page | Static risk analysis visualization showing 16 rules across 8 risk categories with configurable thresholds. |
| Holding detail dialog | Comprehensive holding modal with activity history, price chart, allocation charts, tags management, and market data editor. Deep-linkable via URL query parameters. |
| Benchmark comparator | Chart overlay comparing portfolio performance against a selected market benchmark. |

**Location:**

- `apps/client/src/app/pages/portfolio/` -- portfolio page with 5 sub-routes (analysis, activities, allocations, fire, x-ray)
- `apps/client/src/app/components/holding-detail-dialog/` -- holding detail modal
- `apps/client/src/app/components/benchmark-comparator/` -- benchmark comparison chart
- `apps/client/src/app/components/portfolio-performance/` -- performance display (animated counter)
- `apps/client/src/app/components/portfolio-summary/` -- summary card with emergency fund management

---

### 21. Account Management

**Description:** Frontend for managing investment accounts, including account CRUD, balance tracking, and platform associations.

**Features:**

| Feature | Description |
|---|---|
| Accounts page | List of all investment accounts with create/edit dialogs. |
| Account creation/editing | Dialog for creating or updating accounts with name, currency, platform, and exclusion settings. |
| Balance transfer | Transfer balance between two accounts. |
| Account detail dialog | View account details with balance history and associated activities. |

**Location:**

- `apps/client/src/app/pages/accounts/` -- accounts page
- `apps/client/src/app/components/account-detail-dialog/` -- account detail modal

---

### 22. User Account Settings

**Description:** User profile and settings management including appearance, security, and membership.

**Features:**

| Feature | Description |
|---|---|
| User settings | Appearance/theme selection, base currency, language, date format, performance calculation type, view mode toggle. |
| Access token management | Show/hide access token. Rotate own access token with verification. |
| Biometric authentication | WebAuthn/FIDO2 device registration for passwordless login. |
| Stay signed in | Persistent session toggle via `SettingsStorageService`. |
| Experimental features | Toggle for enabling experimental/beta features. |
| Account deletion | Self-delete with access token confirmation dialog. |
| Membership management | Subscription tier display, Stripe checkout initiation, coupon redemption, API key creation, trial request. |
| Access management | Portfolio sharing configuration: list granted/received access, create/edit/delete access grants via dialogs. |

**Location:**

- `apps/client/src/app/pages/user-account/` -- user account page with 3 tabs (settings, membership, access)
- `apps/client/src/app/components/user-account-settings/` -- settings form
- `apps/client/src/app/components/user-account-membership/` -- membership card and actions
- `apps/client/src/app/components/user-account-access/` -- access grant management

---

### 23. Administration Panel

**Description:** Frontend admin interface for platform management, user administration, market data management, job queue monitoring, and settings configuration.

**Features:**

| Feature | Description |
|---|---|
| Admin overview | Platform statistics (activity count, user count, version), coupon management, system message configuration, data gathering toggle, read-only mode, user signup controls. |
| User management | Paginated user table with analytics (engagement, country, subscription, API requests). User detail dialog. User impersonation. User deletion. |
| Market data management | Paginated asset profile table with filtering (sub-class, data source, presets). Create/edit asset profiles via dialogs. Trigger data gathering per-symbol or globally. |
| Job queue monitoring | Sortable job table with status filtering, priority display, retry/delete actions. Shows both data-gathering and portfolio-snapshot queues. |
| Admin settings | Data provider status/health monitoring, Ghostfolio API key management, platform CRUD, tag CRUD. |
| Cache management | Redis cache flush action. |

**Location:**

- `apps/client/src/app/pages/admin/` -- admin page with 5 tabs (overview, jobs, market-data, settings, users)
- `apps/client/src/app/components/admin-overview/` -- platform overview
- `apps/client/src/app/components/admin-users/` -- user management
- `apps/client/src/app/components/admin-market-data/` -- market data management
- `apps/client/src/app/components/admin-jobs/` -- job queue monitoring
- `apps/client/src/app/components/admin-settings/` -- settings panel
- `apps/client/src/app/components/admin-platform/` -- platform CRUD
- `apps/client/src/app/components/admin-tag/` -- tag CRUD

---

### 24. Authentication and Registration

**Description:** Frontend authentication flows for login, registration, and WebAuthn/FIDO2 passwordless authentication.

**Features:**

| Feature | Description |
|---|---|
| Token-based login | Login dialog with security token input. |
| OAuth redirect handler | Auth page receives JWT from URL parameter (Google/OIDC callback landing), stores token, redirects to app. |
| WebAuthn login | Dedicated WebAuthn/FIDO2 passwordless authentication page. |
| User registration | "Get Started" registration page for new users. Registration dialog for account creation. |
| Demo mode | Live demo landing page for showcasing the application without registration. |

**Location:**

- `apps/client/src/app/pages/auth/` -- OAuth JWT handler
- `apps/client/src/app/pages/webauthn/` -- WebAuthn login page
- `apps/client/src/app/pages/register/` -- registration page
- `apps/client/src/app/pages/demo/` -- demo mode page
- `apps/client/src/app/components/login-with-access-token-dialog/` -- token login dialog

---

### 25. Public Portfolio

**Description:** Publicly accessible portfolio view for shared portfolios without authentication.

**Features:**

| Feature | Description |
|---|---|
| Public portfolio view | Displays shared portfolio performance (1d, YTD, max), holdings with allocation percentages, and optionally recent activities. Access-ID-based routing. |

**Location:**

- `apps/client/src/app/pages/public/` -- public portfolio page

---

### 26. Content and Marketing Pages

**Description:** Public-facing informational, educational, and marketing pages for the Ghostfolio platform.

**Features:**

| Feature | Description |
|---|---|
| About | Project information, team, tech stack. Tabbed with Changelog, License, OSS Friends, Privacy Policy, Terms of Service. |
| Blog | Static blog posts as Angular components, organized by year (2021-2025). Covers milestones, events, promotions, and investment education. |
| FAQ | Frequently asked questions with tabs for general, SaaS, and self-hosting audiences. |
| Features showcase | Product feature marketing page. |
| Pricing | Subscription pricing tiers and plan comparison. |
| Resources | Resource links overview, financial glossary, user guides, market resources, and personal finance tool comparisons (with "open-source alternative to" sub-routes). |
| Markets | Public-facing market overview page. |
| Landing page | Onboarding page for new visitors. |
| Open Startup | Transparency page showing Ghostfolio's own metrics (GitHub stars, Docker pulls, etc.). |

**Location:**

- `apps/client/src/app/pages/about/` -- about section with 6 sub-pages
- `apps/client/src/app/pages/blog/` -- blog listing and 22+ blog post components
- `apps/client/src/app/pages/faq/` -- FAQ with 3 tabs
- `apps/client/src/app/pages/features/` -- feature showcase
- `apps/client/src/app/pages/pricing/` -- pricing page
- `apps/client/src/app/pages/resources/` -- resources with 5 sub-pages
- `apps/client/src/app/pages/markets/` -- public markets page
- `apps/client/src/app/pages/landing/` -- landing page
- `apps/client/src/app/pages/open/` -- open startup page

---

### 27. Internationalization (Frontend)

**Description:** Multi-language support across the Angular client with 13 locales and localized URL paths.

**Features:**

| Feature | Description |
|---|---|
| 13 locales | Catalan, German, English, Spanish, French, Italian, Korean, Dutch, Polish, Portuguese, Turkish, Ukrainian, Chinese. |
| Localized URL paths | Route path segments translated via `$localize` for SEO-friendly localized URLs. |
| XLF translation files | Standard Angular i18n with XLF format. Extraction and merge via `ng-extract-i18n-merge`. |
| Language service | `LanguageService` in core for runtime language management. |
| API page | i18n debugging/inspection page at `/i18n`. |

**Location:**

- `apps/client/src/locales/` -- 13 XLF translation files
- `apps/client/src/app/core/` -- LanguageService
- `apps/client/src/app/pages/i18n/` -- i18n inspection page
- `libs/common/src/lib/routes/routes.ts` -- centralized route definitions with `$localize`

---

### 28. Frontend Infrastructure

**Description:** Cross-cutting frontend infrastructure including centralized HTTP client, authentication interceptors, error handling, and PWA support.

**Features:**

| Feature | Description |
|---|---|
| DataService | Centralized HTTP client with ~60+ methods covering all API domains. Consistent filter building, date parsing, and response transformation. |
| AdminService | Admin-specific HTTP client for administrative operations. |
| Auth interceptor | Attaches JWT Bearer token and impersonation headers to all outgoing requests. |
| Error interceptor | Per-status-code error handling: 401 (redirect to login), 403 (snackbar), 429 (rate limit), 500 (generic). |
| Auth guard | Single route guard handling authentication checks, UTM redirects, view mode routing (ZEN/DEFAULT), language mismatch correction, and public vs. private route access. |
| User state management | `ObservableStore`-based reactive user state in `UserService`. |
| PWA service worker | Offline caching with two asset groups: `app` (prefetch) and `assets` (lazy). No push notifications. |
| Deep-linking | URL query parameters trigger holding detail dialog (`dataSource`, `holdingDetailDialog`, `symbol`). |
| ICS calendar export | Calendar file generation service for activity/dividend export. |

**Location:**

- `libs/ui/src/lib/services/data.service.ts` -- centralized API client
- `libs/ui/src/lib/services/admin.service.ts` -- admin API client
- `apps/client/src/app/core/auth.interceptor.ts` -- auth interceptor
- `apps/client/src/app/core/http-response.interceptor.ts` -- error interceptor
- `apps/client/src/app/core/auth.guard.ts` -- route guard
- `apps/client/src/app/services/user/` -- user state service
- `apps/client/src/app/services/ics/` -- ICS export service
- `apps/client/ngsw-config.json` -- PWA service worker config

---

## Shared Library: `@ghostfolio/common`

---

### 29. Shared Domain Kernel

**Description:** Framework-agnostic shared code used by both backend and frontend. Contains DTOs, interfaces, types, helpers, permissions, route definitions, and calculation utilities.

**Features:**

| Feature | Description |
|---|---|
| 24 DTOs | Data transfer objects with `class-validator` decorators for request validation. |
| 60+ interfaces | Type contracts for domain entities, API responses, and service contracts. |
| 20+ type aliases | Domain type definitions for enumerations and computed types. |
| Permissions system | 4 roles (ADMIN, USER, DEMO, INACTIVE), 65+ fine-grained permissions, role-to-permission mapping. |
| Route definitions | Centralized internal and public route definitions with i18n-localizable paths. |
| Helper functions | Currency utilities, date helpers, filter building, data source mapping, exchange rate logic. |
| Validators | Custom class-validator decorators for domain-specific validation. |
| Configuration constants | Shared constants: default currency, cache TTLs, chart limits, activity types, data sources. |

**Location:**

- `libs/common/src/lib/` -- dtos/, interfaces/, types/, models/, routes/, helpers, permissions, config, validators

---

## Shared Library: `@ghostfolio/ui`

---

### 30. UI Component Library

**Description:** Shared Angular component library with 35+ reusable `gf-`-prefixed standalone components, services, and visualizations used across the client app.

**Features:**

| Feature | Description |
|---|---|
| Data tables | Activities table, accounts table, holdings table -- sortable, paginated, filterable. |
| Charts | Line chart (Chart.js), treemap chart, portfolio proportion chart (pie/donut), world map chart. |
| Filter components | Activities filter, portfolio filter form, tags selector, currency selector, symbol autocomplete. |
| Dialog components | Dialog header/footer, benchmark detail dialog, historical market data editor dialog, alert/confirmation/prompt dialogs. |
| Indicator components | Trend indicator, premium indicator, activity type badge, entity logo, value display. |
| FIRE calculator | Financial Independence, Retire Early calculator component. |
| Assistant | AI assistant chat component with list items. |
| Notifications | Alert dialog, confirmation dialog, prompt dialog system. |
| Benchmark display | Benchmark component with detail dialog. |
| Membership card | Subscription/membership display card. |
| Carousel | Generic and logo carousel components. |
| Top holdings | Top holdings display component. |
| No transactions info | Empty-state placeholder for when no data exists. |

**Location:**

- `libs/ui/src/lib/` -- 35+ component directories with `gf-` prefix
- `libs/ui/.storybook/` -- Storybook configuration (21 stories)

---

## Summary

| # | Functional Area | Application | Feature Count |
|---|---|---|---|
| 1 | Authentication | API (Backend) | 9 |
| 2 | User Management | API (Backend) | 8 |
| 3 | Portfolio Management | API (Backend) | 15 |
| 4 | Activity Management | API (Backend) | 9 |
| 5 | Account Management | API (Backend) | 8 |
| 6 | Import and Export | API (Backend) | 8 |
| 7 | Market Data and Data Providers | API (Backend) | 12 |
| 8 | Background Job Processing | API (Backend) | 9 |
| 9 | Access and Sharing | API (Backend) | 6 |
| 10 | Administration | API (Backend) | 7 |
| 11 | Subscription and Payments | API (Backend) | 6 |
| 12 | AI Portfolio Analysis | API (Backend) | 3 |
| 13 | Platform Management | API (Backend) | 3 |
| 14 | Tag Management | API (Backend) | 3 |
| 15 | Watchlist | API (Backend) | 4 |
| 16 | Application Info and Health | API (Backend) | 6 |
| 17 | Social Media Automation | API (Backend) | 1 |
| 18 | Internationalization (Backend) | API (Backend) | 3 |
| 19 | Dashboard (Home) | Client (Frontend) | 6 |
| 20 | Portfolio Views | Client (Frontend) | 7 |
| 21 | Account Management | Client (Frontend) | 4 |
| 22 | User Account Settings | Client (Frontend) | 8 |
| 23 | Administration Panel | Client (Frontend) | 6 |
| 24 | Authentication and Registration | Client (Frontend) | 5 |
| 25 | Public Portfolio | Client (Frontend) | 1 |
| 26 | Content and Marketing Pages | Client (Frontend) | 9 |
| 27 | Internationalization (Frontend) | Client (Frontend) | 5 |
| 28 | Frontend Infrastructure | Client (Frontend) | 9 |
| 29 | Shared Domain Kernel | Common Library | 8 |
| 30 | UI Component Library | UI Library | 12 |
| | **Total** | | **190** |
