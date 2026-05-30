# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Content Performance Analytics · Created: 2026-05-29

## Philosophy

This model treats every editorial concept — articles, authors, topics, reader sessions, engagement metrics, and conversion events — as a first-class relational entity with explicit foreign keys. Article engagement (pageviews, engaged time, scroll depth) is tracked per article per day in a dedicated metrics table, while author and topic performance are derived through normalised joins. Traffic source attribution, paywall conversion, and social signal data each have their own tables, enabling cross-dimensional queries like "which author's articles on topic X from source Y drive the most subscriptions?"

The schema follows the Parse.ly and Chartbeat data models conceptually — articles as the primary entity, with author and section groupings — but makes every relationship explicit in the schema. IAB Content Taxonomy 3.0 informs the topic classification structure, and MRC Attention Measurement Guidelines shape the engaged-time and scroll-depth metrics.

**Best for:** Editorial teams and data analysts who need full SQL access to every dimension of content performance, with referential integrity across the article → author → topic → engagement → conversion pipeline.

**Trade-offs:**
- (+) Full referential integrity from article to engagement to conversion
- (+) Standard SQL for all analytics — author leaderboards, topic trends, conversion attribution
- (+) Separate metrics tables enable efficient time-series queries with partition pruning
- (+) Clean separation of editorial (articles, authors, topics) and analytical (metrics, conversions) concerns
- (-) Higher table count increases migration complexity
- (-) Real-time dashboard requires materialised views or a caching layer on top of normalised tables
- (-) Adding new engagement dimensions (e.g., video completion rate) requires schema changes

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 19731:2017 | Digital analytics vocabulary and measurement definitions inform metric naming |
| IAB Content Taxonomy 3.0 | Topic classification taxonomy for automated content tagging |
| MRC Attention Measurement Guidelines (2025) | Engaged time and scroll depth metrics defined per MRC attention signal standards |
| MRC Viewable Impression Guidelines | Viewability thresholds inform the engaged_time vs bounce distinction |
| ISO/IEC 5259 | Data quality standards applied to engagement metric pipeline integrity |
| OpenAPI 3.1 | REST API surface documented per OAS 3.1 |
| OAuth 2.0 / JWT | API authentication for CMS integrations and external data sources |
| GDPR | Privacy-first design: cookieless tracking, reader anonymisation, consent management |

---

## Entity Management

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    domain          TEXT NOT NULL,
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    plan            TEXT NOT NULL CHECK (plan IN ('free', 'starter', 'professional', 'enterprise')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           TEXT NOT NULL,
    name            TEXT NOT NULL,
    role            TEXT NOT NULL CHECK (role IN ('owner', 'admin', 'editor', 'analyst', 'viewer', 'api_service')),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users(tenant_id);
```

## Authors & Topics

```sql
CREATE TABLE authors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    email           TEXT,
    bio             TEXT,
    avatar_url      TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, slug)
);

CREATE INDEX idx_authors_tenant ON authors(tenant_id);

CREATE TABLE topics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    parent_topic_id UUID REFERENCES topics(id),
    iab_category_id TEXT,  -- IAB Content Taxonomy 3.0 code
    taxonomy_level  SMALLINT NOT NULL DEFAULT 1,
    is_auto_tagged  BOOLEAN NOT NULL DEFAULT false,
    article_count   INT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, slug)
);

