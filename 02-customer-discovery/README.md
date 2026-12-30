# Customer discovery

A Forward Deployed Engineer (FDE) connects customer problems, business outcomes, software architecture, and production delivery. I approach discovery as a software architect: understand the workflow before selecting technology, establish measurable outcomes, expose constraints, and validate the smallest viable solution before committing to a target architecture.

This guide contains 150 practice questions and answers. They are original or reconstructed study prompts, not verified company interview questions. The company-specific attribution in the earlier draft could not be independently checked and is not reproduced as verified evidence. Examples are illustrative, not claims about projects I personally delivered.

## Contents

- [Quick cheatsheet](#quick-cheatsheet)
- [Study map](#study-map)
- [Interview questions and answers](#interview-questions-and-answers)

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

## Interview questions and answers

## Discovery foundations and preparation

### 1. What is customer discovery?

**Answer**

I identify the real business problem, affected users, constraints and measurable outcome before proposing a solution. I document evidence and assumptions separately so architecture decisions remain traceable.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 2. How does FDE discovery differ from product discovery?

**Answer**

I work within a specific customer's environment and own the path from discovery to deployment. I distinguish reusable product capabilities from customer-specific integration and avoid unnecessary forks.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 3. How do you prepare for a discovery meeting?

**Answer**

I review available architecture diagrams, product documentation, workflow metrics and prior incidents. I prepare hypotheses and open questions rather than presenting a predetermined design.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 4. What do you ask first?

**Answer**

I ask what outcome the customer needs, who performs the work and what prevents success today. I request a recent real example to ground the discussion.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 5. How do you define discovery success?

**Answer**

I agree on a problem statement, baseline, target, owner, constraints and a next decision. A successful meeting is not necessarily a commitment to build.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 6. How do you handle ambiguity?

**Answer**

I maintain an assumption register with confidence, impact and validation method. I resolve high-impact uncertainty first through interviews, data samples or technical spikes.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 7. How do you avoid solution bias?

**Answer**

I separate the requested feature from the underlying need and compare process, configuration, integration and custom development options against the same criteria.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 8. How do you timebox discovery?

**Answer**

I agree on a decision deadline and prioritize unknowns that could invalidate the project. I schedule follow-up work for unresolved dependencies rather than treating them as facts.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 9. What documents do you request?

**Answer**

I request current-state diagrams, API contracts, data dictionaries, access policies, incident reports and operational metrics where relevant. I use approved, redacted samples instead of unnecessary production data.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 10. What is your discovery agenda?

**Answer**

I cover business outcomes, workflow demonstration, stakeholders, technical environment, risks and next steps. I end by confirming decisions, owners and open questions.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

## Interviews and observation

### 11. How do you interview users?

**Answer**

I ask open-ended questions about recent tasks, then follow the actual workflow. I avoid leading questions and verify interpretations with the user.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 12. How do you observe a workflow?

**Answer**

I watch an authorized demonstration from trigger to completion, recording systems, waiting time, decisions and exceptions. I compare observed behavior with documented process.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 13. How do you uncover hidden work?

**Answer**

I ask about spreadsheets, manual reconciliation, copy-paste steps and unofficial workarounds. These often reveal missing integrations or trust gaps.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 14. How do you distinguish symptoms from causes?

**Answer**

I trace a failure through process, data and system boundaries. I use evidence such as logs or sample records to test competing explanations.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 15. How do you ask about pain points?

**Answer**

I ask for the last occurrence, frequency, impact and current workaround. I avoid treating the loudest complaint as the highest-value problem.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 16. How do you handle vague answers?

**Answer**

I ask for concrete examples and measurable ranges. I record uncertainty explicitly when reliable data is unavailable.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 17. How do you interview technical teams?

**Answer**

I discuss contracts, deployment topology, dependencies, security, failure modes and operational ownership. I ask for evidence such as API specifications and incident timelines.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 18. How do you interview executives?

**Answer**

I focus on strategic outcomes, investment constraints, risk tolerance and decision authority. I translate technical options into business trade-offs without hiding material risks.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 19. How do you validate interview findings?

**Answer**

I triangulate user accounts, observed workflows and system evidence. I circulate a concise summary for correction before treating it as agreed scope.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 20. How do you handle conflicting accounts?

**Answer**

I identify differences in roles, workflow variants and incentives. I document the disagreement and seek representative evidence instead of averaging incompatible requirements.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified
