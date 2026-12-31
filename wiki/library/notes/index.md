# Notes

- [Random forests — conversation](random-forests.md) — user explanation of random forests with AI-assistant additions on voting, averaging, tree building, depth, and feature importance.
- [Cross-validation — conversation](cross-validation.md) — user explanation of cross-validation with AI-assistant additions on k-fold, score averaging, choosing settings, and the test set.
- [L1 and L2 regularization — conversation](regularization.md) — user explanation of regularization with an AI-assistant correction about its purpose, an L1 and L2 comparison, and advice on choosing lambda.
- [Bias and variance — conversation](bias-and-variance.md) — user explanation of bias and variance with an AI-assistant correction to the definition of bias, a diagnosis table, and the tradeoff.
- [Large reasoning models — conversation](large-reasoning-models.md) — user explanation of reasoning models with AI-assistant corrections on training stages, reward sources, distillation, and the latency, cost, and accuracy trade-off.
- [Event sourcing — conversation](event-sourcing.md) — user notes on event sourcing with AI-assistant feedback, a Microsoft guidance check, and examples of when the pattern is worth its cost.
- [Upstream and downstream dependencies — conversation](upstream-downstream-dependencies.md) — user–AI assistant conversation covering the service-call definition, a three-service authentication example, the opposite supply-chain convention, and event-driven direction.
- [105. Time-to-live selection — learning session](ttl-selection.md) — user-supplied learning-session summary covering the staleness-versus-refresh-load trade-off, hot keys divided by TTL, staleness-first selection, and the TTL as an invalidation backstop.
- [106. Cache invalidation races — learning session](cache-invalidation-races.md) — user-supplied learning-session summary covering a reader's stale fill after a writer's delete, TTL-bounded damage, timeline reading, and why delete-first widens the window.
- [137. Concurrency limits — learning session](concurrency-limits.md) — user-supplied learning-session summary covering in-flight limits versus rate limits, choosing the limit from the scarcest resource, bounded waits, permit leaks, and per-instance limits.
- [004. Dependency injection — learning session](dependency-injection.md) — user-supplied learning-session summary covering constructor injection versus constructing inside a class, injection styles, and over-long constructors.
- [003. Dependency inversion — learning session](dependency-inversion.md) — user-supplied learning-session summary covering business-owned ports, infrastructure adapters, leaky ports, and the distinction from dependency injection.
- [System Design Fundamentals](system-design-fundamentals.md) — user-supplied technical note about reliability, CAP, service state, partitioning, replication, and consistency models.
- [Graceful Degradation Practices](graceful-degradation-practices.md) — user-supplied note covering overload controls, retry behavior, timeouts, and observability.
- [Java Interview Preparation Summary](java-interview-preparation-summary.md) — user-supplied chat summary on Java maps, JVM runtime areas, string interning, executors, and fork/join.
- [Tokens: the gist](tokens-gist.md) — user-supplied explanatory note about language-model text tokens and why model-specific counts matter.
- [Latencies: Averages and Percentiles](latencies-and-percentiles.md) — user-supplied study note covering tail latency, percentiles, trend monitoring, and multi-call amplification.
- [101. Cache-aside — learning session](cache-aside.md) — user-supplied learning-session summary covering the cache-aside read path, TTL semantics, freshness versus load, and common mistakes.
- [102. Read-through caching — learning session](read-through-caching.md) — user-supplied learning-session summary covering loader-owned misses, comparison with cache-aside, write-path invalidation, and the flexibility trade-off.
- [103. Write-through caching — learning session](write-through-caching.md) — user-supplied learning-session summary covering the synchronous write path, write latency, consistency assumptions, concurrent-writer staleness, and bypassing writers.
- [103. Write-through caching — second learning session](write-through-caching-transactional.md) — user-supplied learning-session summary covering the latency comparison with cache-aside, the read-through pairing, a cache written before the transaction commits, bypassing writers, and write-heavy fit.
- [121. Connection versus request timeouts — learning session](connection-vs-request-timeouts.md) — user-supplied learning-session summary covering pool-acquisition, connect, read, and overall timeouts and which wait each bounds.
- [104. Write-behind caching — learning session](write-behind-caching.md) — user-supplied learning-session summary covering the asynchronous write path, the loss window, crash, eviction, and flush-failure loss, and durability-based fit.
- [Cache Stampedes — Study Notes](cache-stampedes.md) — user-supplied study note covering cache-miss storms, coalescing, expiry jitter, stale serving, and overload protection.
- [Optimistic Locking](optimistic-locking.md) — user-supplied learning note covering version checks, safe retries, JPA, and stale-form reconciliation.

- [SAGA Pattern in Distributed Systems](saga-pattern.md) — user-supplied technical note covering distributed workflow coordination, durable recovery, compensation, idempotency, delivery, and isolation.
- [Senior Java and Spring Boot Interview Knowledge](java-spring-senior-interview-knowledge.md) — synthesized interview notes covering Java, Spring, persistence, reliability, observability, Kafka, and payment workflows.
