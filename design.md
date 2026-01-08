# Design Document

## Overview

The Core URL Shortener is designed as a high-performance, read-optimized service that handles URL shortening with comprehensive analytics and observability. The architecture follows a microservices pattern with separate API and worker components, multi-tier caching, and asynchronous analytics processing.

### Key Design Principles

- **Read-Heavy Optimization**: 95% of traffic is redirects, optimized with multi-tier caching
- **Local-First**: Complete system runs on a laptop with Docker/Kind
- **Observability-First**: Comprehensive metrics, logging, and dashboards built-in
- **Safety-First**: SSRF protection, rate limiting, and input validation
- **Scalability-Ready**: Designed for horizontal scaling with Redis clustering

## Architecture

```mermaid
graph TB
    Client[Client] --> LB[Load Balancer]
    LB --> API1[API Instance 1]
    LB --> API2[API Instance 2]
    
    API1 --> LRU1[In-Process LRU]
    API2 --> LRU2[In-Process LRU]
    
    API1 --> Redis[(Redis Cache + Streams)]
    API2 --> Redis
    
    API1 --> SQLite[(SQLite DB)]
    API2 --> SQLite
    
    Redis --> Worker[Analytics Worker]
    Worker --> SQLite
    
    Worker --> Redpanda[(Redpanda - Optional)]
    
    API1 --> Prom[Prometheus]
    API2 --> Prom
    Worker --> Prom
    
    Prom --> Grafana[Grafana Dashboards]
    
    API1 --> Loki[Loki Logs]
    API2 --> Loki
    Worker --> Loki
```

### Service Components

1. **API Service**: HTTP server handling URL creation and redirection
2. **Analytics Worker**: Background service processing click events
3. **Redis**: Caching layer and event streaming
4. **SQLite**: Primary data store for URLs and aggregated analytics
5. **Monitoring Stack**: Prometheus, Grafana, Loki for observability

## Components and Interfaces

### API Service (`apps/api/`)

**Core Modules:**

- `main.py`: aiohttp application setup and routing
- `handlers.py`: HTTP request handlers for all endpoints
- `model.py`: Pydantic models for request/response validation
- `idgen.py`: Snowflake ID generation and base62 encoding
- `cache.py`: Multi-tier caching with singleflight coalescing
- `storage.py`: SQLite data access layer
- `analytics.py`: Event enqueueing for click tracking
- `ratelimit.py`: Token bucket rate limiting per IP
- `safety.py`: URL validation and SSRF protection
- `metrics.py`: Prometheus metrics collection
- `logging_json.py`: Structured JSON logging

**HTTP Endpoints:**

```python
# Public API
POST /v1/links          # Create short URL
GET /{id}              # Redirect to target URL

# Admin API  
GET /v1/links/{id}     # Get URL metadata
DELETE /v1/links/{id}  # Delete URL
GET /v1/links/{id}/stats # Get analytics

# System
GET /healthz           # Health check
GET /readyz           # Readiness check
GET /metrics          # Prometheus metrics
```

### Analytics Worker (`apps/worker/`)

**Core Modules:**

- `consumer.py`: Redis stream consumer with batching
- `flusher.py`: Periodic analytics aggregation
- `exports.py`: Optional Redpanda event publishing
- `admin.py`: Worker admin endpoints and controls
- `metrics.py`: Worker-specific metrics

**Processing Flow:**

1. Consume events from Redis stream `redirects`
2. Batch events by `(id, day)` up to `CLICK_FLUSH_BATCH` or `CLICK_FLUSH_EVERY_MS`
3. Upsert daily aggregates to `clicks_agg` table
4. Update HyperLogLog for unique visitors (if enabled)
5. Export to Redpanda (if enabled)

### ID Generation Strategy

**Snowflake-Style 64-bit IDs:**

```
|-- 41 bits: timestamp_ms - EPOCH --|-- 10 bits: machine_id --|-- 12 bits: sequence --|
```

- **Timestamp**: Milliseconds since configurable epoch (2025-01-01)
- **Machine ID**: 0-1023, allows horizontal scaling
- **Sequence**: 0-4095, enables 4096 IDs per millisecond per machine
- **Base62 Encoding**: Uses `0-9a-zA-Z` for URL-safe short codes

