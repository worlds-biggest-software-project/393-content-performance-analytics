# Content Performance Analytics — Phased Development Plan

> Project: 393-content-performance-analytics · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three data-model
suggestions. The relational schema follows **data-model-suggestion-1 (Entity-Centric Normalized Relational)**
as the canonical store, because the core buyer (editorial teams and analysts) needs full SQL access across the
article → author → topic → engagement → conversion pipeline with referential integrity. The high-volume raw
ingestion path borrows the append-only idea from suggestion-3 (a partitioned `raw_events` table that is rolled
up into the daily `article_metrics` aggregates), so we get both replayable raw history and fast dashboard reads.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language (backend) | **Python 3.12** | The differentiating features are NLP topic tagging (spaCy / Hugging Face Transformers) and predictive trending — both are Python-native per research.md. Keeping ingestion, analytics, and ML in one language avoids a polyglot split. |
| API framework | **FastAPI** | Async (needed for high-throughput event ingestion and concurrent external API pulls), first-class Pydantic models, and auto-generated **OpenAPI 3.1** specs — a stated standards requirement. |
| Data validation | **Pydantic v2** | Drives request/response schemas and the OpenAPI 3.1 / JSON Schema 2020-12 surface required by standards.md. |
| Primary database | **PostgreSQL 16** | Suggestion-1 relies on declarative range **partitioning** (metrics, search, social, conversions, audit), `JSONB`, `GIN` indexes, arrays, and `gen_random_uuid()`. Self-hostable per README deployment goal. |
| Time-series rollups | **PostgreSQL native partitioning** (+ optional TimescaleDB extension) | Avoids a second datastore for the MVP. Daily-partitioned `article_metrics` gives period-over-period queries with partition pruning. |
| Cache / real-time counters | **Redis 7** | Real-time active-reader display and rate counters need sub-second reads that must not hit Postgres on every heartbeat. Also backs the task queue. |
| Task queue | **Celery + Redis broker** | Async workloads: GSC/BuzzSumo pulls, NLP tagging, nightly rollups, digest generation. Celery Beat replaces Airflow for scheduling (lighter to self-host than Airflow for this scope). |
| Search / faceted catalogue | **PostgreSQL full-text (tsvector) for MVP; Elasticsearch optional later** | research.md lists Elasticsearch, but Postgres FTS covers MVP catalogue search without a second service. Elasticsearch is a Phase-9 opt-in. |
| Tracking tag | **Vanilla TypeScript, bundled to a single minified JS** | CMS-agnostic JS tag is the MVP integration surface (features.md). No framework dependency keeps the tag <5 KB and privacy-first (cookieless). |
| Frontend dashboard | **Next.js 15 (React, App Router) + Tremor charts + Tailwind** | Editorial users need a polished dashboard, not a notebook. Tremor gives analytics-oriented chart components quickly. |
| NLP | **spaCy 3 (NER, lemmatisation) + Hugging Face Transformers (zero-shot classification)** | Automated topic tagging mapped to **IAB Content Taxonomy 3.0**; spaCy is MIT, Transformers Apache-2.0 (licence-clean per features.md). |
| LLM provider abstraction | **LiteLLM** wrapper | Editorial briefings and headline suggestions need an LLM; LiteLLM lets a self-hoster point at OpenAI, Anthropic, or a local model. |
| External integrations | **google-api-python-client** (Search Console), BuzzSumo REST, GA4 Data API | Listed data sources in research.md / standards.md. |
| Auth | **OAuth 2.0 + JWT (RFC 6749 / 7519)**, OIDC-ready | standards.md mandates OAuth 2.0 for the developer API and OIDC for enterprise SSO. JWT access tokens, opaque refresh tokens. |
| Migrations | **Alembic** | Standard for SQLAlchemy; suggestion-1 has 14 tables incl. partitioned ones needing managed DDL. |
| ORM / query layer | **SQLAlchemy 2.0 (core + ORM)** | Editorial entities use ORM; high-volume metric reads use Core for tuned SQL. |
| Testing | **pytest, pytest-asyncio, testcontainers (Postgres/Redis), Playwright (frontend e2e)** | Real-dependency integration tests via ephemeral containers; Playwright for dashboard e2e. |
| Code quality | **Ruff (lint+format), mypy (strict), ESLint+Prettier (frontend)** | Single fast toolchain for Python; standard JS tooling. |
| Packaging / runtime | **uv (Python deps), pnpm (frontend), Docker + docker-compose** | Self-hostable per README; compose brings up api, worker, beat, postgres, redis, web. |
| Observability | **structlog (JSON logs), OpenTelemetry traces, Prometheus `/metrics`** | API observability; `Cache-Status` header (RFC 9211) on cached report endpoints. |

### Project Structure

