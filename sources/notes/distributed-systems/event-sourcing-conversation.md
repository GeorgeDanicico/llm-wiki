# Capture metadata

- Title: Event sourcing — conversation
- Captured: 2026-12-13
- Source type: User–AI assistant conversation (user notes and questions, assistant feedback and examples, one documentation check)
- Origin: Claude Code conversation in this repository on 2026-12-13. The user wrote personal notes on event sourcing and asked for feedback, then asked for examples where the pattern is worth its cost before saving, citing a Microsoft warning that the pattern is hard to move away from.
- Provenance note: The user's messages are preserved verbatim, including typos. The assistant's replies are preserved verbatim; they were marked "Beyond the wiki" in the conversation because the wiki held no event-sourcing page, and they come from the assistant's general knowledge except where the Microsoft page is cited. The Microsoft page was fetched on 2026-12-13 (page metadata: last updated 2026-09-25); its content is summarized in section 3 rather than copied, apart from one short quotation.

---

## 1. User

> event sourcing helps you save every state change. What happened to the package?
>
> what it is?
> every change -> new record in the db
> each record is an event, and it shows a business step
> all events create a stream. All new events are appended at the end, called append only
>
> event store -> where the events are stored, it could be a db
>
> when creating objects, isntead of the palin get queries from sql dbs, we have to replay all the events for a specific order and build the objects based on the events.
>
> deleting something or undoing is done by adding a new event that reverts that action, and is called a compensating event. We can also create read models helping us to easily read the state of an order, but it might not be up to date with the latest changes anda backogrund worker usually does this. The read models also answers questions about more orders
>
> Event sourcing is a good fit when you care about the history.
>
> in order to avoid replaying tousands of events, we save a copy at the last parsed events, called a snapshot
>
> what is optimistic concurrency? - we assume that thre are no conflicts when saving the data, and only check the data at the moment of saving based on the version attribute.
>
> what do you think of these explanations?

## 1. Assistant

> Your notes are mostly right. A few points need tightening, and one idea is missing. The wiki has nothing on event sourcing, CQRS, snapshots or optimistic concurrency yet, so everything below is **Beyond the wiki**: it's my own feedback, not stored knowledge.
>
> **"Every change → new record; each record is an event showing a business step"** ✅ Events are **immutable facts named in the past tense**, like `OrderPlaced`, `ItemAdded` or `OrderShipped`. "Business step" is the important part: an event records what happened in the domain, not a technical change like "row updated, status=3".
>
> **"All events create a stream, append-only"** ✅ One detail is missing: there's usually **one stream per entity** (one per order, for example), not one big stream for everything. That's why you can replay "all events for a specific order" cheaply.
>
> **"Event store, could be a DB"** ✅ It can be a Postgres table, or a dedicated store like EventStoreDB or Axon. What it must do: append to a stream, read a stream in order, and reject an append when the version doesn't match.
>
> **"Instead of plain GET queries, replay events to build the object"** ✅ The usual phrasing: you **load the stream and fold each event into the state**, starting from empty. For example, `OrderPlaced` sets the items, then `OrderPaid` sets status to PAID.
>
> **"Undo = compensating event"** ✅ You never edit or delete past events. You append a new one, like `OrderCancelled` or `ItemRemoved`. The SAGA page uses the same "compensate, don't roll back" idea.
>
> **Read models** ⚠️ Right idea, but two concepts are mixed together:
>
> 1. **What they are:** views (also called **projections**) built by a component that subscribes to events and updates a query-friendly table.
> 2. **Why they exist:** the event store is good at "give me order 42's history" and bad at "all orders shipped to Berlin last week". Read models answer questions across many orders.
> 3. **The trade-off:** they're **eventually consistent**, so they lag a little behind the latest events.
> 4. **Missing:** read models are disposable. You can delete one and rebuild it by replaying all events. Separating the write side from the read side like this is called **CQRS**. It often goes with event sourcing, but it's a separate pattern.
>
> **"Good fit when you care about the history"** ✅ True, but only half the picture. More reasons: audit trails, answering "what was the state on date X?", debugging by replaying, and building new views later from old events. Costs: more complexity, eventual consistency, and changing the shape of events over time ("event versioning" or upcasting) is hard. Not for simple CRUD where nobody cares about the history.
>
> **Snapshots** ✅ You load the **latest snapshot plus only the events after it**. A snapshot is only a performance shortcut, not the source of truth. You can always throw snapshots away and rebuild them from the events.
>
> **Optimistic concurrency** ⚠️ It doesn't assume there are *no* conflicts. It assumes conflicts are **rare**, so it skips locks and **detects** a conflict at write time. You read order 42 at version 5 and append with "expected version = 5". If someone else appended in the meantime and the stream is now at version 6, the store **rejects** your write. You reload, check your decision again, and retry. Without it, two commands running at once could both append conflicting events, like two `OrderCancelled` events, or selling the last item twice.
>
> **Your opening hook:** "What happened to the package?" shows the key difference: a normal database tells you where the package *is*, while event sourcing tells you *how it got there*.

