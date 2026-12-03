# Capture metadata

- Title: 105. Time-to-live selection — learning session
- Captured: 2026-12-03
- Source type: User-supplied learning-session summary
- Origin: Local file `~/Documents/Projects/Learning/session-notes/2026-12-03-105-time-to-live-selection.md` (20-minute software-engineering learning session, area 06. Caching)
- Provenance note: Generated as a learning-session summary by an AI tutor. No external documentation was fetched during the session; the capacity figures, key counts, and TTL values are illustrative, and the delayed-second-delete mitigation was named from memory and is unverified.

---
# 105. Time-to-live selection

- **Date:** 2026-12-03
- **Subject:** Software engineering · **Topic:** 105 (area 06. Caching)
- **Source:** software-engineering-20-minute-topics.md

## Lesson boundary
Balance acceptable staleness against refresh load.

## Why it matters
The TTL is the safety net that decides how long stale data can stay in the cache (see 101 and 106), but a short TTL isn't free: every expiry sends a reload to the database. Choosing a TTL means choosing deliberately between "how wrong can users be?" and "how hard is the database hit?".

## Learning outcomes
- Estimate the database refresh load a given TTL produces.
- Choose a TTL by starting from how stale the data is allowed to be, not by guessing.

## Core idea
One TTL value turns two dials in opposite directions:

| | Short TTL (e.g. 10 s) | Long TTL (e.g. 1 h) |
|---|---|---|
| **Staleness**: worst case ≈ TTL | low | high |
| **Refresh load** on the DB | high | low |

- **Acceptable staleness**: how old a value may be before it harms the business. This is a product decision (a product description might tolerate an hour, a stock count at checkout zero).
- **Refresh load**: the reloads caused by expiry. A key read often enough misses **about once per TTL**, however much traffic it gets.

```
refresh load ≈ (number of hot keys) / TTL      (reloads per second)
```

Request volume is not in the formula: for hot keys, the TTL decides how often the database is hit. Caveat: a key read less than once per TTL misses on almost every read, so its load is its read rate, not 1/TTL.

## Worked example
Product page. The database has spare capacity for about **500 reloads/s**; each item has 20,000 hot keys.

| Item | 1. Acceptable staleness (product decides) | 2. TTL ≤ staleness | 3. Load = 20,000 / TTL | 4. Within 500/s? |
|---|---|---|---|---|
| Description | 1 hour | 3,600 s | ~6/s | ✅ |
| Price | 1 minute | 60 s | ~333/s | ✅ (tight) |
| "In stock" badge | 5 seconds | 5 s | 4,000/s | ❌ |

1. Start from staleness, not from a nice round number. Staleness is a business answer.
2. That sets the **maximum** TTL.
3. Compute the refresh load from the TTL.
4. If the load is too high, a TTL alone can't meet that staleness budget. The stock badge needs a different approach, such as invalidating on write or not caching it.

## Trade-off / common mistake
Mistake: treating the TTL as the **only** freshness mechanism.

With a delete on every write, normal freshness comes from the invalidation, so the TTL can be longer than the staleness budget and refresh load drops. But invalidation isn't guaranteed:
- a race (106) can put the old value back after the `DEL`;
- the `DEL` itself can fail (network error, crash after the commit);
- another writer can update the database without going through the code that deletes.

In each case only the TTL ends the staleness, so a longer TTL means a longer worst case. The TTL's role changes from "how often we refresh" to **"how long we can tolerate a missed invalidation"**. For prices, 10–15 minutes might be acceptable as a backstop where 24 hours probably wouldn't; that is a product decision, not a rule.

## Assessment
| # | Question | Your answer (summary) | Feedback |
|---|---|---|---|
| Check-in | 2,000 hot keys, TTL 60 s: reloads/s? And at TTL 6 s? | 2,000 reloads per minute; depends on when keys were cached; 6 s means far more load. | ✅ ~33/s average; 6 s gives ~333/s (10× shorter TTL, 10× load). ➕ Good point: keys cached together expire together and burst (topic 109, TTL jitter). |
| Pitfall | With delete-on-write for prices, keep TTL at 60 s or lengthen it? | Lengthen it: invalidation on every write refreshes it and prices change rarely. | ✅ Right. ➕ Missing the 106 risk: races, failed deletes, and bypassing writers mean invalidation can be missed, and then only the TTL ends the staleness. The TTL becomes a backstop for missed invalidations. |
| 1 | What does the TTL trade, and which do you decide first? | Staleness (the cached value no longer up to date) versus refresh load (pressure on the database). | ✅ Both right. ➕ Decide staleness first: it is a business limit that sets the maximum TTL; then check whether the load fits. |
| 2 | 50,000 hot profile keys, display name may be stale ≤ 5 min, DB headroom 100 reloads/s: TTL, load, fit? | TTL 5 min → ~167/s, does not fit. Push back to the product team on the budget; check how often names change; invalidate on update and cache ~1 hour; this would also avoid the race because one profile rarely has multiple concurrent updates. | ✅ Strong: arithmetic right; both fixes valid; 1 h gives ~14/s. ➕ The 106 race is a reader versus one writer, not two writers, and profiles are read constantly, so it can still happen (rarely). When it does, the stale name lasts up to 1 hour, past the 5-minute promise: accept that with the product team or add a mitigation such as a delayed second delete. |

## Key takeaways
1. A TTL trades staleness against refresh load. For hot keys, load ≈ hot keys / TTL per second, whatever the traffic.
2. Decide staleness first (a business limit), which gives the maximum TTL; then check whether the load fits. If it doesn't, the TTL alone can't meet the budget.
3. With invalidation on write, the TTL becomes a backstop that limits how long a missed invalidation (a race, a failed `DEL`, a bypassing writer) can last. That lets it be longer, but it is still the worst case.

## Next steps
- Suggested next topic: **109. TTL jitter**, the burst when keys cached together expire together.
- Something to try on your own: for one cache in a system you know, write down its staleness budget, hot-key count, and TTL, and compute its refresh load.
