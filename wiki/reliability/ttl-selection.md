# TTL Selection

## The trade-off

One TTL value turns two dials in opposite directions. A short TTL keeps the worst-case staleness low but sends more reloads to the database. A long TTL does the reverse. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#core-idea)

| | Short TTL (e.g. 10 s) | Long TTL (e.g. 1 h) |
| --- | --- | --- |
| Staleness (worst case ≈ TTL) | low | high |
| Refresh load on the database | high | low |

- **Acceptable staleness** is how old a value may be before it harms the business. It is a product decision: a product description might tolerate an hour, a stock count at checkout none.
- **Refresh load** is the reloads that expiry causes.

[Source](../../sources/notes/reliability/ttl-selection-learning-session.md#core-idea)

## Estimating refresh load

A key that is read often enough misses about once per TTL, however much traffic it gets. So for hot keys: [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#core-idea)

```
refresh load ≈ (number of hot keys) / TTL      (reloads per second)
```

Request volume is not in the formula. Traffic decides the hit rate, but for hot keys the TTL decides how often the database is hit. A key read less than once per TTL misses on almost every read, so its load is its read rate, not one reload per TTL. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#core-idea)

Example: 2,000 hot keys with a 60-second TTL give about 33 reloads per second on average. A 6-second TTL gives about 333 per second: a TTL ten times shorter means ten times the load. The figure is an average; keys cached at the same moment also expire together and arrive as a burst, which is the problem TTL jitter addresses (see [Cache stampedes](cache-stampedes.md#complementary-controls)). [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#assessment)

## Choosing a TTL

Decide staleness first, because it is a business limit, and it sets the maximum TTL. Then compute the refresh load and check whether the database can absorb it. Picking a TTL that keeps the database comfortable, and working backwards, quietly hands a business decision to whatever the infrastructure can take. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#assessment)

Worked example: a database with spare capacity for about 500 reloads per second, and 20,000 hot keys per item. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#worked-example)

| Item | Acceptable staleness | TTL | Load = 20,000 / TTL | Within 500/s? |
| --- | --- | --- | --- | --- |
| Description | 1 hour | 3,600 s | about 6/s | yes |
| Price | 1 minute | 60 s | about 333/s | yes (tight) |
| "In stock" badge | 5 seconds | 5 s | 4,000/s | no |

When the load does not fit, a TTL alone cannot meet that staleness budget. The stock badge needs a different approach, such as invalidating on write or not caching it. The capacities and counts are illustrative. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#worked-example)

This agrees with [Cache stampedes](cache-stampedes.md#failure-mode), which says to set TTLs from the data's freshness contract rather than lengthening them to hide a concurrency problem.

## The TTL as a backstop

A common mistake is to treat the TTL as the only freshness mechanism. With a delete on every write, normal freshness comes from the invalidation, so the TTL can be longer than the staleness budget and the refresh load drops. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#trade-off--common-mistake)

Invalidation is not guaranteed, though:

- a race can put the old value back after the delete (see [Cache invalidation races](cache-invalidation-races.md));
- the delete itself can fail, for example on a network error or a crash after the commit;
- another writer can update the database without going through the code that deletes.

In each case only the TTL ends the staleness, so a longer TTL means a longer worst case. The TTL's role changes from "how often we refresh" to "how long we can tolerate a missed invalidation". The session's illustration: 10 to 15 minutes might be an acceptable backstop for prices where 24 hours probably would not, and that is a product decision rather than a rule. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#trade-off--common-mistake)

## Applied scenario

A user-profile service has 50,000 hot keys, a five-minute staleness budget for display names, and about 100 reloads per second of database headroom. A five-minute TTL gives about 167 reloads per second, which does not fit. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#assessment)

The learner's response, judged valid in the session: first negotiate the staleness budget with the product team; check how often names actually change; then invalidate on update and use a long backstop TTL, such as one hour (about 14 reloads per second). [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#assessment)

The session's correction: the invalidation race is a reader against a single writer, not two writers, and profiles are read constantly, so a race can still happen, though rarely. When it does, the stale name lasts up to the one-hour backstop, past the five-minute promise. Either the product team accepts that, or a mitigation such as a delayed second delete is added; that mitigation was named, not taught, and is unverified. [Source](../../sources/notes/reliability/ttl-selection-learning-session.md#assessment)

## Source status and related knowledge

This page synthesizes one learning-session summary without independent external verification. All capacities, key counts, and TTL values are illustrative, not recommended defaults. No conflicting wiki claims were found. Related pages: [Cache-aside](cache-aside.md) (the read path and write-time TTL), [Cache invalidation races](cache-invalidation-races.md) (why invalidation can be missed) and [Cache stampedes](cache-stampedes.md) (synchronized expiry and TTL jitter).

Sources: [captured TTL selection learning session](../../sources/notes/reliability/ttl-selection-learning-session.md), library entry [105. Time-to-live selection — learning session](../library/notes/ttl-selection.md)