```
content-performance-analytics/
├── pyproject.toml                 # uv-managed; ruff + mypy + pytest config
├── docker-compose.yml             # api, worker, beat, postgres, redis, web
├── Dockerfile                     # multi-stage: builder -> runtime (api/worker share image)
├── .env.example
├── alembic.ini
├── README.md
├── docs/
│   └── metric-taxonomy.md         # the open, published engagement-metric definitions
├── migrations/                    # Alembic versions (incl. partition management)
│   └── versions/
├── src/
│   └── cpa/
│       ├── __init__.py
│       ├── config.py              # Pydantic Settings (env-driven)
│       ├── main.py                # FastAPI app factory, router registration
│       ├── db/
│       │   ├── session.py         # async engine, session maker
│       │   ├── base.py            # SQLAlchemy declarative base, mixins
│       │   ├── models/            # one module per entity group
│       │   │   ├── tenant.py
│       │   │   ├── author.py
│       │   │   ├── topic.py
│       │   │   ├── article.py
│       │   │   ├── metrics.py
│       │   │   ├── signals.py     # search_impressions, social_signals
│       │   │   ├── conversion.py
│       │   │   ├── trend.py
│       │   │   └── ai_audit.py
│       │   └── partitions.py      # helper to create/rotate range partitions
│       ├── schemas/               # Pydantic request/response models
│       ├── api/
│       │   ├── deps.py            # auth, tenant-scoping, pagination deps
│       │   ├── routers/
│       │   │   ├── auth.py
│       │   │   ├── ingest.py      # /collect event endpoint
│       │   │   ├── articles.py
│       │   │   ├── authors.py
│       │   │   ├── topics.py
│       │   │   ├── reports.py     # aggregated analytics queries
│       │   │   ├── realtime.py    # active readers
│       │   │   ├── conversions.py
│       │   │   ├── trends.py
│       │   │   ├── insights.py    # AI suggestions / briefings
│       │   │   └── integrations.py
│       │   └── errors.py
│       ├── services/              # business logic (pure, testable)
│       │   ├── ingestion.py
│       │   ├── sessionizer.py
│       │   ├── rollup.py
│       │   ├── realtime.py
│       │   ├── attribution.py
│       │   ├── trending.py
│       │   ├── tagging.py         # NLP
│       │   ├── briefing.py        # LLM
│       │   └── roi.py
│       ├── integrations/
│       │   ├── search_console.py
│       │   ├── buzzsumo.py
│       │   └── ga4.py
│       ├── tasks/                 # Celery tasks + beat schedule
│       │   ├── app.py
│       │   ├── rollups.py
│       │   ├── fetchers.py
│       │   ├── nlp.py
│       │   └── digests.py
│       ├── security/              # oauth, jwt, password, consent
│       └── telemetry.py
├── tracker/                       # the JS tracking tag (TypeScript)
│   ├── package.json
│   ├── src/cpa.ts
│   └── tests/cpa.spec.ts          # jsdom unit tests
├── web/                           # Next.js dashboard
│   ├── package.json
│   ├── app/
│   ├── components/
│   └── lib/api-client.ts          # typed client generated from OpenAPI
└── tests/
    ├── conftest.py                # testcontainers fixtures
    ├── unit/
    ├── integration/
    └── e2e/
```

---

## Phase 1: Foundation & Tenancy

### Purpose
Stand up the repository, configuration, database, migrations, and multi-tenant primitives that every later phase
depends on. After this phase the API boots, connects to Postgres and Redis, runs migrations, and serves an
authenticated, tenant-scoped health and `/me` endpoint. No analytics yet — just the skeleton everything hangs on.

### Tasks

#### 1.1 — Project scaffold, config, and container stack

**What**: Create the repo layout, `pyproject.toml`, Docker/compose stack, and a Pydantic-driven settings module.

**Design**:
- `Settings` (pydantic-settings) reads env vars with defaults:
```python
class Settings(BaseSettings):
    environment: Literal["dev", "test", "prod"] = "dev"
    database_url: PostgresDsn
    redis_url: RedisDsn
    jwt_secret: SecretStr
    jwt_access_ttl_seconds: int = 900
    jwt_refresh_ttl_seconds: int = 60 * 60 * 24 * 30
    cors_origins: list[str] = []
    llm_model: str = "gpt-4o-mini"          # via LiteLLM
    gsc_credentials_json: SecretStr | None = None
    buzzsumo_api_key: SecretStr | None = None
    default_timezone: str = "UTC"
    model_config = SettingsConfigDict(env_prefix="CPA_", env_file=".env")
```
- `docker-compose.yml` services: `postgres:16`, `redis:7`, `api` (uvicorn), `worker` (celery), `beat` (celery beat), `web` (next). Healthchecks on postgres/redis; api waits for both.
- FastAPI app factory `create_app()` registers routers, exception handlers, CORS, structlog middleware, and an OpenTelemetry instrumentor.
- `GET /healthz` returns `{status, db, redis, version}` by pinging both backends.

