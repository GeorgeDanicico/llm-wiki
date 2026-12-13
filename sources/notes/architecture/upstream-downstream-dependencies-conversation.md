# Capture metadata

- Title: Upstream and downstream dependencies — conversation
- Captured: 2026-12-03
- Source type: User–AI assistant conversation (user questions and claims, assistant explanations)
- Origin: Claude Code conversation in this repository on 2026-12-03. The user asked whether the wiki defines upstream and downstream dependencies, proposed definitions, raised a three-service counterexample, and disputed one answer; then asked to save "this simple notion" in the wiki.
- Provenance note: The user's messages are preserved verbatim, including typos. The assistant's replies are preserved verbatim except where noted; they were marked "Beyond the wiki" in the conversation because the wiki held no definition, and they come from the assistant's general knowledge. No external documentation was fetched. The first assistant reply's wiki-coverage paragraph is summarized rather than copied, because its file links do not resolve from this directory. The user did not confirm whether service Z calls service Y or consumes events from it.

---

## 1. User

> does the llm wiki specifies what is a downstream and upstream dependency?

## 1. Assistant (summarized wiki-coverage part)

The wiki used both terms but defined neither. "Downstream" appeared many times, almost always meaning a service or database the current service calls (cache stampedes, service resilience, timeouts, Kafka consumers). "Upstream" appeared once, as "upstream network or edge protection", meaning a layer in front of the service, closer to the client.

## 1. Assistant (verbatim "Beyond the wiki" part)

> **Beyond the wiki:** the usual convention is that requests flow from upstream to downstream.
> - **Downstream dependency:** something your service calls and depends on, such as a database, another API or a payment provider. If it's slow or down, your service suffers. Timeouts, retries, circuit breakers and bulkheads protect you from it.
> - **Upstream:** whatever calls you, or sits between the client and you, such as clients, gateways or edge proxies. Your slowness or failure spreads to them.
>
> One caveat: some teams and tools reverse these words, especially in data pipelines and build or package dependency graphs. That's why it helps to state the direction explicitly.

## 2. User

> lets say we have our service X. A downstream dependency Y its a dependency in which we depend on the implementation of Y, right? For example we need a call to check something thats not related to our service, maybe the authentication. An upstream dependency is a dependency which depends on our work. For example, In the X and Y example, from Y's perspective The dependency X is an upstream dependency because it depends on the implementation of Y's endpoint.Is this right?

## 2. Assistant

