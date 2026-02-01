# Local Development Quick Start

This document describes how to set up the Ghostfolio project for local development as quickly as possible.

For a comprehensive overview of the project architecture, see [project-setup.md](project-setup.md).

## Prerequisites

### Software

| Software | Version | Purpose | Required |
| -------- | ------- | ------- | -------- |
| Node.js | `>=22.18.0` (see [.nvmrc](../../.nvmrc) and `engines` in [package.json](../../package.json)) | JavaScript runtime for backend and frontend | Yes |
| npm | Ships with Node.js | Package manager for dependency installation and scripts | Yes |
| Docker (with Compose v2) | No pinned version | Runs PostgreSQL and Redis containers for development | Yes |
| Git | No pinned version | Version control, cloning the repository | Yes |
| Visual Studio Code | Any recent | IDE with debug configuration for API debugging | No |
| openssl | Any recent | Generate self-signed SSL certificates for HTTPS on localhost | No (needed once for client HTTPS) |
| nvm | Any recent | Node.js version manager; reads `.nvmrc` automatically | No (recommended) |

### Infrastructure Services (via Docker)

| Service | Image | Purpose |
| ------- | ----- | ------- |
| PostgreSQL | `postgres:15-alpine` | Primary relational database (Prisma ORM) |
| Redis | `redis:alpine` | Application cache and Bull job queue backend |

Source: [docker/docker-compose.yml](../../docker/docker-compose.yml), [docker/docker-compose.dev.yml](../../docker/docker-compose.dev.yml)

### Accesses

No external accounts, API keys, or third-party registrations are required for basic local development. The default data sources (Yahoo Finance, CoinGecko without key, Manual) work out of the box.

| Access | Purpose | How to Obtain | Required |
| ------ | ------- | ------------- | -------- |
| CoinGecko API Key | Higher rate limits for cryptocurrency data | Register at https://www.coingecko.com/en/api | No |
| Alpha Vantage API Key | Stock/ETF market data provider | Register at https://www.alphavantage.co/support/#api-key | No |
| Google OAuth credentials | Google sign-in feature | Create OAuth 2.0 credentials in Google Cloud Console | No |
| OIDC provider credentials | OpenID Connect sign-in | Register app with your OIDC provider | No |
| Other data provider API keys | EOD Historical Data, Financial Modeling Prep, RapidAPI, OpenFIGI | Register at respective provider websites | No |

See [README.md](../../README.md) "Supported Environment Variables" section for the full list of optional API key environment variables.

## Setup

See also [DEVELOPMENT.md](../../DEVELOPMENT.md) for the official development guide.

1. **Clone the repository**
   ```bash
   git clone https://github.com/ghostfolio/ghostfolio.git
   cd ghostfolio
   ```

2. **Configure the environment file**
   ```bash
   cp .env.dev .env
   ```
   Edit `.env` and replace the 4 placeholders with your own values:

   | Placeholder | Variable | How to Generate |
   | ----------- | -------- | --------------- |
   | `<INSERT_POSTGRES_PASSWORD>` | `POSTGRES_PASSWORD` | Any password string (e.g. `openssl rand -hex 16`) |
   | `<INSERT_REDIS_PASSWORD>` | `REDIS_PASSWORD` | Any password string (e.g. `openssl rand -hex 16`) |
   | `<INSERT_RANDOM_STRING>` | `ACCESS_TOKEN_SALT` | A random string (e.g. `openssl rand -hex 32`) |
   | `<INSERT_RANDOM_STRING>` | `JWT_SECRET_KEY` | A different random string (e.g. `openssl rand -hex 32`) |

   All other values in `.env.dev` have usable defaults. Source: [.env.dev](../../.env.dev)

3. **Install Node.js dependencies**
   ```bash
   npm install
   ```
   This automatically runs `prisma generate` (via `postinstall`) and sets up Husky git hooks (via `prepare`).

4. **Start Docker infrastructure services**
   ```bash
   docker compose -f docker/docker-compose.dev.yml up -d
   ```
   Wait until both containers are healthy:
   ```bash
   docker ps --format "table {{.Names}}\t{{.Status}}"
   ```
   Expected: `gf-postgres-dev` and `gf-redis-dev` both show `Up ... (healthy)`.

5. **Initialize the database**
   ```bash
   npm run database:setup
   ```
   This runs `prisma db push` (creates schema) then `prisma db seed` (creates two default tags: `EMERGENCY_FUND` and `EXCLUDE_FROM_ANALYSIS`).

