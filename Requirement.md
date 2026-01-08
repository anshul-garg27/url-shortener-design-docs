# Requirements Document

## Introduction

The Core URL Shortener is a high-performance, read-heavy optimized URL shortening service designed to run locally with comprehensive observability and analytics. The system uses base62 encoded Snowflake IDs, implements multi-tier caching (in-process LRU + Redis), and provides asynchronous analytics with daily aggregation. The service is built with Python/aiohttp and includes full local-first infrastructure (Docker, Kind/Helm) with monitoring via Prometheus/Grafana/Loki.

## Requirements

### Requirement 1: URL Shortening and Management

**User Story:** As a user, I want to create short URLs from long URLs with optional custom aliases, so that I can share compact links that redirect to my target destinations.

#### Acceptance Criteria

1. WHEN a user submits a POST request to `/v1/links` with a valid HTTP/HTTPS URL THEN the system SHALL generate a unique base62-encoded ID and return a short URL
2. WHEN a user provides a custom alias in the request THEN the system SHALL validate the alias against the regex pattern and use it if available
3. WHEN a user specifies a redirect code (301, 302, 307, 308) THEN the system SHALL store and use that code for redirects
4. WHEN a user sets an expiration time THEN the system SHALL enforce the expiration and return 404 for expired links
5. WHEN a URL exceeds MAX_URL_LEN (2048 characters) THEN the system SHALL reject the request with appropriate error
6. WHEN BLOCK_PRIVATE_IPS is enabled and a URL resolves to private IP ranges THEN the system SHALL reject the request to prevent SSRF attacks

### Requirement 2: High-Performance URL Redirection

**User Story:** As an end user, I want to be redirected quickly when clicking short URLs, so that I experience minimal latency in accessing the target content.

#### Acceptance Criteria

1. WHEN a user accesses GET `/{id}` THEN the system SHALL first check the in-process LRU cache for the mapping
2. IF the mapping is not in LRU cache THEN the system SHALL check Redis cache before querying the database
3. WHEN multiple concurrent requests access the same uncached ID THEN the system SHALL use singleflight coalescing to perform only one database lookup
4. WHEN a valid mapping is found THEN the system SHALL return the appropriate redirect response (302 default) and enqueue an analytics event
5. WHEN an ID is not found or expired THEN the system SHALL return 404 and cache the negative result with NEGATIVE_TTL_MS
6. WHEN a redirect occurs THEN the system SHALL update cache layers with write-through behavior

### Requirement 3: Scalable ID Generation

**User Story:** As a system administrator, I want guaranteed unique, orderable IDs that can handle high throughput, so that the system can scale without ID collisions.

#### Acceptance Criteria

1. WHEN generating IDs THEN the system SHALL use Snowflake-style 64-bit timestamps with machine ID and sequence number
2. WHEN encoding IDs THEN the system SHALL use base62 encoding (0-9, a-z, A-Z) for URL-safe short codes
3. WHEN the system generates up to 4096 IDs per millisecond THEN there SHALL be no collisions with SEQ_BITS=12
4. WHEN IDs are generated THEN they SHALL be chronologically orderable based on creation time
5. WHEN custom aliases are provided THEN they SHALL be validated against ALIAS_REGEX and checked for uniqueness
6. WHEN reserved paths are used as aliases THEN the system SHALL reject them to prevent conflicts

### Requirement 4: Multi-Tier Caching Strategy

**User Story:** As a system operator, I want efficient caching across multiple tiers to minimize database load and maximize response speed, so that the system can handle read-heavy traffic patterns.

#### Acceptance Criteria

1. WHEN caching mappings THEN the system SHALL implement in-process LRU cache with configurable capacity (LRU_CAPACITY_ITEMS)
2. WHEN LRU cache misses occur THEN the system SHALL check Redis cache with TTL of REDIS_TTL_SEC
3. WHEN both cache tiers miss THEN the system SHALL query SQLite and populate both cache layers
4. WHEN cache entries expire THEN the system SHALL respect CACHE_TTL_MS for positive entries and NEGATIVE_TTL_MS for 404s
5. WHEN links are created or deleted THEN the system SHALL use write-through caching to maintain consistency
6. WHEN cache stampedes occur THEN the system SHALL use singleflight pattern to coalesce concurrent misses

### Requirement 5: Asynchronous Analytics and Aggregation

**User Story:** As a business user, I want to track click analytics and view usage statistics for my short URLs, so that I can understand link performance and user engagement.

#### Acceptance Criteria

