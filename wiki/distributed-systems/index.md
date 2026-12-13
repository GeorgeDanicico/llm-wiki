# Distributed Systems

Knowledge about distributed coordination, data processing, stream-processing semantics, and safe external side effects.

- [Event time and processing time](event-time-and-processing-time.md) — why occurrence time and observation time can diverge.
- [Stream windows](stream-windows.md) — tumbling, hopping, sliding, and session windows.
- [Stream joins](stream-joins.md) — stream–stream correlation and stream–table enrichment.
- [Time-dependent stream joins](time-dependent-stream-joins.md) — out-of-order events and changing reference data.
- [Stream-processing fault tolerance](stream-processing-fault-tolerance.md) — why recovery differs between bounded batch input and continuous streams.
- [Kafka consumer progress and durability](kafka-consumer-progress-and-durability.md) — how committed offsets, rebalancing, acknowledgement modes, ISR policy, and idempotence combine into end-to-end behavior.
- [SAGA pattern for distributed workflows](saga-pattern.md) — local transactions, orchestration and choreography, durable compensation, idempotency, isolation limits, and operational recovery.
- [Event sourcing](event-sourcing.md) — events, streams, rehydration, compensating events, read models and CQRS, snapshots, optimistic concurrency, and when the pattern is worth its cost.
- [Payment idempotency and double-charge prevention](payment-idempotency-and-double-charge-prevention.md) — how order-scoped attempts, atomic claims, stable provider keys, and reconciliation make duplicate requests converge safely.
- [Payment processing with Spring and Kafka](payment-processing-with-spring-and-kafka.md) — idempotent acceptance, transactional outbox, external-provider ambiguity, consumer replay, and compensation.
- [System design fundamentals](system-design-fundamentals.md) — reliability and availability, CAP, stateless services, partitioning, replication, and consistency models.

Sources: [personal Chapter 11 book notes](../../sources/books/designing-data-intensive-applications.md), [Kafka consumers and durability article](../../sources/articles/kafka-consumers-and-durability.md), [SAGA pattern note](../../sources/notes/distributed-systems/saga-pattern.md), [event sourcing conversation](../../sources/notes/distributed-systems/event-sourcing-conversation.md), [system-design fundamentals note](../../sources/notes/distributed-systems/system-design-fundamentals.md), [payment-idempotency design summary](../../sources/designs/payment-idempotency-design-summary.md), and [Senior Java and Spring Boot interview notes](../../sources/notes/interview-preparation/java-spring-senior-interview-knowledge.md)
