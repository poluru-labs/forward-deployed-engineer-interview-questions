# Customer discovery

A Forward Deployed Engineer (FDE) connects customer problems, business outcomes, software architecture, and production delivery. I approach discovery as a software architect: understand the workflow before selecting technology, establish measurable outcomes, expose constraints, and validate the smallest viable solution before committing to a target architecture.

This guide contains 150 practice questions and answers. They are original or reconstructed study prompts, not verified company interview questions. The company-specific attribution in the earlier draft could not be independently checked and is not reproduced as verified evidence. Examples are illustrative, not claims about projects I personally delivered.

## Contents

- [Quick cheatsheet](#quick-cheatsheet)
- [Study map](#study-map)
- [Interview questions and answers](#interview-questions-and-answers)
- [Reusable discovery brief](#reusable-discovery-brief)
- [Architecture decision record](#architecture-decision-record)
- [Discovery exit criteria](#discovery-exit-criteria)
- [Related guides](#related-guides)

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

## Evidence, metrics and value

### 41. How do you establish a baseline?

**Answer**

I agree on the population, time window, data source and metric definition. I capture variability and missing data so comparisons remain meaningful.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 42. How do you select KPIs?

**Answer**

I choose metrics tied to business outcomes and pair them with guardrails such as quality, security and user satisfaction.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 43. How do you quantify manual work?

**Answer**

I sample representative tasks, measure active and waiting time separately, and multiply by eligible volume. I validate estimates with process owners.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 44. How do you estimate ROI?

**Answer**

I model realized benefits, upfront investment and recurring costs under conservative and optimistic assumptions. I distinguish capacity released from actual cash savings.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 45. How do you measure adoption?

**Answer**

I define eligible users and meaningful workflow completion, not just logins. I examine retention, abandonment and reasons for non-use.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 46. How do you measure quality?

**Answer**

I define correctness criteria and sample representative cases. I track severity and error categories rather than relying on a single aggregate score.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 47. How do you handle missing metrics?

**Answer**

I propose a short baseline measurement period or an explicitly labeled proxy. I avoid presenting estimates as observed facts.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 48. How do you validate customer claims?

**Answer**

I request approved evidence, compare independent sources and document limitations. I treat disagreement as a discovery opportunity.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 49. How do you avoid misleading comparisons?

**Answer**

I control for workload mix, seasonality and changes in process. Where feasible I compare equivalent cohorts or use a controlled experiment.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 50. How do you report value?

**Answer**

I show baseline, target, observed result, measurement period and limitations. I include operating cost and unintended effects alongside benefits.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

## Requirements and technical feasibility

### 51. How do you gather functional requirements?

**Answer**

I translate workflow needs into observable behaviors, business rules and acceptance examples. I trace each requirement to an owner and outcome.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 52. How do you gather nonfunctional requirements?

**Answer**

I quantify latency, availability, throughput, accessibility, security and recovery needs under expected workloads. I negotiate trade-offs when targets conflict.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 53. How do you assess existing architecture?

**Answer**

I inspect component boundaries, runtime dependencies, data flows and deployment practices. I validate diagrams against actual behavior where authorized.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 54. How do you assess API feasibility?

**Answer**

I review schemas, auth, quotas, pagination, errors and versioning. I test representative requests in a permitted environment before estimating integration work.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 55. How do you assess data readiness?

**Answer**

I examine completeness, freshness, identifiers, access rights and quality. I define remediation or reject assumptions that depend on unavailable data.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 56. How do you assess security constraints?

**Answer**

I classify data, map trust boundaries and identify identity, encryption, audit and retention requirements. I obtain the appropriate approvals.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 57. How do you assess performance feasibility?

**Answer**

I estimate workload and latency budgets across dependencies, then test critical paths. I distinguish peak load from average traffic.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 58. How do you assess deployment constraints?

**Answer**

I identify network restrictions, hosting policies, environments, release approvals and rollback mechanisms. I validate operational ownership before selecting deployment patterns.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 59. How do you handle legacy dependencies?

**Answer**

I document supported interfaces, failure behavior and change constraints. I consider adapters and incremental replacement rather than assuming a rewrite.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 60. How do you communicate feasibility?

**Answer**

I present validated capabilities, unresolved risks, alternatives and evidence needed for a decision. I avoid unconditional commitments based on a demo.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

## Prioritization, scope and pilots

### 61. How do you prioritize requirements?

**Answer**

I compare business impact, risk reduction, effort and dependencies. I treat legal and security obligations as constraints rather than optional scoring items.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 62. How do you define an MVP?

**Answer**

I choose one end-to-end workflow that proves value and feasibility. I include essential security, accessibility and operational controls from the start.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 63. How do you manage scope creep?

**Answer**

I maintain an agreed baseline and assess new requests against outcomes and delivery impact. I ask the accountable owner to approve changes or trade-offs.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 64. How do you choose a pilot?

**Answer**

I select a representative cohort, manageable risk and measurable baseline. I define success, failure and expansion criteria before launch.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 65. How do you estimate delivery?

**Answer**

I decompose work into capabilities, integrations and validation tasks. I communicate ranges, assumptions and dependency uncertainty rather than false precision.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 66. How do you handle tight deadlines?

**Answer**

I reduce optional scope and sequence delivery around critical dependencies. I do not silently remove security or correctness requirements.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 67. How do you define acceptance criteria?

**Answer**

I specify observable behavior, representative inputs, exceptions and measurable thresholds. I agree on who validates each criterion.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 68. How do you plan rollout?

**Answer**

I choose staged exposure with monitoring, feature flags where appropriate and rollback criteria. I verify that operational teams can support each stage.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 69. How do you manage dependencies?

**Answer**

I track dependency owner, needed date, status and fallback. I surface critical-path risks early and adjust sequencing when necessary.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 70. How do you decide not to build?

**Answer**

I recommend stopping when expected value, feasibility or risk fails agreed thresholds. I document alternatives and evidence rather than treating sunk cost as justification.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

## Experiments, AI and validation

### 71. How do you design a technical spike?

**Answer**

I define one uncertainty, a timebox, a test and a decision criterion. I discard exploratory code unless it meets production standards.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 72. How do you distinguish prototype from production?

**Answer**

I use prototypes to validate assumptions; production requires security, reliability, testing, support and lifecycle ownership. I label demo limitations explicitly.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 73. How do you decide whether AI is needed?

**Answer**

I compare deterministic rules, search, conventional ML and generative AI. I choose AI only when its capabilities justify additional uncertainty and operating cost.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 74. How do you validate an AI use case?

**Answer**

I build representative evaluation cases with expected outcomes and failure categories. I measure task success, grounding, safety, latency and cost against a baseline.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 75. How do you evaluate RAG?

**Answer**

I measure retrieval relevance and authorization separately from answer correctness and citation support. I test stale, missing and conflicting documents.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 76. How do you validate an agent?

**Answer**

I test tool selection, argument correctness, permission enforcement, task completion and recovery. I constrain actions and require approval for consequential writes.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 77. How do you handle hallucinations?

**Answer**

I ground answers in authorized evidence, require abstention when evidence is insufficient and evaluate unsupported claims. I do not assume prompting eliminates the risk.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 78. How do you run a controlled pilot?

**Answer**

I define cohort, baseline, metrics, guardrails and duration before exposure. I review outcomes and adverse effects before expanding.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 79. How do you handle failed experiments?

**Answer**

I document the hypothesis, evidence and decision. I distinguish implementation defects from invalid assumptions and avoid repeating tests without a reason.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 80. How do you validate usability?

**Answer**

I observe representative users completing realistic tasks, including keyboard and assistive technology use where relevant. I measure completion, errors and friction.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

## Communication, adoption and handoff

### 81. How do you communicate architecture?

**Answer**

I tailor diagrams to the audience, showing context for executives and interfaces or sequences for engineers. I explain trade-offs and unresolved assumptions.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 82. How do you write a discovery summary?

**Answer**

I include the problem, evidence, outcomes, proposed options, constraints, decisions and next actions. I keep detailed technical artifacts linked rather than duplicating them.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 83. How do you present a demo?

**Answer**

I demonstrate a representative workflow and its failure behavior. I distinguish implemented functionality from mock data and planned capabilities.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 84. How do you handle negative feedback?

**Answer**

I ask for concrete examples and determine whether the issue is usability, correctness or expectation mismatch. I prioritize fixes against agreed outcomes.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 85. How do you drive adoption?

**Answer**

I involve users early, integrate into existing workflows and provide role-specific training. I measure meaningful usage and address barriers.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 86. How do you train customer teams?

**Answer**

I provide task-based exercises, operational runbooks and troubleshooting examples. I verify that designated owners can perform critical tasks independently.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 87. How do you prepare production handoff?

**Answer**

I deliver architecture diagrams, deployment instructions, dashboards, alerts, runbooks and ownership details. I validate recovery and escalation procedures.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 88. How do you define operational ownership?

**Answer**

I assign service, data, security and incident responsibilities with escalation paths. I clarify support boundaries and maintenance obligations.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 89. How do you collect post-launch feedback?

**Answer**

I combine telemetry, support tickets and structured user interviews. I maintain a prioritized backlog tied to outcomes and reliability.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 90. How do you close discovery?

**Answer**

I obtain agreement on scope, acceptance criteria, architecture direction, risks and owners. I record remaining unknowns and their validation plan.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

## Behavioral and customer scenarios

### 91. How would you handle an unhappy customer?

**Answer**

I listen, establish the impact and confirm the facts. I agree on a recovery plan, owner and update cadence, then verify resolution with the customer.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 92. How would you handle a difficult customer decision?

**Answer**

I clarify competing goals, present evidence and explain trade-offs. I respect the authorized decision while documenting risks and escalation needs.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 93. What if the customer requests an unnecessary feature?

**Answer**

I ask what outcome the feature supports and compare simpler alternatives. I recommend a small validation exercise before committing substantial effort.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 94. What if customer data is unreliable?

**Answer**

I quantify quality issues, identify owners and define remediation. I restrict or defer functionality that cannot safely operate with the available data.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 95. What if a stakeholder rejects your design?

**Answer**

I ask which requirement or constraint it fails, then compare alternatives using agreed criteria. I revise the design when evidence supports the change.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 96. What if production access is delayed?

**Answer**

I use approved synthetic data or a sandbox to validate independent components. I update the delivery plan and avoid claiming end-to-end validation.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 97. What if a pilot succeeds but adoption is low?

**Answer**

I investigate workflow friction, trust, incentives and training. I distinguish technical success from realized value and address the actual adoption barrier.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 98. What if the customer wants full automation immediately?

**Answer**

I propose a staged rollout from observation to assistance to controlled action. I require evidence and approvals before increasing autonomy.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 99. How would you discover requirements for a support assistant?

**Answer**

I map ticket handling, knowledge sources, permissions and escalation. I establish resolution quality, handling time and safe abstention criteria before designing retrieval or tools.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

### 100. How would you discover requirements for an enterprise modernization?

**Answer**

I map critical journeys, legacy dependencies, data ownership and release constraints. I propose incremental migration slices with coexistence, rollback and measurable outcomes.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified

## Enterprise architecture and modernization

### 101. How do you conduct an architecture workshop?

**Answer**

I bring business, engineering, data, security and operations owners together around a real workflow. I capture current state, constraints, options and decisions in shared artifacts.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 102. How do you document current-state architecture?

**Answer**

I use C4 context and container views, data flows and critical sequences. I validate ownership, dependencies and actual deployment against available evidence.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 103. How do you define target-state architecture?

**Answer**

I derive capabilities and quality attributes from outcomes, then compare candidate designs. I document transition states, trade-offs and unresolved assumptions.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 104. How do you choose modernization versus replacement?

**Answer**

I compare change cost, operational risk, remaining useful life and migration feasibility. I favor incremental change when it can meet the outcome without disproportionate complexity.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 105. How do you identify domain boundaries?

**Answer**

I map business capabilities, vocabulary, invariants and ownership. I use bounded contexts to guide contracts, not automatically to create separate services.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 106. When do you recommend microservices?

**Answer**

I require a reason such as independent scaling, deployment or ownership. I compare a modular monolith and account for distributed consistency, networking and operational overhead.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 107. When do you recommend micro-frontends?

**Answer**

I assess independent team ownership and release needs against shared UX, runtime performance and dependency complexity. I define shell contracts, versioning and integration tests before adoption.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 108. How do you discover design system requirements?

**Answer**

I audit component duplication, accessibility, tokens and adoption across teams. I define contribution governance, versioning, migration and measurable reuse goals.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 109. How do you decide build versus buy?

**Answer**

I compare functional fit, integration, security, extensibility, lifecycle cost and exit options. I validate critical vendor claims with a proof of capability.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 110. How do you assess technical debt?

**Answer**

I connect debt to delivery delays, incidents, security exposure or operating cost. I prioritize remediation that unlocks outcomes rather than rewriting code for aesthetic reasons.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

## Data architecture, APIs and integrations

### 111. How do you discover data architecture?

**Answer**

I map sources, consumers, ownership, identifiers, transformations and retention. I establish freshness, quality and access requirements for each critical data flow.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 112. How do you identify a system of record?

**Answer**

I agree on authoritative ownership for each entity or attribute. I document write authority, synchronization and conflict resolution across replicas.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 113. How do you choose consistency guarantees?

**Answer**

I identify business invariants and tolerance for stale reads. I use strong consistency where necessary and explicit eventual consistency with reconciliation elsewhere.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 114. How do you evaluate API readiness?

**Answer**

I inspect contracts, auth, quotas, sandbox availability and failure semantics. I test representative payloads and verify versioning and support commitments.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 115. How do you choose REST, GraphQL, gRPC or events?

**Answer**

I compare consumer needs, coupling, latency, compatibility and operational support. REST suits many resource APIs, GraphQL flexible reads, gRPC typed RPC, and events asynchronous notifications; none is universally best.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 116. When do you recommend event-driven architecture?

**Answer**

I use events when asynchronous decoupling or independent processing provides value. I define schema evolution, delivery semantics, idempotency, replay and dead-letter handling.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 117. How do you assess third-party integrations?

**Answer**

I review service limits, data handling, contractual availability and change policies. I design timeouts, bounded retries, circuit breakers and fallback behavior according to failure risk.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 118. How do you discover migration requirements?

**Answer**

I profile source data, map schemas and define reconciliation and cutover criteria. I plan repeatable migration, validation, rollback and handling of concurrent writes.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 119. How do you discover data governance needs?

**Answer**

I identify classification, lineage, access, retention and deletion obligations. I assign owners and design enforcement and audit mechanisms across derived stores.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 120. How do you select search architecture?

**Answer**

I compare exact, lexical, semantic and hybrid retrieval using representative queries. I evaluate relevance, freshness, authorization and operating cost before choosing an index.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

## Security, infrastructure and operations

### 121. How do you conduct security discovery?

**Answer**

I classify assets, map trust boundaries and model threats with security owners. I translate controls into testable requirements and track residual risk.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 122. How do you discover identity requirements?

**Answer**

I identify users, workloads, identity providers, roles and delegation. I distinguish authentication from authorization and enforce least privilege at the service boundary.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 123. How do you design tenant isolation?

**Answer**

I assess isolation requirements across storage, compute, caches, indexes and telemetry. I enforce tenant context server-side and test cross-tenant access denial.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 124. How do you select cloud and deployment models?

**Answer**

I compare customer policy, residency, network connectivity, managed services and operational skills. I document trade-offs between SaaS, customer cloud and on-premises deployment.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 125. How do you discover scalability requirements?

**Answer**

I estimate concurrency, traffic distribution, data growth and dependency limits. I validate bottlenecks with load tests and plan capacity with headroom.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 126. How do you define latency budgets?

**Answer**

I set end-to-end percentile targets for critical journeys and allocate budgets across dependencies. I measure real user experience and avoid hiding tail latency behind averages.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 127. How do you define disaster recovery?

**Answer**

I agree on RTO and RPO per capability, then design backups, replication and recovery procedures. I verify recovery through restore tests rather than assuming backups are sufficient.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 128. How do you discover observability needs?

**Answer**

I identify critical journeys, SLIs and failure modes. I define correlated logs, metrics and traces with privacy controls, actionable alerts and named owners.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 129. How do you assess CI/CD readiness?

**Answer**

I inspect build reproducibility, automated tests, artifact promotion, secrets and approval controls. I establish safe rollout and rollback procedures appropriate to the environment.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 130. How do you assess operational readiness?

**Answer**

I review SLOs, dashboards, capacity, incident response, dependency support and recovery evidence. I require accountable owners and explicit risk acceptance before launch.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

## AI, RAG, agents and MCP

### 131. How do you discover enterprise AI architecture?

**Answer**

I map the experience, orchestration, model, knowledge, tool integration and governance concerns. I establish trust boundaries, evaluation criteria and cost constraints before selecting frameworks.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 132. When do you recommend RAG?

**Answer**

I use retrieval when answers depend on changing or private knowledge. I enforce document authorization before ranking or exposing content, track provenance and evaluate retrieval and generation separately.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 133. When is an AI agent necessary?

**Answer**

I choose agents for tasks requiring dynamic decisions or tool selection when fixed workflows are insufficient. I prefer deterministic orchestration for predictable steps and constrain agent permissions.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 134. When do you use multiple agents?

**Answer**

I require evidence that specialized roles or isolation improve outcomes over a single agent. I evaluate coordination overhead, state consistency, latency and failure propagation.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 135. How do you discover MCP requirements?

**Answer**

I identify host, client and server responsibilities, approved tools and resources, authentication and authorization. I treat MCP as an integration protocol, not a substitute for access control or business validation.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 136. How do you select a model?

**Answer**

I benchmark candidate models on representative tasks, quality, latency, cost, privacy and deployment constraints. I consider smaller models and deterministic components where they meet requirements.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 137. How do you design agent memory and state?

**Answer**

I separate transient execution state from durable user or workflow records. I define retention, tenant isolation, provenance, concurrency and deletion rather than storing all conversation data indefinitely.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 138. How do you define AI guardrails?

**Answer**

I treat retrieved content as untrusted, constrain tools with allowlists and server-side validation, and require human approval for consequential actions. I use idempotency and audit records for approved writes.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 139. How do you design AI evaluation and monitoring?

**Answer**

I maintain versioned datasets covering normal, edge and adversarial cases. I track task success, groundedness, tool errors, latency and cost; I review regressions before promotion.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 140. How do you estimate AI cost and capacity?

**Answer**

I model input and output tokens, retrieval, tool calls, retries and concurrency. I test realistic workloads and enforce budgets, timeouts and bounded execution.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

## Governance, delivery and advanced scenarios

### 141. How do you use architecture decision records?

**Answer**

I record context, options, decision, rationale and consequences with an owner and review trigger. I preserve superseded decisions rather than rewriting history.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 142. How do you manage architecture risks and assumptions?

**Answer**

I maintain separate registers with impact, likelihood or confidence, owner and validation action. I review high-impact items at delivery milestones.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 143. How do you balance deadlines and architecture quality?

**Answer**

I distinguish non-negotiable controls from deferrable improvements. I reduce scope, document debt and agree on remediation instead of hiding risk.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 144. How do you create a phased architecture roadmap?

**Answer**

I sequence business capabilities and enabling dependencies into independently valuable releases. I include measurable gates, transition architectures and ownership.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 145. How do you design coexistence during migration?

**Answer**

I route selected workflows to new capabilities while retaining legacy support. I define authoritative writes, reconciliation, compatibility and rollback before cutover.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 146. How do you manage vendor lock-in?

**Answer**

I assess switching costs, proprietary data formats and contractual exit rights. I introduce abstractions only where credible portability needs justify their maintenance cost.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 147. How do you calculate total cost of ownership?

**Answer**

I include implementation, licensing, infrastructure, model usage, integration, support, security and migration or exit costs. I compare options over the same time horizon and workload assumptions.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 148. How would you modernize a legacy platform with AI?

**Answer**

I first map business domains and critical journeys, then stabilize contracts and migrate selected capabilities incrementally. I add AI only to validated use cases and preserve security, rollback and operational ownership.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 149. How would you design an agent across CRM and ERP?

**Answer**

I establish system-of-record boundaries and delegated permissions. I start with authorized read-only retrieval, introduce assistance, then approved idempotent writes with validation, audit and reconciliation.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

### 150. What are your final discovery deliverables?

**Answer**

I deliver the agreed problem and success metrics, workflow maps, current and target architecture, requirements, ADRs, risks, pilot plan and ownership. I make unresolved decisions explicit and define the next validation gate.

**Tags:** #CustomerDiscovery #FDE #CompanyUnverified #SoftwareArchitecture

## Reusable discovery brief

```text
Customer / initiative:
Sponsor and accountable owner:
Users and affected workflow:
Current problem and evidence:
Baseline / target / measurement window:
Current architecture and system owners:
Data sources, classification and access:
Functional and nonfunctional requirements:
Integration contracts and dependencies:
Security, accessibility and compliance constraints:
Architecture options and trade-offs:
Pilot scope and exclusions:
Acceptance criteria and guardrails:
Rollout, rollback and support plan:
Open assumptions and risks:
Next decision, owner and date:
```

### Architecture artifacts

| Artifact | Purpose |
| --- | --- |
| C4 context and container diagrams | Boundaries and dependencies |
| Sequence and swimlane diagrams | Runtime interactions and workflow ownership |
| Data flow diagram and ERD | Data movement, ownership and relationships |
| Threat model | Trust boundaries, threats and mitigations |
| API contracts | Interfaces, errors and compatibility |
| ADRs | Decisions and trade-offs |
| Runbooks and SLOs | Production support and reliability |
| Evaluation dataset | Repeatable AI quality and safety validation |

## Architecture decision record

```text
ADR ID / title:
Status / date / owner:
Context and constraints:
Options considered:
Decision and rationale:
Positive and negative consequences:
Security and operational implications:
Validation evidence:
Review trigger:
```

## Risk and assumption register

| ID | Risk or assumption | Impact | Likelihood / confidence | Validation or mitigation | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| R-01 | API quota may constrain peak traffic | High | Unknown | Test approved sandbox and confirm limits | Integration owner | Open |

## Requirements traceability matrix

| ID | Business outcome | Requirement | Acceptance criterion | Design reference | Owner |
| --- | --- | --- | --- | --- | --- |
| REQ-01 | Reduce case handling time | Retrieve authorized knowledge | No unauthorized documents in access-control tests; agreed quality threshold met | ADR-01 | Product owner |

## Discovery exit criteria

- [ ] Problem, baseline, target and measurement owner agreed.
- [ ] Representative workflows and exceptions validated.
- [ ] Current architecture, dependencies and data ownership mapped.
- [ ] Security, privacy, accessibility and operational constraints identified.
- [ ] Architecture options and material trade-offs documented.
- [ ] Pilot scope, exclusions and acceptance criteria agreed.
- [ ] Critical assumptions tested or assigned validation owners.
- [ ] Rollout, rollback and support responsibilities defined.
- [ ] Remaining risks and next decision explicitly recorded.

## Common discovery mistakes

- Selecting a framework before understanding the workflow.
- Treating a successful demo as proof of production readiness.
- Measuring adoption without measuring business value.
- Ignoring data ownership, access controls and exception paths.
- Introducing microservices or agents without a demonstrated need.
- Committing to dates before validating external dependencies.

## Related guides

- [FDE fundamentals](../01-fde-fundamentals/README.md)
- [System design](../03-system-design/README.md)
- [Customer deployment](../17-customer-deployment/README.md)
- [Behavioral leadership](../19-behavioral-leadership/README.md)