> **Beyond the wiki** (the wiki doesn't define these terms, so this comes from general knowledge): Yes, you have the direction right.
>
> - **From X's side:** X calls Y, for example an auth service, to finish its own work. Y is X's **downstream dependency**. If Y is slow or down, X suffers.
> - **From Y's side:** X calls Y, so X is **upstream** of Y. If Y fails or changes, X feels it.
>
> Two small corrections:
>
> 1. **"Upstream dependency" is a bit loose.** Y doesn't depend on X. X depends on Y. So for Y, X is better called an **upstream caller**, **client** or **consumer** (a "dependent"). Many people do say "upstream dependency," but it can make it sound like Y needs X, which isn't true.
>
> 2. **X depends on Y's contract, not its implementation.** X relies on Y's API, its behaviour, its availability and its latency. Y can rewrite its internals freely as long as the contract stays the same. That's why changing Y's endpoint breaks things for its upstream callers.
>
> A simple way to remember it: requests flow from upstream to downstream, like water. Failures and slowness flow the other way, from the downstream service back up to its callers. That's why timeouts, retries and circuit breakers sit on the caller's side, protecting X from Y.

## 3. User

> I understand your analogy, but I would say that there is a catch. Let's assume we have three dependencies, X, Y, Z and Y is in the middle, and the flow is from X to Z. Let's assume, for example, that X is an authentication service, and we have a microservices architecture, and the Y service is Let's say it is a client-facing service and the Z service is an internal service, it doesn't have client-facing endpoints. Well, Y basically will call X for the let's say authentication contract to validate the request and then Y will perform the check what it does and That's it. Well, basically, the request goes to Y and then Y goes to X for the validation and then z Z will depend on Y's contract for, I don't know, something. That analogy with the request flow from upstream to downstream now, in my opinion, no longer holds.

## 3. Assistant

> **Beyond the wiki:** The analogy still holds once you apply it to each call separately. The thing that breaks it is a different idea: assuming services sit in one fixed line, with the client-facing service at the top. Your scenario also has a second catch, which I explain below.
>
> **Apply it one call at a time.** "Upstream" and "downstream" describe one call, from caller to callee. They aren't fixed positions in the system. Here are your calls, written as caller → callee:
>
> ```
> Client ──► Y ──► X (auth)
> Z ──────► Y
> ```
>
> - **Y → X:** Y calls X to validate the request. Y is upstream and X is downstream. If X is slow, Y is slow.
> - **Z → Y:** Z calls Y's contract. Z is upstream and Y is downstream.
> - **Client → Y:** the client is upstream of Y.
>
> So Y is downstream of both the client and Z, and Y is upstream of X. On each call, the request goes from upstream to downstream, and failures travel back to the caller.
>
> **Two points from your scenario:**
>
> 1. **Client-facing or internal doesn't decide direction.** Z is internal and Y is client-facing, but Z is still upstream of Y because Z makes the call. Whether a service is exposed to the network tells you nothing about which way the calls go.
> 2. **Auth isn't the start of the flow.** You described the flow as "from X to Z," but every call goes *toward* X. Auth is a leaf: many services call it, and it calls almost nothing. That's why an auth outage hurts everyone: it is downstream of nearly everything.
>
> **The real catch: events can reverse the direction.** "Z depends on Y's contract" can mean two things:
>
> | How Z uses Y | Data flow | Z relative to Y |
> |---|---|---|
> | Z calls Y's endpoint (synchronous) | request goes from Z to Y | Z is **upstream** |
> | Y publishes events and Z consumes them (for example, Kafka) | data goes from Y to Z | Z is **downstream** |
>
> In both rows, Z depends on Y's contract. But in the event case, data moves from the producer to the consumer, so the dependent service ends up downstream. This is where "the dependent is upstream" stops being true. It's also why people in data pipelines use the terms the opposite way from people working with request/response calls.
>
> **A rule that always works:** state the direction explicitly, for example "Z calls Y" or "Z consumes Y's events." Then say who protects against whom: the dependent side needs timeouts, retries and fallbacks, whatever the arrows look like.

## 4. User

> This is completely wrong what you've got. Z is not upstream, Y is the upstream dependency of Z, because it depends on Y's contract.And from the Z perspective, Y is a downstream.

## 4. Assistant

> **Beyond the wiki:** I don't think we disagree on the facts. Your two sentences use two different conventions, and they contradict each other:
>
> 1. "From Z's perspective, Y is a downstream." This matches what I said. Z depends on Y, so Y is Z's **downstream dependency**.
> 2. "Y is the upstream dependency of Z." This says the opposite. Y can't be both upstream and downstream of Z in the same convention.
>
> When I wrote "Z is upstream," I meant Z is upstream *relative to Y*: Z is Y's caller. That's the same relationship as your sentence 1, seen from Y's side.
>
> Both conventions do exist:
>
> | Convention | Z depends on Y, so… | Typical use |
> |---|---|---|
> | **Service calls** (runtime) | Y is **downstream** of Z, and Z is **upstream** of Y | Microservices, resilience, "the downstream is timing out" |
> | **Supply chain** (source, packages, data) | Y is **upstream** of Z, and Z is **downstream** of Y | "Upstream library," "send the patch upstream," data pipelines |
>
> Your sentence 2 follows the supply-chain convention. Your sentence 1, and everything I wrote, follows the service-call convention. Neither is wrong on its own. The confusion comes from mixing them in one description.
>
> In a microservices discussion like your X, Y, Z example, the service-call convention is the usual one:
> - Z depends on Y, so Y is Z's downstream.
> - Y depends on X (auth), so X is Y's downstream.
> - Z and Y are upstream callers of the services they call.
>
> If I've misread your setup and Y actually calls Z, rather than Z calling Y, tell me and I'll redo it.

## 5. User

> alright, i want you to add this simple notion in a md file in the wiki. Also add a very detailed and sketched diagram, raise a pr