**Testing**:
- `Unit: Settings loads from env with CPA_ prefix → correct typed values; missing database_url → ValidationError`.
- `Integration (testcontainers): GET /healthz with live pg+redis → 200, db="ok", redis="ok"`.
- `Integration: stop redis container → /healthz returns 503 with redis="down"`.

#### 1.2 — Database models, base mixins, and Alembic migrations

**What**: Implement SQLAlchemy models for `tenants` and `users` (suggestion-1) plus shared mixins, and the initial Alembic migration.

**Design**:
- `TimestampMixin` (created_at/updated_at), `UUIDPKMixin` (uuid pk default).
- `Tenant` and `User` models mirror suggestion-1 DDL exactly (roles: owner/admin/editor/analyst/viewer/api_service; plans: free/starter/professional/enterprise; `UNIQUE(tenant_id, email)`).
- `partitions.py` exposes `create_range_partition(table, suffix, start, end)` and `ensure_partitions(table, months_ahead)` used by later phases for `article_metrics`, `search_impressions`, `social_signals`, `conversions`, `audit_log`.
- Alembic migration `0001_init` creates `tenants`, `users`, the `pgcrypto` extension (for `gen_random_uuid`), and indexes.

**Testing**:
- `Integration (testcontainers): run alembic upgrade head → tables exist, indexes present (query pg_indexes)`.
- `Unit: create Tenant with plan="bogus" → CHECK violation surfaced as IntegrityError`.
- `Unit: ensure_partitions("article_metrics", 2) → creates current + 2 future monthly partitions; idempotent on re-run`.

#### 1.3 — Auth: OAuth 2.0 password/refresh, JWT, tenant scoping

**What**: Implement login, token issuance/refresh, password hashing, and dependencies that enforce tenant isolation and RBAC.

**Design**:
- Endpoints (OpenAPI-documented, RFC 6749 password + refresh grants):
  - `POST /auth/token` body `{grant_type, email, password}` or `{grant_type=refresh_token, refresh_token}` → `{access_token, refresh_token, token_type:"bearer", expires_in}`.
- JWT (RFC 7519) claims: `sub` (user id), `tid` (tenant id), `role`, `exp`, `iat`, `jti`. Refresh tokens stored opaque in Redis keyed by `jti` for revocation.
- Passwords hashed with `argon2`.
- Deps: `current_user()`, `require_role(*roles)`, `tenant_scope()` returns the tenant id; every query helper takes `tenant_id` to prevent cross-tenant reads (OWASP API1 BOLA).
- `GET /me` → current user + tenant summary.

**Testing**:
- `Unit: issue+verify JWT round-trips claims; expired token → 401`.
- `Integration: POST /auth/token valid creds → 200 with tokens; wrong password → 401`.
- `Integration: refresh_token reuse after logout (jti revoked in redis) → 401`.
- `Integration (BOLA): user of tenant A requests tenant B resource → 404 (not 403, no existence leak)`.

---

## Phase 2: Content Catalogue (Articles, Authors, Topics)

### Purpose
Model the editorial domain — the stable reference layer that engagement data attaches to. After this phase a
tenant can register articles (manually or via CMS sync), authors with multi-byline contribution roles, and a
hierarchical topic taxonomy, and search/browse the catalogue. This is the backbone for all attribution.

### Tasks

#### 2.1 — Article, author, topic models and junctions

**What**: Implement `articles`, `authors`, `topics`, `article_authors`, `article_topics` per suggestion-1.

**Design**:
- Models match suggestion-1 DDL: `articles` with `content_type`, `status`, `is_paywalled`, `paywall_type`, `tags TEXT[]`, `metadata JSONB`, GIN index on tags; `article_authors` junction with `contribution_role`; `article_topics` junction with `relevance_score`, `is_primary`, `tagging_method`.
- `topics` hierarchical via `parent_topic_id`, with `iab_category_id` (IAB Content Taxonomy 3.0) and `taxonomy_level`.
- Add a generated `search_vector tsvector` column on `articles` (title + excerpt) with a GIN index for catalogue FTS.
- Migration `0002_catalogue`.

**Testing**:
- `Integration: insert article with 3 authors (primary/co_author/editor) → article_authors has 3 rows with roles`.
- `Unit: article_topics tagging_method not in enum → CHECK error`.
- `Integration: topic with parent_topic_id forming 3 levels → recursive CTE returns ancestor chain`.

#### 2.2 — Catalogue CRUD + bulk upsert API

**What**: REST endpoints to create/read/update/list articles, authors, topics, including idempotent bulk upsert keyed by `external_id`.

**Design**:
- `POST /articles` (single), `POST /articles/bulk` (idempotent upsert on `(tenant_id, external_id)`), `GET /articles/{id}`, `GET /articles?q=&content_type=&section=&author_id=&topic_id=&published_after=&page=&size=`.
- Pydantic `ArticleIn` / `ArticleOut`; list returns Parse.ly-style envelope `{data:[...], meta:{page,size,total}, links:{next,prev}, success:true}` (standards.md reference design).
- Author endpoints `POST/GET /authors`, topic endpoints `POST/GET /topics` (taxonomy tree via `?tree=true`).
- Cursor-or-page pagination; cap `size` at 200.

