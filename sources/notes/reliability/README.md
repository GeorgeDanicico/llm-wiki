# Reliability source notes

Immutable source material about service reliability, caching, and downstream protection.

- [105. Time-to-live selection — learning session](ttl-selection-learning-session.md) — user-supplied learning-session summary about acceptable staleness versus refresh load, hot keys divided by TTL, and the TTL as an invalidation backstop; captured on 2026-12-03.
- [106. Cache invalidation races — learning session](cache-invalidation-races-learning-session.md) — user-supplied learning-session summary about a reader repopulating stale data after a writer's delete, TTL-bounded damage, timeline reading, and delete-first ordering; captured on 2026-11-25.
- [103. Write-through caching — second learning session](write-through-caching-transactional-learning-session.md) — user-supplied learning-session summary about write latency compared with cache-aside, the read-through pairing, a cache written before the transaction commits, bypassing writers, and write-heavy fit; captured on 2026-10-20.
- [103. Write-through caching — learning session](write-through-caching-learning-session.md) — user-supplied learning-session summary about the synchronous write path, write latency, consistency assumptions, concurrent-writer staleness, and bypassing writers; captured on 2026-10-10.
- [121. Connection versus request timeouts — learning session](connection-vs-request-timeouts-learning-session.md) — user-supplied learning-session summary about pool-acquisition, connect, read, and overall HTTP client timeouts and which wait each bounds; captured on 2026-10-08.
- [102. Read-through caching — learning session](read-through-caching-learning-session.md) — user-supplied learning-session summary about loader-owned cache misses, the comparison with cache-aside, write-path invalidation, and the flexibility trade-off; captured on 2026-10-06.
- [101. Cache-aside — learning session](cache-aside-learning-session.md) — user-supplied learning-session summary about the cache-aside read path, TTL semantics, freshness versus database load, and common mistakes; captured on 2026-10-05.
- [Graceful Degradation Practices](graceful-degradation-practices.md) — user-supplied note about rate limiting, request coalescing, load shedding, retry jitter, circuit breakers, timeouts, and monitoring; captured on 2026-09-29.
- [Latencies: Averages and Percentiles](latencies-and-percentiles.md) — user-supplied study note about tail latency, percentile interpretation, monitoring trends, and compounding slow-call risk; captured on 2026-09-20.
- [Cache Stampedes — Study Notes](cache-stampede-study-notes.md) — user-supplied study note about cache-miss storms, request coalescing, expiry jitter, stale serving, and downstream overload protection; captured on 2026-09-12.
