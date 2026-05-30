# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Content Performance Analytics · Created: 2026-05-29

## Philosophy

This model treats every editorial action, reader interaction, search impression, and social signal as an immutable event in a single append-only store. The article engagement dashboard is not a table — it is a projection computed by replaying page_viewed, scroll_depth_recorded, and engaged_time_measured events. Author leaderboards, topic trending scores, and conversion attribution are all derived from the event stream. Read models serve the editorial dashboard, real-time active-reader display, and trending engine.

Content analytics is inherently temporal: an article's performance evolves from publication-day spike through long-tail traffic. An event-sourced model preserves the complete temporal shape, enabling "what was engagement like on day 3 after publication?" queries without maintaining separate metrics tables. Trending detection benefits directly from event-level granularity — search velocity and social velocity are computed from the rate of incoming events, not from pre-aggregated daily totals.

**Best for:** Platforms requiring full temporal engagement history for AI-driven content optimisation, real-time trending detection from raw event streams, retroactive topic re-classification without data loss, and editorial audit trails showing exactly how engagement was measured.

**Trade-offs:**
- (+) Complete temporal engagement history for every article from publication to archive
- (+) Real-time trending computed from event velocity, not lagged daily aggregates
- (+) Topic re-classification replays events through new taxonomy without re-ingesting data
- (+) New metrics added by creating new projections — no schema migration
- (-) Read models must be maintained and kept in sync with the event store
- (-) Simple lookups ("total pageviews for article X") require read models
- (-) High-traffic publishers generate substantial event volume requiring partition management
- (-) More complex for developers unfamiliar with CQRS/event sourcing

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IAB Content Taxonomy 3.0 | Topic classification events reference IAB category IDs; re-classification is a new event, not an update |
| MRC Attention Measurement Guidelines | Engaged time and scroll depth events defined per MRC attention signal standards |
| CloudEvents v1.0 | Event store uses CloudEvents envelope for vendor-neutral event format |
| ISO 19731:2017 | Digital analytics vocabulary informs event type naming |
| GDPR | Crypto-shredding: reader PII encrypted per-reader; key deletion renders events unreadable while preserving aggregates |

---

## Event Infrastructure

```sql
CREATE TABLE event_store (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL CHECK (stream_type IN (
        'tenant', 'user', 'author', 'topic',
        'article', 'reader', 'session',
        'search', 'social', 'conversion',
        'trending', 'ab_test', 'ai', 'config'
    )),
    stream_id       UUID NOT NULL,
    version         BIGINT NOT NULL,
    event_type      TEXT NOT NULL,
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
        'user', 'system', 'api_key', 'webhook', 'ai',
        'pixel', 'reader', 'cms', 'search_console',
        'social_api', 'nlp_tagger', 'scheduler', 'projection_engine'
    )),
    actor_id        TEXT,
    tenant_id       UUID,

    -- CloudEvents envelope
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_time         TIMESTAMPTZ NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',

    data            JSONB NOT NULL,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, version)
) PARTITION BY RANGE (ce_time);

CREATE INDEX idx_events_stream ON event_store(stream_type, stream_id, version);
CREATE INDEX idx_events_tenant ON event_store(tenant_id, ce_time);
CREATE INDEX idx_events_type ON event_store(event_type, ce_time);

CREATE TABLE stream_snapshots (
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    version         BIGINT NOT NULL,
    state           JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_type, stream_id, version)
);

CREATE TABLE projection_checkpoints (
    projection_name TEXT NOT NULL,
    partition_key   TEXT NOT NULL DEFAULT '_global',
    last_event_id   UUID NOT NULL,
    last_event_time TIMESTAMPTZ NOT NULL,
    state           JSONB NOT NULL DEFAULT '{}',
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (projection_name, partition_key)
);
```

## Event Taxonomy

### Tenant & Configuration Events
- `tenant_created` — {name, slug, domain, timezone, plan}
- `tenant_config_updated` — {field, old_value, new_value}
- `user_added` — {user_id, email, role}
- `data_source_connected` — {source_type, config}

### Author Events
- `author_added` — {name, slug, email, bio}
- `author_updated` — {fields_changed}
- `author_deactivated` — {}

### Topic Events
- `topic_created` — {name, slug, parent_topic_id, iab_category_id, taxonomy_level}
- `topic_updated` — {fields_changed}
- `topic_merged` — {merged_into_topic_id, articles_reassigned}
- `topic_iab_mapping_changed` — {old_iab_id, new_iab_id}