**Testing**:
- `Integration: bulk upsert same external_id twice → one row, updated fields, no duplicate`.
- `Integration: GET /articles?q=climate → FTS matches title/excerpt, ranked`.
- `Integration: list with size=500 → clamped to 200, meta.size=200`.
- `Unit: ArticleIn missing url → 422 with field name`.

---

## Phase 3: Event Ingestion & the Tracking Tag

### Purpose
This is the heart of the product: capture engagement. After this phase a `<script>` tag on any CMS sends
privacy-first, cookieless events (pageview, scroll, engaged-time heartbeats) to a high-throughput `/collect`
endpoint that validates, enriches, and writes them to an append-only partitioned `raw_events` store. Nothing is
aggregated yet — but the raw signal is flowing and durable.

### Tasks

#### 3.1 — Event schema, `/collect` endpoint, and raw store

**What**: Define the wire event format, the ingestion endpoint, and the partitioned `raw_events` table.

**Design**:
- Wire event (JSON, batchable; sent via `navigator.sendBeacon`):
```json
{
  "t": "engaged",            // pageview | scroll | engaged | conversion | recirculation
  "u": "https://site/x",      // page url
  "r": "https://google.com",  // referrer (for source attribution)
  "sid": "anon-uuid-v4",      // session id (rotates, no PII)
  "ts": 1717000000000,        // client epoch ms
  "d": {"scroll_pct": 65, "engaged_ms": 15000, "device": "mobile"}
}
```
- `POST /collect` accepts a single event or array (≤500, ≤500 KB — Segment/Mixpanel-aligned limits). Returns `204` fast; never blocks the browser. Validates origin against the tenant `domain`, derives `tenant_id` from a public site key in the path: `POST /collect/{site_key}`.
- Server enriches: server-receive timestamp, parsed traffic source category (search/social/direct/referral/email/other) from referrer, geo/device from UA (no IP stored beyond country derivation — GDPR).
- `raw_events` table, range-partitioned by day:
```sql
CREATE TABLE raw_events (
    id            BIGSERIAL,
    tenant_id     UUID NOT NULL,
    article_id    UUID,            -- resolved by URL match, nullable until matched
    url           TEXT NOT NULL,
    event_type    TEXT NOT NULL,
    session_id    TEXT NOT NULL,
    occurred_at   TIMESTAMPTZ NOT NULL,
    received_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    traffic_source TEXT,
    device        TEXT,
    country       CHAR(2),
    payload       JSONB NOT NULL DEFAULT '{}',
    PRIMARY KEY (id, occurred_at)
) PARTITION BY RANGE (occurred_at);
```
- Buffered write: events pushed to a Redis list, drained by a Celery task into Postgres `COPY` batches (decouples request latency from DB writes).

**Testing**:
- `Integration: POST /collect/{key} batch of 100 → 204, redis buffer length +100`.
- `Integration: drain task → rows in correct daily partition; received_at set`.
- `Unit: referrer "https://t.co/x" → traffic_source="social"; "" → "direct"`.
- `Integration: event from origin not matching tenant domain → 403, nothing buffered`.
- `Integration: batch of 600 → 413 payload-too-large`.

#### 3.2 — Tracking tag (TypeScript)

**What**: Build the CMS-agnostic JS tag that emits the events above, cookieless and <5 KB minified.

**Design**:
- `cpa.ts` exposes auto-init via `data-cpa-site` attribute on the script tag.
- Behaviour: on load → `pageview`; throttled scroll listener → max-scroll `scroll` events; an "engaged time" timer accumulating only while the tab is visible and the user is active (mousemove/scroll/keydown within 5 s), flushed on `visibilitychange` and `pagehide` via `sendBeacon` (Chartbeat-style active-time methodology, MRC Attention aligned).
- Session id: random v4 stored in `sessionStorage` (no cookie, expires with tab) — cookieless/GDPR.
- Respects `navigator.doNotTrack` and a `window.cpaConsent` flag.

**Testing**:
- `Unit (jsdom): load tag → one pageview beacon with correct url/referrer`.
- `Unit: simulate 10 s visible + active then hide → engaged event with engaged_ms≈10000`.
- `Unit: 10 s with tab hidden → engaged_ms≈0`.
- `Unit: doNotTrack=1 → no beacons sent`.

#### 3.3 — URL→article resolution

**What**: Resolve incoming event URLs to `article_id` for attribution.

**Design**:
- `resolve_article(tenant_id, url) -> uuid | None`: normalise URL (strip query/utm, trailing slash), match against `articles.url`; cache hits in Redis (`url→article_id`, TTL 1 h). Unmatched URLs logged to an `unmatched_urls` counter for catalogue gap reporting.
- Resolution runs in the drain task, not the request path.

