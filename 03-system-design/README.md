# System design for Forward Deployed Engineers

A practical interview and architecture review guide for engineers who must turn customer workflows into secure, reliable, maintainable production systems. The emphasis is not merely on drawing scalable services, but on making defensible decisions inside real enterprise constraints.

This collection contains 100 practice questions, not a frequency ranking. Examples and targets are illustrative, not claims about production experience. Answers use a first-person interview voice; adapt them to your own experience.

## Attribution

Questions 1–90 and 93–100 are original practice material with unverified interview origins. Their `#AmazonRelevant` tag denotes broad editorial relevance to [Amazon's SDE III preparation guide](https://amazon.jobs/content/en-gb/how-we-hire/sde-iii-interview-prep), not evidence that Amazon asked them. Questions 91 and 92 retain the candidate-reported attributions supplied in the original material. Those reports do not independently establish interview provenance or an FDE role. Source links are retained from the supplied draft and have not been independently revalidated in this revision.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Requirements and architecture decisions |
| 11–20 | APIs and service boundaries |
| 21–30 | Storage and data modeling |
| 31–40 | Distributed correctness |
| 41–50 | Performance and cost |
| 51–60 | Messaging and pipelines |
| 61–70 | Reliability and operations |
| 71–80 | Enterprise security and integration |
| 81–90 | AI and customer deployment |
| 91–100 | End-to-end architecture exercises |

## Architecture interview playbook

1. Discover the actors, workflow, current pain, baseline and measurable business outcome.
2. Separate functional requirements, quality attributes, constraints and exclusions.
3. Estimate traffic, storage, concurrency, peak load and cost; label assumptions.
4. Establish authoritative data owners, invariants, API contracts and trust boundaries.
5. Draw the simplest viable architecture and trace a successful request.
6. Trace concurrency, timeout, duplicate delivery, dependency failure and recovery paths.
7. Compare alternatives and record the decision, consequences and migration triggers.
8. Define rollout, acceptance tests, operational ownership and handoff.

## Quick cheatsheet

| Decision | Default starting point | Reconsider when |
| --- | --- | --- |
| Application boundaries | Modular monolith | Independent ownership, isolation or scaling is required |
| Transactional data | Relational database | Access patterns or scale justify a specialized store |
| Integration | Supported API or event contract | Legacy constraints require approved file exchange or CDC |
| Background work | Durable queue and idempotent worker | Immediate completion is a business requirement |
| Search | Derived index | Source queries already meet latency and relevance needs |
| Tenant isolation | Explicit tenant context and enforced policies | Dedicated infrastructure is required by risk or workload |
| AI | Evaluated retrieval and bounded workflow | Evidence supports more autonomous execution |
| Deployment | Repeatable single-region deployment | Residency, latency or recovery objectives justify more regions |

### Capacity formulas

- Average RPS = requests per day / 86,400.
- Peak RPS = average RPS × justified peak multiplier.
- Raw storage = records per day × bytes per record × retention days.
- Payload bandwidth = RPS × average payload bytes.
- Average in-flight work = arrival rate × average time in system (Little's Law, under stable conditions).
- Cache hit ratio = hits / eligible lookups.
- Time-based error budget = window × (1 − availability target).

Example: 8.64 million requests/day = 100 average RPS. A hypothetical 10× peak is 1,000 RPS. At 20 KB per response, peak payload egress is 20 MB/s before overhead. A 99.9% time-based SLO permits 43.2 minutes of unavailability in a 30-day window. These estimates guide benchmarks; they do not establish actual capacity.

## Reference architecture

```mermaid
flowchart LR
    U[Customer users] --> G[Gateway / identity enforcement]
    G --> A[Application and domain services]
    A --> D[(Authoritative database)]
    A --> C[(Optional cache)]
    D --> O[Outbox publisher]
    O --> Q[Durable messaging]
    Q --> W[Integration workers]
    W --> E[Approved enterprise systems]
    W --> S[(Derived search or analytics store)]
    A --> T[Telemetry]
    W --> T
```

The diagram is illustrative. Add network boundaries, deployment zones and authorization enforcement points for the actual customer. Do not introduce every component by default.

## Questions and answers

## Requirements, estimation and architecture decisions

### 1. How do you approach a system-design interview?

**Answer**

**Architecture approach:** I start with the business workflow and acceptance criteria, then estimate the workload, establish data ownership and sketch the simplest viable design. I trace success and failure paths before optimizing. For an FDE engagement I also confirm customer identity, network, integration and support constraints.

**Tradeoffs and validation:** A design is incomplete until I can explain who operates it and what evidence would justify changing it.

**Tags:** #DesignApproach #CompanyUnverified #AmazonRelevant

### 2. What functional requirements should you clarify first?

**Answer**

**Architecture approach:** I identify actors, inputs, outputs, lifecycle transitions and business rules. For an order workflow I distinguish reservation, payment, cancellation and fulfillment rather than treating them as one action.

**Tradeoffs and validation:** Agree on a first-release scope and test duplicate submissions, missing inputs and rejected approvals.

**Tags:** #FunctionalRequirements #CompanyUnverified #AmazonRelevant

### 3. How do you define nonfunctional requirements?

**Answer**

**Architecture approach:** I convert fast, secure and reliable into measurable quality attributes: p95 latency, throughput, availability, durability, recovery and access policy. I distinguish mandatory requirements from preferences.

**Tradeoffs and validation:** A nightly reconciliation job and an interactive lookup need different targets; document the measurement population and window.

**Tags:** #QualityAttributes #CompanyUnverified #AmazonRelevant

### 4. How do you estimate capacity?

**Answer**

**Architecture approach:** I estimate active users, actions, payloads, peak patterns, retention and fan-out. I include internal retries, indexes, replicas and growth separately from public request volume.

**Tradeoffs and validation:** Use sensitivity analysis and representative load tests rather than treating arithmetic as a server benchmark.

**Tags:** #CapacityEstimation #CompanyUnverified #AmazonRelevant

### 5. Why do averages hide important design problems?

**Answer**

**Architecture approach:** Averages hide bursts, expensive tenants and slow dependencies. I inspect distributions, p95/p99, queueing and end-to-end critical paths.

**Tradeoffs and validation:** Do not add independent percentile measurements mechanically; trace correlated slow requests.

**Tags:** #TailLatency #CompanyUnverified #AmazonRelevant

### 6. When should you choose a monolith instead of microservices?

**Answer**

**Architecture approach:** I favor a modular monolith when one team owns evolving requirements. I extract services when independent deployment, scaling, ownership or fault isolation has measurable value.

**Tradeoffs and validation:** Keep domain interfaces clear and account for network failures, distributed consistency and operational overhead before splitting.

**Tags:** #ServiceArchitecture #CompanyUnverified #AmazonRelevant

### 7. How do you decide whether to build or buy?

**Answer**

**Architecture approach:** I compare capability, integration effort, security, quotas, residency, reliability, support skills and total ownership cost. Managed services reduce some operational work but introduce dependencies.

**Tradeoffs and validation:** Test the hardest constraint first and document an exit strategy, especially for restricted customer environments.

**Tags:** #BuildVsBuy #CompanyUnverified #AmazonRelevant

### 8. What makes an architecture diagram useful?

**Answer**

**Architecture approach:** I show responsibilities, synchronous and asynchronous flows, authoritative stores, trust boundaries and deployment ownership. I trace a concrete request rather than presenting disconnected boxes.

**Tradeoffs and validation:** Use context, container and deployment views where necessary; keep each diagram focused on a decision.

**Tags:** #ArchitectureCommunication #CompanyUnverified #AmazonRelevant

### 9. How do you design for growth without overengineering?

**Answer**

**Architecture approach:** I size for the known workload with measured headroom and preserve inexpensive migration options. A well-indexed database may be sufficient before replicas or sharding.

**Tradeoffs and validation:** Define triggers such as sustained saturation or SLO breaches and a migration path for each anticipated bottleneck.

**Tags:** #EvolutionaryDesign #CompanyUnverified #AmazonRelevant

### 10. How do you compare two valid architectures?

**Answer**

**Architecture approach:** I compare both against the same correctness, latency, cost, security and maintainability criteria. I recommend one, identify its disadvantages and state what would reverse the decision.

**Tradeoffs and validation:** Record the outcome in an architecture decision record (ADR), including rejected alternatives and assumptions.

**Tags:** #ArchitectureTradeoffs #CompanyUnverified #AmazonRelevant

## APIs, networking and service boundaries

### 11. How do you design a clear API contract?

**Answer**

**Architecture approach:** I specify schemas, identity, authorization, validation, error semantics, pagination and compatibility. Long-running work returns a durable job identifier and explicit status.

**Tradeoffs and validation:** Define cancellation, idempotency and uncertain outcomes; accepted does not mean completed.

**Tags:** #APIDesign #CompanyUnverified #AmazonRelevant

### 12. When would you use REST, RPC or GraphQL?

**Answer**

**Architecture approach:** REST fits resource-oriented HTTP interfaces, RPC fits explicit typed operations, and GraphQL supports flexible client views. I select based on consumers, tooling and access patterns.

**Tradeoffs and validation:** GraphQL needs field-level authorization and query-cost controls; RPC and REST also require compatibility and observability.

**Tags:** #APIStyles #CompanyUnverified #AmazonRelevant

### 13. How should pagination work for a large collection?

**Answer**

**Architecture approach:** I use deterministic ordering with a unique tie-breaker. Offset is simple; indexed cursor pagination avoids deep offsets and reduces shifting-page problems.

**Tradeoffs and validation:** Specify whether results represent a live collection or snapshot. A cursor alone does not guarantee snapshot consistency.

**Tags:** #Pagination #CompanyUnverified #AmazonRelevant

### 14. What distinguishes a load balancer from an API gateway?

**Answer**

**Architecture approach:** A load balancer distributes traffic; a gateway commonly applies API routing, identity and quota policies. Products may overlap.

**Tradeoffs and validation:** Business authorization remains at trusted service boundaries. Test gateway failure and configuration rollout.

**Tags:** #TrafficManagement #CompanyUnverified #AmazonRelevant

### 15. When would you use polling, SSE or WebSockets?

**Answer**

**Architecture approach:** Polling fits modest freshness needs, SSE fits server-to-client updates, and WebSockets fit frequent bidirectional interactions.

**Tradeoffs and validation:** Plan connection limits, proxy behavior, reauthentication, reconnect cursors and durable history where required.

**Tags:** #RealtimeCommunication #CompanyUnverified #AmazonRelevant

### 16. How do DNS, TLS and connection setup affect performance?

**Answer**

**Architecture approach:** I measure resolution, connection establishment, TLS, transit and application processing separately. Connection reuse and geographic placement can reduce overhead.

**Tradeoffs and validation:** Validate customer proxies, certificate renewal and trust stores without disabling certificate verification.

**Tags:** #NetworkLatency #CompanyUnverified #AmazonRelevant

### 17. How do you choose timeouts and propagate deadlines?

**Answer**

**Architecture approach:** I allocate downstream time from the end-to-end deadline, reserve response time and propagate cancellation where supported.

**Tradeoffs and validation:** A timeout does not prove no side effect occurred. Use status lookup or safe idempotent retries.

**Tags:** #Timeouts #CompanyUnverified #AmazonRelevant

### 18. How do you evolve an API safely?

**Answer**

**Architecture approach:** I favor compatible additive changes, contract tests and staged migration for breaking changes. I track old-client usage before retiring versions.

**Tradeoffs and validation:** Even a new enum value can break strict consumers; validate actual client behavior.

**Tags:** #APICompatibility #CompanyUnverified #AmazonRelevant

### 19. How do you design an idempotent create operation?

**Answer**

**Architecture approach:** I scope a key to caller and operation, bind it to a request fingerprint and atomically record the result with the local business change.

**Tradeoffs and validation:** Reject mismatched payloads, define key retention and reconcile external side effects that cannot share the transaction.

**Tags:** #IdempotentAPIs #CompanyUnverified #AmazonRelevant

### 20. How do you control expensive API traffic?

**Answer**

**Architecture approach:** I combine identity-aware quotas, weighted request cost, size limits and concurrency budgets. I reject invalid requests before expensive processing.

**Tradeoffs and validation:** Protect interactive traffic from exports and define fail-open or fail-closed behavior for each limiting dependency.

**Tags:** #AdmissionControl #CompanyUnverified #AmazonRelevant

## Databases and storage

### 21. How do you choose a database?

**Answer**

**Architecture approach:** I start with access patterns, invariants, relationships, growth and operational constraints. Relational storage is a strong default for transactional workflows; specialized stores address specific needs.

**Tradeoffs and validation:** Compare actual transaction, indexing, backup and migration capabilities rather than SQL versus NoSQL slogans.

**Tags:** #DatabaseSelection #CompanyUnverified #AmazonRelevant

### 22. How do you design a data model?

**Answer**

**Architecture approach:** I identify entities, stable identifiers, lifecycle states, relationships and authoritative owners. I map important reads and writes to constraints.

**Tradeoffs and validation:** Separate orders, reservations and payment attempts; test cancellation and uncertain payment outcomes.

**Tags:** #DataModeling #CompanyUnverified #AmazonRelevant

### 23. When should you normalize or denormalize?

**Answer**

**Architecture approach:** Normalization protects shared facts; denormalization optimizes specific read paths. I define the source of truth and update or repair strategy for copied data.

**Tradeoffs and validation:** Decide whether historical records should preserve original values or display current values.

**Tags:** #Normalization #CompanyUnverified #AmazonRelevant

### 24. How do indexes help and what do they cost?

**Answer**

**Architecture approach:** I design indexes from filters, joins, ordering and query plans. Composite order and selectivity matter; indexes consume storage and write capacity.

**Tradeoffs and validation:** Benchmark representative tenant-scoped queries and avoid indexing every field indiscriminately.

**Tags:** #Indexing #CompanyUnverified #AmazonRelevant

### 25. What does transaction isolation protect against?

**Answer**

**Architecture approach:** I identify the invariant and choose constraints, conditional writes, locks or an appropriate isolation level. Transactions alone do not make every read-modify-write safe.

**Tradeoffs and validation:** Serializable transactions can abort; implement bounded retries and verify database-specific semantics.

**Tags:** #TransactionIsolation #CompanyUnverified #AmazonRelevant

### 26. How do replication and sharding differ?

**Answer**

**Architecture approach:** Replication copies data for durability, availability or reads. Sharding divides data and workload; each shard can have replicas.

**Tradeoffs and validation:** Explain write authority, replica lag, routing, hot tenants and rebalancing.

**Tags:** #ReplicationAndSharding #CompanyUnverified #AmazonRelevant

### 27. How do you choose a partition key?

**Answer**

**Architecture approach:** I balance cardinality, distribution, locality and growth. I examine real tenant skew and avoid concentrating all current writes in one partition.

**Tradeoffs and validation:** Hashing improves distribution but can hurt range queries; plan routing and data movement before resharding.

**Tags:** #PartitionKeys #CompanyUnverified #AmazonRelevant

### 28. How do you store large files?

**Answer**

**Architecture approach:** I store binary content in object storage and ownership, checksums, versions and lifecycle state in a database. Scoped upload sessions avoid proxying large payloads unnecessarily.

**Tradeoffs and validation:** Verify completion before processing and reconcile orphaned objects or pending metadata.

**Tags:** #ObjectStorage #CompanyUnverified #AmazonRelevant

### 29. How do you keep a search index from becoming authoritative?

**Answer**

**Architecture approach:** I maintain canonical records separately and update a derived index using versioned changes. I monitor lag, rejected records and rebuild capability.

**Tradeoffs and validation:** Enforce sufficiently current permissions and deletions at serving time; stale index entries must not expose restricted data.

**Tags:** #SearchArchitecture #CompanyUnverified #AmazonRelevant

### 30. How do you migrate a database schema safely?

**Answer**

**Architecture approach:** I use expand-and-contract: add compatible fields, deploy tolerant code, backfill, verify, switch and retire old fields.

**Tradeoffs and validation:** Measure locks and replication lag; rollback of code may not reverse transformed or deleted data.

**Tags:** #SchemaMigration #CompanyUnverified #AmazonRelevant

## Distributed systems and correctness

### 31. What does CAP mean in practice?

**Answer**

**Architecture approach:** During a network partition, a distributed read/write system cannot guarantee both linearizable consistency and availability for every request. I decide behavior per operation.

**Tradeoffs and validation:** A catalog can tolerate stale reads; scarce inventory may reject writes without authoritative coordination. CAP availability is not an uptime percentage.

**Tags:** #CAPTheorem #CompanyUnverified #AmazonRelevant

### 32. How do strong and eventual consistency differ?

**Answer**

**Architecture approach:** I specify the actual guarantee. Linearizability respects real-time operation ordering; eventual consistency permits temporary divergence with convergence under its assumptions.

**Tradeoffs and validation:** Eventual consistency does not imply bounded staleness. Permission revocation and financial invariants need explicit guarantees.

**Tags:** #ConsistencyModels #CompanyUnverified #AmazonRelevant

### 33. When do you need consensus?

**Answer**

**Architecture approach:** I use established consensus-backed systems when nodes must agree on authoritative state despite specified failures. Quorum loss can prevent progress.

**Tradeoffs and validation:** Consensus does not automatically make external actions atomic; avoid adding coordination where no invariant requires it.

**Tags:** #Consensus #CompanyUnverified #AmazonRelevant

### 34. How do you prevent split-brain?

**Answer**

**Architecture approach:** I constrain leadership through a coordination mechanism and enforce authority at the receiving resource using fencing tokens or equivalent checks.

**Tradeoffs and validation:** A paused former leader can resume after its lease expires; election alone cannot stop stale writes.

**Tags:** #LeaderElection #CompanyUnverified #AmazonRelevant

### 35. What does exactly-once processing mean?

**Answer**

**Architecture approach:** I identify the exact effect and transaction boundary. Broker-level exactly-once guarantees do not automatically cover external payments or emails.

**Tradeoffs and validation:** At-least-once delivery with durable idempotency and reconciliation is often the practical end-to-end design.

**Tags:** #DeliverySemantics #CompanyUnverified #AmazonRelevant

### 36. How do you coordinate cross-service workflows?

**Answer**

**Architecture approach:** I model steps, authoritative state and irreversible actions. A saga can use durable orchestration or event coordination with retries and compensations.

**Tradeoffs and validation:** Compensation is a new business action, not a perfect rollback; provide manual resolution for irrecoverable states.

**Tags:** #DistributedWorkflows #CompanyUnverified #AmazonRelevant

### 37. How does a transactional outbox work?

**Answer**

**Architecture approach:** I commit the domain change and outbox event in one local transaction, then publish committed events asynchronously.

**Tradeoffs and validation:** A publisher crash after sending can cause duplicates; consumers need idempotency, ordering policy and backlog monitoring.

**Tags:** #TransactionalOutbox #CompanyUnverified #AmazonRelevant

### 38. How do you handle concurrent updates?

**Answer**

**Architecture approach:** I choose locking, optimistic version checks, domain merging or explicit conflict resolution according to the invariant.

**Tradeoffs and validation:** An approval transition can require an expected version and state; last-write-wins may silently discard meaningful edits.

**Tags:** #ConcurrencyControl #CompanyUnverified #AmazonRelevant

### 39. What challenges do distributed clocks create?

**Answer**

**Architecture approach:** Wall clocks can drift or jump. I use monotonic clocks for local durations and explicit versions or sequence numbers for ordering.

**Tradeoffs and validation:** Late events require a defined processing policy; timestamps alone do not establish global business order.

**Tags:** #TimeAndOrdering #CompanyUnverified #AmazonRelevant

### 40. How do you prevent overselling?

**Answer**

**Architecture approach:** I enforce stock at the authoritative write boundary with an atomic conditional decrement or equivalent transaction. Reservations and purchases have distinct states.

**Tradeoffs and validation:** Test simultaneous requests, expiration races, uncertain payments and retries after lost responses.

**Tags:** #InventoryCorrectness #CompanyUnverified #AmazonRelevant

## Caching, performance and cost

### 41. When should you add a cache?

**Answer**

**Architecture approach:** I add caching when repeated expensive work and measured reuse justify it. I define key, freshness, capacity and miss behavior.

**Tradeoffs and validation:** Protect the source during cold starts and cache outages; a cache is not automatically authoritative.

**Tags:** #Caching #CompanyUnverified #AmazonRelevant

### 42. How do cache-aside, write-through and write-behind differ?

**Answer**

**Architecture approach:** Cache-aside loads on misses; write-through updates durable storage through the cache layer; write-behind persists asynchronously after acknowledgement.

**Tradeoffs and validation:** Verify implementation-specific durability, ordering and partial failure semantics before choosing a pattern.

**Tags:** #CachePatterns #CompanyUnverified #AmazonRelevant

### 43. How do you invalidate cached data?

**Answer**

**Architecture approach:** I choose TTLs, versioned keys or event-driven invalidation according to acceptable staleness. I account for delayed refresh and concurrent writers.

**Tradeoffs and validation:** An in-flight reader can repopulate stale content; use version checks and current authorization where necessary.

**Tags:** #CacheInvalidation #CompanyUnverified #AmazonRelevant

### 44. How do you prevent cache stampedes?

**Answer**

**Architecture approach:** I coalesce per-key refreshes, jitter expirations and bound backend concurrency. Stale-while-revalidate works only where stale values are acceptable.

**Tradeoffs and validation:** Define refresh-owner failure and never use stale authorization or inventory decisions as an unexamined fallback.

**Tags:** #CacheStampede #CompanyUnverified #AmazonRelevant

### 45. How do you handle hot keys?

**Answer**

**Architecture approach:** I identify whether skew affects reads, writes or coordination. Replicated caches, coalescing, tenant isolation or partition splitting address different bottlenecks.

**Tradeoffs and validation:** A globally ordered counter cannot be distributed freely without changing its semantics.

**Tags:** #HotKeys #CompanyUnverified #AmazonRelevant

### 46. What should a CDN cache?

**Answer**

**Architecture approach:** I separate versioned static assets, public dynamic responses and private data. I define cache keys, variation, TTL and origin protection.

**Tradeoffs and validation:** Incorrect shared caching of authenticated content can leak data; validate cache policy and revocation behavior.

**Tags:** #CDN #CompanyUnverified #AmazonRelevant

### 47. How do you investigate a slow endpoint?

**Answer**

**Architecture approach:** I trace network, queue, application, database and dependency time, compare slow and fast requests and inspect recent changes.

**Tradeoffs and validation:** Validate the fix at comparable load using tail latency and errors; adding replicas can worsen database contention.

**Tags:** #PerformanceDiagnosis #CompanyUnverified #AmazonRelevant

### 48. How do you design backpressure?

**Answer**

**Architecture approach:** I use bounded queues, concurrency controls and explicit admission decisions to protect downstream capacity.

**Tradeoffs and validation:** Define which work can wait, fail or degrade; monitor oldest job age as well as queue depth.

**Tags:** #Backpressure #CompanyUnverified #AmazonRelevant

### 49. How do you choose autoscaling signals?

**Answer**

**Architecture approach:** I scale on actual bottlenecks such as utilization, outstanding work or queue age. I account for startup delay, quotas and minimum capacity.

**Tradeoffs and validation:** More workers cannot solve a saturated shared database; retain admission controls and test scaling transitions.

**Tags:** #Autoscaling #CompanyUnverified #AmazonRelevant

### 50. How do you control infrastructure cost?

**Answer**

**Architecture approach:** I measure cost per successful business task and inspect compute, storage, egress, licenses and support labor.

**Tradeoffs and validation:** Optimize dominant costs against SLOs; cheaper infrastructure can increase operational or correction costs.

**Tags:** #CostEngineering #CompanyUnverified #AmazonRelevant

## Messaging and data pipelines

### 51. When should you use a queue?

**Answer**

**Architecture approach:** I queue work when delayed completion is acceptable, bursts need buffering or processing needs independent retries.

**Tradeoffs and validation:** Durably accept jobs, expose status and define cancellation; synchronous calls remain appropriate for immediate decisions.

**Tags:** #AsynchronousProcessing #CompanyUnverified #AmazonRelevant

### 52. How do work queues and publish-subscribe differ?

**Answer**

**Architecture approach:** A work queue distributes attempts among competing workers; pub-sub delivers to independent subscriptions. Retained logs may support replay.

**Tradeoffs and validation:** Verify broker-specific durability and ordering; isolate slow consumers and their recovery policies.

**Tags:** #MessagingPatterns #CompanyUnverified #AmazonRelevant

### 53. How do you make consumers safe under redelivery?

**Answer**

**Architecture approach:** I use stable event IDs and atomically record the local effect and deduplication state where possible. I acknowledge after durable completion.

**Tradeoffs and validation:** External effects need downstream idempotency or reconciliation; retention must cover the supported replay window.

**Tags:** #ConsumerIdempotency #CompanyUnverified #AmazonRelevant

### 54. How do you preserve event ordering while scaling?

**Answer**

**Architecture approach:** I determine whether order is global or per entity. Partition by entity and preserve order during consumer execution.

**Tradeoffs and validation:** Handle gaps, duplicates and late events; parallel execution can undo broker ordering guarantees.

**Tags:** #EventOrdering #CompanyUnverified #AmazonRelevant

### 55. How do you manage poison messages?

**Answer**

**Architecture approach:** I distinguish transient failures from permanent invalid input, bound retries and route exhausted work to an inspectable failure state.

**Tradeoffs and validation:** Define ownership, repair and controlled replay; skipping an event may invalidate later events for that entity.

**Tags:** #PoisonMessages #CompanyUnverified #AmazonRelevant

### 56. When do you choose batch versus streaming?

**Answer**

**Architecture approach:** I choose the simplest processing model that meets the business decision deadline. Streaming is justified by meaningful low-latency value.

**Tradeoffs and validation:** Both require validation and recovery; streaming also needs explicit event-time and late-data policies.

**Tags:** #BatchVsStreaming #CompanyUnverified #AmazonRelevant

### 57. How do you design customer database CDC?

**Answer**

**Architecture approach:** I confirm approved source access and coordinate an initial snapshot with a log position. I track changes, deletes, checkpoints and schema versions.

**Tradeoffs and validation:** Monitor lag against source-log retention and plan resnapshot; row changes are not necessarily domain events.

**Tags:** #ChangeDataCapture #CompanyUnverified #AmazonRelevant

### 58. How do you design replayable pipelines?

**Answer**

**Architecture approach:** I retain approved source events, stable IDs, lineage and transformation versions. I separate replayable derivations from irreversible actions.

**Tradeoffs and validation:** Rebuild into isolated destinations or use safe updates; respect deletion and current authorization during replay.

**Tags:** #Replay #CompanyUnverified #AmazonRelevant

### 59. How do you evolve event schemas?

**Answer**

**Architecture approach:** I establish compatibility rules and validate producer and consumer changes. I preserve semantic meaning and version breaking changes.

**Tradeoffs and validation:** Changing currency units without changing the contract can silently corrupt data; test old-event replay.

**Tags:** #EventSchemas #CompanyUnverified #AmazonRelevant

### 60. How do you detect silent data loss?

**Answer**

**Architecture approach:** I reconcile stable IDs, totals and domain invariants across defined windows, accounting for expected lag and transformations.

**Tradeoffs and validation:** Matching counts can hide missing and duplicated records; repair through an auditable process with verification.

**Tags:** #DataReconciliation #CompanyUnverified #AmazonRelevant

## Reliability, observability and deployment

### 61. How do SLIs, SLOs and SLAs differ?

**Answer**

**Architecture approach:** An SLI measures behavior, an SLO sets a target, and an SLA is an agreement that may specify consequences. I select indicators tied to user outcomes.

**Tradeoffs and validation:** Measure background completion separately from API acceptance and define eligible events and exclusions.

**Tags:** #ServiceObjectives #CompanyUnverified #AmazonRelevant

### 62. How do you avoid single points of failure?

**Answer**

**Architecture approach:** I trace request and recovery paths, distribute redundancy across independent failure domains and verify surviving capacity.

**Tradeoffs and validation:** Shared identity, DNS, credentials or databases can defeat redundant application instances; test failover.

**Tags:** #FailureDomains #CompanyUnverified #AmazonRelevant

### 63. How do circuit breakers, bulkheads and load shedding differ?

**Answer**

**Architecture approach:** Breakers limit calls to unhealthy dependencies, bulkheads isolate resources, and shedding rejects excess work.

**Tradeoffs and validation:** Coordinate thresholds with deadlines and retries; define user-visible degradation and recovery probes.

**Tags:** #ResiliencePatterns #CompanyUnverified #AmazonRelevant

### 64. How do you prevent retry storms?

**Answer**

**Architecture approach:** I retry suitable transient failures with bounded attempts, backoff, jitter and a total deadline. I avoid retry multiplication across layers.

**Tradeoffs and validation:** Respect overload signals and use retry budgets; verify operations are safe to repeat.

**Tags:** #RetryBudgets #CompanyUnverified #AmazonRelevant

### 65. What observability do you include from the start?

**Answer**

**Architecture approach:** I instrument traffic, errors, latency, saturation and business completion. Correlated traces and structured logs expose dependency and queue behavior.

**Tradeoffs and validation:** Protect sensitive data and control cardinality; alerts need actionable impact, an owner and runbook.

**Tags:** #Observability #CompanyUnverified #AmazonRelevant

### 66. How do you design disaster recovery?

**Answer**

**Architecture approach:** I agree on RTO and RPO per critical workflow, then design backups, replication, key recovery and infrastructure restoration.

**Tradeoffs and validation:** Test actual restore time and business correctness; replicas can propagate corruption and deletion.

**Tags:** #DisasterRecovery #CompanyUnverified #AmazonRelevant

### 67. How do you roll out changes safely?

**Answer**

**Architecture approach:** I automate compatible deployments, use canaries or staged activation and compare health against stop criteria.

**Tradeoffs and validation:** Plan roll-forward and rollback, including mixed versions, schema changes and irreversible side effects.

**Tags:** #SafeDeployment #CompanyUnverified #AmazonRelevant

### 68. When does multi-region architecture make sense?

**Answer**

**Architecture approach:** I use multiple regions for justified residency, latency, isolation or recovery needs. I specify write ownership, routing and replication.

**Tradeoffs and validation:** Test failover and failback, surviving capacity and conflicts; multi-region does not guarantee zero downtime or loss.

**Tags:** #MultiRegion #CompanyUnverified #AmazonRelevant

### 69. How do you load-test an architecture?

**Answer**

**Architecture approach:** I reproduce request mix, data size, tenant skew and bursts. I test steady, spike, soak, cold-cache and selected failure scenarios.

**Tradeoffs and validation:** Measure latency, errors, saturation and recovery; ensure the load generator is not the limiting resource.

**Tags:** #LoadTesting #CompanyUnverified #AmazonRelevant

### 70. What makes a system operationally maintainable?

**Answer**

**Architecture approach:** I establish ownership, repeatable deployment, diagnostics, dependency inventory, access controls and recovery runbooks.

**Tradeoffs and validation:** Ask the receiving team to perform a routine operation and simulated incident before accepting handoff.

**Tags:** #Operability #CompanyUnverified #AmazonRelevant

## Enterprise architecture and security

### 71. How do you design a multi-tenant application?

**Answer**

**Architecture approach:** I define tenant identity, data boundaries, workload variation and isolation requirements. Shared, dedicated and hybrid deployments have different costs and risks.

**Tradeoffs and validation:** Enforce tenant context in queries, jobs, caches, files and indexes; test cross-tenant denial and fairness.

**Tags:** #MultiTenancy #CompanyUnverified #AmazonRelevant

### 72. How do authentication and authorization differ?

**Answer**

**Architecture approach:** Authentication establishes identity; authorization evaluates action, resource and tenant permissions. I enforce deny-by-default policies at trusted boundaries.

**Tradeoffs and validation:** A valid token does not authorize every record. Test background jobs, administrative paths and revocation.

**Tags:** #IdentityAndAccess #CompanyUnverified #AmazonRelevant

### 73. How do you integrate enterprise SSO and provisioning?

**Answer**

**Architecture approach:** I establish the identity provider, OIDC or SAML federation, stable subject mapping and provisioning lifecycle, potentially using SCIM.

**Tradeoffs and validation:** Validate protocol-specific issuer, audience, signatures and replay controls; define deprovisioning and session behavior.

**Tags:** #EnterpriseIdentity #CompanyUnverified #AmazonRelevant

### 74. How do you manage secrets and encryption keys?

**Answer**

**Architecture approach:** I use approved secret stores, scoped workload identities, rotation, audit and environment separation. Credentials never belong in client bundles or logs.

**Tradeoffs and validation:** Test renewal, outage and recovery; encrypted backups are useless if recovery keys are unavailable.

**Tags:** #SecretsManagement #CompanyUnverified #AmazonRelevant

### 75. How do you design audit logging?

**Answer**

**Architecture approach:** I record actor, action, target, outcome, time and correlation context for required events. I protect integrity and restrict access.

**Tradeoffs and validation:** Minimize sensitive payloads and define whether critical actions must fail when durable audit recording is unavailable.

**Tags:** #AuditLogs #CompanyUnverified #AmazonRelevant

### 76. How do you design retention and deletion?

**Answer**

**Architecture approach:** I map data across primary stores, replicas, caches, indexes, logs, exports and backups. I distinguish logical deletion from physical cleanup.

**Tradeoffs and validation:** Track propagation and apply current deletion records after restore; confirm obligations with responsible specialists.

**Tags:** #DataLifecycle #CompanyUnverified #AmazonRelevant

### 77. How do you integrate legacy systems without modern APIs?

**Answer**

**Architecture approach:** I evaluate supported exports, views, file exchange or integration gateways with the system owner. An adapter isolates the legacy contract.

**Tradeoffs and validation:** Avoid unsupported direct writes; define freshness, validation, load limits and reconciliation.

**Tags:** #LegacyIntegration #CompanyUnverified #AmazonRelevant

### 78. How do you deploy into a restricted customer network?

**Answer**

**Architecture approach:** I verify ingress, egress, proxies, DNS, trust stores, identity and approved artifact channels from the actual environment.

**Tradeoffs and validation:** Inventory dependencies and support paths; redesign unavailable integrations instead of bypassing customer controls.

**Tags:** #RestrictedNetworks #CompanyUnverified #AmazonRelevant

### 79. How do you prevent noisy neighbors?

**Answer**

**Architecture approach:** I apply tenant-aware quotas, fair queues, concurrency budgets and resource isolation. I measure consumption by workload.

**Tradeoffs and validation:** Separate bulk exports from interactive capacity and address storage or database hotspots, not only HTTP traffic.

**Tags:** #NoisyNeighbor #CompanyUnverified #AmazonRelevant

### 80. How do you reconcile customer customization with a shared product?

**Answer**

**Architecture approach:** I separate reusable capabilities from local rules using configuration, stable extension interfaces and isolated adapters.

**Tradeoffs and validation:** Evaluate upgrade burden, ownership and test coverage; generalize only when shared needs are demonstrated.

**Tags:** #CustomerExtensions #CompanyUnverified #AmazonRelevant

## AI systems and FDE deployment

### 81. How do you design enterprise RAG?

**Answer**

**Architecture approach:** I separate ingestion from serving. Ingestion parses approved sources, tracks versions, chunks, permissions and provenance. Serving authenticates, retrieves authorized evidence, reranks when useful and generates grounded responses.

**Tradeoffs and validation:** Evaluate retrieval recall, answer support, abstention, latency and cost separately. Enforce revocation, deletion and prompt-injection boundaries.

**Tags:** #RAGArchitecture #CompanyUnverified #AmazonRelevant

### 82. How do you choose keyword, vector or hybrid retrieval?

**Answer**

**Architecture approach:** Keyword search handles exact identifiers; vectors capture semantic similarity; hybrid combines signals. I compare representative queries and evidence judgments.

**Tradeoffs and validation:** Measure recall at k, ranking quality, permission filtering and latency; exact codes and negation deserve dedicated tests.

**Tags:** #RetrievalDesign #CompanyUnverified #AmazonRelevant

### 83. How do you design an AI agent that updates customer systems?

**Answer**

**Architecture approach:** I use bounded workflow state and typed tools, potentially exposed through MCP. Trusted code validates arguments, permissions, policy and approval requirements before writes.

**Tradeoffs and validation:** MCP is an integration protocol, not an authorization boundary. Record action outcomes, reconcile uncertain writes and bound steps, time and cost.

**Tags:** #AgentArchitecture #CompanyUnverified #AmazonRelevant

### 84. How do you control inference latency and cost?

**Answer**

**Architecture approach:** I measure retrieval, tool calls, token use, time to first output and total completion. I reduce unnecessary context and select models using evaluated task quality.

**Tradeoffs and validation:** Streaming improves perceived responsiveness but may not reduce computation. Optimize cost per successful task, not tokens alone.

**Tags:** #InferencePerformance #CompanyUnverified #AmazonRelevant

### 85. What makes model fallback safe?

**Answer**

**Architecture approach:** I define trigger conditions and evaluate alternative models for quality, privacy, residency, latency and tool compatibility.

**Tradeoffs and validation:** Bound attempts and expose degradation; use explicit failure or human handoff when no approved alternative meets requirements.

**Tags:** #ModelFallback #CompanyUnverified #AmazonRelevant

### 86. How do you release and monitor variable AI outputs?

**Answer**

**Architecture approach:** I version prompts, models, retrieval, tools and evaluation datasets. I run offline regression checks and staged releases with quality and safety stop criteria.

**Tradeoffs and validation:** Monitor groundedness, task completion, corrections, latency and cost. Roll back the entire configuration, not just application code.

**Tags:** #AIOperations #CompanyUnverified #AmazonRelevant

### 87. How do you design for intermittent connectivity?

**Answer**

**Architecture approach:** I identify safe offline reads and actions, use durable local state and stable operation IDs, then synchronize through an authenticated protocol.

**Tradeoffs and validation:** Define conflicts, stale data, device loss and revocation limits. Scarce-resource decisions may require online authority.

**Tags:** #OfflineFirst #CompanyUnverified #AmazonRelevant

### 88. How do you design bidirectional CRM integration?

**Answer**

**Architecture approach:** I assign authority per entity or field, map stable IDs and use supported events or polling with checkpoints.

**Tradeoffs and validation:** Prevent update loops using provenance or versions; reconcile concurrent edits, deletes and partial failures under external quotas.

**Tags:** #CRMIntegration #CompanyUnverified #AmazonRelevant

### 89. How do you migrate a customer system with minimal downtime?

**Answer**

**Architecture approach:** I rehearse an initial copy and ongoing change capture, validate behavior and data, and define a cutover with explicit write authority.

**Tradeoffs and validation:** Dual writes are not inherently atomic. Recovery must account for new writes after cutover and avoid losing them during failback.

**Tags:** #SystemMigration #CompanyUnverified #AmazonRelevant

### 90. How do you turn an FDE pilot into production?

**Answer**

**Architecture approach:** I compare pilot conditions with production scale, identity, security, support, reliability and cost. I replace mocked integrations and manual credentials, then stage rollout.

**Tradeoffs and validation:** Agree on measurable acceptance criteria, operational handoff, support ownership and a rollback plan before declaring readiness.

**Tags:** #PilotToProduction #CompanyUnverified #AmazonRelevant

## End-to-end design exercises

### 91. Design a URL shortener.

**Answer**

**Attribution:** [Candidate report attributed to TeamApt](https://www.glassdoor.com/Interview/Design-a-url-shortener-The-interwiew-was-for-45-60-minutes-unless-one-has-previously-practiced-the-question-which-defeat-QTN_6528702.htm). Not independently verified.

**Architecture approach:** I clarify aliases, expiry, abuse, analytics and read/write ratio. POST creates a unique alias in an authoritative store; GET resolves it and redirects. Cache popular mappings and process analytics asynchronously.

**Tradeoffs and validation:** Enforce uniqueness, handle collisions and revocation, and measure redirect p99 and cache-miss load. Permanent redirects can complicate revocation.

**Tags:** #URLShortener #TeamApt #CandidateReported

### 92. Design a rate limiter allowing five requests per rolling 60-second window.

**Answer**

**Attribution:** [Candidate report attributed to Blackbird Labs](https://www.glassdoor.com/Interview/Design-a-rate-limiter-that-allows-5-requests-in-a-rolling-60-second-window-There-were-two-additional-requirements-that-wo-QTN_8991614.htm). Additional unspecified requirements are not invented.

**Architecture approach:** I define the identity key and exact window (t−60s, t]. In one atomic operation, remove timestamps at or before the lower boundary, count remaining accepted requests and append a unique entry only if fewer than five remain.

**Tradeoffs and validation:** Coordinate state per key, expire inactive keys and use a consistent enforcement clock. Token buckets have different semantics. Define store-outage behavior and test simultaneous requests and exact boundaries.

**Tags:** #RateLimiter #BlackbirdLabs #CandidateReported

### 93. Design a real-time chat system.

**Answer**

**Architecture approach:** I clarify group size, retention, attachments and delivery semantics. Authenticated connection gateways route to a message service that checks membership and durably appends messages with stable IDs and per-conversation ordering.

**Tradeoffs and validation:** Fan-out to connected clients; reconnect via cursors. Distinguish durable acceptance, delivery and read receipts. Test membership revocation, duplicates and offline recovery.

**Tags:** #ChatSystem #CompanyUnverified #AmazonRelevant

### 94. Design a personalized news feed.

**Answer**

**Architecture approach:** I store posts and relationships authoritatively and build a feed read model. Use fan-out on write for ordinary publishers and on read for unusually large audiences when justified.

**Tradeoffs and validation:** Use stable pagination and current visibility checks; monitor publish-to-feed lag, relevance and fan-out backlog. Ranking needs a bounded fallback.

**Tags:** #NewsFeed #CompanyUnverified #AmazonRelevant

### 95. Design a multi-channel notification service.

**Answer**

**Architecture approach:** I durably record an authorized intent and idempotency key, apply preferences and schedule channel jobs. Workers call providers within quotas and record attempts and callbacks.

**Tradeoffs and validation:** Distinguish accepted, provider-accepted and delivered. Recheck preferences, enforce expiry, authenticate webhooks and reconcile uncertain sends.

**Tags:** #Notifications #CompanyUnverified #AmazonRelevant

### 96. Design a distributed job scheduler.

**Answer**

**Architecture approach:** I store schedules and next eligible runs durably. Coordinated claims create execution jobs with stable occurrence IDs. Workers persist progress and completion.

**Tradeoffs and validation:** Use fencing or conditional state transitions and idempotent effects. Define DST, missed runs, overlap, cancellation and bounded catch-up after outages.

**Tags:** #JobScheduler #CompanyUnverified #AmazonRelevant

### 97. Design a limited-seat ticket booking system.

**Answer**

**Architecture approach:** I separate approximate browsing, authoritative holds, payment and confirmation. Atomic seat transitions prevent overlapping holds; expiration uses conditional updates.

**Tradeoffs and validation:** Reconcile uncertain payment outcomes and prevent expired holds from being confirmed after reassignment. Test concurrent claims, duplicate callbacks and crash recovery.

**Tags:** #BookingSystem #CompanyUnverified #AmazonRelevant

### 98. Design a large-file upload and processing service.

**Answer**

**Architecture approach:** I create authorized upload sessions with scoped object access, resumable parts and integrity verification. Durable jobs trigger isolated scanning, extraction and transformation.

**Tradeoffs and validation:** Track upload and processing states separately, limit untrusted processing resources, clean abandoned objects and make stage retries idempotent.

**Tags:** #FileProcessing #CompanyUnverified #AmazonRelevant

### 99. Design enterprise search across customer systems.

**Answer**

**Architecture approach:** I ingest approved content and permission metadata using isolated connectors, stable identifiers, checkpoints and versioned index updates. Query services enforce tenant and resource access and return provenance.

**Tradeoffs and validation:** Measure freshness and relevance; handle deletes, quota limits, connector outages and reindexing. Communicate partial results and enforce sufficiently current permissions.

**Tags:** #EnterpriseSearch #CompanyUnverified #AmazonRelevant

### 100. Design a near-real-time operational analytics dashboard.

**Answer**

**Architecture approach:** I define decision deadlines and metric semantics. Approved events or CDC flow through durable ingestion, validated transformations and a serving store separate from transactional load.

**Tradeoffs and validation:** Handle late events, duplicates, corrections and time zones. Reconcile against authoritative totals, show freshness and enforce tenant isolation. Prefer batch if it meets the deadline.

**Tags:** #AnalyticsDashboard #CompanyUnverified #AmazonRelevant

## Production design review

| Gate | Evidence required |
| --- | --- |
| Discovery | Workflow baseline, target outcome, stakeholder and acceptance criteria |
| Architecture | Context diagram, contracts, authoritative owners, invariants and ADRs |
| Security | Threat model, access matrix, tenant denial tests and approved data flows |
| Integration | Sandbox validation, quotas, error handling and reconciliation |
| Reliability | SLOs, load tests, failure exercises, measured restore and rollback |
| AI quality | Representative evaluation set, regression thresholds and safe tool-action tests |
| Delivery | Reproducible artifacts, environment configuration and staged rollout |
| Handoff | Named owners, runbooks, training, support boundaries and cost visibility |

### ADR template

```markdown
# ADR-001: Decision title
- Status: Proposed / Accepted / Superseded
- Context and customer constraint:
- Requirements and measurable targets:
- Alternatives considered:
- Decision and rationale:
- Negative consequences and residual risks:
- Validation evidence:
- Owner and review trigger:
```

### AI deployment reference flow

```mermaid
flowchart TD
    S[Approved sources] --> I[Connectors and parsing]
    I --> X[(Versioned index and provenance)]
    U[Authenticated user] --> P[Policy enforcement]
    P --> R[Authorized retrieval]
    X --> R
    R --> M[Model and bounded workflow]
    M --> V[Trusted tool validation]
    V --> H{Approval required?}
    H -->|Yes| A[Human approval]
    H -->|No| E[Authorized execution]
    A -->|Approved| E
    E --> D[Durable outcome and audit]
```

The model proposes actions; trusted application code enforces policy. Denied approvals terminate or return to a safe review state. Read-only responses do not require tool execution.

## Technical references

- [AWS Builders' Library: timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [PostgreSQL: transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Apache Kafka: design and delivery semantics](https://kafka.apache.org/41/design/design/)
- [Google SRE: service-level objectives](https://sre.google/sre-book/service-level-objectives/)
- [Azure Architecture Center: multitenant architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview)
- [OWASP: authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP: LLM prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)

## Practice plan

Study ten questions at a time. For each exercise, spend time on requirements, capacity, interfaces, a diagram, a success path, a concurrency or failure path, and operational tradeoffs. Explain why each component exists and what would justify removing or replacing it. Use the review gates above to assess your answer rather than memorizing a technology stack.

Continue with [customer discovery](../02-customer-discovery/README.md), [backend APIs](../08-backend-apis/README.md), [databases](../09-databases/README.md), [customer deployment](../17-customer-deployment/README.md), and [production troubleshooting](../18-production-troubleshooting/README.md).