## 2. User

> yes but before saving can you give me more examples in which event sourcing would be really worth it? because it a pattern quite complex and once a team implmeneted it it is very hard to move away from it, as even microsoft on their website said this about this

## 3. Assistant (documentation check, summarized)

The assistant fetched Microsoft's Azure Architecture Center page on the event sourcing pattern (https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) and reported:

- An "Important" note calls event sourcing a complex pattern with significant trade-offs, says "It's costly to migrate to or from an event sourcing solution", says that adopting it constrains later design decisions in the parts of the system that use it, and says traditional data management is enough for most systems and most parts of a system.
- A tip says adoption need not be all-or-nothing: apply it selectively, for example to a payment ledger or order pipeline, and use CRUD elsewhere, for example for user profiles or configuration.
- Suitable when: intent or reason must be captured in the data; conflicting updates must be minimized; events must be recorded, replayed, rolled back, or kept as history and audit; the application already uses events naturally; data input should be decoupled from the work that acts on it; read-model formats must be able to change; and eventual consistency of read models is acceptable.
- Possibly unsuitable when: the system is plain CRUD with no need for audit, replay, or historical reconstruction; it is a prototype, MVP, or short-lived system; it needs strong consistency and real-time views; the data is mostly static reference data; or the team lacks event-driven experience.
- Considerations: events should capture business intent, not only resulting state; projections are eventually consistent; event schema changes are handled with tolerant deserialization, version identifiers, upcasting (preferred), or in-place migration (last resort); there is no SQL-style querying of the store; a message broker such as Kafka is not a substitute for an event store; snapshots speed up rehydration but the stream stays the source of truth; optimistic concurrency rejects stale appends, but conflicts spanning several entities must be reconciled by the application; handlers must be idempotent because delivery is usually at least once; append-only storage conflicts with right-to-be-forgotten rules, so personal data can be kept outside the store or crypto-shredded with per-subject keys.

## 3. Assistant

> **Beyond the wiki** (examples and heuristics from general knowledge; the Microsoft points are from the page above):
>
> **The test:** event sourcing pays off when the *history itself is a business requirement*, meaning someone (a customer, an auditor, a court, a regulator, another team) will ask "how did we get here?" or "what was true on date X?". If the history is only nice to have, a cheaper option usually gives you enough.
>
> **Strong fits:**
>
> 1. **Money ledgers (bank accounts, wallets, loyalty points).** A balance is just the sum of credits and debits. Accountants have kept append-only ledgers for centuries: you never erase an entry, you post a reversing one. Disputes and audits need the full trail.
> 2. **Payments and order lifecycles.** An order moves through placed, paid, partly refunded, charged back, re-shipped. Support and finance need to know exactly which step happened when, and why. Microsoft names the payment ledger and the order pipeline as good places to apply the pattern selectively.
> 3. **Inventory and stock movements.** `StockReceived`, `Reserved`, `Picked`, `Shipped`, `Adjusted`. When the count on the shelf doesn't match the system, the event history is how you find the leak.
> 4. **Insurance policies and claims.** The key question is "as of" a date: what cover did this customer have on the day of the accident, given that the policy was changed afterwards with a backdated effect?
> 5. **Shipment tracking (your package hook).** The history *is* the product: the customer wants every scan, not only the current location.
> 6. **Trading, betting and exchange systems.** Regulators can demand an exact replay of who did what and in which order. Replaying the same input events should give the same result.
> 7. **Workflows with approvals (loans, claims, compliance cases).** Who approved, on what information, and when, matters as much as the final decision.
>
> **Warning signs that it's *not* worth it:** user profiles, product catalogs, content management, configuration, admin CRUD screens, prototypes and MVPs, anything where the business only ever asks "what is it now?".
>
> **Cheaper ways to get history** when you only need an audit trail:
>
> - an audit or history table written in the same transaction;
> - database temporal tables (system-versioned tables);
> - change data capture or a transactional outbox to publish changes to other systems.
>
> These give you "who changed what, when" without making the event log your source of truth.
>
> **How to reduce the lock-in risk:** apply it to one bounded context, such as the ledger, and keep the rest CRUD; design events around business intent so they stay meaningful for years; plan event versioning (upcasting) from day one; and keep personal data out of events so you can honour deletion requests.
