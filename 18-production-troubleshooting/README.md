# Production troubleshooting

Incident and debugging questions: reading logs and traces, isolating a bad deploy, reproducing a customer-only failure, and communicating status while you fix it.

These are 25 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| First minutes | Name the user impact, an incident lead, the next customer update, and the fastest reversible mitigation. |
| Slices | A healthy average can hide one tenant, region, or version. Start from a few request ids. |
| Updates | Say what you know, what is still a hypothesis, and when you will speak again. |
| Coordination | Keep one timeline. Give each team a hypothesis. Route production changes through the lead. |
| Traces | Follow one slow request across hops, and separate the customer's network from your service. |
| Releases | Compare the failure with the deploy. Roll back when the evidence points at the release and the rollback is safe. |
| Queues | The age of the oldest message matters more than a calm CPU graph. |
| AI failures | Freeze the prompt, model, and index version. Separate a retrieval miss from a generation change. |
| Cost | Stable request volume and a higher bill means larger prompts, more tool calls, or retries. |
| Follow-through | Recovery includes the customer's delayed work. A quiet alert needs a new signal. Remove a temporary mitigation on purpose. |

**Operating habit:** mitigate first when the mitigation is reversible, and write down the evidence before you change a second thing.

## Study map

| Questions | Focus |
| --- | --- |
| 1–5 | Triage and incident coordination |
| 6–10 | Tracing and diagnosis |
| 11–15 | Releases and asynchronous processing |
| 16–20 | AI-specific failure modes |
| 21–25 | Recovery and follow-through |
## Triage and incident coordination

### 1. What would you do in the first 15 minutes of a customer production incident?

**Answer**

Confirm the user-visible impact, declare severity, and establish an incident lead and a timeline. Assign someone to investigate and someone to update the customer. Choose the fastest reversible mitigation supported by the evidence.

[#palantir]

### 2. Dashboards show healthy averages while a customer reports failures. What would you inspect first?

**Answer**

Obtain a few request IDs and compare the affected tenant, region, workflow, and release version with working traffic. Inspect errors and tail latency for the affected slice and add targeted monitoring if the aggregate missed it.

[#openai]

### 3. How would you explain an incident when the cause is still uncertain?

**Answer**

State the observed impact, affected scope, what the team is doing, and when the next update will arrive. Label hypotheses as unconfirmed and avoid promising a recovery time the team cannot support.

[#anthropic]

### 4. Two teams are debugging the same failure in parallel. How would you coordinate them?

**Answer**

Keep one incident timeline and assign each team a distinct hypothesis or component to investigate. Record evidence and owners in the shared channel, and route production changes through the incident lead.

[#scale-ai]

### 5. How do you decide whether to repair in place or fail over?

**Answer**

Compare expected recovery time, data freshness, failover health, and the risk of losing or duplicating writes. Before switching, confirm fencing and ownership of writes, then check how the team will return to the primary.

[#databricks]

## Tracing and diagnosis

### 6. An API request slows down intermittently. How would you narrow down the source?

**Answer**

Select slow and normal traces for the same request class. Compare wall-clock time along the critical path across queueing, application work, and downstream calls. Use timestamps and dependency metrics to confirm where the extra time is spent.

[#openai]

### 7. How would you diagnose a failure that occurs only inside one customer network?

**Answer**

Run approved checks from the failing runtime and compare against a healthy one. Start with name resolution, proxy settings, TLS trust, and identity. Change one variable at a time and record how the result changes.

[#palantir]

### 8. A query became slow after data volume doubled. What would you check?

**Answer**

Compare execution plans and inspect scan volume, partition pruning, skew, and spill. Check whether statistics are current, then test the smallest targeted change on representative data and measure its effect.

[#databricks]

### 9. What would you do when a service restarts repeatedly with no clear application error?

**Answer**

Check the previous container's exit reason, health probes, memory limits, and deployment events. Correlate restart timing with resource or dependency changes, and collect evidence before changing probe or resource settings.

[#scale-ai]

### 10. One dependency times out, and requests to other endpoints also slow down. How would you investigate?

**Answer**

Check whether affected routes share workers, connections, or queues. Compare utilization and retry volume during the slowdown, then safely isolate or shed work for the failing dependency and verify recovery of the other routes.

[#anthropic]

## Releases and asynchronous processing

### 11. An incident begins shortly after a deployment. How would you test whether the deployment caused it?

**Answer**

Compare healthy and affected cohorts by build and configuration version. Check the first failures against the rollout timeline. Pause expansion and, if safe, compare symptoms after reverting a small cohort or disabling the relevant flag.

[#palantir]

### 12. How would you investigate a growing queue backlog?

**Answer**

Compare arrival rate, completion rate, age of the oldest message, and retry volume. Find whether particular partitions or payload types dominate. Address the limiting stage and monitor time to drain alongside live arrivals.

[#databricks]

### 13. A job reports success but its output is missing. Where would you look?

**Answer**

Trace the attempt through staging, commit, publication, and downstream visibility using its correlation ID. Check for partial writes, status updates emitted before commit, and consumers reading a stale location or manifest.

[#scale-ai]

### 14. What would you do if clients keep retrying an overloaded endpoint?

**Answer**

Reduce retry amplification with retry budgets, backoff with jitter, and appropriate retry hints. Protect critical traffic through admission control and monitor user-visible success, request volume, and downstream saturation during recovery.

[#openai]

### 15. How would you replay work after a consumer outage without duplicating business effects?

**Answer**

Identify the last durable checkpoint and verify deduplication or idempotency at the output boundary. Replay a bounded range first, compare expected with actual effects, and throttle further replay to protect live work.

[#databricks]

## AI-specific failure modes

### 16. An assistant's answers degrade after a model or prompt update. How would you isolate the regression?

**Answer**

Replay affected cases using pinned old and new versions, keeping inputs and retrieval context fixed when testing generation. Change one component at a time and compare against a human-checked rubric before rolling out a fix.

[#openai]

### 17. An agent repeatedly calls the same tool without progressing. What would you inspect?

**Answer**

Follow the trace for repeated arguments, state transitions, and tool results. Check how errors and success are surfaced. Enforce iteration and time budgets, and add a regression case covering the stuck path.

[#anthropic]

### 18. A RAG system starts returning stale citations. How would you find the stale layer?

**Answer**

Compare the source version, ingestion checkpoint, indexed record, and cached retrieval response for an affected document. Verify that changes and deletions propagate through each layer and retest with formerly stale citations.

[#databricks]

### 19. Model API costs spike while request volume stays stable. How would you investigate?

**Answer**

Break spend down by feature, model, tokens per request, and retries. Look for larger context, longer outputs, repeated tool calls, or cache changes. Verify the suspected driver on representative requests before applying limits.

[#openai]

### 20. A tool call works in staging and fails in production. How would you compare the environments?

**Answer**

Compare deployed schema versions, credentials, role scopes, endpoints, timeouts, and representative request arguments. Reproduce with an approved minimally scoped fixture and inspect the tool response independently of the assistant.

[#anthropic]

## Recovery and follow-through

### 21. How would you verify recovery after an incident that delayed customer work?

**Answer**

Confirm new work completes, measure remaining backlog, and reconcile delayed or retried items with downstream records. Use customer-facing checks to verify that the expected outputs are visible and correct.

[#scale-ai]

### 22. How would you write a postmortem for an incident with several contributing factors?

**Answer**

Build a timeline from evidence and identify the conditions that enabled the failure, delayed detection, or complicated recovery. Give each corrective action an owner, due date, and a way to verify it.

[#palantir]

### 23. An alert stayed quiet during a data outage. How would you improve detection?

**Answer**

Identify which user outcome failed and which upstream metric stayed healthy. Add an end-to-end signal such as freshness or completeness, validate it against historical evidence, and test delivery to the responsible on-call team.

[#databricks]

### 24. How would you prepare a temporary mitigation for removal?

**Answer**

Record the original failure condition, the mitigation's side effects, and the permanent fix's acceptance checks. Assign an owner and expiry, then remove it in stages while watching the original symptom.

[#openai]

### 25. How would you turn a customer-reported incident into a reliable regression check?

**Answer**

Extract a minimal, de-identified fixture that preserves the triggering conditions. Run it through the normal production path in a test environment, assert the expected customer outcome, and verify that the check fails with the previous behavior.

[#scale-ai]

## How to practice

1. Start from impact and one request id before you name a subsystem.
2. Say which single change you would make first, and what evidence would make you undo it.
3. Pair this set with [cloud and DevOps](../10-cloud-devops/README.md), [RAG architecture](../12-rag-architecture/README.md), and [LLM evaluation](../15-llm-evaluation/README.md).

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