**Testing**:
- `Unit: "https://s/x/?utm_source=fb" matches stored "https://s/x/" → article_id`.
- `Integration: unmatched url → article_id NULL, unmatched counter incremented`.

---

## Phase 4: Aggregation & Core Editorial Dashboard

### Purpose
Turn raw events into the daily metrics editors actually read, and ship the first user-facing value: the
article-level engagement dashboard with pageviews, unique visitors, scroll depth, and **engaged time** — the
headline differentiator. After this phase an editor logs into the web app and sees ranked article performance.

### Tasks

#### 4.1 — Sessionization and daily rollup

**What**: Roll `raw_events` into `article_metrics` (suggestion-1) per article per day.

**Design**:
- `article_metrics` model per suggestion-1 (volume, engagement-quality, recirculation, traffic-source breakdown, device breakdown), daily-partitioned, `UNIQUE(tenant_id, article_id, metric_date)`.
- `rollup_day(tenant_id, date)` Celery task: aggregate events → unique_visitors (distinct session_id), pageviews (count pageview), engaged_time_seconds (sum engaged_ms/1000), avg_scroll_depth, completion_rate (sessions reaching ≥90% scroll), bounce_rate (single-pageview sessions), traffic_* and device_* breakdowns. Upsert (idempotent re-run).
- Celery Beat schedules incremental rollup of the current day every 15 min and a final pass at day close (tenant timezone aware).

**Testing**:
- `Integration: seed 1 session, 3 pageviews on 2 articles, 20 s engaged → metrics rows match`.
- `Integration: rollup_day run twice → identical totals (idempotent upsert)`.
- `Unit: session with max scroll 95% → counted toward completion_rate`.
- `Unit: tenant in America/New_York → day boundary computed in local tz`.

#### 4.2 — Reports API (aggregated queries with caching)

**What**: Endpoints serving article/author/topic time-series and rankings with period-over-period comparison.

**Design**:
- `GET /reports/articles?metric=engaged_time&from=&to=&compare=prev_period&sort=&page=` → ranked list + deltas.
- `GET /reports/articles/{id}/timeseries?metric=&granularity=day` → series + benchmark vs tenant median for similar content_type/section (historical benchmarking, Chartbeat/Parse.ly pattern).
- `GET /reports/authors` and `/reports/topics` aggregate via joins through `article_authors` / `article_topics`.
- Responses carry `Cache-Control` and `Cache-Status` (RFC 9111 / 9211); cached in Redis keyed by `(tenant, query-hash)` with short TTL (60 s for current day, 1 h for closed periods).

**Testing**:
- `Integration: /reports/articles?compare=prev_period → each row has value + pct_delta`.
- `Integration: second identical request → Cache-Status: hit`.
- `Integration: author report sums engaged_time across that author's articles only`.
- `Unit: from>to → 422`.

#### 4.3 — Next.js editorial dashboard (MVP)

**What**: The editorial UI: article leaderboard ranked by engaged time, article detail with timeseries, date-range picker, author/topic views.

**Design**:
- Typed API client generated from the OpenAPI spec. Auth via the OAuth token flow; tokens in httpOnly cookies set by a thin Next route handler.
- Pages: `/login`, `/` (article leaderboard, sortable by engaged time / pageviews / completion), `/articles/[id]` (timeseries + benchmark + traffic-source donut), `/authors`, `/topics`. Tremor charts.
- Default sort is **engaged time, not pageviews** (deliberate editorial-culture nudge per research.md challenge).

**Testing**:
- `E2E (Playwright): login → leaderboard renders sorted by engaged time`.
- `E2E: change date range → charts refetch and update`.
- `E2E: click article → detail timeseries + benchmark line visible`.

---

## Phase 5: Real-Time Active Readers