### Article Events
- `article_published` — {url, title, slug, content_type, section, word_count, reading_time_seconds, is_paywalled, paywall_type, cms_source, tags}
- `article_updated` — {fields_changed}
- `article_archived` — {}
- `article_author_assigned` — {author_id, contribution_role}
- `article_author_removed` — {author_id}
- `article_topic_assigned` — {topic_id, relevance_score, tagging_method, is_primary}
- `article_topic_removed` — {topic_id}
- `article_topic_reclassified` — {old_topic_id, new_topic_id, reason}

### Reader Engagement Events
- `page_viewed` — {article_id, reader_id, session_id, traffic_source, device_type, country, referrer}
- `scroll_depth_recorded` — {article_id, reader_id, session_id, depth_pct, time_at_depth_seconds}
- `engaged_time_measured` — {article_id, reader_id, session_id, seconds, is_active_tab}
- `article_completed` — {article_id, reader_id, session_id, total_engaged_seconds}
- `recirculation_clicked` — {source_article_id, target_article_id, link_position}
- `content_shared` — {article_id, reader_id, platform}
- `content_commented` — {article_id, reader_id}
- `content_highlighted` — {article_id, reader_id, text_excerpt}
- `video_played` — {article_id, reader_id, duration_seconds}
- `video_completed` — {article_id, reader_id, total_seconds}

### Session Events
- `session_started` — {reader_id, device_type, country, landing_article_id, traffic_source, utm_source, utm_medium, utm_campaign}
- `session_ended` — {reader_id, duration_seconds, articles_viewed, engaged_time_total_seconds}

### Search Signal Events
- `search_impression_recorded` — {article_id, url, query, impressions, clicks, ctr, avg_position, country, device}
- `search_velocity_detected` — {topic_id, velocity_score, period_days, query_cluster}

### Social Signal Events
- `social_engagement_recorded` — {article_id, url, platform, shares, likes, comments, total_engagement}
- `social_velocity_detected` — {topic_id, platform, velocity_score, period_days}

### Conversion Events
- `conversion_occurred` — {article_id, conversion_type, reader_id, session_id, traffic_source, revenue_cents, currency}
- `paywall_hit` — {article_id, reader_id, paywall_type}
- `paywall_converted` — {article_id, reader_id, subscription_type}

### Trending Events
- `topic_trend_computed` — {topic_id, search_velocity, social_velocity, onsite_velocity, composite_score, trend_direction, predicted_peak_date, confidence}
- `topic_breakout_detected` — {topic_id, composite_score, trigger_signals}

### A/B Test Events
- `ab_test_started` — {article_id, variants: [{variant, headline, traffic_pct}]}
- `ab_test_impression_recorded` — {article_id, variant, reader_id}
- `ab_test_engagement_recorded` — {article_id, variant, engaged_time_seconds}
- `ab_test_completed` — {article_id, winner, confidence, improvement_pct}

### AI Events
- `ai_suggestion_generated` — {suggestion_type, entity_type, entity_id, title, description, evidence, confidence}
- `ai_suggestion_accepted` — {suggestion_id}
- `ai_suggestion_dismissed` — {suggestion_id, reason}
- `ai_topic_tagged` — {article_id, topic_id, relevance_score, model_version}
- `ai_editorial_briefing_generated` — {period, opportunities: [{topic, score, rationale}]}
- `ai_headline_suggestion_generated` — {article_id, suggested_headlines: [{headline, predicted_engagement_lift}]}
- `ai_taxonomy_drift_detected` — {topic_id, drift_score, examples}

---

## Read Models

