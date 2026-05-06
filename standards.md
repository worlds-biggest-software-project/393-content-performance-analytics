# Standards & API Reference

> Project: Content Performance Analytics · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO 19731:2017 — Digital Analytics and Web Analyses**
- URL: https://www.iso.org/standard/66187.html
- Provides vocabulary and service requirements for digital analytics and web analyses for purposes of market, opinion, and social research. Directly relevant as the foundational ISO standard governing digital measurement practices and terminology used in content analytics.

**ISO 20252:2019 — Market, Opinion and Social Research**
- URL: https://www.iso.org/standard/73671.html
- Establishes service requirements for market research including insights and data analytics. Relevant to how content performance data is collected, analysed, and reported within research contexts.

**ISO/IEC 5259-1:2024 — Data Quality for Analytics and Machine Learning (Part 1)**
- URL: https://www.iso.org/standard/81088.html
- Foundational standard covering data quality for analytics and ML: overview, terminology, and examples. Relevant to ensuring integrity and reliability of content performance metrics fed into AI-powered analytics.

**ISO/IEC 5259-3:2024 — Data Quality for Analytics and Machine Learning (Part 3)**
- URL: https://www.iso.org/standard/81092.html
- Covers data quality management requirements and guidelines across the full data lifecycle. Applicable to maintaining consistent, trustworthy engagement metric pipelines.

### W3C & IETF Standards

**RFC 9111 — HTTP Caching**
- URL: https://datatracker.ietf.org/doc/rfc9111/
- Defines HTTP caches and associated header fields controlling cache behaviour. Relevant to how content performance analytics APIs should handle caching of frequently requested reports and time-series data.

**RFC 9213 — Targeted HTTP Cache Control**
- URL: https://httpwg.org/specs/rfc9213.html
- Defines targeted cache control headers (e.g., CDN-Cache-Control). Relevant when serving analytics dashboards or API responses via CDN edge nodes.

**RFC 9211 — Cache-Status HTTP Response Header Field**
- URL: https://datatracker.ietf.org/doc/rfc9211/
- Standardises the Cache-Status response header for communicating how a request was handled by a cache. Useful for analytics API observability and debugging.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://oauth.net/2/
- The foundational authorisation standard used by virtually all major analytics platforms (Google Analytics, Adobe Analytics, Amplitude, etc.) for API authentication. Any content analytics platform exposing a developer API should implement OAuth 2.0.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Defines compact, URL-safe token format widely used for API authentication tokens in analytics platforms. OpenID Connect (which builds on OAuth 2.0) relies on JWTs for identity assertions.

### Data Model & API Specifications

**OpenAPI Specification v3.1**
- URL: https://spec.openapis.org/oas/v3.1.0.html
- The de-facto standard for describing REST APIs. Content analytics platforms (Google Analytics Data API, Adobe Analytics 2.0, Parse.ly API) all expose or describe their REST interfaces in formats compatible with OpenAPI. Any new content analytics platform should publish an OpenAPI-compliant spec.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/
- Underpins OpenAPI 3.1 data models. Used to define request and response payloads for analytics event ingestion, metric query results, and configuration objects. Parse.ly uses a "data envelope" JSON format consistent with JSON Schema conventions.

**IAB Content Taxonomy 3.0**
- URL: https://iabtechlab.com/standards/content-taxonomy/
- Provides a common classification language for content categories. Version 3.0 improves support for CTV/Video, Podcasts, Games, and Mobile Apps. Directly applicable for tagging and categorising content in a performance analytics platform to enable cross-channel topic trending and brand safety signals.

**IAB Tech Lab Open Measurement SDK (OM SDK)**
- URL: https://iabtechlab.com/standards/open-measurement-sdk/
- Provides a common set of APIs for third-party measurement providers to access impression, viewability, and engagement data from websites and apps. Relevant for publishers integrating content analytics with advertising measurement.

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749)**
- URL: https://oauth.net/2/
- Industry-standard protocol for delegated authorisation. All major analytics platforms use OAuth 2.0 for secure API access. Required for any content analytics platform offering third-party integrations.

**OpenID Connect (OIDC)**
- URL: https://openid.net/developers/how-connect-works/
- Authentication layer built on top of OAuth 2.0, providing identity verification and single sign-on. Used by enterprise analytics platforms (Adobe Analytics, HubSpot) for SSO integration with corporate identity providers.

**OWASP API Security Top 10**
- URL: https://owasp.org/www-project-api-security/
- Industry reference for API security risks. Analytics APIs handling potentially sensitive engagement data (reader behaviour, author performance) must be designed to avoid broken object-level authorisation, excessive data exposure, and injection vulnerabilities.

