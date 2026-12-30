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