```sql
CREATE TABLE rm_article_dashboard (
    tenant_id       UUID NOT NULL,
    article_id      UUID NOT NULL,

    -- Article identity
    url             TEXT NOT NULL,
    title           TEXT NOT NULL,
    content_type    TEXT NOT NULL,
    section         TEXT,
    published_at    TIMESTAMPTZ,
    is_paywalled    BOOLEAN NOT NULL DEFAULT false,
    tags            TEXT[] NOT NULL DEFAULT '{}',

    -- Authors and topics
    authors         JSONB NOT NULL DEFAULT '[]',
    topics          JSONB NOT NULL DEFAULT '[]',

    -- Lifetime engagement
    pageviews           INT NOT NULL DEFAULT 0,
    unique_visitors     INT NOT NULL DEFAULT 0,
    total_engaged_time_seconds BIGINT NOT NULL DEFAULT 0,
    avg_engaged_time_seconds   NUMERIC(10,2),
    avg_scroll_depth_pct       NUMERIC(5,2),
    completion_rate     NUMERIC(5,4),
    bounce_rate         NUMERIC(5,4),
    recirculation_rate  NUMERIC(5,4),
    peak_concurrent     INT NOT NULL DEFAULT 0,

    -- Traffic sources
    traffic_breakdown   JSONB NOT NULL DEFAULT '{}',
    device_breakdown    JSONB NOT NULL DEFAULT '{}',

    -- Conversions
    conversions_json    JSONB NOT NULL DEFAULT '{}',

    -- Search & social
    search_json         JSONB NOT NULL DEFAULT '{}',
    social_json         JSONB NOT NULL DEFAULT '{}',

    -- A/B test
    ab_test_json        JSONB,

    -- Performance curve (engagement by days since publication)
    performance_curve   JSONB NOT NULL DEFAULT '[]',
    -- [{"day": 0, "pageviews": 5000, "engaged_time": 150000},
    --  {"day": 1, "pageviews": 3200, "engaged_time": 96000}, ...]

    last_event_id   UUID NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, article_id)
);

CREATE INDEX idx_rm_article_published ON rm_article_dashboard(tenant_id, published_at);
CREATE INDEX idx_rm_article_section ON rm_article_dashboard(tenant_id, section);
CREATE INDEX idx_rm_article_tags ON rm_article_dashboard USING GIN (tags);

CREATE TABLE rm_author_leaderboard (
    tenant_id       UUID NOT NULL,
    author_id       UUID NOT NULL,

    -- Author identity
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,

    -- Aggregate performance
    total_articles      INT NOT NULL DEFAULT 0,
    total_pageviews     BIGINT NOT NULL DEFAULT 0,
    total_engaged_time_seconds BIGINT NOT NULL DEFAULT 0,
    avg_engaged_time_per_article NUMERIC(10,2),
    avg_scroll_depth_pct NUMERIC(5,2),
    total_conversions   INT NOT NULL DEFAULT 0,
    total_conversion_revenue_cents BIGINT NOT NULL DEFAULT 0,
    recirculation_rate  NUMERIC(5,4),

    -- Composite leaderboard score
    leaderboard_score   NUMERIC(10,4),

    -- Topic affinity
    top_topics          JSONB NOT NULL DEFAULT '[]',
    -- [{"topic_id": "uuid", "name": "AI", "articles": 12, "avg_engaged_time": 35.2}]

    -- Trend
    articles_30d        INT NOT NULL DEFAULT 0,
    pageviews_30d       BIGINT NOT NULL DEFAULT 0,
    trend               TEXT CHECK (trend IN ('rising', 'stable', 'declining')),

    last_event_id   UUID NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, author_id)
);

CREATE INDEX idx_rm_author_score ON rm_author_leaderboard(tenant_id, leaderboard_score DESC);

CREATE TABLE rm_topic_trending (
    tenant_id       UUID NOT NULL,
    topic_id        UUID NOT NULL,

    -- Topic identity
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    iab_category_id TEXT,
    parent_topic_id UUID,

    -- Current trending state
    search_velocity     NUMERIC(10,4),
    social_velocity     NUMERIC(10,4),
    onsite_velocity     NUMERIC(10,4),
    composite_score     NUMERIC(10,4),
    trend_direction     TEXT NOT NULL DEFAULT 'stable' CHECK (trend_direction IN ('rising', 'stable', 'falling', 'breakout')),
    predicted_peak_date DATE,
    confidence          NUMERIC(5,4),

    -- Volume
    total_articles      INT NOT NULL DEFAULT 0,
    articles_7d         INT NOT NULL DEFAULT 0,
    pageviews_7d        BIGINT NOT NULL DEFAULT 0,
    social_engagement_7d INT NOT NULL DEFAULT 0,
    search_impressions_7d INT NOT NULL DEFAULT 0,

    -- Top performing articles
    top_articles        JSONB NOT NULL DEFAULT '[]',
    -- [{"article_id": "uuid", "title": "...", "pageviews": 5000, "engaged_time_avg": 35.2}]

    -- History
    trend_history       JSONB NOT NULL DEFAULT '[]',
    -- [{"date": "2026-05-28", "composite_score": 1.85, "direction": "rising"}]

    last_event_id   UUID NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, topic_id)
);

CREATE INDEX idx_rm_topic_score ON rm_topic_trending(tenant_id, composite_score DESC);
CREATE INDEX idx_rm_topic_direction ON rm_topic_trending(tenant_id, trend_direction);

CREATE TABLE rm_realtime_active (
    tenant_id       UUID NOT NULL,
    article_id      UUID NOT NULL,

    -- Current state (updated on every page_view/session_ended event)
    concurrent_readers  INT NOT NULL DEFAULT 0,
    title               TEXT NOT NULL,
    url                 TEXT NOT NULL,
    section             TEXT,
    published_at        TIMESTAMPTZ,

    -- Source breakdown of current readers
    readers_search      INT NOT NULL DEFAULT 0,
    readers_social      INT NOT NULL DEFAULT 0,
    readers_direct      INT NOT NULL DEFAULT 0,
    readers_referral    INT NOT NULL DEFAULT 0,
    readers_email       INT NOT NULL DEFAULT 0,

    -- Minute-by-minute recent trend
    recent_trend        JSONB NOT NULL DEFAULT '[]',
    -- [{"minute": "2026-05-29T14:30", "readers": 42},
    --  {"minute": "2026-05-29T14:31", "readers": 45}]

    last_event_id   UUID NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, article_id)
);

CREATE INDEX idx_rm_realtime_readers ON rm_realtime_active(tenant_id, concurrent_readers DESC);

CREATE TABLE rm_conversion_attribution (
    tenant_id       UUID NOT NULL,
    period_month    DATE NOT NULL,

    -- Overall conversion metrics
    total_conversions       INT NOT NULL DEFAULT 0,
    total_revenue_cents     BIGINT NOT NULL DEFAULT 0,

    -- By conversion type
    type_breakdown          JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "email_signup": {"count": 250, "top_articles": [...]},
    --   "paywall_conversion": {"count": 45, "revenue_cents": 449550, "top_articles": [...]},
    --   "newsletter_subscribe": {"count": 180, "top_articles": [...]}
    -- }

    -- By traffic source
    source_breakdown        JSONB NOT NULL DEFAULT '{}',

    -- By topic
    topic_breakdown         JSONB NOT NULL DEFAULT '[]',

    -- Top converting articles
    top_articles            JSONB NOT NULL DEFAULT '[]',
    -- [{"article_id": "uuid", "title": "...", "conversions": 28, "revenue_cents": 279720}]

    -- Top converting authors
    top_authors             JSONB NOT NULL DEFAULT '[]',

    last_event_id   UUID NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, period_month)
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_article_dashboard, rm_author_leaderboard, rm_topic_trending, rm_realtime_active, rm_conversion_attribution |
| **Total** | **8** | 1 partitioned table |

---

## Key Design Decisions

1. **Engagement as event replay** — pageviews, engaged time, scroll depth, and completion are all events in the store. The rm_article_dashboard projection aggregates them. Adding a new engagement metric (e.g., highlight frequency) means adding a new event type and updating the projection — no schema migration.

2. **Real-time active readers as a projection** — rm_realtime_active maintains concurrent reader counts and source breakdown, updated on every page_view and session_ended event. This replaces the polling-based approach of Chartbeat's real-time API with an event-driven projection.

3. **Topic trending from event velocity** — topic_trend_computed events feed rm_topic_trending, which maintains composite scores from search, social, and onsite velocity. The breakout detection threshold is configurable and fires topic_breakout_detected events for editorial alerts.

4. **Article topic reclassification as events** — article_topic_reclassified events enable retroactive topic reassignment. The rm_topic_trending projection replays from the reclassification point, updating trending scores for both old and new topics. No data loss.

5. **Author leaderboard as a projection** — rm_author_leaderboard aggregates engagement and conversion metrics across all articles by all authors, computing the composite leaderboard score per the tenant's configured metric weights. Multi-author articles attribute engagement proportionally.

6. **Performance curve embedded on article dashboard** — rm_article_dashboard.performance_curve stores daily engagement by days-since-publication, enabling "day 3 performance" comparisons across articles without querying the event store.

7. **Conversion attribution as a monthly projection** — rm_conversion_attribution materialises top-converting articles, authors, and topics by month, powering the editorial ROI dashboard. The projection listens to both conversion_occurred and article events.

8. **Crypto-shredding for GDPR** — reader PII in events (reader_id) is encrypted with a per-reader key. Deletion request destroys the key, making all historical events for that reader unreadable while preserving aggregate projections (total pageviews, cohort counts).

9. **A/B tests as event sequences** — ab_test_started → ab_test_impression_recorded → ab_test_engagement_recorded → ab_test_completed forms a complete audit trail of headline experiments, enabling post-hoc analysis of why specific variants won.

10. **AI taxonomy drift detection** — ai_taxonomy_drift_detected events fire when NLP auto-tagging diverges significantly from the existing taxonomy, alerting editors to review and correct before aggregate metrics are affected.