**GDPR (General Data Protection Regulation)**
- URL: https://gdpr-info.eu/
- EU regulation governing personal data collection and processing. Content analytics platforms that track individual user behaviour (page views, session durations, scroll depth) must address: consent management, IP anonymisation, data retention limits, and right-to-erasure mechanisms. Non-compliance has resulted in billions of euros in fines by 2025, with analytics tracking a specific enforcement priority.

### MRC Measurement Standards

**MRC Digital Audience-Based Measurement Standards**
- URL: https://mediaratingcouncil.org/sites/default/files/Standards/MRC%20Digital%20Audience-Based%20Measurement%20Standards%20Final%201.0.pdf
- Media Rating Council standard for digital audience measurement, defining how audiences are counted and verified across digital channels. Relevant to ensuring content reach and unique visitor metrics meet industry-accepted definitions.

**MRC Viewable Impression Measurement Guidelines**
- URL: https://mediaratingcouncil.org/standards-and-guidelines
- Defines viewability thresholds: at least 50% of pixels visible for 1 continuous second (display) or 2 seconds (video). Relevant when measuring content viewability and engagement quality (distinguishing a genuine read from a bounce).

**MRC Attention Measurement Guidelines (2025)**
- URL: https://mediaratingcouncil.org/standards-and-guidelines
- Finalised November 2025 in collaboration with IAB Tech Lab. Builds on viewability standards to define attention signals beyond impressions. Directly applicable to article-level engagement scoring in content analytics.

---

## Similar Products — Developer Documentation & APIs

### Google Analytics Data API (GA4)

- **Description:** Google's primary analytics platform. The Data API v1 provides programmatic access to GA4 report data including page performance, engagement metrics, audience segments, and funnel analysis.
- **API Documentation:** https://developers.google.com/analytics/devguides/reporting/data/v1/rest
- **SDKs/Libraries:** Python, JavaScript, Java, PHP, Ruby, Go — https://developers.google.com/analytics/devguides/reporting/data/v1/quickstart
- **Developer Guide:** https://developers.google.com/analytics/devguides/reporting/data/v1/
- **Admin API:** https://developers.google.com/analytics/devguides/config/admin/v1/rest
- **Standards:** REST/JSON, OAuth 2.0
- **Authentication:** OAuth 2.0, service account credentials

### Adobe Analytics 2.0 APIs

- **Description:** Enterprise content analytics platform. The 2.0 API provides direct access to Adobe's reporting engine, supporting advanced KPI queries, breakdowns, segments, and calculated metrics for content performance.
- **API Documentation:** https://developer.adobe.com/analytics-apis/docs/2.0/
- **API Reference:** https://developer.adobe.com/analytics-apis/docs/2.0/apis/
- **Reporting Endpoint Guide:** https://developer.adobe.com/analytics-apis/docs/2.0/guides/endpoints/reports/
- **GitHub Source:** https://github.com/AdobeDocs/analytics-2.0-apis
- **Standards:** REST/JSON, OpenAPI compatible
- **Authentication:** OAuth 2.0, Adobe IMS (Identity Management System)

### Parse.ly Content Analytics API

- **Description:** Editorial analytics platform purpose-built for publishers and media companies. The v2 API returns article-level and author-level engagement metrics, referrer breakdowns, and trending content data.
- **API Documentation:** https://docs.parse.ly/api/
- **Analytics Endpoint:** https://docs.parse.ly/api/api-endpoints/api-analytics-endpoint/
- **Metadata Endpoint:** https://docs.parse.ly/api/api-endpoints/api-metadata-endpoint/
- **Base URL:** `https://api.parsely.com/v2/`
- **Response Format:** JSON data-envelope format — `{ "data": [...], "meta": {}, "links": {}, "success": true }`
- **Key Endpoints:** `/analytics/(type)` for posts/authors/sections/tags, `/referrers/(referrer_type)`, `/metadata/(type)`, `/top-10`, `/conversions`
- **Standards:** REST/JSON, aligned to JSON API community standards
- **Authentication:** API key per site

### Chartbeat Real-Time API

- **Description:** Real-time content intelligence platform for publishers. API surfaces live traffic, concurrent readers, scroll depth, and engaged time — focused on now rather than historical trends.
- **API Documentation:** https://docs.chartbeat.com/cbp/api/real-time-apis
- **Getting Started:** https://docs.chartbeat.com/cbp/api/real-time-apis/getting-started-with-our-real-time-api
- **Help Guide:** https://help.chartbeat.com/hc/en-us/articles/360045337214-Guide-to-Chartbeat-APIs
- **Example Endpoint:** `http://api.chartbeat.com/live/toppages/v3/?apikey={apikey}&host={domain}`
- **Rate Limits:** 200 requests per minute, per domain
- **Standards:** REST/JSON
- **Authentication:** API key

