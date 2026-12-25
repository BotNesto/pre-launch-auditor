# Performance & Scalability

## Database
- N+1 query patterns (looping over results and querying per-item instead of a join/batch fetch) — the single most common pre-launch performance bug
- Missing indexes on columns used in `WHERE`/`JOIN`/`ORDER BY` for frequently-hit queries
- Unbounded queries (no `LIMIT` on a list endpoint that could return thousands of rows)
- Connection pool configured sensibly (not opening a new DB connection per request with no pool/limit)

## API & payload size
- Large responses not paginated (returning an entire table to render a dropdown)
- No compression (gzip/brotli) enabled on responses
- Images/assets not optimized or served without resizing (shipping a 5MB image for a 200px thumbnail)

## Caching
- Any caching layer (CDN edge cache, Redis, in-memory) for expensive/repeated computations or frequently-read-rarely-written data
- Cache invalidation actually correct (stale data isn't silently served forever, and isn't invalidated so aggressively the cache does nothing)

## Scalability traps
- In-memory state that won't survive a restart or work across multiple server instances (session data, job queues, rate-limit counters stored in a plain JS object instead of Redis/DB) — breaks the moment the app scales beyond one process
- Synchronous blocking calls for things that should be async/queued (sending email inline in the request path instead of a background job)
- Cold-start-sensitive serverless functions doing heavy initialization on every invocation

## How to check
Grep for query patterns inside loops, check for `LIMIT`/pagination on list endpoints, check whether session/job state lives in a shared store vs. process memory, and skim for obviously unoptimized asset handling. If a live URL is available, a quick Lighthouse-style read on page weight/load time is useful context, but full load testing is out of scope here (see ddos-infra.md) — point the user to proper load testing from their own infra for real scale numbers.

## Additional performance checks

- Core Web Vitals (LCP, INP/FID, CLS) measured on key pages; aim for “good” thresholds before launch
- Image strategy: modern formats (WebP/AVIF), proper sizing, lazy loading, CDN
- Database connection pooling is configured and will not exhaust under expected concurrent users
- Unbounded list endpoints have pagination or hard limits
- Cold-start behavior (serverless) is acceptable for the product’s latency expectations