1. WHEN a redirect occurs THEN the system SHALL enqueue an analytics event to Redis streams without blocking the response
2. WHEN analytics events accumulate THEN the worker SHALL consume them in batches of CLICK_FLUSH_BATCH or every CLICK_FLUSH_EVERY_MS
3. WHEN processing analytics batches THEN the system SHALL upsert daily aggregates into clicks_agg table
4. WHEN HLL_UNIQUES is enabled THEN the system SHALL track approximate unique visitors using Redis HyperLogLog
5. WHEN users request statistics THEN the system SHALL provide daily aggregates via GET `/v1/links/{id}/stats`
6. WHEN analytics processing fails THEN the system SHALL maintain data consistency and handle retries appropriately

### Requirement 6: Rate Limiting and Abuse Prevention

**User Story:** As a system administrator, I want to prevent abuse and ensure fair usage of the URL creation service, so that the system remains available for legitimate users.

#### Acceptance Criteria

1. WHEN users create URLs THEN the system SHALL enforce rate limiting using token bucket algorithm per IP address
2. WHEN rate limits are exceeded THEN the system SHALL return 429 Too Many Requests with appropriate headers
3. WHEN BLOCK_PRIVATE_IPS is enabled THEN the system SHALL resolve URLs and block private IP ranges
4. WHEN validating URLs THEN the system SHALL only allow HTTP and HTTPS protocols
5. WHEN custom aliases are provided THEN the system SHALL validate them against security patterns
6. WHEN TOKEN_BUCKET_RPM_CREATE limit is reached THEN the system SHALL temporarily block creation requests from that IP

### Requirement 7: Comprehensive Observability

**User Story:** As a DevOps engineer, I want detailed metrics, logs, and dashboards to monitor system health and performance, so that I can proactively identify and resolve issues.

#### Acceptance Criteria

1. WHEN handling requests THEN the system SHALL emit Prometheus metrics for request counts, durations, and status codes
2. WHEN cache operations occur THEN the system SHALL track hit/miss ratios and cache performance metrics
3. WHEN database operations execute THEN the system SHALL measure and expose latency and operation counts
4. WHEN singleflight coalescing occurs THEN the system SHALL track active groups and waiting requests
5. WHEN analytics events are processed THEN the system SHALL monitor flush rates and processing lag
6. WHEN the system runs THEN it SHALL output structured JSON logs compatible with Loki ingestion

### Requirement 8: Local-First Infrastructure

**User Story:** As a developer, I want to run the complete system locally with all dependencies and monitoring tools, so that I can develop, test, and demonstrate the system without external dependencies.

#### Acceptance Criteria

1. WHEN using Docker Compose THEN the system SHALL start all services (API, worker, Redis, Prometheus, Grafana, Loki) with one command
2. WHEN deploying to Kind THEN the system SHALL provide Helm charts with appropriate resource limits for local development
3. WHEN services start THEN they SHALL use non-root containers and environment-driven configuration
4. WHEN WITH_REDIS is enabled THEN the system SHALL use Redis for caching and streams
5. WHEN WITH_RPANDA is enabled THEN the system SHALL export analytics events to Redpanda topics
6. WHEN accessing monitoring THEN Grafana dashboards SHALL be pre-configured with relevant metrics and alerts

### Requirement 9: Data Persistence and Management

**User Story:** As a system administrator, I want reliable data storage with proper schema design and data lifecycle management, so that URL mappings and analytics are preserved and queryable.

#### Acceptance Criteria

1. WHEN storing URL mappings THEN the system SHALL use SQLite with links table containing id, target_url, timestamps, and metadata
2. WHEN aggregating analytics THEN the system SHALL maintain clicks_agg table with daily rollups per link
3. WHEN optional export is enabled THEN the system SHALL use outbox table for reliable event publishing
4. WHEN links are deleted THEN the system SHALL mark them as deleted rather than hard delete to preserve analytics
5. WHEN database operations fail THEN the system SHALL handle SQLite lock busy conditions gracefully
6. WHEN initializing THEN the system SHALL provide schema migration and seed data capabilities

### Requirement 10: Testing and Quality Assurance

**User Story:** As a developer, I want comprehensive test coverage and load testing capabilities, so that I can ensure system reliability and performance under various conditions.

#### Acceptance Criteria

1. WHEN running unit tests THEN the system SHALL validate ID generation, caching behavior, and safety checks
2. WHEN running integration tests THEN the system SHALL verify end-to-end flows including analytics processing
3. WHEN running load tests THEN the system SHALL handle read-heavy traffic patterns (95% reads, 5% writes)
4. WHEN testing stampede scenarios THEN the system SHALL demonstrate singleflight effectiveness
5. WHEN testing cache behavior THEN the system SHALL verify hit ratios and TTL enforcement
6. WHEN running E2E tests THEN the system SHALL meet latency SLAs (p95 < target) and availability requirements