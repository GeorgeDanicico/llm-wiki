# Reliability and operations

Review questions for the [Reliability and operations](../../wiki/reliability/index.md) topic.

## REL-GD-001 — How do rate limiting, request coalescing, and load shedding protect a service in different ways?

Source: [Service resilience and observability](../../wiki/reliability/service-resilience-and-observability.md#graceful-degradation-controls)

Expected points:

- Rate limiting caps request volume for a chosen identity, resource, or service over time; an IP-based example is not a universal policy or a full DDoS defense.
- Coalescing shares one in-flight operation among equivalent same-key callers.
- Load shedding rejects work when capacity is unsafe; graceful degradation can also reduce work or return a cheaper useful result.
- Prioritization decides which work to preserve and depends on business correctness and durability guarantees.
- 429 is for rate limiting; 503 can report temporary service overload.

## REL-GD-002 — What makes retry jitter useful, and what conditions must a retry policy satisfy?

Source: [Service resilience and observability](../../wiki/reliability/service-resilience-and-observability.md#retry-backoff-and-jitter)

Expected points:

- Randomized backoff spreads synchronized retries and reduces retry bursts.
- Retry only plausibly transient failures; cap attempts and elapsed time and observe the request deadline and retry budget.
- Do not retry a mutation unless it is safe to repeat, for example through idempotency.
- Avoid retrying independently at multiple layers; respect Retry-After when provided.
- Jitter helps distribute load but does not by itself guarantee service recovery.

## REL-GD-003 — How does a circuit breaker allow a dependency to recover without flooding it?

Source: [Service resilience and observability](../../wiki/reliability/service-resilience-and-observability.md#circuit-breakers)

Expected points:

- Closed state sends calls while tracking recent outcomes.
- A configured failure threshold opens the breaker and calls fail fast.
- After a recovery interval, half-open permits only limited probes.
- Success closes the breaker; failure reopens it.
- A timeout interval is configuration, not proof that the dependency is healthy or repaired.

## REL-GD-004 — What should an overload alerting setup measure, and what does OpenTelemetry provide?

Source: [Service resilience and observability](../../wiki/reliability/service-resilience-and-observability.md#monitoring-and-alerts)

Expected points:

- Monitor user-facing latency, traffic, and errors as well as resource saturation.
- Choose actionable thresholds tied to user impact or imminent capacity trouble.
- OpenTelemetry instruments and exports telemetry signals such as metrics, traces, and logs.
- A separate monitoring or alerting backend evaluates telemetry and routes notifications.
- Observability improves detection and diagnosis but cannot guarantee an alert precedes customer reports.

## REL-RES-001 — How do circuit breakers, bulkheads, and load shedding differ?

Source: [Service resilience and observability](../../wiki/reliability/service-resilience-and-observability.md)

Expected points:

- A circuit breaker fails fast when recent dependency outcomes indicate it is unhealthy.
- A bulkhead isolates concurrency or resource capacity between operations.
- Load shedding rejects work when safe local capacity is exhausted.
- The controls can work together and do not replace deadlines or idempotency.

## REL-CACHE-001 — Why does a longer TTL not by itself prevent a cache stampede?

Source: [Cache stampedes](../../wiki/reliability/cache-stampedes.md#failure-mode)

Expected points:

- A cache stampede is concurrent duplicate work after the same miss or expiration.
- A longer TTL can make that event less frequent.
- It does not coordinate the callers that arrive when the hot key eventually misses.
- TTL must meet the data freshness contract.

## REL-CACHE-002 — How do TTL jitter and single-flight address different cache failure modes?

Source: [Cache stampedes](../../wiki/reliability/cache-stampedes.md#complementary-controls)

Expected points:

- TTL jitter spreads the expiration of many independently keyed entries.
- Single-flight shares one in-flight load among callers for the same key.
- Jitter does not stop a hot key’s duplicate refreshes.
- Single-flight does not create backend capacity for many distinct misses.

## REL-CACHE-003 — What must protect a database during a Redis outage?

Source: [Cache stampedes](../../wiki/reliability/cache-stampedes.md#protecting-a-downstream-during-cache-failure)

Expected points:

- Treat every request as potential backend work rather than letting cache failure bypass limits.
- Bound database concurrency and retain only a finite queue.
- Shed work that exceeds the real residual database capacity.
- Use coordinated, bounded retries and stale data only when the policy permits it.

## REL-CACHE-004 — Which signals reveal that coalescing is effective and a stampede is occurring?

Source: [Cache stampedes](../../wiki/reliability/cache-stampedes.md#observability)

Expected points:

- Track in-flight cache loads, coalesced loads, leader duration, and waiter count.
- Monitor cache hit and miss behavior together with downstream QPS, pool pressure, latency, and errors.
- A rise in cache misses, database QPS, and database latency together is a strong stampede signal.

## REL-CA-001 — In cache-aside, who loads data into the cache on a miss, and why does that matter?

Source: [Cache-aside](../../wiki/reliability/cache-aside.md#pattern-and-responsibility)

Expected points:

- The application loads it: it reads the database, then writes the result to the cache.
- The cache is passive and never talks to the database.
- The application sending the `SET` is what distinguishes cache-aside from read-through caching.

## REL-CA-002 — What are the four steps of a cache-aside read?

Source: [Cache-aside](../../wiki/reliability/cache-aside.md#read-path)

Expected points:

- `GET` the key from the cache.
- On a hit, return the value without touching the database.
- On a miss, query the database.
- `SET` the result in the cache with a TTL, then return it.
- A miss means the key was never stored (cold cache or evicted) or has expired.

## REL-CA-003 — Does a plain Redis `GET` hit reset a cached key's TTL, and what does that imply about staleness?

Source: [Cache-aside](../../wiki/reliability/cache-aside.md#ttl-semantics)

Expected points:

- No; the TTL countdown starts when the key is written.
- The TTL is therefore an upper bound on how stale a cached value can be.
- In the worked trace with a five-minute TTL, a key written at 10:00:00 misses again at 10:06:00 even though it was hit at 10:00:10.

## REL-CA-004 — What is the main trade-off when choosing a cache-aside TTL, and what data should not be served from the cache?

Source: [Cache-aside](../../wiki/reliability/cache-aside.md#freshness-versus-database-load)

Expected points:

- Freshness versus database load: a short TTL gives fresher data but more misses; a long TTL gives fewer reads but staler data.
- The TTL is how stale you can afford to be.
- Cache rarely changing data, such as product descriptions, with a long TTL.
- Do not serve decision-critical data, such as stock at checkout, from the cache; at most cache a display value with a very short TTL.

## REL-CA-005 — A user renamed their profile but the old name was served for about an hour. Why, and what are the fixes?

Source: [Cache-aside](../../wiki/reliability/cache-aside.md#freshness-versus-database-load)

Expected points:

- The value was cached before the update and nothing evicted it, so it was served until the TTL expired.
- Evicting the key on update fixes it but has its own race conditions.
- A shorter TTL reduces the stale window but increases database load.

## REL-CA-006 — Name two common cache-aside mistakes and their consequences.

Source: [Cache-aside](../../wiki/reliability/cache-aside.md#common-mistakes)

Expected points:

- No TTL: keys live until evicted, so changed data can stay stale indefinitely.
- Not caching "not found": lookups for missing IDs miss the cache and hit the database every time.

## REL-CA-007 — What happens to cache-aside reads when the cache server goes down?

Source: [Cache-aside](../../wiki/reliability/cache-aside.md#cache-failure)

Expected points:

- Reads fall through to the database, but only if the code treats cache errors as misses (catching exceptions, short timeouts).
- The database then takes the full load, the same risk as a cache stampede.

## REL-RT-001 — In read-through caching, who calls the database on a miss, and how does the cache know how to load?

Source: [Read-through caching](../../wiki/reliability/read-through-caching.md#pattern-and-responsibility)

Expected points:

- The cache itself calls the database, not the application call site.
- It invokes a loader, a `key → value` function registered when the cache was built.
- The caller only calls `get(key)` and never sees a miss.

## REL-RT-002 — What is the core difference between cache-aside and read-through, and what does not change?

Source: [Read-through caching](../../wiki/reliability/read-through-caching.md#what-stays-the-same-as-cache-aside)

Expected points:

- The difference is where the loading logic lives: repeated at every call site in cache-aside, written once in the cache's loader in read-through.
- The loading code is moved, not removed; the service still calls `cache.get(key)`.
- Cold misses still hit the database, staleness is still bounded by the TTL, and writes still need explicit invalidation.

## REL-RT-003 — A read-through user-profile cache shows an old display name for up to its TTL after an update. Why, and what is the fix?

Source: [Read-through caching](../../wiki/reliability/read-through-caching.md#writes-and-invalidation)

Expected points:

- Read-through covers only the read path; the update wrote the database without touching the cache.
- The cached value stays until the TTL expires; eviction policies remove entries only eventually.
- Call `cache.invalidate(id)` in the write path after saving, so the next `get` reloads the fresh value.

## REL-RT-004 — Why can't a plain Redis server act as a read-through cache by itself?

Source: [Read-through caching](../../wiki/reliability/read-through-caching.md#where-read-through-needs-a-loader-capable-layer)

Expected points:

- Redis has no loader hook: no query code and no database credentials, so a miss just returns nothing.
- Read-through on Redis needs an application-side layer that owns the loader, such as Redisson `MapLoader`.
- The pattern is about who owns the loading logic from the business code's point of view, not which process runs the query.

## REL-RT-005 — Name the main limitation of read-through caching and one access pattern that fits it poorly.

Source: [Read-through caching](../../wiki/reliability/read-through-caching.md#trade-off-centralisation-costs-flexibility)

Expected points:

- One loader per cache means one way to load a key: centralisation costs flexibility.
- Poor fits: callers that must bypass the cache for fresh data, multi-criteria lookups such as search filters or pagination.
- Database failures and latency surface from a `cache.get()` that looks cheap at the call site.

## REL-TO-001 — Name the four separate waits in an outbound HTTP call and the setting that bounds each.

Source: [Connection versus request timeouts](../../wiki/reliability/connection-versus-request-timeouts.md#separate-waits-separate-settings)

Expected points:

- Pool acquisition: waiting for the caller's own pool, bounded by e.g. Apache HttpClient `connectionRequestTimeout`.
- Connect: establishing the connection (TCP, and TLS on some clients), bounded by `connectTimeout`.
- Read/socket: the silence between reads, bounded by `readTimeout` or `SO_TIMEOUT`.
- Request/overall: the whole response from the start, bounded by e.g. JDK `HttpRequest.timeout(...)`; a wait with no setting can last forever.

## REL-TO-002 — A dependency accepts connections and then goes silent. Why doesn't a 2 s connect timeout help?

Source: [Connection versus request timeouts](../../wiki/reliability/connection-versus-request-timeouts.md#separate-waits-separate-settings)

Expected points:

- The connection was established, so the connect timeout has already done its job and never fires again for that call.
- The stuck wait is reading the response, which needs a read or overall timeout.

## REL-TO-003 — Why can a 5 s read timeout fail to stop a call that lasts ten minutes?

Source: [Connection versus request timeouts](../../wiki/reliability/connection-versus-request-timeouts.md#read-timeouts-are-not-total-caps)

Expected points:

- A read timeout bounds the gap between bytes, and each arriving byte resets the clock.
- A server that trickles data (for example one byte every 4 s) never trips it.
- Only an overall/request timeout caps the total elapsed time.

## REL-TO-004 — A pool of 20 connections, a slow dependency (p99 1.8 s, read timeout 2 s), all 200 threads busy, almost no timeout errors. What is happening and what do you change first?

Source: [Connection versus request timeouts](../../wiki/reliability/connection-versus-request-timeouts.md#pool-acquisition-the-forgotten-wait)

Expected points:

- Threads are queued on acquiring a connection from the caller's own pool and never touch the network.
- The slow calls stay under the read timeout, and connect/read timeouts have not started for queued requests, so nothing fires.
- Set a pool-acquisition timeout such as `connectionRequestTimeout` to about 1 s or less so overload fails visibly.

## REL-TO-005 — What goes wrong with a connect timeout that is too high, and with one that is too low?

Source: [Connection versus request timeouts](../../wiki/reliability/connection-versus-request-timeouts.md#trade-off-too-tight-versus-too-loose)

Expected points:

- Too high (e.g. 30 s in one region): every call to a dead host holds a thread for the full timeout, risking thread-pool exhaustion.
- Too low (e.g. 100 ms or less): ordinary SYN loss causes needless failures, which can trigger retry storms.
- A few hundred milliseconds to about one second is a common same-region range.

## REL-LAT-001 — Why can an average latency hide a poor user experience?

Source: [Latency averages and percentiles](../../wiki/reliability/latency-averages-and-percentiles.md#why-an-average-is-insufficient)

Expected points:

- An average combines fast and slow requests into one aggregate number.
- A small fraction of very slow requests can be obscured by many fast ones.
- Percentiles show how latency is distributed across request groups.

## REL-LAT-002 — What does a stable p50 with rising p90 and p95 indicate?

Source: [Latency averages and percentiles](../../wiki/reliability/latency-averages-and-percentiles.md#reading-the-distribution)

Expected points:

- Typical requests can remain stable while a broader group is slowing down.
- The change is evidence of a worsening observed latency distribution, not proof of its cause.
- Inspect traces, queues, dependencies, and resource metrics to identify the cause.

## REL-LAT-003 — How can a small slow-call rate affect many page loads?

Source: [Latency averages and percentiles](../../wiki/reliability/latency-averages-and-percentiles.md#compounding-page-load-risk)

Expected points:

- Multiple independent calls give each page load multiple chances to include a slow call.
- With ten independent calls at five-percent slow probability, at least one is slow about 40% of the time.
- Shared dependencies can invalidate the independence assumption, so the calculation is illustrative.
## REL-WT-001 — In write-through caching, what is the order of a write, and what does a successful write guarantee?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#pattern-and-write-path)

Expected points:

- The cache layer writes to the database synchronously, then stores the value in the cache, then acknowledges the client.
- After a successful write the cache and the database hold the same value, so reads are fresh without invalidation.
- If the database write fails, the cache must not keep the new value.

## REL-WT-002 — What is the main cost of write-through caching, and when is it a good fit?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#trade-off-and-fit)

Expected points:

- Write latency is cache time plus database time, and written-but-never-read data still uses cache space.
- It suits read-heavy data that is read soon after it is written (write once, read many).
- It fits poorly where data is write-heavy and rarely read.

## REL-WT-003 — Which assumptions must hold for a write-through cache to match the database?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#consistency-assumptions)

Expected points:

- All writers go through the cache layer; a direct database write leaves the cache stale.
- Writes to the same key are ordered.
- The two stores are not atomic, so a failed cache update after a committed database write leaves the old value cached.

## REL-WT-004 — Two threads update the same product concurrently under write-through. How can the database and cache end up with different prices?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#worked-example-concurrent-writers)

Expected points:

- The database and cache steps of the two writes can interleave: for example A writes the database, B writes the database and the cache, then A writes the cache.
- The database ends with B's value while the cache ends with A's older value.
- Readers see the stale value until it expires or is evicted.
- Mitigations: serialize writes per key, use versions, keep a TTL as a safety net, or delete the key instead of putting a value.

## REL-WT-005 — A nightly job updates prices with SQL directly against a write-through-cached database, and customers see old prices. What happened and what are better fixes than flushing the whole cache?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#trade-off-and-fit)

Expected points:

- The job bypassed the cache layer, breaking the assumption that all writers go through it.
- Flushing everything works but removes correct entries and causes a burst of database misses.
- Better: write through the cache layer, or evict only the changed keys; keep a TTL as a safety net.

## REL-WT-006 — The database write succeeds but the cache update then fails under write-through. What is the state and what should the cache layer do?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#worked-example-concurrent-writers)

Expected points:

- The database has the new value and the cache still has the old one.
- Evict or invalidate the key and/or return an error so the caller retries, so readers do not keep the stale entry.
- Rolling back the already-committed database write is not the normal fix, and write-through gives no atomicity across the two stores.

## REL-WT-007 — A Spring `@Transactional` method updates the database through a repository and then writes the new value to Redis. Why can the cache still be written "too early", and how do you fix it?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#worked-example-cache-written-before-the-transaction-commits)

Expected points:

- The commit happens when the method returns, after the cache write, even though the repository call comes first in the code.
- If the commit fails, the database rolls back but the cache keeps an uncommitted value; readers can also see it before it is visible in the database.
- Fix: update the cache after the commit, for example with `TransactionSynchronization.afterCommit()` or `@TransactionalEventListener(phase = AFTER_COMMIT)`.

## REL-WT-008 — Compared with cache-aside invalidation, what does write-through actually change for the next read, and why is "double latency" an overstatement?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#cost)

Expected points:

- Write-through leaves the fresh value in the cache, so the next read hits; cache-aside leaves the key empty, so the next read misses and reloads.
- Both make a cache call on write (a put or an invalidation), and the cache round trip is usually small next to the database commit.
- Write-through still adds a synchronous cache step to every write.

## REL-WT-009 — 100,000 devices write a latest reading every second, but only about 2% are viewed. Would you use write-through, and what would you use instead?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#trade-off-and-fit)

Expected points:

- No: writes far outnumber reads, so write-through pays write latency and fills the cache with keys nobody reads (cache pollution).
- Use cache-aside with invalidation on write, or a short TTL.
- Reconsider write-through if the read share grows.

## REL-WT-010 — Another microservice writes directly to the shared database behind a write-through cache. What are two ways to stop it serving stale data?

Source: [Write-through caching](../../wiki/reliability/write-through-caching.md#trade-off-and-fit)

Expected points:

- Route that service's writes through the owning service or cache layer, so all writers go through the cache.
- Invalidate the key when the database changes, using a published change event or change data capture from the database log.
- Keep a TTL as a backstop.


## REL-CIR-001 — In cache-aside with update-then-delete, how can a reader put a stale value back into the cache after the writer's delete?

Source: [Cache invalidation races](../../wiki/reliability/cache-invalidation-races.md#the-race)

Expected points:

- The reader's miss path (read from the database, then write to the cache) is not atomic.
- The reader reads the old value, then pauses; the writer commits the new value and deletes the key, which is still empty.
- The reader's late `SET` writes the old value, so the invalidation is lost.

## REL-CIR-002 — After an invalidation race, how long does the stale value stay in the cache?

Source: [Cache invalidation races](../../wiki/reliability/cache-invalidation-races.md#how-long-the-stale-value-lives)

Expected points:

- Until the TTL expires, counted from the reader's late `SET`, not from the write.
- Or until the next write's delete clears it.
- With no TTL it can stay indefinitely, so the TTL is the safety net that caps the damage.

## REL-CIR-003 — Given an interleaved timeline of a cache-aside reader and a writer, what one question tells you whether the cache ends stale?

Source: [Cache invalidation races](../../wiki/reliability/cache-invalidation-races.md#reading-a-timeline)

Expected points:

- Which happened last: the reader's `SET` or the writer's `DEL`?
- If the `SET` came last, the cache holds the stale value.
- If the `DEL` came last, it removes the stale value and the next read loads the fresh one.

## REL-CIR-004 — A teammate proposes deleting the cache key before updating the database to avoid stale reads. Does it work?

Source: [Cache invalidation races](../../wiki/reliability/cache-invalidation-races.md#delete-first-does-not-fix-it)

Expected points:

- No: it widens the race window.
- Between the delete and the commit, any reader misses, reads the old value from the database, and caches it.
- A database failure after the delete is mostly harmless (one extra miss); the real problem is the larger window.

## REL-TTL-001 — What two things does a cache TTL trade against each other, and which should you decide first?

Source: [TTL selection](../../wiki/reliability/ttl-selection.md#choosing-a-ttl)

Expected points:

- Staleness (how out of date a cached value may be) against refresh load (reloads that expiry sends to the database).
- Decide the acceptable staleness first: it is a business limit and sets the maximum TTL.
- Then compute the refresh load and check that the database can absorb it.

## REL-TTL-002 — 2,000 hot keys are cached with a 60-second TTL. About how many reloads per second does expiry cause, and what happens at a 6-second TTL?

Source: [TTL selection](../../wiki/reliability/ttl-selection.md#estimating-refresh-load)

Expected points:

- About 33 per second on average (2,000 / 60), because each hot key misses about once per TTL regardless of traffic.
- At 6 seconds, about 333 per second: a TTL ten times shorter means ten times the load.
- The average hides bursts when keys were cached, and so expire, together.

## REL-TTL-003 — Your staleness budget requires a TTL whose refresh load exceeds the database's headroom. What does that tell you, and what are your options?

Source: [TTL selection](../../wiki/reliability/ttl-selection.md#choosing-a-ttl)

Expected points:

- A TTL alone cannot meet that staleness budget.
- Negotiate the budget with the product owner, or invalidate on write and use a longer TTL as a backstop, or do not cache that data.
- Do not simply lengthen the TTL to fit the database, because that silently changes a business decision.

## REL-TTL-004 — You delete the cache key on every write. Why can the TTL be longer, and what does that longer TTL now cost?

Source: [TTL selection](../../wiki/reliability/ttl-selection.md#the-ttl-as-a-backstop)

Expected points:

- Normal freshness comes from the invalidation, so the TTL no longer has to match the staleness budget, and refresh load drops.
- Invalidation can be missed: a reader race, a failed delete, or a writer that bypasses the code.
- Then only the TTL ends the staleness, so a longer TTL means a longer worst case; it becomes "how long we can tolerate a missed invalidation".

## REL-CL-001 — Why does a concurrency limit protect a slow, expensive endpoint better than a rate limit does?

Source: [Concurrency limits](../../wiki/reliability/concurrency-limits.md#what-a-concurrency-limit-counts)

Expected points:

- A rate limit caps how many requests start per unit of time; a concurrency limit caps how many are running at the same moment.
- By Little's Law, in-flight work ≈ arrival rate × latency, so under a fixed rate limit in-flight work grows when latency rises.
- Example: 10 requests per second at 4 seconds is about 40 in flight; at 20 seconds it is about 200, and the rate limiter does not stop it.
- Under a concurrency limit a slot frees only when a request finishes, fails, or times out, so new work enters only as fast as old work completes.

## REL-CL-002 — Each PDF render needs about 500 MB of heap and one CPU core; the pod has 4 GB of heap for renders and 3 cores, and a render takes 2 seconds. What limit do you choose, and what is the maximum throughput?

Source: [Concurrency limits](../../wiki/reliability/concurrency-limits.md#choosing-the-limit)

Expected points:

- Compute a limit per resource and take the smallest: heap allows about 8 (fewer with headroom), CPU allows 3.
- N = 3, because CPU is the binding constraint; more concurrent renders only time-share the cores and raise latency.
- Maximum throughput is about N divided by duration: 3 ÷ 2 s ≈ 1.5 renders per second.
- A limit set far below the binding constraint is also a failure mode, because it rejects work the pod could handle.

## REL-CL-003 — A controller acquires a semaphore permit, calls an expensive service, then calls `release()` without a `finally` block. What happens after a period of exceptions, and how do you fix it?

Source: [Concurrency limits](../../wiki/reliability/concurrency-limits.md#worked-example)

Expected points:

- Each exception skips `release()` and permanently leaks one permit.
- Once all permits leak, the endpoint rejects every request with 503 even after the dependency recovers, until the instance restarts.
- Release in `finally`, and only after a successful acquire.
- Bound the wait for a permit (for example with `tryAcquire` and a short timeout) and fail fast with 503 and `Retry-After` rather than waiting indefinitely.

## REL-CL-004 — Six pods each allow eight concurrent reports against a database budget of 24 connections, and the team wants to scale to twelve pods. What should change and what risk remains?

Source: [Concurrency limits](../../wiki/reliability/concurrency-limits.md#limits-are-per-instance)

Expected points:

- Limits are per instance: 6 × 8 = 48 already exceeds the 24-connection budget.
- With a shared resource, the per-pod limit is the shared budget divided by the pod count: 24 ÷ 12 = 2.
- Scaling out adds no report capacity; the cluster still runs about 24 reports at once.
- Small per-pod limits plus uneven load balancing can produce 503s on busy pods while others are idle, so watch the 503 rate.

## REL-WB-001 — In write-behind caching, what is the loss window for one write, and where does the only copy of the write live during it?

Source: [Write-behind caching](../../wiki/reliability/write-behind-caching.md#the-loss-window)

Expected points:

- The window runs from the acknowledgement to the caller until the database commit of that write.
- During it the cache is the system of record for the dirty entry, and the cache usually lives in volatile memory (an in-process map or Redis).
- After the commit, a crash costs only a cache miss, because the next read reloads the persisted value.

## REL-WB-002 — Name three ways write-behind can lose a write the caller was already told succeeded.

Source: [Write-behind caching](../../wiki/reliability/write-behind-caching.md#the-loss-window)

Expected points:

- The cache node crashes or restarts before the flush.
- A dirty entry is evicted under memory pressure.
- The flush fails and the flusher drops the batch.

## REL-WB-003 — Why is a failed database write worse in write-behind than in write-through?

Source: [Write-behind caching](../../wiki/reliability/write-behind-caching.md#the-loss-window)

Expected points:

- In write-through the caller waits for the commit, so a failure comes back as an error and the caller can retry.
- In write-behind the caller already received "OK", so it believes the write succeeded and will not retry.
- The error has nobody to go to unless the flusher retries, dead-letters, or alerts.

## REL-WB-004 — A flusher removes a key from the dirty set and then calls the database, which throws. What happens to the write, and how do you fix the flusher?

Source: [Write-behind caching](../../wiki/reliability/write-behind-caching.md#worked-example-a-flush-failure-that-loses-a-write)

Expected points:

- The key is no longer dirty, so no later flush retries it and the database keeps the old value permanently while the cache shows the new one.
- Clear the dirty mark only after the commit succeeds, and only if the cached value did not change during the flush.
- The fix covers flush failures but not a crash of the JVM or cache node, because the data is still only in RAM.

## REL-WB-005 — Gold balances are cached with write-behind (Redis without persistence, 10-second flush). Redis restarts 4 seconds after a purchase. What does the player see, and what would you change?

Source: [Write-behind caching](../../wiki/reliability/write-behind-caching.md#worked-example-a-restart-before-or-after-the-flush)

Expected points:

- The dirty balance is lost and the cache reloads the pre-purchase balance from Postgres, so the deduction disappears (possibly a free item).
- The system falls back to the last persisted state, not the last acknowledged one; a restart after a successful flush would only cost a cache miss.
- Currency needs a synchronous database commit; a durable cache such as Redis AOF only shrinks the window.