**Benefits:**
- Chronologically sortable
- Collision-free across machines
- High throughput (4M IDs/sec per machine)
- Compact representation

### Caching Architecture

**Three-Tier Caching Strategy:**

1. **In-Process LRU Cache**
   - Fastest access (nanoseconds)
   - Per-instance, configurable capacity
   - TTL: `CACHE_TTL_MS`

2. **Redis Shared Cache**
   - Shared across API instances
   - TTL: `REDIS_TTL_SEC`
   - Negative caching for 404s

3. **SQLite Database**
   - Source of truth
   - Populated on cache misses

**Cache Keys:**
- Positive: `link:{id}` → `{target_url, redirect, expire_at, deleted}`
- Negative: `neg:{id}` → existence indicates 404

**Singleflight Coalescing:**
- Groups concurrent requests for same uncached ID
- Single database query fills all waiting requests
- Prevents cache stampedes

## Data Models

### SQLite Schema

```sql
-- URL mappings
CREATE TABLE links (
    id TEXT PRIMARY KEY,
    target_url TEXT NOT NULL,
    created_at INTEGER NOT NULL,
    expire_at INTEGER NULL,
    redirect INTEGER DEFAULT 302,
    deleted INTEGER DEFAULT 0,
    custom_alias INTEGER DEFAULT 0
);

-- Daily analytics aggregates
CREATE TABLE clicks_agg (
    id TEXT NOT NULL,
    day TEXT NOT NULL,
    clicks INTEGER DEFAULT 0,
    uniques INTEGER DEFAULT 0,
    PRIMARY KEY (id, day)
);

-- Optional: Event export outbox
CREATE TABLE outbox (
    seq INTEGER PRIMARY KEY AUTOINCREMENT,
    kind TEXT NOT NULL,
    payload BLOB NOT NULL,
    created_at INTEGER NOT NULL,
    processed_at INTEGER NULL
);
```

### Redis Data Structures

```python
# Cache entries
"link:{id}" → JSON({
    "target_url": "https://example.com",
    "redirect": 302,
    "expire_at": 1735689600,
    "deleted": false
})

# Negative cache
"neg:{id}" → "" (TTL indicates 404)

# Analytics stream
"redirects" → Stream([{
    "id": "abc123",
    "timestamp": 1735689600000,
    "ip_sha": "sha256_hash",
    "user_agent": "Mozilla/5.0..."
}])

# Daily counters (ephemeral)
"c:{id}:{YYYYMMDD}" → INTEGER

# Unique visitors (optional)
"hll:{id}:{YYYYMMDD}" → HyperLogLog
```

### Pydantic Models

```python
@dataclass
class CreateLinkRequest:
    url: str
    custom_alias: Optional[str] = None
    redirect: Optional[int] = 302
    expire_in_sec: Optional[int] = None

@dataclass
class CreateLinkResponse:
    id: str
    short_url: str
    alias_used: bool

@dataclass
class LinkMetadata:
    id: str
    target_url: str
    created_at: datetime
    expire_at: Optional[datetime]
    redirect: int
    total_clicks: int
    today_clicks: int
    deleted: bool

@dataclass
class AnalyticsEvent:
    id: str
    timestamp: int
    ip_sha: str
    user_agent: Optional[str] = None
```

## Error Handling

### HTTP Error Responses

```python
# Validation errors
400 Bad Request: {
    "error": "validation_failed",
    "details": ["url must be http/https", "custom_alias invalid format"]
}

# Rate limiting
429 Too Many Requests: {
    "error": "rate_limit_exceeded",
    "retry_after": 60
}

# Not found
404 Not Found: {
    "error": "link_not_found",
    "id": "abc123"
}

# SSRF protection
400 Bad Request: {
    "error": "invalid_url",
    "reason": "private_ip_blocked"
}
```

### Failure Modes and Resilience

**Redis Unavailable:**
- Degrade to LRU + SQLite only
- Disable analytics enqueueing
- Continue serving redirects

**SQLite Lock Busy:**
- Implement exponential backoff
- Use WAL mode for better concurrency
- Circuit breaker for persistent failures