6. **Generate SSL certificates** (one-time, required for the client dev server)
   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes \
     -keyout apps/client/localhost.pem \
     -out apps/client/localhost.cert \
     -days 365 \
     -subj "/C=CH/ST=State/L=City/O=Organization/OU=Unit/CN=localhost"
   ```

7. **Start the API server** (Terminal 1)
   ```bash
   npm run start:server
   ```
   The API runs at **http://localhost:3333**. Verify: `curl http://localhost:3333/api/v1/health` should return `{"status":"OK"}`.

8. **Start the client** (Terminal 2)
   ```bash
   npm run start:client
   ```
   The client opens at **https://localhost:4200/en** (accept the self-signed certificate in your browser).

9. **Create the first user**
   - Open https://localhost:4200/en in your browser
   - Click "Get Started"
   - The first user created automatically receives the `ADMIN` role

### Dependency chain

```
Clone repo
  └─> cp .env.dev .env (fill 4 placeholders)
       └─> npm install (deps + prisma generate + husky hooks)
            └─> docker compose up -d (PostgreSQL + Redis)
                 └─> npm run database:setup (requires PostgreSQL healthy)
                      └─> npm run start:server (Terminal 1, requires DB + Redis)
                           └─> npm run start:client (Terminal 2, requires API + SSL certs)
                                └─> Create first ADMIN user in browser
```

## Running the Stack

| Service | Command | Port | Notes |
| ------- | ------- | ---- | ----- |
| PostgreSQL | `docker compose -f docker/docker-compose.dev.yml up -d` | 5432 | Container: `gf-postgres-dev` |
| Redis | (started with PostgreSQL above) | 6379 | Container: `gf-redis-dev` |
| API Server (serve) | `npm run start:server` | 3333 | NestJS with live reload |
| API Server (debug) | `npm run watch:server` + VS Code "Debug API" | 3333 | Build in watch mode, attach VS Code debugger |
| Client (English) | `npm run start:client` | 4200 | Angular with HMR, HTTPS |
| Storybook | `npm run start:storybook` | 4400 | Component library UI |
| Prisma Studio | `npm run database:gui` | 5555 | Database browser GUI |

Start order:

1. Docker infrastructure (PostgreSQL + Redis)
2. API server (requires DB + Redis)
3. Client (requires API server for proxy)
4. Storybook (independent, optional)

### Stopping services

```bash
# Stop Docker infrastructure
docker compose -f docker/docker-compose.dev.yml down

# Stop and destroy database volume (full reset)
docker compose -f docker/docker-compose.dev.yml down -v
```

API server and client: stop with `Ctrl+C` in their respective terminals.

### Changing client locale

Edit the `start:client` script in `package.json` and change `--configuration=development-en` to the desired locale (e.g. `--configuration=development-de`), then open `https://localhost:4200/de`.

Available locales: `ca`, `de`, `en`, `es`, `fr`, `it`, `ko`, `nl`, `pl`, `pt`, `tr`, `uk`, `zh`.

## URLs and Ports

| URL | Purpose |
| --- | ------- |
| `https://localhost:4200/en` | Angular client (default English) |
| `http://localhost:3333` | NestJS API server |
| `http://localhost:3333/api/v1/health` | API health check |
| `http://localhost:4400` | Storybook component library |
| `http://localhost:5555` | Prisma Studio (database GUI) |

### API proxy

The Angular dev server proxies `/api/*` and `/assets/*` requests to `http://0.0.0.0:3333`. Source: [apps/client/proxy.conf.json](../../apps/client/proxy.conf.json)

### Example requests

```bash
# Health check (no auth required)
curl -s http://localhost:3333/api/v1/health
# Response: {"status":"OK"}

# Authenticate (get Bearer token)
curl -s -X POST http://localhost:3333/api/v1/auth/anonymous \
  -H "Content-Type: application/json" \
  -d '{"accessToken": "<SECURITY_TOKEN_OF_ACCOUNT>"}'
# Response: {"authToken":"eyJh..."}

# Use Bearer token for authenticated requests
curl -s http://localhost:3333/api/v1/info \
  -H "Authorization: Bearer eyJh..."

# Import activities (auth required)
curl -s -X POST http://localhost:3333/api/v1/import \
  -H "Authorization: Bearer eyJh..." \
  -H "Content-Type: application/json" \
  -d '{
    "activities": [{
      "currency": "USD",
      "dataSource": "YAHOO",
      "date": "2021-09-15T00:00:00.000Z",
      "fee": 19,
      "quantity": 5,
      "symbol": "MSFT",
      "type": "BUY",
      "unitPrice": 298.58
    }]
  }'
```

See [README.md](../../README.md) "Public API" section for the complete API documentation.

### API versioning