CREATE INDEX idx_topics_tenant ON topics(tenant_id);
CREATE INDEX idx_topics_parent ON topics(parent_topic_id);
CREATE INDEX idx_topics_iab ON topics(iab_category_id);
```

## Articles & Content

```sql
CREATE TABLE articles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    external_id     TEXT,
    url             TEXT NOT NULL,
    title           TEXT NOT NULL,
    slug            TEXT NOT NULL,
    content_type    TEXT NOT NULL CHECK (content_type IN (
        'article', 'blog_post', 'video', 'podcast', 'newsletter',
        'landing_page', 'interactive', 'gallery'
    )),
    status          TEXT NOT NULL DEFAULT 'published' CHECK (status IN (
        'draft', 'published', 'updated', 'archived'
    )),
    published_at    TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ,
    word_count      INT,
    reading_time_seconds INT,
    section         TEXT,
    is_paywalled    BOOLEAN NOT NULL DEFAULT false,
    paywall_type    TEXT CHECK (paywall_type IN ('hard', 'metered', 'freemium', 'none')),
    cms_source      TEXT,
    thumbnail_url   TEXT,
    excerpt         TEXT,
    tags            TEXT[] NOT NULL DEFAULT '{}',
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_articles_tenant ON articles(tenant_id);
CREATE INDEX idx_articles_published ON articles(tenant_id, published_at);
CREATE INDEX idx_articles_content_type ON articles(tenant_id, content_type);
CREATE INDEX idx_articles_section ON articles(tenant_id, section);
CREATE INDEX idx_articles_tags ON articles USING GIN (tags);

CREATE TABLE article_authors (
    article_id      UUID NOT NULL REFERENCES articles(id),
    author_id       UUID NOT NULL REFERENCES authors(id),
    contribution_role TEXT NOT NULL DEFAULT 'primary' CHECK (contribution_role IN (
        'primary', 'co_author', 'contributor', 'editor', 'photographer', 'illustrator'
    )),
    PRIMARY KEY (article_id, author_id)
);

CREATE INDEX idx_article_authors_author ON article_authors(author_id);

CREATE TABLE article_topics (
    article_id      UUID NOT NULL REFERENCES articles(id),
    topic_id        UUID NOT NULL REFERENCES topics(id),
    relevance_score NUMERIC(5,4),  -- NLP confidence score
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    tagging_method  TEXT NOT NULL CHECK (tagging_method IN ('manual', 'nlp_auto', 'rule_based')),
    PRIMARY KEY (article_id, topic_id)
);

CREATE INDEX idx_article_topics_topic ON article_topics(topic_id);
```

## Engagement Metrics

```sql
CREATE TABLE article_metrics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    article_id      UUID NOT NULL REFERENCES articles(id),
    metric_date     DATE NOT NULL,

    -- Volume metrics
    pageviews       INT NOT NULL DEFAULT 0,
    unique_visitors INT NOT NULL DEFAULT 0,
    sessions        INT NOT NULL DEFAULT 0,

    -- Engagement quality (MRC Attention Measurement aligned)
    engaged_time_seconds    BIGINT NOT NULL DEFAULT 0,
    avg_engaged_time_seconds NUMERIC(10,2),
    avg_scroll_depth_pct    NUMERIC(5,2),
    completion_rate         NUMERIC(5,4),  -- % readers reaching article end

    -- Recirculation
    recirculation_clicks    INT NOT NULL DEFAULT 0,
    recirculation_rate      NUMERIC(5,4),
    bounce_rate             NUMERIC(5,4),

    -- Active readers (peak concurrent during this day)
    peak_concurrent_readers INT NOT NULL DEFAULT 0,

    -- Traffic source breakdown
    traffic_search      INT NOT NULL DEFAULT 0,
    traffic_social      INT NOT NULL DEFAULT 0,
    traffic_direct      INT NOT NULL DEFAULT 0,
    traffic_referral    INT NOT NULL DEFAULT 0,
    traffic_email       INT NOT NULL DEFAULT 0,
    traffic_other       INT NOT NULL DEFAULT 0,

    -- Device breakdown
    device_desktop      INT NOT NULL DEFAULT 0,
    device_mobile       INT NOT NULL DEFAULT 0,
    device_tablet       INT NOT NULL DEFAULT 0,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, article_id, metric_date)
) PARTITION BY RANGE (metric_date);

CREATE INDEX idx_article_metrics_article ON article_metrics(article_id, metric_date);
CREATE INDEX idx_article_metrics_tenant_date ON article_metrics(tenant_id, metric_date);
```

## Search & Social Signals

```sql
CREATE TABLE search_impressions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    article_id      UUID REFERENCES articles(id),
    url             TEXT NOT NULL,
    query           TEXT NOT NULL,
    impression_date DATE NOT NULL,
    impressions     INT NOT NULL DEFAULT 0,
    clicks          INT NOT NULL DEFAULT 0,
    ctr             NUMERIC(8,6),
    avg_position    NUMERIC(6,2),
    country         CHAR(2),
    device          TEXT CHECK (device IN ('desktop', 'mobile', 'tablet')),
    source          TEXT NOT NULL DEFAULT 'google_search_console',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (impression_date);

CREATE INDEX idx_search_tenant_date ON search_impressions(tenant_id, impression_date);
CREATE INDEX idx_search_article ON search_impressions(article_id);
CREATE INDEX idx_search_query ON search_impressions(tenant_id, query);

CREATE TABLE social_signals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    article_id      UUID REFERENCES articles(id),
    url             TEXT NOT NULL,
    platform        TEXT NOT NULL CHECK (platform IN (
        'facebook', 'x_twitter', 'linkedin', 'reddit',
        'pinterest', 'hacker_news', 'other'
    )),
    signal_date     DATE NOT NULL,
    shares          INT NOT NULL DEFAULT 0,
    likes           INT NOT NULL DEFAULT 0,
    comments        INT NOT NULL DEFAULT 0,
    total_engagement INT NOT NULL DEFAULT 0,
    source          TEXT NOT NULL CHECK (source IN ('buzzsumo_api', 'platform_api', 'manual')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (signal_date);

CREATE INDEX idx_social_tenant_date ON social_signals(tenant_id, signal_date);
CREATE INDEX idx_social_article ON social_signals(article_id);
CREATE INDEX idx_social_platform ON social_signals(tenant_id, platform);
```

## Conversions & Trending

```sql
CREATE TABLE conversions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    article_id      UUID NOT NULL REFERENCES articles(id),
    conversion_type TEXT NOT NULL CHECK (conversion_type IN (
        'email_signup', 'newsletter_subscribe', 'paywall_conversion',
        'trial_start', 'subscription_start', 'registration', 'form_submit'
    )),
    occurred_at     TIMESTAMPTZ NOT NULL,
    reader_id       TEXT,  -- anonymised reader identifier
    session_id      TEXT,
    traffic_source  TEXT,
    revenue_cents   BIGINT,
    currency        CHAR(3),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

CREATE INDEX idx_conversions_tenant ON conversions(tenant_id, occurred_at);
CREATE INDEX idx_conversions_article ON conversions(article_id);
CREATE INDEX idx_conversions_type ON conversions(tenant_id, conversion_type);

CREATE TABLE topic_trends (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    topic_id        UUID NOT NULL REFERENCES topics(id),
    trend_date      DATE NOT NULL,
    search_velocity     NUMERIC(10,4),  -- rate of change in search impressions
    social_velocity     NUMERIC(10,4),  -- rate of change in social engagement
    onsite_velocity     NUMERIC(10,4),  -- rate of change in article pageviews
    composite_score     NUMERIC(10,4),  -- blended trending score
    trend_direction     TEXT NOT NULL CHECK (trend_direction IN ('rising', 'stable', 'falling', 'breakout')),
    predicted_peak_date DATE,
    confidence          NUMERIC(5,4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, topic_id, trend_date)
);

CREATE INDEX idx_topic_trends_tenant ON topic_trends(tenant_id, trend_date);
CREATE INDEX idx_topic_trends_topic ON topic_trends(topic_id);
CREATE INDEX idx_topic_trends_score ON topic_trends(tenant_id, composite_score DESC);
```

## AI & Audit

```sql
CREATE TABLE ai_suggestions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    suggestion_type TEXT NOT NULL CHECK (suggestion_type IN (
        'topic_opportunity', 'headline_optimization', 'content_gap',
        'author_pairing', 'trending_alert', 'engagement_anomaly',
        'conversion_insight', 'recirculation_improvement',
        'editorial_briefing', 'taxonomy_drift'
    )),
    entity_type     TEXT,
    entity_id       UUID,
    severity        TEXT NOT NULL CHECK (severity IN ('info', 'warning', 'critical')),
    title           TEXT NOT NULL,
    description     TEXT NOT NULL,
    evidence        JSONB NOT NULL DEFAULT '{}',
    recommended_action TEXT,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
        'pending', 'accepted', 'dismissed', 'expired', 'auto_applied'
    )),
    confidence      NUMERIC(5,4),
    model_version   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at     TIMESTAMPTZ
);

CREATE INDEX idx_ai_suggestions_tenant ON ai_suggestions(tenant_id);
CREATE INDEX idx_ai_suggestions_type ON ai_suggestions(tenant_id, suggestion_type);
CREATE INDEX idx_ai_suggestions_pending ON ai_suggestions(tenant_id) WHERE status = 'pending';

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    actor_type      TEXT NOT NULL CHECK (actor_type IN ('user', 'system', 'api_key', 'webhook', 'ai', 'scheduler')),
    actor_id        TEXT,
    action          TEXT NOT NULL,
    resource_type   TEXT NOT NULL,
    resource_id     UUID,
    changes         JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_log_tenant ON audit_log(tenant_id, created_at);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Entity Management | 2 | tenants, users |
| Authors & Topics | 2 | authors, topics (hierarchical) |
| Articles & Content | 3 | articles, article_authors (junction), article_topics (junction) |
| Engagement Metrics | 1 | article_metrics (partitioned) |
| Search & Social | 2 | search_impressions (partitioned), social_signals (partitioned) |
| Conversions & Trending | 2 | conversions (partitioned), topic_trends |
| AI & Audit | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **14** | 5 partitioned tables |

---

## Key Design Decisions

1. **Article-author as a junction table** — article_authors supports multiple bylines with contribution roles (primary, co_author, contributor, editor), solving the collaborative authorship problem that Parse.ly and Chartbeat handle poorly.

2. **Article-topic junction with NLP scores** — article_topics stores relevance_score from NLP auto-tagging and tagging_method, enabling taxonomy management and drift detection when automated tags diverge from manual assignments.

3. **Article metrics as daily time series** — article_metrics stores one row per article per day, partitioned by metric_date. This enables efficient period-over-period comparison and avoids real-time aggregation overhead for the dashboard.

4. **Engaged time as primary metric** — avg_engaged_time_seconds and completion_rate follow MRC Attention Measurement Guidelines, distinguishing genuine reading from bounce traffic. This is the key differentiator over pageview-centric analytics.

5. **Search impressions from Google Search Console** — search_impressions captures query-level impression, click, CTR, and position data per article, enabling search velocity calculations for the trending engine.

6. **Social signals as a separate table** — social_signals stores per-platform engagement (shares, likes, comments) from BuzzSumo API or direct platform APIs, feeding the social velocity component of topic trending.

7. **Topic trends with composite scoring** — topic_trends combines search_velocity, social_velocity, and onsite_velocity into a composite_score with trend_direction, powering the predictive commissioning dashboard.

8. **Conversions attributed to articles** — conversions links paywall conversions, email signups, and subscription starts to specific articles, enabling the editorial ROI calculation (cost-per-article vs. conversion value).

9. **IAB Content Taxonomy 3.0 alignment** — topics.iab_category_id references the IAB standard taxonomy, enabling cross-publisher topic comparison and brand safety classification.

10. **Hierarchical topics** — topics.parent_topic_id enables topic clusters (e.g., "Technology > AI > Large Language Models"), supporting both broad trending analysis and granular topic drill-down.