**Analytics Stream Backlog:**
- Monitor stream length
- Scale worker instances
- Implement backpressure controls

**Hot Key Overload:**
- LRU cache absorbs most load
- Singleflight prevents stampedes
- Consider pre-warming popular keys

## Testing Strategy

### Unit Tests

**ID Generation (`test_base62_and_snowflake.py`):**
- Verify uniqueness across time windows
- Test base62 encoding/decoding
- Validate chronological ordering

**Caching (`test_cache_hit_miss_and_ttl.py`):**
- LRU eviction policies
- TTL expiration behavior
- Negative caching correctness

**Safety (`test_safety_ssrf_block.py`):**
- Private IP blocking
- Protocol validation
- URL length limits

### Integration Tests

**End-to-End Flow (`test_create_then_redirect_and_count.py`):**
- Create URL → redirect → analytics increment
- Cache population and invalidation
- Worker batch processing

**Stampede Protection (`test_coalesce_stampede_single_upstream_lookup.py`):**
- Concurrent requests for same uncached ID
- Verify single database query
- Measure singleflight effectiveness

### Load Tests (k6)

**Read-Heavy Pattern (`k6-read-heavy.js`):**
- 95% GET redirects, 5% POST creates
- Target: p95 < 50ms, cache hit > 90%
- Sustained load: 1000 RPS for 5 minutes

**Stampede Simulation (`k6-stampede-hotkey.js`):**
- 100 concurrent requests for same new ID
- Verify single DB hit and stable latency
- Measure singleflight group metrics

**Mixed Cardinality (`k6-mixed-cards.js`):**
- Zipf distribution across many IDs
- Test cache efficiency with realistic patterns
- Monitor memory usage and hit ratios

### Performance Targets

- **Redirect Latency**: p95 < 50ms, p99 < 100ms
- **Cache Hit Ratio**: LRU > 80%, Redis > 95%
- **Throughput**: 10K redirects/sec per instance
- **Analytics Lag**: < 5 seconds from event to aggregation
- **Memory Usage**: < 512MB per API instance

## Monitoring and Observability

### Prometheus Metrics

**HTTP Metrics:**
```python
us_http_requests_total{route, method, status}
us_request_duration_seconds_bucket{route}
us_redirects_total{code}
```

**Cache Metrics:**
```python
us_cache_events_total{event="lru_hit|redis_hit|miss|store|neg_store|purge"}
us_cache_hit_ratio{tier="lru|redis"}
us_singleflight_groups_open
us_waiters_total
```

**Database Metrics:**
```python
us_db_ops_total{op="get|insert|delete|agg_upsert"}
us_db_latency_seconds_bucket{op}
us_db_connections_active
```

**Analytics Metrics:**
```python
us_click_events_total{stage="enqueued|flushed"}
us_analytics_lag_seconds
us_batch_size_histogram
us_uniques_events_total
```

### Grafana Dashboards

**Overview Dashboard:**
- Request rate and latency percentiles
- Cache hit ratios across tiers
- Error rates and status code distribution
- Active singleflight groups

**Performance Dashboard:**
- Database operation latencies
- Memory usage and GC metrics
- Redis connection pool status
- Worker processing rates

**Business Dashboard:**
- Top URLs by clicks
- Geographic distribution (if enabled)
- Daily/hourly traffic patterns
- Unique visitor trends

### Structured Logging

**Log Format (JSON):**
```json
{
    "timestamp": "2025-01-15T10:30:00Z",
    "level": "INFO",
    "service": "api",
    "trace_id": "abc123",
    "message": "redirect_served",
    "fields": {
        "id": "xyz789",
        "target_url": "https://example.com",
        "cache_tier": "lru",
        "latency_ms": 2.5,
        "ip_hash": "sha256..."
    }
}
```

**Key Log Events:**
- `link_created`: New URL shortened
- `redirect_served`: Successful redirect with cache tier
- `cache_miss`: Cache miss requiring DB lookup
- `rate_limit_hit`: Request blocked by rate limiter
- `analytics_batch_processed`: Worker batch completion
- `error_occurred`: Any error with context

This design provides a robust, scalable foundation for the URL shortener while maintaining simplicity for local development and testing.