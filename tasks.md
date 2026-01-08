# Implementation Plan

- [ ] 1. Set up project structure and core configuration
  - Create directory structure for apps/api, apps/worker, db, load, test directories
  - Implement configuration management with environment variables and defaults
  - Create requirements.txt files for API and worker services
  - _Requirements: 8.3, 8.4_

- [ ] 2. Implement core data models and validation
  - Create Pydantic models for API requests and responses (CreateLinkRequest, CreateLinkResponse, LinkMetadata)
  - Implement URL validation with protocol checking and length limits
  - Create analytics event models for Redis stream processing
  - _Requirements: 1.5, 6.4, 9.4_

- [ ] 3. Build Snowflake ID generation and base62 encoding
  - Implement Snowflake-style 64-bit ID generator with timestamp, machine ID, and sequence
  - Create base62 encoder/decoder using 0-9a-zA-Z character set
  - Add custom alias validation with regex pattern matching
  - Write unit tests for ID uniqueness, ordering, and encoding correctness
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

- [ ] 4. Create SQLite database layer and schema
  - Implement database schema with links, clicks_agg, and optional outbox tables
  - Create SQLite data access layer with connection management and WAL mode
  - Implement CRUD operations for URL mappings with proper error handling
  - Add database initialization and migration capabilities
  - _Requirements: 9.1, 9.2, 9.3, 9.5, 9.6_

- [ ] 5. Implement multi-tier caching system
  - Create in-process LRU cache with configurable capacity and TTL
  - Implement Redis cache layer with positive and negative caching
  - Build singleflight coalescing mechanism to prevent cache stampedes
  - Add write-through caching for create and delete operations
  - Write tests for cache hit/miss behavior and TTL enforcement
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 2.1, 2.2, 2.3_

- [ ] 6. Build URL safety and SSRF protection
  - Implement URL validation for HTTP/HTTPS protocols only
  - Create IP address resolution and private IP range blocking
  - Add hostname validation and reserved alias checking
  - Write tests for SSRF protection and safety validation
  - _Requirements: 1.6, 6.3, 6.5_

- [ ] 7. Implement rate limiting system
  - Create token bucket rate limiter with per-IP tracking
  - Implement rate limit enforcement for URL creation endpoint
  - Add rate limit headers and appropriate HTTP responses
  - Write tests for rate limiting behavior and token bucket math
  - _Requirements: 6.1, 6.2, 6.6_

- [ ] 8. Create HTTP API handlers and routing
  - Implement aiohttp application setup with routing configuration
  - Create POST /v1/links handler for URL creation with validation and caching
  - Implement GET /{id} redirect handler with multi-tier cache lookup
  - Add admin endpoints for metadata retrieval and URL deletion
  - Create health check and readiness endpoints
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 2.4, 2.5_

- [ ] 9. Build asynchronous analytics system
  - Implement Redis stream event enqueueing for redirect tracking
  - Create analytics event models with IP hashing and user agent capture
  - Add non-blocking event publishing that doesn't delay redirect responses
  - Write tests for analytics event enqueueing and data integrity
  - _Requirements: 5.1, 2.4_

- [ ] 10. Implement analytics worker and batch processing
  - Create Redis stream consumer with consumer group management
  - Implement batch processing with configurable batch size and time limits
  - Build daily aggregation logic with upsert operations to clicks_agg table
  - Add optional HyperLogLog unique visitor tracking
  - Create worker admin endpoints for health and control
  - _Requirements: 5.2, 5.3, 5.4, 5.6_

- [ ] 11. Add comprehensive Prometheus metrics
  - Implement HTTP request metrics with route, method, and status labels
  - Create cache performance metrics for hit/miss ratios across tiers
  - Add database operation metrics with latency histograms
  - Implement singleflight and analytics processing metrics
  - Create metrics exposition endpoint at /metrics
  - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_

- [ ] 12. Implement structured JSON logging
  - Create structured logging configuration compatible with Loki
  - Add contextual logging for key operations (create, redirect, cache events)
  - Implement log correlation with trace IDs
  - Configure log levels and output formatting
  - _Requirements: 7.6_

- [ ] 13. Create Docker containerization
  - Write Dockerfiles for API and worker services with non-root users
  - Create docker-compose.yml with all services (API, worker, Redis, monitoring)
  - Implement environment-driven configuration for containers
  - Add health checks and proper service dependencies
  - _Requirements: 8.1, 8.3_

- [ ] 14. Build monitoring and observability stack
  - Configure Prometheus with service discovery and scraping rules
  - Create Grafana dashboards for performance, business, and system metrics
  - Set up Loki for log aggregation with Promtail configuration
  - Add alerting rules for critical system conditions
  - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 8.6_

- [ ] 15. Implement comprehensive test suite
  - Write unit tests for ID generation, caching, and safety validation
  - Create integration tests for end-to-end URL creation and redirection flows
  - Implement tests for analytics processing and worker batch operations
  - Add tests for singleflight coalescing and stampede protection
  - Write tests for error handling and failure scenarios
  - _Requirements: 10.1, 10.2, 10.5, 10.6_

- [ ] 16. Create k6 load testing scenarios
  - Implement read-heavy load test with 95% redirects and 5% creates
  - Create stampede simulation test for cache coalescing verification
  - Build mixed cardinality test with Zipf distribution patterns
  - Add performance assertions for latency and cache hit ratio targets
  - _Requirements: 10.3, 10.4_

- [ ] 17. Add optional Redpanda export functionality
  - Implement event export module for publishing to Redpanda topics
  - Create compacted topic configuration for analytics events
  - Add export controls and error handling for message publishing
  - Write tests for event export reliability and ordering
  - _Requirements: 8.5_

- [ ] 18. Create Kind/Helm deployment configuration
  - Write Helm chart with configurable replicas and resource limits
  - Implement Kubernetes manifests for local Kind deployment
  - Add ServiceMonitor configuration for Prometheus scraping
  - Create secrets management for sensitive configuration
  - Configure ingress for local development access
  - _Requirements: 8.2, 8.6_

- [ ] 19. Build Makefile and automation scripts
  - Create Makefile with targets for setup, testing, and deployment
  - Implement database initialization and migration scripts
  - Add load testing automation and result reporting
  - Create Kind cluster setup and Helm installation scripts
  - _Requirements: 8.1, 8.2_

- [ ] 20. Create comprehensive documentation
  - Write detailed README with architecture overview and quickstart guide
  - Document API endpoints with request/response examples
  - Create troubleshooting guide for common failure scenarios
  - Add performance tuning recommendations and scaling guidance
  - Document monitoring and alerting setup
  - _Requirements: All requirements for operational understanding_