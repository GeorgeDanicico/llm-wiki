# Upstream and Downstream Dependencies

## The notion in one line

In a service-to-service (runtime) setting, **the service you call is downstream of you, and whoever calls you is upstream of you.** If service Z depends on service Y, Y is Z's **downstream dependency**, and Z is an **upstream caller** (a client, consumer, or dependent) of Y. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#2-assistant) [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#4-assistant)

- Requests travel upstream → downstream.
- Slowness and failures travel back downstream → upstream, to the callers.
- So the caller (upstream side) is the one that needs protection: timeouts, retries, circuit breakers, bulkheads, and fallbacks. See [Service resilience and observability](../reliability/service-resilience-and-observability.md#timeouts-and-deadlines).

"Upstream" and "downstream" describe **one call between two services**, not a fixed position in the whole system. The same service can be downstream of one service and upstream of another. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#3-assistant)

The caller depends on the callee's **contract** (its API, behavior, availability, and latency), not on its implementation. The callee can rewrite its internals freely as long as the contract stays the same; changing the contract is what breaks its upstream callers. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#2-assistant)

## The X, Y, Z example

The worked example has three services: X is an authentication service, Y is a client-facing service, and Z is an internal service with no public endpoints. A client calls Y; Y calls X to validate the request; Z depends on Y's contract, taken here to mean that Z calls Y's API. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#3-user)

```text
   UPSTREAM                                                                     DOWNSTREAM
   (callers: they depend)                                         (callees: they are depended on)
   ════════════════════════════════════════════════════════════════════════════════════════▶
                               requests travel this way  ───▶
                        ◀───  slowness and failures travel back this way

   ┌─────────────────────────┐
   │  Client                 │
   │  browser / mobile app   │   (1) GET /orders
   │  (outside the system)   │ ─────────────────────┐
   └─────────────────────────┘                      │
                                                    ▼
                                    ┌───────────────────────────────┐                ┌───────────────────────────────┐
                                    │  Y  client-facing service     │ (2) POST       │  X  authentication service    │
                                    │                               │     /validate  │                               │
                                    │  exposes contract: /orders    │ ─────────────▶ │  exposes contract: /validate  │
                                    │  depends on: X's /validate    │                │  depends on: (almost nothing) │
                                    │                               │ ◀───────────── │  → a LEAF: downstream of      │
                                    │  downstream of: Client, Z     │ (3) 200 valid  │    nearly everything          │
                                    │  upstream of:   X             │     or 401     │                               │
                                    └───────────────────────────────┘                └───────────────────────────────┘
                                                    ▲
   ┌─────────────────────────┐                      │
   │  Z  internal service    │   (4) calls Y's API  │
   │  no public endpoints    │ ─────────────────────┘
   │  depends on: Y's        │
   │  contract               │
   └─────────────────────────┘

   Column 1 (Client, Z) ──calls──▶ Column 2 (Y) ──calls──▶ Column 3 (X)
   Being client-facing (Y) or internal (Z) does NOT decide the column. Who calls whom does.
```

Read every arrow as "caller ──▶ callee". Each arrow is one upstream → downstream relationship: [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#3-assistant)

| Call | Upstream (caller, depends) | Downstream (callee, depended on) | If the downstream is slow or down… |
| --- | --- | --- | --- |
| Client → Y | Client | Y | the client sees errors or waits |
| Z → Y | Z | Y | Z's work that needs Y stalls |
| Y → X | Y | X | Y cannot validate requests, so Client and Z feel it too |

Two points the example makes clear: [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#3-assistant)

- **Exposure does not set direction.** Z is internal and Y is client-facing, but Z is still upstream of Y because Z makes the call.
- **Authentication is not the start of the flow.** Every call goes *toward* X. An auth service is usually a leaf that many services call and that calls almost nothing, which is why an auth outage hurts everyone: it is downstream of nearly everything.

## Failures travel back to the caller

```text
   time ─────────────────────────────────────────────────────────────────────▶

   X  auth    ▓▓▓▓ slow (GC pause, overload, outage) ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
                 │
                 │ Y's threads wait on X
                 ▼
   Y          threads / connection pool fill up ──▶ Y becomes slow too
                 │                          │
                 │                          │
                 ▼                          ▼
   Client     requests time out          Z  its calls to Y time out

   Protection sits on the UPSTREAM side of each arrow:
     Y protects itself from X   : timeout on /validate, bounded retries, circuit breaker, bulkhead
     Z protects itself from Y   : timeout, retry budget, fallback or graceful degradation
     Client protects itself     : deadline, user-facing error
```

**Synthesis:** This is the same mechanism described on [Service resilience and observability](../reliability/service-resilience-and-observability.md): long waits on a downstream call retain the caller's threads and connections, and retries multiply downstream load. The upstream/downstream vocabulary just names which side of the call is which.

## Two conventions for the same words

The words are used in two opposite ways, and mixing them in one sentence produces contradictions such as "Y is the upstream dependency of Z" alongside "from Z's perspective, Y is downstream". [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#4-user) [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#4-assistant)

```text
   Z depends on Y

   SERVICE-CALL convention (runtime, microservices) — the one used on this page
   ┌─────┐   calls    ┌─────┐
   │  Z  │ ─────────▶ │  Y  │        Z = upstream (caller)     Y = downstream (callee)
   └─────┘            └─────┘        "our downstream is timing out"

   SUPPLY-CHAIN convention (source code, packages, data pipelines)
   ┌─────┐  flows to  ┌─────┐
   │  Y  │ ─────────▶ │  Z  │        Y = upstream (origin)     Z = downstream (receiver)
   └─────┘            └─────┘        "upstream library", "send the patch upstream"
```

| Convention | Z depends on Y, so… | Typical use |
| --- | --- | --- |
| Service calls (runtime) | Y is downstream of Z; Z is upstream of Y | Microservices, resilience, timeouts |
| Supply chain (source, packages, data) | Y is upstream of Z; Z is downstream of Y | Libraries, forks and patches, data pipelines |

Neither convention is wrong on its own; the confusion comes from switching between them. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#4-assistant)

**Disagreement preserved:** In the conversation, the user first stated "Y is the upstream dependency of Z" (supply-chain wording) and, in the same message, "from the Z perspective, Y is a downstream" (service-call wording). The assistant's reading is that both relationships are the same fact described in two conventions. The user's final request was to save the simple notion; this page uses the service-call convention as the default for microservices and records the other convention rather than discarding it. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#4-user)

## Events can flip the data direction

"Z depends on Y's contract" can mean a synchronous call or an event subscription, and the data direction differs. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#3-assistant)

```text
   (a) Synchronous call                     (b) Events (for example, Kafka)

   ┌─────┐  request   ┌─────┐               ┌─────┐  publish  ┌──────────┐  consume  ┌─────┐
   │  Z  │ ─────────▶ │  Y  │               │  Y  │ ────────▶ │  topic   │ ────────▶ │  Z  │
   └─────┘ ◀───────── └─────┘               └─────┘           └──────────┘           └─────┘
           response                          producer                                 consumer

   Z = upstream of Y (caller)                data flows Y ──▶ Z, so Z = downstream of Y
   Z depends on Y's API contract             Z still depends on Y's EVENT contract (schema)
```

| How Z uses Y | Data flow | Z relative to Y |
| --- | --- | --- |
| Z calls Y's endpoint (synchronous) | request goes from Z to Y | Z is upstream |
| Y publishes events and Z consumes them | data goes from Y to Z | Z is downstream |

In both rows Z depends on Y's contract, but in the event case the dependent service ends up downstream. A rule that always works: state the direction explicitly ("Z calls Y" or "Z consumes Y's events"), then say which side needs protection. The dependent side needs timeouts, retries, and fallbacks whatever the arrows look like. [Source](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md#3-assistant) Kafka consumer behavior is covered in [Kafka consumer progress and durability](../distributed-systems/kafka-consumer-progress-and-durability.md).

## Relation to dependency inversion

**Synthesis (agent inference, not stated in the source):** [Dependency inversion](dependency-inversion.md#the-inversion-the-business-side-owns-the-port) separates two directions inside one service: the source-code dependency can point from the infrastructure adapter toward the domain, while runtime calls still flow from the service to the database. Upstream/downstream in the service-call convention follows the **runtime call** direction, not the source-code import direction.

## Source status

This page synthesizes one conversation in which the definitions came from an AI assistant's general knowledge, marked "Beyond the wiki" at the time. No external documentation was fetched, so the conventions and their typical uses are unverified. The example assumes Z calls Y's API; the user did not confirm whether Z calls Y or consumes Y's events. Earlier wiki pages already use "downstream" in the service-call sense (for example [Cache stampedes](../reliability/cache-stampedes.md#protecting-a-downstream-during-cache-failure) and [Connection versus request timeouts](../reliability/connection-versus-request-timeouts.md)); no conflicting wiki claims were found.

Source: [Upstream and downstream dependencies — conversation](../../sources/notes/architecture/upstream-downstream-dependencies-conversation.md)
