# Customer discovery

A Forward Deployed Engineer (FDE) connects customer problems, business outcomes, software architecture, and production delivery. I approach discovery as a software architect: understand the workflow before selecting technology, establish measurable outcomes, expose constraints, and validate the smallest viable solution before committing to a target architecture.

This guide contains 150 practice questions and answers. They are original or reconstructed study prompts, not verified company interview questions. The company-specific attribution in the earlier draft could not be independently checked and is not reproduced as verified evidence. Examples are illustrative, not claims about projects I personally delivered.

## Contents

- [Quick cheatsheet](#quick-cheatsheet)
- [Study map](#study-map)

## Quick cheatsheet

| Area | What I establish |
| --- | --- |
| Business | Outcome, baseline, target, accountable owner |
| Workflow | Actors, triggers, steps, exceptions, handoffs |
| Architecture | Current state, boundaries, target state, trade-offs |
| Data | Ownership, quality, lineage, access, retention |
| Integration | Contracts, authentication, quotas, failure semantics |
| Security | Trust boundaries, least privilege, audit, tenant isolation |
| AI | Evaluation dataset, grounding, tool permissions, human approval |
| Operations | SLOs, telemetry, incident ownership, rollback |
| Delivery | Scope, dependencies, acceptance criteria, phased rollout |
| Adoption | Training, feedback, usage and realized value |

```mermaid
flowchart LR
    A[Discovery] --> B[Architecture hypothesis]
    B --> C[Prototype]
    C --> D[Validation]
    D --> E[Production rollout]
    E --> F[Measure and improve]
    D -->|Evidence changes assumptions| B
    F --> G[Operational handoff]
```

### Value calculations

| Metric | Calculation | Illustrative example |
| --- | --- | --- |
| Time saved | Volume × minutes saved / 60 | 1,200 cases × 5 / 60 = 100 hours/month |
| Gross capacity value | Hours saved × loaded hourly cost | 100 × $50 = $5,000/month |
| Net monthly benefit | Realized benefit − incremental operating cost | $5,000 − $2,000 = $3,000 |
| Simple payback | Upfront cost / net monthly benefit | $18,000 / $3,000 = 6 months |
| Error rate | Failed cases / eligible cases | 20 / 1,000 = 2% |

Capacity value is not automatically cash savings. Validate adoption, realization, seasonality and ongoing costs with the business owner.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Discovery foundations and preparation |
| 11–20 | Interviews and observation |
| 21–30 | Stakeholders and alignment |
| 31–40 | Workflow and problem framing |
| 41–50 | Evidence, metrics and value |
| 51–60 | Requirements and technical feasibility |
| 61–70 | Prioritization, scope and pilots |
| 71–80 | Experiments, AI and validation |
| 81–90 | Communication, adoption and handoff |
| 91–100 | Behavioral and customer scenarios |
| 101–110 | Enterprise architecture and modernization |
| 111–120 | Data architecture, APIs and integrations |
| 121–130 | Security, infrastructure and operations |
| 131–140 | AI, RAG, agents and MCP |
| 141–150 | Governance, delivery and advanced scenarios |
