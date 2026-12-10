# Customer deployment

Taking a working build into a customer environment: networking, identity, data access, cutover, training, and the handoff back to the customer's team.

These are 25 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| Date | Name the dependencies, the owners, and which misses move the date or cut the scope. |
| First milestone | One cohort, one workflow, a quality bar, and a rule for expanding. |
| Hosting | Compare the data boundary, the network, upgrades, and who answers an incident. |
| Install | Prove private connectivity, repeat the install with restricted internet, and smoke-test with synthetic data. |
| Records | Match people and records to the identity system before you import them. |
| Migration | Reconcile counts and samples before cutover. Keep a backfill off the live path. Make duplicate events safe. |
| Cutover | Write entry checks, a decision owner, and a rollback that still understands the new data. |
| Agent writes | Start in shadow or read-only, then a small cohort. Require approval before record changes. |
| Adoption | Train the people who do the work. Measure whether the outcome changed, not only whether users logged in. |
| Handoff | The customer can upgrade, roll back, and reach someone. The first weeks of feedback have an owner. |

**Operating habit:** do not announce a go-live date until the rollback and the smoke test have both been run in the target environment.

## Study map

| Questions | Focus |
| --- | --- |
| 1–5 | Discovery and readiness |
| 6–10 | Connectivity, access, and installation |
| 11–15 | Data migration and integration |
| 16–20 | Cutover and rollback |
| 21–25 | Adoption and operational handoff |
## Discovery and readiness

### 1. What would you confirm before agreeing to a customer go-live date?

**Answer**

Identify critical dependencies, owners, and lead times for access, environments, networking, testing, and approvals. Set a readiness checkpoint and agree which prerequisites can move the date or reduce launch scope.

[#palantir]

### 2. How would you define the first deployment milestone for an AI workflow?

**Answer**

Choose one user group and one end-to-end workflow with representative inputs. Agree on a quality threshold, safeguards, and how users will report issues. Make expansion conditional on evidence from that first cohort.

[#openai]

### 3. How would you choose between a managed deployment and a customer-hosted deployment?

**Answer**

Compare data boundaries, network requirements, upgrade ownership, incident response, and operational effort. Turn each hard requirement into an acceptance check and document who will own the additional work under each option.

[#anthropic]

### 4. How would you identify production dependencies missing from a staging environment?

**Answer**

Compare dependency inventories for both environments, including identity claims, network rules, data schemas, capacity, and operational ownership. Exercise high-risk differences with scoped synthetic or approved data before cutover.

[#databricks]

### 5. What belongs in a pilot acceptance agreement?

**Answer**

Define the workflow, cohort, data set, exit metrics, evaluation window, and who signs off. Record exclusions, user support arrangements, and the conditions for extending or stopping the pilot.

[#scale-ai]

## Connectivity, access, and installation

### 6. How would you validate connectivity inside a customer network?

**Answer**

Test from the deployment runtime using an approved synthetic request. Check DNS, routing, TLS, and authenticated access to each required service. Record the successful source, destination, and configuration so the customer can repeat the test.

[#palantir]

### 7. How would you deliver a repeatable installation in an environment with restricted internet access?

**Answer**

Package versioned artifacts and dependencies for the approved transfer path. Verify signatures or checksums and rehearse installation, upgrade, and rollback in a comparable environment. Document which steps require the customer's operators.

[#anthropic]

### 8. How would you verify identities before importing customer data?

**Answer**

Test the production workload's authentication and access on a small approved sample. Confirm the role and storage scope, then verify that the destination and retention settings match the deployment plan before enabling the full import.

[#databricks]

### 9. How would you run a production smoke test before opening access to users?

**Answer**

Use a synthetic account with the same role as the launch cohort. Execute the critical workflow and verify the output, latency, permissions, and telemetry. Remove reversible test artifacts and record evidence for the release decision.

[#openai]

### 10. How would you manage customer-specific settings across environments?

**Answer**

Keep a versioned configuration schema, validate it before rollout, and maintain environment-specific values separately. Inject secrets through the approved store and record the effective non-secret configuration in the release evidence.

[#scale-ai]

## Data migration and integration

### 11. How would you reconcile a data migration before switching the application to the new store?

**Answer**

Compare source and destination counts by partition, plus key totals, hashes where meaningful, and sampled records. Investigate discrepancies against explicit tolerances and agree who can approve any remaining differences.

[#databricks]

### 12. How would you keep a long backfill from disrupting the customer's live ingestion?

**Answer**

Run the backfill in bounded batches or isolated capacity. Checkpoint progress, keep writes idempotent, and monitor live ingestion lag. Pause or throttle the backfill when live processing crosses the agreed threshold.

[#databricks]

### 13. A customer sends inconsistent field formats. How would you handle them during onboarding?

**Answer**

Profile representative inputs and agree on normalization rules and a reject policy. Quarantine ambiguous records with actionable errors, report rejected proportions, and version the mapping so reimports produce a predictable result.

[#scale-ai]

### 14. How would you integrate a new system that delivers the same business event more than once?

**Answer**

Choose a stable business event identifier and make processing idempotent at the durable write boundary. Verify that retries after partial failure reuse the same identifier and produce one business effect.

[#openai]

### 15. How would you migrate a customer whose legacy application must remain available?

**Answer**

Take a consistent snapshot, catch up with changes, and compare old and new results during a controlled overlap. Set a final sync checkpoint and define which system is authoritative throughout cutover and rollback.

[#palantir]

## Cutover and rollback

### 16. What belongs in a cutover runbook?

**Answer**

List preflight checks, execution steps, owners, estimated durations, verification criteria, and communication checkpoints. Include the last safe rollback point and the person authorized to call it.

[#palantir]

### 17. How would you stage the rollout of an agent that can update customer records?

**Answer**

Begin with tool writes disabled or capture proposed changes for review. Enable narrowly scoped writes for an approved cohort, audit every change, and expand only after meeting agreed accuracy and safety checks.

[#anthropic]

### 18. What would you do when the canary's response time rises but the error rate stays flat?

**Answer**

Compare the canary with control traffic by request type and examine dependency timings and queueing. Pause expansion while the cause is unknown. Revert if latency breaches the agreed release guardrail.

[#openai]

### 19. How do you plan rollback after a migration that changes stored data?

**Answer**

Use backward-compatible changes where practical and identify the first incompatible write. Rehearse restore or reconciliation before reaching that point. Set a time limit for rollback and document how the team will recover after it.

[#databricks]

### 20. What would make you postpone go-live during a scheduled customer change window?

**Answer**

Use predefined decision gates such as incomplete reconciliation, a critical smoke-test failure, or insufficient time for a safe rollback. Document the evidence and coordinate the next window with the authorized release owner.

[#scale-ai]

## Adoption and operational handoff

### 21. How would you train a customer team on a new review workflow?

**Answer**

Use representative cases, including uncertain cases and escalation paths. Let reviewers practice, check their decisions against the agreed rubric, and update training based on consistent points of confusion.

[#scale-ai]

### 22. What should be true before the customer takes ownership of a deployment?

**Answer**

Give operators access to dashboards, runbooks, escalation channels, and release procedures. Have them perform a recovery or rollback drill and assign owners and due dates for remaining gaps.

[#palantir]

### 23. How would you tell whether pilot users are getting value from an AI feature?

**Answer**

Track task completion, time saved, quality, and correction rates against a baseline for comparable work. Segment by user and workflow, then follow up on cases where usage or outcomes depart from expectations.

[#openai]

### 24. How would you set up feedback for the first weeks of a deployment?

**Answer**

Provide a clear channel with a case ID, workflow context, and severity guidance. Define who triages feedback, how sensitive context is handled, and how contributors learn when their reports are resolved.

[#anthropic]

### 25. How would you prepare the customer for volume growth after handoff?

**Answer**

Share measured capacity and cost per workload, along with the assumptions behind both. Set alerts for demand, quota, and backlog trends. Agree who approves capacity changes and how the team will test them.

[#databricks]

## How to practice

1. Before you name a date, list the access, data, and approval items that can move it.
2. Describe the smoke test, the rollback, and the person who decides to continue.
3. Pair this set with [security and compliance](../16-security-compliance/README.md), [production troubleshooting](../18-production-troubleshooting/README.md), and [customer discovery](../02-customer-discovery/README.md).

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
