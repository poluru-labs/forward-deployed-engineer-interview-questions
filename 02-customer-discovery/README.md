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

## Stakeholders and alignment

### 21. How do you identify stakeholders?

**Answer**

I map sponsors, users, process owners, engineering, security, data owners and operations. I identify who approves scope, access, deployment and acceptance.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 22. How do you identify the decision maker?

**Answer**

I ask who controls funding, risk acceptance and production approval. Different decisions may have different accountable owners.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 23. How do you manage stakeholder conflict?

**Answer**

I establish shared evaluation criteria, present options and quantify consequences. I escalate unresolved decisions to the accountable owner and record the outcome.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 24. How do you use RACI?

**Answer**

I assign responsible, accountable, consulted and informed roles for deliverables and decisions. I avoid multiple accountable owners for a single decision where possible.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 25. How do you build trust?

**Answer**

I make small commitments, communicate limitations early and demonstrate working increments. I do not promise capabilities before feasibility is established.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 26. How do you manage an unavailable sponsor?

**Answer**

I identify a delegated decision maker and document decisions that cannot proceed. I avoid silently assuming approval for scope or risk changes.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 27. How do you align engineering and business teams?

**Answer**

I connect each technical requirement to a workflow and measurable outcome. I use shared diagrams and acceptance criteria rather than separate incompatible narratives.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 28. How do you work with security teams?

**Answer**

I engage them early with data flows, trust boundaries and proposed controls. I track approvals as dependencies, not last-minute deployment tasks.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 29. How do you manage stakeholder expectations?

**Answer**

I distinguish committed scope, candidate enhancements and unresolved assumptions. I communicate changes with impact on cost, schedule and outcomes.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 30. How do you close an alignment meeting?

**Answer**

I summarize decisions, dissent, actions, owners and due dates. I request explicit confirmation for consequential decisions.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

## Workflow and problem framing

### 31. How do you map a workflow?

**Answer**

I identify triggers, actors, inputs, decisions, outputs and exceptions. I use a swimlane or sequence diagram to expose handoffs and system dependencies.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 32. How do you write a problem statement?

**Answer**

I describe the affected actor, current failure, evidence, business impact and desired outcome without embedding a preferred technology.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 33. How do you define system boundaries?

**Answer**

I map responsibilities, data ownership and external dependencies. I distinguish what the solution controls from systems it merely integrates with.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 34. How do you find bottlenecks?

**Answer**

I measure queue time, processing time and rework at each stage. I prioritize the constraint that limits end-to-end throughput rather than optimizing isolated steps.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 35. How do you handle workflow exceptions?

**Answer**

I categorize common and high-risk exceptions, define escalation paths and include representative cases in acceptance tests.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 36. How do you identify automation opportunities?

**Answer**

I look for repeatable, measurable tasks with stable inputs and clear decision rules. I consider human judgment, reversibility and consequences before automating.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 37. How do you separate needs from wants?

**Answer**

I connect each request to an outcome and ask what happens if it is omitted. I classify mandatory constraints separately from preferences.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 38. How do you model business rules?

**Answer**

I capture inputs, conditions, decisions, owners and exceptions in decision tables. I keep policy logic testable and versioned where practical.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 39. How do you handle multiple workflow variants?

**Answer**

I identify common capabilities and explicit variation points. I avoid forcing incompatible processes into one implementation merely to simplify the diagram.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 40. How do you define the future workflow?

**Answer**

I describe how work changes for users, systems and operators, including failure recovery. I validate it with stakeholders before committing to implementation.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified
