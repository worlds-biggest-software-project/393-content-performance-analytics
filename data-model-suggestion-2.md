# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Content Performance Analytics · Created: 2026-05-29

## Philosophy

This model keeps the high-volume analytical tables relational (engagement events, search impressions, social signals) while embedding author rosters, topic taxonomies, conversion summaries, and trending scores into JSONB columns on their parent records. Articles embed their author list and topic assignments directly, eliminating junction tables. The tenant record holds the full editorial configuration including taxonomy definitions, data source connections, and alert thresholds.

Content analytics has two distinct access patterns: a write-heavy event ingestion pipeline (page views, scroll depth, engaged time) that needs relational indexing for real-time dashboards, and a read-heavy editorial reference layer (articles, authors, topics) where relationships change infrequently. Embedding the latter into JSONB reduces joins for the article detail view — a single row fetch returns the article with its authors, topics, engagement summary, and conversion data.

**Best for:** Rapid MVP development where the team wants to iterate on article metadata, topic taxonomies, and author attribution models without schema migrations, while maintaining relational performance for the engagement event pipeline.

**Trade-offs:**
- (+) Fewer tables — simpler migrations and faster onboarding
- (+) Article record is self-contained: authors, topics, engagement summary, conversions in one document
- (+) New article metadata fields or topic taxonomy changes require no ALTER TABLE
- (+) Engagement events remain fully relational with partitioning for real-time queries
- (-) Cross-article author queries require JSONB operators or a GIN index on authors_json
- (-) Referential integrity between embedded author/topic IDs validated in application code
- (-) Larger article rows for pieces with many authors or deep topic assignments

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IAB Content Taxonomy 3.0 | Topic taxonomy stored in tenant config with iab_category_id mapping |
| MRC Attention Measurement Guidelines | Engaged time and scroll depth tracked as primary engagement metrics |
| ISO 19731:2017 | Digital analytics vocabulary informs metric naming |
| OpenAPI 3.1 | REST API surface documented per OAS 3.1 |
| OAuth 2.0 / JWT | API authentication for CMS integrations |
| GDPR | Reader anonymisation, consent-aware tracking |

---

## Core Tables

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    domain          TEXT NOT NULL,
    timezone        TEXT NOT NULL DEFAULT 'UTC',

    -- Embedded users
    users_json      JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "email": "...", "name": "...",
    --   "role": "owner|admin|editor|analyst|viewer|api_service",
    --   "is_active": true
    -- }]

    -- Author roster
    authors_json    JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "name": "Jane Doe", "slug": "jane-doe",
    --   "email": "jane@example.com", "bio": "...", "avatar_url": "...",
    --   "is_active": true
    -- }]

    -- Topic taxonomy
    topics_json     JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "name": "Artificial Intelligence", "slug": "ai",
    --   "parent_id": "uuid_of_technology", "iab_category_id": "IAB19-7",
    --   "taxonomy_level": 2, "article_count": 45
    -- }]

    -- Data source connections
    data_sources_json JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "name": "Google Search Console",
    --   "source_type": "google_search_console|buzzsumo|ga4|plausible|segment|cms_webhook",
    --   "status": "active", "credentials_ref": "vault://...",
    --   "last_sync_at": "2026-05-29T...", "config": {}
    -- }]

    -- Platform configuration
    config_json     JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "plan": "professional",
    --   "tracking": {"pixel_domain": "track.example.com", "consent_required": true},
    --   "trending": {
    --     "search_weight": 0.4, "social_weight": 0.3, "onsite_weight": 0.3,
    --     "lookback_days": 7, "breakout_threshold": 2.0
    --   },
    --   "alerts": {
    --     "engagement_anomaly_threshold_pct": 50,
    --     "channels": ["email", "slack"],
    --     "editorial_briefing_day": "monday"
    --   },
    --   "leaderboard": {
    --     "metric_weights": {"engaged_time": 0.4, "pageviews": 0.2, "conversions": 0.3, "recirculation": 0.1}
    --   },
    --   "ab_testing": {"enabled": true, "default_traffic_split": 0.5}
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tenants_slug ON tenants(slug);
CREATE INDEX idx_tenants_authors ON tenants USING GIN (authors_json);
CREATE INDEX idx_tenants_topics ON tenants USING GIN (topics_json);
```

## Articles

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
    section         TEXT,
    word_count      INT,
    reading_time_seconds INT,
    is_paywalled    BOOLEAN NOT NULL DEFAULT false,
    paywall_type    TEXT CHECK (paywall_type IN ('hard', 'metered', 'freemium', 'none')),
    tags            TEXT[] NOT NULL DEFAULT '{}',

    -- Embedded authors
    authors_json    JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "author_id": "uuid", "name": "Jane Doe",
    --   "contribution_role": "primary|co_author|contributor|editor|photographer"
    -- }]

    -- Embedded topics
    topics_json     JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "topic_id": "uuid", "name": "Artificial Intelligence",
    --   "iab_category_id": "IAB19-7",
    --   "is_primary": true, "relevance_score": 0.92,
    --   "tagging_method": "nlp_auto|manual|rule_based"
    -- }]

    -- Engagement summary (pre-computed from engagement_events)
    engagement_json JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "lifetime": {
    --     "pageviews": 12500, "unique_visitors": 8900,
    --     "total_engaged_time_seconds": 375000,
    --     "avg_engaged_time_seconds": 30.0, "avg_scroll_depth_pct": 68.5,
    --     "completion_rate": 0.42, "bounce_rate": 0.35,
    --     "recirculation_clicks": 1200, "recirculation_rate": 0.096,
    --     "peak_concurrent_readers": 85
    --   },
    --   "last_7d": {
    --     "pageviews": 450, "unique_visitors": 380,
    --     "avg_engaged_time_seconds": 28.5
    --   },
    --   "traffic_sources": {
    --     "search": 5200, "social": 3100, "direct": 2800,
    --     "referral": 900, "email": 500
    --   },
    --   "devices": {"desktop": 6000, "mobile": 5500, "tablet": 1000}
    -- }

    -- Conversion summary
    conversions_json JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "email_signups": 45, "newsletter_subscribes": 28,
    --   "paywall_conversions": 12, "subscription_starts": 8,
    --   "total_revenue_cents": 79200,
    --   "conversion_rate": 0.0014
    -- }

    -- A/B test results
    ab_test_json    JSONB,
    -- {
    --   "test_id": "uuid", "status": "completed",
    --   "variants": [
    --     {"variant": "A", "headline": "Original Title", "engaged_time_avg": 28.5, "traffic_pct": 0.50},
    --     {"variant": "B", "headline": "AI Rewrites Everything", "engaged_time_avg": 35.2, "traffic_pct": 0.50}
    --   ],
    --   "winner": "B", "confidence": 0.95, "improvement_pct": 23.5
    -- }

    -- Search performance summary
    search_json     JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "top_queries": [
    --     {"query": "content analytics tools", "impressions": 2500, "clicks": 180, "ctr": 0.072, "avg_position": 4.2}
    --   ],
    --   "total_impressions": 15000, "total_clicks": 850,
    --   "velocity": 1.15
    -- }

    -- Social performance summary
    social_json     JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "facebook": {"shares": 120, "likes": 340, "comments": 28},
    --   "x_twitter": {"shares": 85, "likes": 210, "comments": 15},
    --   "linkedin": {"shares": 45, "likes": 180, "comments": 22},
    --   "total_engagement": 1045, "velocity": 0.85
    -- }

    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_articles_tenant ON articles(tenant_id);
CREATE INDEX idx_articles_published ON articles(tenant_id, published_at);
CREATE INDEX idx_articles_content_type ON articles(tenant_id, content_type);
CREATE INDEX idx_articles_section ON articles(tenant_id, section);
CREATE INDEX idx_articles_tags ON articles USING GIN (tags);
CREATE INDEX idx_articles_authors ON articles USING GIN (authors_json);
CREATE INDEX idx_articles_topics ON articles USING GIN (topics_json);
```

## Engagement Events & Signals

```sql
CREATE TABLE engagement_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    article_id      UUID NOT NULL REFERENCES articles(id),
    event_type      TEXT NOT NULL CHECK (event_type IN (
        'page_view', 'scroll_depth', 'engaged_time', 'recirculation_click',
        'share', 'comment', 'highlight', 'print', 'video_play', 'video_complete'
    )),
    occurred_at     TIMESTAMPTZ NOT NULL,
    reader_id       TEXT,  -- anonymised
    session_id      TEXT,
    traffic_source  TEXT CHECK (traffic_source IN ('search', 'social', 'direct', 'referral', 'email', 'other')),
    device_type     TEXT CHECK (device_type IN ('desktop', 'mobile', 'tablet')),
    country         CHAR(2),

    -- Event-specific data
    event_data_json JSONB NOT NULL DEFAULT '{}',
    -- For scroll_depth: {"depth_pct": 75, "time_at_depth_seconds": 45}
    -- For engaged_time: {"seconds": 32, "is_active_tab": true}
    -- For recirculation_click: {"target_article_id": "uuid", "link_position": "inline|sidebar|bottom"}
    -- For share: {"platform": "x_twitter"}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

CREATE INDEX idx_engagement_tenant ON engagement_events(tenant_id, occurred_at);
CREATE INDEX idx_engagement_article ON engagement_events(article_id, occurred_at);
CREATE INDEX idx_engagement_type ON engagement_events(tenant_id, event_type);
CREATE INDEX idx_engagement_reader ON engagement_events(tenant_id, reader_id) WHERE reader_id IS NOT NULL;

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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (impression_date);

CREATE INDEX idx_search_tenant_date ON search_impressions(tenant_id, impression_date);
CREATE INDEX idx_search_article ON search_impressions(article_id);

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
| Configuration | 1 | tenants (embeds users, authors, topics, data sources, config) |
| Articles | 1 | articles (embeds authors, topics, engagement, conversions, search, social, A/B tests) |
| Events & Signals | 3 | engagement_events (partitioned), search_impressions (partitioned), social_signals (partitioned) |
| AI & Audit | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **7** | 4 partitioned tables |

---

## Key Design Decisions

1. **Article as a complete editorial document** — authors, topics, engagement summary, conversions, search performance, social signals, and A/B test results are all embedded on the article record. The article detail view is a single-row fetch.

2. **Author and topic rosters on tenant** — the tenant.authors_json and tenant.topics_json arrays serve as the canonical roster. Articles reference author/topic IDs from these arrays. Adding a new author or topic is a JSONB update on the tenant, not an INSERT into a separate table.

3. **Junction tables eliminated** — article_authors and article_topics from the normalized model are replaced by articles.authors_json and articles.topics_json. Multi-author attribution with contribution roles is fully captured in the embedded array.

4. **Engagement events remain relational** — the highest-volume table stays fully relational with partitioning. event_data_json carries event-specific properties (scroll depth, engaged time, share platform) without widening the table with nullable columns.

5. **Pre-computed engagement summaries** — articles.engagement_json stores lifetime and rolling-window metrics, avoiding expensive aggregation queries on engagement_events for the dashboard. Updated by a periodic projection job.

6. **Search and social as separate relational tables** — search_impressions and social_signals remain relational because they are ingested in bulk from external APIs (Google Search Console, BuzzSumo) and queried by date range for trending velocity calculations.

7. **A/B testing embedded on articles** — ab_test_json stores test variants, engaged-time results, winner, and confidence directly on the article. No separate experiment table needed for the MVP.

8. **Topic taxonomy with IAB mapping** — topics_json entries include iab_category_id for IAB Content Taxonomy 3.0 alignment, enabling standardised topic reporting and potential cross-publisher comparison.
