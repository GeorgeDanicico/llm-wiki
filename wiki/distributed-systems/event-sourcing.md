# Event Sourcing

## The idea in one line

Event sourcing stores **every state change as an event**, instead of overwriting the current state. A normal table tells you where a package *is*; an event-sourced system tells you *how it got there*. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-user)

## Core concepts

| Concept | Meaning |
| --- | --- |
| Event | An immutable fact about one business step, named in the past tense: `OrderPlaced`, `ItemAdded`, `OrderShipped`. It records domain intent, not a technical change such as "row updated, status=3". |
| Stream | The ordered events of one entity, usually one stream per entity (for example, per order). New events are only appended at the end. |
| Event store | Where streams live. It can be a relational table or a dedicated store. It must append to a stream, read a stream in order, and reject an append whose expected version is stale. |
| Rehydration | Rebuilding current state by loading an entity's stream and folding each event into the state, starting from empty. |
| Compensating event | A new event that reverses an earlier one (`OrderCancelled`, `ItemRemoved`). Past events are never edited or deleted. |
| Read model (projection) | A query-friendly view built by a component that subscribes to events. |
| Snapshot | A saved copy of the state at some version, so loading needs only the snapshot plus the later events. |

The user's notes introduced events, streams, append-only storage, the event store, replay, compensating events, read models, and snapshots; the assistant added one stream per entity, past-tense naming, the fold description, and the event store's minimum capabilities. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-user) [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-assistant)

Microsoft's guidance adds that events should capture business intent rather than only the resulting state, and that a message broker such as Kafka is not a substitute for an event store: it lacks per-stream reads and optimistic concurrency. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant-documentation-check-summarized)

Compensation in event sourcing follows the same "compensate, don't roll back" idea as the [SAGA pattern](saga-pattern.md).

## Read models and CQRS

The event store answers "give me order 42's history" well and "all orders shipped to Berlin last week" badly. Read models answer questions across many entities. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-assistant)

- They are **eventually consistent**: a background projector updates them after events are stored, so they can lag behind the latest changes. The user's notes already stated this. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-user)
- They are **disposable**: delete one and rebuild it by replaying all events.
- Separating the write side (events) from the read side (projections) is **CQRS**. It often accompanies event sourcing but is a separate pattern.

Projection handlers usually receive events at least once, so they must be idempotent, for example by tracking the last processed sequence number. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant-documentation-check-summarized) The same concern appears in [Kafka consumer progress and durability](kafka-consumer-progress-and-durability.md).

## Snapshots

Replaying thousands of events on every load is slow, so the system periodically saves a snapshot. Loading reads the latest snapshot and only the events after its version. A snapshot is a performance shortcut, not the source of truth: snapshots can be thrown away and regenerated from the stream. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-assistant) [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant-documentation-check-summarized)

## Optimistic concurrency

Optimistic concurrency assumes conflicts are **rare**, not absent. It takes no locks and **detects** a conflict at write time using the stream version. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-assistant)

```text
Command A reads order 42 at version 5
Command B reads order 42 at version 5
Command B appends OrderCancelled, expected version 5  -> accepted, stream is now version 6
Command A appends OrderCancelled, expected version 5  -> rejected, stream is at version 6
Command A reloads at version 6, re-checks its decision, and retries or gives up
```

Without the check, two concurrent commands could both append conflicting events, such as two cancellations or selling the last item twice. The check protects one stream only: conflicts that span several entities (for example, stock versus orders) must still be reconciled by the application. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant-documentation-check-summarized) The same version check, and the advice to retry the operation's intent rather than a stale value, is covered for database rows in [Optimistic locking](../data-access/optimistic-locking.md#retry-the-operations-intent).

**Correction recorded:** the user's notes described optimistic concurrency as assuming "there are no conflicts". The assistant's refinement is that it assumes conflicts are rare and detects them at save time. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-user) [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#1-assistant)

## When it is worth the cost

Microsoft's guidance calls event sourcing complex, with significant trade-offs, says migrating to or from it is costly, says adopting it constrains later design decisions in the parts of the system that use it, and says traditional data management is enough for most systems. It recommends adopting it selectively, for example for a payment ledger or order pipeline, with CRUD elsewhere. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant-documentation-check-summarized) This matches the user's concern that the pattern is hard to move away from once adopted. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#2-user)

**The test** (assistant heuristic): it pays off when the *history itself is a business requirement*, meaning someone such as a customer, auditor, court, or regulator will ask "how did we get here?" or "what was true on date X?". [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant)

### Strong fits

These examples come from the assistant's general knowledge and are unverified illustrations. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant)

| Domain | Why history matters |
| --- | --- |
| Money ledgers (accounts, wallets, loyalty points) | The balance is the sum of credits and debits; entries are reversed, never erased; disputes and audits need the trail. |
| Payments and order lifecycles | Placed, paid, partly refunded, charged back: support and finance need each step and its timing. |
| Inventory and stock movements | When the shelf count disagrees with the system, the movement history locates the discrepancy. |
| Insurance policies and claims | "As of" questions: what cover applied on the accident date, despite later backdated changes? |
| Shipment tracking | The history is the product: customers want every scan, not only the current location. |
| Trading, betting, and exchanges | Regulators can demand an exact replay of who did what and in which order. |
| Approval workflows (loans, compliance cases) | Who approved, on what information, and when, matters as much as the outcome. |

### Warning signs and cheaper alternatives

Usually not worth it: user profiles, product catalogs, content management, configuration, admin CRUD screens, prototypes, MVPs, and anywhere the business only asks "what is it now?". Microsoft's unsuitable list also includes systems needing strong consistency and real-time views, mostly static reference data, and teams without event-driven experience. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant) [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant-documentation-check-summarized)

When only an audit trail is needed, cheaper options give "who changed what, when" without making the event log the source of truth: an audit table written in the same transaction, database temporal (system-versioned) tables, or change data capture or a [transactional outbox](payment-processing-with-spring-and-kafka.md) to publish changes. [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant)

### Reducing lock-in

- Apply it to one bounded context, such as the ledger, and keep the rest CRUD.
- Design events around business intent so they stay meaningful for years.
- Plan event versioning from day one. Microsoft lists tolerant deserialization, version identifiers, upcasting (preferred, because stored events stay unchanged), and in-place migration (last resort, because it breaks immutability).
- Keep personal data out of events, or crypto-shred it with per-subject keys, so deletion requests can be honoured in an append-only store.

[Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant) [Source](../../sources/notes/distributed-systems/event-sourcing-conversation.md#3-assistant-documentation-check-summarized)

## Source status

The core definitions come from the user's own notes, refined by an AI assistant's general knowledge; the domain examples and the "history is a business requirement" test are the assistant's heuristics and are unverified. The adoption warnings, suitability lists, and considerations come from Microsoft's Azure Architecture Center page, fetched on 2026-12-13 and summarized in the source. The named products (EventStoreDB, Axon) were mentioned as examples and not checked. No conflicting wiki claims were found.

Source: [Event sourcing — conversation](../../sources/notes/distributed-systems/event-sourcing-conversation.md)