### HubSpot Analytics API

- **Description:** Marketing platform with content analytics covering blog posts, landing pages, and website pages. API enables exporting HubSpot engagement data to external BI tools.
- **API Documentation:** https://legacydocs.hubspot.com/docs/methods/analytics/analytics-overview
- **Developer Overview:** https://developers.hubspot.com/docs/api/overview
- **Key Metrics:** Page views, form submissions, CTR, sessions by content type
- **Standards:** REST/JSON, OpenAPI 3.0
- **Authentication:** OAuth 2.0, Private App tokens

### Amplitude Analytics APIs

- **Description:** Product analytics platform tracking user behaviour and content engagement events. REST APIs cover event ingestion, dashboard queries, and funnel analysis.
- **API Documentation:** https://amplitude.com/docs/apis
- **Analytics API Reference:** https://amplitude.com/docs/apis/analytics
- **Dashboard REST API:** https://amplitude.com/docs/apis/analytics/dashboard-rest
- **Developer Centre:** https://www.docs.developers.amplitude.com/
- **Rate Limits:** Up to 5 concurrent requests; per-hour query rate limits apply
- **Standards:** REST/JSON
- **Authentication:** API key + secret key per project

### Mixpanel API

- **Description:** Event-based product analytics platform. The Ingestion and Query APIs support tracking content interactions, building funnels, and analysing cohorts of readers or authors.
- **API Reference:** https://developer.mixpanel.com/reference/overview
- **Developer Home:** https://mixpanel.com/developer/
- **Tracking Endpoint:** `https://api.mixpanel.com/import`
- **Batch Support:** Up to 500 KB per batch, 32 KB per individual event
- **Standards:** REST/JSON
- **Authentication:** Project token (client-side), API secret (server-side)

### Matomo Analytics API (Open Source)

- **Description:** Leading open-source alternative to Google Analytics. The Reporting API provides full access to all analytics data including content tracking, page performance, referrers, and custom dimensions — self-hosted with complete data ownership.
- **API Reference:** https://developer.matomo.org/api-reference
- **Reporting API:** https://developer.matomo.org/api-reference/reporting-api
- **Guides:** https://matomo.org/guide/apis/
- **Content Tracking Actions API:** Covers Page URLs, Events, Content Tracking, File Downloads, and external link clicks
- **Standards:** REST/JSON, CSV, XML export formats
- **Authentication:** Token-based (auth_token parameter)

### Segment (Twilio) HTTP Tracking API & Public API

- **Description:** Customer Data Platform (CDP) that standardises event tracking across sources. The HTTP Tracking API enables any platform to send content interaction events to Segment, which then routes to analytics destinations.
- **API Documentation:** https://segment.com/docs/connections/sources/catalog/libraries/server/http-api/
- **Public API Docs:** https://docs.segmentapis.com/
- **Track Spec:** https://segment.com/docs/connections/spec/track/
- **Analytics.js:** https://segment.com/docs/connections/sources/catalog/libraries/website/javascript/
- **Batch Limits:** 500 KB per batch request, 32 KB per call
- **Standards:** REST/JSON; uses structured Track, Page, Identify, Group event taxonomy
- **Authentication:** Write key (source-specific)

---

## Notes

**Emerging area — Attention metrics:** The finalisation of MRC Attention Measurement Guidelines in November 2025 signals a shift from viewability (was the content visible?) toward attention (did the reader actually engage?). This is directly relevant to a content performance analytics platform seeking to go beyond pageviews toward quality-of-engagement signals.

**Privacy regulation trajectory:** GDPR enforcement against analytics tracking is intensifying (€5.65 billion in fines by March 2025). An AI-native content analytics platform built around privacy-first design (cookieless tracking, aggregated reporting, no personal data storage) would avoid this compliance burden and be competitive against platforms struggling to reconcile GA4 with EU data protection requirements.

**No single universal standard for content engagement metrics:** Despite efforts by IAB, MRC, and the former Web Analytics Association (WAA/DAA), there is still no globally agreed-upon definition set for content engagement metrics (engaged time, scroll depth, return visits per author). This represents both a challenge and an opportunity for a new platform to define and publish an open, well-documented metric taxonomy.

**Parse.ly and Chartbeat API designs** are the closest reference implementations for editorial content analytics REST APIs and are worth studying as primary technical references alongside the general-purpose analytics APIs (GA4, Adobe, Amplitude).
