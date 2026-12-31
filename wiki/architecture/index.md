# Architecture

Principles for structuring application code and its dependencies.

- [Dependency inversion](dependency-inversion.md) — a business service owning a port that infrastructure adapters implement, leaky ports, and the distinction from dependency injection. [Source](../../sources/notes/architecture/dependency-inversion-learning-session.md)

- [Dependency injection](dependency-injection.md) — constructor injection versus constructing collaborators inside a class, the distinction from inversion, injection styles, and over-long constructors. [Source](../../sources/notes/architecture/dependency-injection-learning-session.md)
- [Upstream and downstream dependencies](upstream-and-downstream-dependencies.md) — the caller is upstream and the callee downstream, per call; failure direction and caller-side protection; the opposite supply-chain convention; and how events flip the data direction. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md)

Sources: [Upstream and downstream dependencies — conversation](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md), [004. Dependency injection — learning session](../../sources/notes/architecture/dependency-injection-learning-session.md), [003. Dependency inversion — learning session](../../sources/notes/architecture/dependency-inversion-learning-session.md)