### Purpose
Add the live newsroom heads-up display: concurrent active readers per article, updated every few seconds. This
is a defining editorial feature (Chartbeat's signature). It is independent of the batch rollup path and can be
built in parallel with Phase 6.

### Tasks

#### 5.1 — Real-time counter service

**What**: Maintain live active-reader counts in Redis from the engaged-time heartbeats.

**Design**:
- Each `engaged` heartbeat (sent every ~15 s by the tag while active) calls `realtime.touch(tenant_id, article_id, session_id)` → adds `session_id` to a Redis sorted set `rt:{tenant}:{article}` with score = now; a sweeper removes members older than 30 s.
- `realtime.snapshot(tenant_id)` → top-N articles by current set cardinality, with traffic-source split from a parallel small set.
- Peak concurrent per day captured into `article_metrics.peak_concurrent_readers` during rollup.

**Testing**:
- `Unit: 3 touches in 30 s window → count 3; advance clock 31 s, sweep → count 0`.
- `Integration: snapshot returns articles ordered by live count`.

#### 5.2 — Realtime API + dashboard widget (SSE)

**What**: Stream live counts to the dashboard.

**Design**:
- `GET /realtime/stream` Server-Sent Events, pushing a snapshot every 5 s (tenant-scoped). `GET /realtime/snapshot` one-shot for non-SSE clients.
- Dashboard "Right Now" panel: live total + top stories table updating in place.

**Testing**:
- `Integration: open SSE, generate touches → receive snapshot frames within 5 s`.
- `E2E: open dashboard, simulate beacons → live count increments`.

---

## Phase 6: Search Console & Social Signal Integrations

### Purpose
Bring in external reach signals — organic search impressions (Google Search Console) and social engagement
(BuzzSumo / platform APIs). These populate `search_impressions` and `social_signals`, completing the unified
queryable layer (the core research.md opportunity) and feeding the trending engine in Phase 8.

### Tasks

#### 6.1 — Integration framework & credentials

**What**: A pluggable connector interface with per-tenant encrypted credentials and sync scheduling.

**Design**:
- `Connector` protocol: `name`, `validate(creds)`, `fetch(tenant_id, since, until) -> Iterable[Record]`.
- `integration_connections` table: `(tenant_id, type, status, credentials JSONB encrypted, last_synced_at, config)`. Credentials encrypted at rest (Fernet, key from settings).
- `POST /integrations`, `GET /integrations`, `POST /integrations/{id}/sync` (manual trigger), Celery Beat nightly auto-sync.

**Testing**:
- `Unit: credentials round-trip encrypt/decrypt; stored value is ciphertext`.
- `Integration: invalid creds on validate → connection.status="error"`.

#### 6.2 — Google Search Console connector

**What**: Pull URL-level query impressions/clicks/CTR/position into `search_impressions`.

**Design**:
- OAuth 2.0 service-account / delegated creds (google-api-python-client). Daily fetch of Search Analytics rows dimensioned by `[page, query, date, country, device]`.
- Map `page` → `article_id` via URL resolver; upsert into partitioned `search_impressions` (suggestion-1). Backfill up to 16 months on first sync (GSC limit).

**Testing**:
- `Integration (mocked GSC client): fixture response → search_impressions rows with correct ctr/avg_position`.
- `Integration: re-sync same day → upsert, no duplicates`.

#### 6.3 — BuzzSumo / social connector

**What**: Pull per-platform share/like/comment counts into `social_signals`.

**Design**:
- BuzzSumo REST by domain/URL; map to `social_signals` rows per platform/day (suggestion-1 enum). Source tagged `buzzsumo_api`. Graceful degradation when API quota/availability is limited (features.md notes degraded social data) — partial writes + a logged warning, never a failed sync.

**Testing**:
- `Integration (mocked): fixture → social_signals rows per platform`.
- `Integration: 429 from BuzzSumo → retried with backoff, partial data persisted`.

---

## Phase 7: Conversion & Revenue Attribution + Editorial ROI

### Purpose
Connect engagement to money. Track paywall conversions, email signups, and subscription starts, attribute them
to the article that drove them, and compute editorial ROI (cost-per-article vs. attributed revenue). This is the
gap incumbents leave open (research.md) and a key v1.1 feature.

### Tasks

#### 7.1 — Conversion ingestion & attribution

**What**: Capture conversion events and attribute them to articles.

**Design**:
- `conversions` table per suggestion-1 (types: email_signup/newsletter_subscribe/paywall_conversion/trial_start/subscription_start/registration/form_submit; `revenue_cents`, `currency`, anonymised `reader_id`).
- Conversion events arrive via `/collect` (`t:"conversion"`) or a server-to-server `POST /conversions` (for backend-confirmed subscription starts). Attribution model: **last-touch within session** by default, with configurable `attribution_window_hours` and a `first_touch` / `linear` option; the article is the last content piece in the session before conversion.
- `recirculation` events feed `recirculation_clicks`/`recirculation_rate` in rollup (which article drives onward reading).

**Testing**:
- `Unit: session views A then B then converts → last-touch attributes to B; linear splits 50/50`.
- `Integration: server POST /conversions with revenue_cents → row with currency, attributed article`.
- `Integration: conversion outside attribution_window → unattributed (article_id required → falls back to landing article)`.

#### 7.2 — ROI calculator & conversion reports

**What**: Endpoints + dashboard view for conversion attribution and editorial ROI.

**Design**:
- Per-article `cost_cents` stored on `articles.metadata` or a `content_costs` side table; `roi.compute(article)` = attributed_revenue − cost, plus subscriber-acquisition count and cost-per-acquisition.
- `GET /reports/conversions?group_by=article|author|topic`, `GET /reports/roi`. Dashboard `/conversions` and `/roi` views.

**Testing**:
- `Integration: article cost 50000c, attributed revenue 200000c → roi=150000c`.
- `Integration: /reports/conversions?group_by=author → totals per author`.

---

## Phase 8: NLP Topic Tagging & Predictive Trending

### Purpose
Deliver the AI-native differentiators: consistent automated topic classification mapped to IAB Taxonomy 3.0
(solving taxonomy drift), and a predictive trending engine blending search/social/on-site velocity to surface
themes before they peak. Requires Phases 2, 6 (signals).

### Tasks

#### 8.1 — NLP topic tagging service

**What**: Auto-tag articles to the topic taxonomy with confidence scores and drift detection.

**Design**:
- `tagging.tag_article(article)`: spaCy for entity/keyphrase extraction + a Hugging Face zero-shot classifier (`facebook/bart-large-mnli` or configurable) scoring against the tenant's topic labels; writes `article_topics` rows with `relevance_score`, `tagging_method='nlp_auto'`.
- IAB Content Taxonomy 3.0 seed loaded as the default topic tree; tenants extend it.
- **Drift detection**: nightly job compares the auto-tag distribution of recent articles against the established taxonomy; large divergence raises an `ai_suggestions` row `suggestion_type='taxonomy_drift'`.
- Celery task tags new articles on ingest; manual `POST /articles/{id}/retag`.

**Testing**:
- `Unit (fixture article): tagging returns ≥1 topic with score in [0,1], method nlp_auto`.
- `Integration: retag does not delete manual tags (tagging_method='manual' preserved)`.
- `Integration: synthetic drift → taxonomy_drift suggestion created`.

#### 8.2 — Predictive trending engine

**What**: Compute composite topic trend scores and predicted peaks into `topic_trends`.

**Design**:
- `topic_trends` per suggestion-1. Daily `trending.compute(tenant_id, date)`:
  - `search_velocity` = normalised rate-of-change of topic search impressions (from `search_impressions` via `article_topics`).
  - `social_velocity` = rate-of-change of `social_signals`.
  - `onsite_velocity` = rate-of-change of pageviews from `article_metrics`.
  - `composite_score` = configurable weighted blend; `trend_direction` ∈ rising/stable/falling/breakout via thresholds + simple change-point check; `predicted_peak_date` from velocity extrapolation; `confidence` from signal agreement across the three sources.
- `GET /trends?direction=breakout&sort=composite_score` powers the commissioning view.

**Testing**:
- `Unit: monotonically rising 3-signal series → direction in {rising,breakout}, peak in future`.
- `Unit: flat series → stable, low composite`.
- `Integration: compute writes one topic_trends row per topic per day, idempotent`.

---

## Phase 9: AI Editorial Briefings, Optimisation & A/B Testing

### Purpose
Layer the LLM-driven "forward-looking" surface on top of the analytics: natural-language weekly briefings,
headline/content optimisation suggestions, and headline A/B testing scored by engaged time. These translate the
data into editorial action (the README's AI-native thesis).

### Tasks

#### 9.1 — AI editorial briefing generator

**What**: Weekly natural-language briefing of top opportunities, persisted as an `ai_suggestions` briefing.

**Design**:
- `briefing.generate(tenant_id)` assembles a structured context (top breakout trends, under-performing high-potential topics, best/worst authors by engaged time, content gaps from unmatched search queries) and prompts the LLM (LiteLLM) with a fixed system prompt:
  > "You are an editorial strategist. Given this week's content analytics, produce 3–5 specific, ranked commissioning recommendations. Cite the metric driving each. Be concrete; no generic advice."
- Output stored as `ai_suggestions(suggestion_type='editorial_briefing')` with `evidence` JSONB (the structured context) for traceability. Celery Beat weekly. `GET /insights/briefing/latest`.

**Testing**:
- `Integration (mocked LLM): context assembled → briefing row with evidence populated; prompt contains top-trend names`.
- `Unit: context builder selects breakout topics and bottom-quartile authors correctly`.

#### 9.2 — Content optimisation suggestions

**What**: Per-article suggestions correlating concrete edits with higher engaged time.

**Design**:
- Heuristic + LLM: compare an article's engaged-time/completion against benchmarks for its topic/length; if below, generate `headline_optimization` / `recirculation_improvement` suggestions (e.g., "add internal links to 2 trending related articles"). Stored as `ai_suggestions`; `GET /insights?entity_type=article&entity_id=`; accept/dismiss transitions the `status` field.

**Testing**:
- `Integration: low-completion article → suggestion created; high performer → none`.
- `Integration: POST accept → status='accepted', resolved_at set`.

#### 9.3 — Headline A/B testing

**What**: Serve headline variants and pick the winner by engaged time.

**Design**:
- `experiments` + `experiment_variants` tables; tag delivers a `variant` field in events. `experiments.evaluate()` compares mean engaged time per variant with a significance check (two-sample test); declares a winner when threshold met. `POST /experiments`, `GET /experiments/{id}` with current standings.

**Testing**:
- `Unit: variant B engaged-time clearly higher with enough samples → winner=B`.
- `Unit: insufficient samples → status='running', no winner`.

---

## Phase 10: Privacy, Hardening & Public API

### Purpose
Make it shippable and compliant: GDPR consent/erasure, OWASP API hardening, rate limiting, audit logging, the
published metric taxonomy, the OpenAPI-described public API with OAuth scopes, and the self-host packaging.

### Tasks

#### 10.1 — GDPR & privacy controls

**What**: Consent enforcement, IP anonymisation, retention, and right-to-erasure.

**Design**:
- No PII stored: only rotating session ids and country (derived, IP discarded). `consent` flag honoured server-side (drop events without consent when tenant requires it).
- Retention job purges `raw_events` partitions older than configurable `raw_retention_days` (default 90); aggregates retained.
- `DELETE /privacy/reader/{reader_id}` erases matching `conversions.reader_id` and any reader-linked rows (right-to-erasure); aggregates unaffected.
- `docs/metric-taxonomy.md` publishes open definitions of engaged time, scroll depth, completion, return visit (standards.md "no universal standard" opportunity), aligned to MRC Attention Guidelines.

**Testing**:
- `Integration: tenant requires consent, event without consent flag → dropped`.
- `Integration: retention job → raw_events older than N days gone, article_metrics intact`.
- `Integration: erasure → reader rows removed, daily aggregate totals unchanged`.

#### 10.2 — API hardening, rate limits, audit log

**What**: OWASP API Top-10 mitigations, per-tenant rate limiting, and the audit trail.

**Design**:
- Per-tenant + per-key rate limiting in Redis (token bucket); ingestion has a higher bucket than reporting.
- `audit_log` (suggestion-1, partitioned) written on every mutating action via middleware (`actor_type`, `action`, `resource_type/id`, `changes`).
- Strict object-level authorisation review on every router (BOLA); response models exclude internal fields (no excessive data exposure); input validation via Pydantic everywhere.
- Public API key issuance with OAuth scopes (`read:reports`, `write:ingest`, `read:trends`).

**Testing**:
- `Integration: exceed reporting rate limit → 429 with Retry-After`.
- `Integration: mutating call → audit_log row with diff`.
- `Integration: API key lacking write:ingest → 403 on /collect server route`.

#### 10.3 — Self-host packaging, OpenAPI export, seed/demo

**What**: One-command self-host, exported OpenAPI 3.1 spec, and a demo seeder.

**Design**:
- `docker compose up` brings the full stack; an `init` profile runs migrations + IAB taxonomy seed + a demo tenant with synthetic articles/events for instant exploration.
- `GET /openapi.json` is the canonical OpenAPI 3.1 spec; a build step generates the typed web API client from it. README documents env vars and integration setup.

**Testing**:
- `E2E: fresh compose up + seed → login to demo tenant, dashboards populated`.
- `Integration: GET /openapi.json validates against OAS 3.1 schema`.
- `CI: docker build of api+worker+web images succeeds`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Tenancy            ─── required by everything
    │
Phase 2: Content Catalogue               ─── requires 1
    │
Phase 3: Event Ingestion + Tracking Tag  ─── requires 1, 2 (URL→article)
    │
Phase 4: Aggregation + Editorial Dashboard ── requires 3   ← core value ships here
    ├── Phase 5: Real-Time Active Readers ─── requires 3 (can parallel with 6/7)
    ├── Phase 6: Search/Social Integrations ─ requires 2 (can parallel with 5)
    │       │
    │   Phase 7: Conversion & ROI         ─── requires 3, 4 (can parallel with 6)
    │       │
    └── Phase 8: NLP Tagging + Trending   ─── requires 2, 6
            │
        Phase 9: AI Briefings/Optimisation/A-B ── requires 4, 7, 8
            │
        Phase 10: Privacy, Hardening, Public API ── requires all; finalises ship
```

**Parallelism opportunities**
- After Phase 4: Phases 5, 6, and 7 can be developed concurrently (independent data paths).
- The tracking tag (3.2) and the Next.js dashboard (4.3 / 5.2 / 7.2) are frontend work that can run alongside backend phases once their APIs are specified.
- NLP tagging (8.1) can begin as soon as Phase 2 exists; the trending half (8.2) waits on Phase 6 signals.

---

## Definition of Done (per phase)

A phase is complete only when all of the following hold:

1. All tasks in the phase are implemented.
2. All unit and integration tests for the phase pass; new tests cover happy-path and the listed edge cases.
3. `ruff check` and `ruff format --check` pass; `mypy --strict` passes for new modules (ESLint/Prettier for frontend tasks).
4. Alembic migration(s) created for any schema change and `alembic upgrade head` / `downgrade` both run cleanly on a fresh DB.
5. Partition-management helpers cover any new partitioned table (current + future partitions auto-created).
6. New/changed endpoints appear correctly in the generated **OpenAPI 3.1** spec, with auth and tenant scoping enforced.
7. New config options are added to `.env.example` and documented in the README.
8. `docker compose build` succeeds for affected services; the feature works end-to-end via `docker compose up`.
9. Tenant isolation (BOLA) is verified for every new resource; no cross-tenant read/write is possible.
10. Privacy posture is maintained: no new PII persisted without an erasure/retention path.