The API uses URI-based versioning with `/api/v1/` as default. Some endpoints use `/api/v2/` (e.g. portfolio performance, Ghostfolio data provider). A few endpoints (OAuth callbacks, sitemap) are version-neutral.

### No Swagger/OpenAPI

The project does not include Swagger or OpenAPI documentation. The API is documented in [README.md](../../README.md).

## Infrastructure Credentials

> **Note:** All credentials below are for local development only. Values are set in your `.env` file (copied from [.env.dev](../../.env.dev)).

### PostgreSQL

| Field | Value |
| ----- | ----- |
| Host | `localhost` |
| Port | `5432` (configurable via `POSTGRES_PORT`) |
| Database | `ghostfolio-db` |
| Username | `user` |
| Password | Your chosen value for `POSTGRES_PASSWORD` |
| Connection URL | `postgresql://user:<password>@localhost:5432/ghostfolio-db?connect_timeout=300&sslmode=prefer` |

### Redis

| Field | Value |
| ----- | ----- |
| Host | `localhost` |
| Port | `6379` (configurable via `REDIS_PORT`) |
| Password | Your chosen value for `REDIS_PASSWORD` |
| Database Index | `0` (default) |

### Security Tokens

| Field | Value |
| ----- | ----- |
| `ACCESS_TOKEN_SALT` | Your chosen random string |
| `JWT_SECRET_KEY` | Your chosen random string |

Generate with: `openssl rand -hex 32`

## Test Accounts

There are **no pre-defined test accounts**. The database seed only creates two tags, no users.

**Creating users:**

- The first user created via "Get Started" in the browser automatically becomes `ADMIN`
- All subsequent users receive the `USER` role
- Authentication is via security token by default (`ENABLE_FEATURE_AUTH_TOKEN=true`)

**Available roles:**

| Role | Description |
| ---- | ----------- |
| `ADMIN` | Full access including admin panel, user management, platform management |
| `USER` | Standard access to own accounts, orders, portfolio |
| `DEMO` | Read-only access (for public demo) |
| `INACTIVE` | Disabled account with no permissions |

**Demo user:** Configured at runtime through the admin panel by setting `DEMO_USER_ID` and `DEMO_ACCOUNT_ID` in the database `Property` table. Not available out of the box.

## Development Commands

See [DEVELOPMENT.md](../../DEVELOPMENT.md) for additional context on development workflows.

### Essential commands

| Command | Purpose |
| ------- | ------- |
| `npm run start:server` | Start API server with live reload |
| `npm run start:client` | Start Angular client with HMR |
| `npm run start:storybook` | Start Storybook component library |
| `npm test` | Run all tests (API + common) |
| `npm run lint` | Lint all projects |
| `npm run format` | Auto-format all files with Prettier |
| `npm run database:setup` | Initialize database (schema push + seed) |
| `npm run database:push` | Sync Prisma schema to database |
| `npm run database:gui` | Open Prisma Studio GUI |

### Build commands

| Command | Purpose |
| ------- | ------- |
| `npm run build:production` | Full production build (API + client + Storybook) |
| `npm run analyze:client` | Build client with bundle analyzer (opens on port 1234) |

### Test commands

| Command | Purpose |
| ------- | ------- |
| `npm test` | Run API and common tests sequentially |
| `npm run test:api` | Run API tests only |
| `npm run test:common` | Run common library tests only |
| `npm run test:single` | Run a single test file (edit filename in script) |
| `npm run watch:test` | Run tests in watch mode |
| `npm run affected:test` | Run tests for affected projects only |

### Lint and format commands

| Command | Purpose |
| ------- | ------- |
| `npm run lint` | Lint all projects |
| `npm run affected:lint` | Lint affected projects only |
| `npm run format:write` | Auto-fix formatting |
| `npm run format:check` | Check formatting without writing |

### Database commands

| Command | Purpose |
| ------- | ------- |
| `npm run database:setup` | Full setup: push schema + seed |
| `npm run database:push` | Push Prisma schema (no migration files) |
| `npm run database:migrate` | Apply pending migrations (production) |
| `npm run database:seed` | Seed the database |
| `npm run database:gui` | Open Prisma Studio |
| `npm run database:generate-typings` | Regenerate Prisma client types |
| `npm run database:format-schema` | Format Prisma schema file |
| `npm run database:validate-schema` | Validate Prisma schema file |
| `npm run prisma migrate dev --name <name>` | Create a named migration |

### Utility commands

| Command | Purpose |
| ------- | ------- |
| `npm run dep-graph` | Open Nx dependency graph visualization |
| `npm run extract-locales` | Extract i18n translation strings |
| `npm run watch:server` | Build API in watch mode (for VS Code debugging) |

### Git hooks (automatic via Husky)

The pre-commit hook runs:
1. `npm run affected:lint` -- lints affected files, aborts on errors
2. `npm run format:check --uncommitted` -- checks formatting, aborts on issues

Source: [.husky/pre-commit](../../.husky/pre-commit)

## Environment Variables

See [README.md](../../README.md) "Supported Environment Variables" section for the documented subset. The full configuration is defined in [apps/api/src/services/configuration/configuration.service.ts](../../apps/api/src/services/configuration/configuration.service.ts).

### Required (must be set in `.env`)

| Variable | Description |
| -------- | ----------- |
| `ACCESS_TOKEN_SALT` | Random string for hashing access tokens |
| `JWT_SECRET_KEY` | Random string for signing JWTs |
| `DATABASE_URL` | PostgreSQL connection URL (auto-constructed in `.env.dev` from `POSTGRES_*` vars) |
| `POSTGRES_DB` | PostgreSQL database name (default: `ghostfolio-db`) |
| `POSTGRES_USER` | PostgreSQL username (default: `user`) |
| `POSTGRES_PASSWORD` | PostgreSQL password (no default, must be set) |
| `REDIS_PASSWORD` | Redis password (no default in `.env.dev`, must be set) |

### Optional (with defaults)

| Variable | Description | Default |
| -------- | ----------- | ------- |
| `HOST` | Application bind address | `0.0.0.0` |
| `PORT` | Application port | `3333` |
| `ROOT_URL` | Root URL for callbacks and links | `https://0.0.0.0:4200` (dev) |
| `REDIS_HOST` | Redis hostname | `localhost` |
| `REDIS_PORT` | Redis port | `6379` |
| `REDIS_DB` | Redis database index | `0` |
| `REQUEST_TIMEOUT` | Data provider request timeout (ms) | `3000` |
| `DATA_SOURCE_EXCHANGE_RATES` | Exchange rate data source | `YAHOO` |
| `DATA_SOURCE_IMPORT` | Default import data source | `YAHOO` |
| `DATA_SOURCES` | Enabled data sources (JSON array) | `["COINGECKO","MANUAL","YAHOO"]` |
| `CACHE_TTL` | General cache TTL (ms) | `1` |
| `CACHE_QUOTES_TTL` | Market quotes cache TTL (ms) | `60000` |
| `MAX_ACTIVITIES_TO_IMPORT` | Max activities per import | unlimited |
| `MAX_CHART_ITEMS` | Max chart data points | `365` |

### Feature toggles

| Variable | Description | Default |
| -------- | ----------- | ------- |
| `ENABLE_FEATURE_AUTH_TOKEN` | Token-based authentication | `true` |
| `ENABLE_FEATURE_AUTH_GOOGLE` | Google OAuth login | `false` |
| `ENABLE_FEATURE_AUTH_OIDC` | OpenID Connect login | `false` |
| `ENABLE_FEATURE_FEAR_AND_GREED_INDEX` | Fear & Greed Index widget | `false` |
| `ENABLE_FEATURE_GATHER_NEW_EXCHANGE_RATES` | Auto-gather exchange rates | `true` |
| `ENABLE_FEATURE_READ_ONLY_MODE` | Read-only mode | `false` |
| `ENABLE_FEATURE_STATISTICS` | Usage statistics | `false` |
| `ENABLE_FEATURE_SUBSCRIPTION` | Premium subscriptions | `false` |
| `ENABLE_FEATURE_SYSTEM_MESSAGE` | System-wide notifications | `false` |

### External service API keys (all optional, all default to empty string)

| Variable | Service |
| -------- | ------- |
| `API_KEY_ALPHA_VANTAGE` | Alpha Vantage |
| `API_KEY_COINGECKO_DEMO` | CoinGecko (Demo tier) |
| `API_KEY_COINGECKO_PRO` | CoinGecko (Pro tier) |
| `API_KEY_EOD_HISTORICAL_DATA` | EOD Historical Data |
| `API_KEY_FINANCIAL_MODELING_PREP` | Financial Modeling Prep |
| `API_KEY_OPEN_FIGI` | OpenFIGI |
| `API_KEY_RAPID_API` | RapidAPI |
| `GOOGLE_CLIENT_ID` / `GOOGLE_SECRET` | Google OAuth |
| `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` / `OIDC_ISSUER` | OpenID Connect |
| `STRIPE_SECRET_KEY` | Stripe payments |

See [README.md](../../README.md) for the complete OIDC variable list and descriptions.
