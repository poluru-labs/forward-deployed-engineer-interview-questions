# Anthropic

Anthropic applied and deployment loops: safety constraints, tool use, and shipping Claude-based systems inside customer environments.

## 50 Forward Deployed Engineer interview questions and answers

Anthropic's Applied AI FDE posting describes building Claude applications inside customer systems, delivering production tools such as MCP servers, and bringing field findings back to Product and Engineering. [Anthropic FDE job posting][fde-role]

The guides and interview accounts available publicly describe a limited set of prompts and exercises. Questions 1–4 paraphrase publicly reported prompts, 5–10 are original exercises based on reported formats, and 11–50 are original role-based practice. The numbering follows a study order. For behavioral questions, use examples from your own work. Anthropic permits AI for preparation and requires explicit permission for its use during live interviews and take-home assessments. [Anthropic candidate AI guidance][ai-guidance]

| Questions | Focus |
| --- | --- |
| 1–4 | [Publicly reported prompts](#publicly-reported-prompts) |
| 5–10 | [Practice based on reported exercises](#practice-based-on-reported-exercises) |
| 11–20 | [Claude API, agents, and MCP](#claude-api-agents-and-mcp) |
| 21–30 | [Evaluations, safety, and security](#evaluations-safety-and-security) |
| 31–40 | [Enterprise deployment and troubleshooting](#enterprise-deployment-and-troubleshooting) |
| 41–50 | [Customer judgment and leadership](#customer-judgment-and-leadership) |

## Publicly reported prompts

### 1. Why Anthropic, and what about its culture appeals to you?

**Answer**

Connect one aspect of Anthropic’s mission to a choice you’ve made. For example, if you introduced human review before a sensitive launch, explain the failure you observed, the evidence that changed the release plan, and why you want to bring that judgment to customer deployments. Name a piece of Anthropic’s public work you’ve actually read.

An FDE onsite recap describes a question about motivation and culture. [FDE onsite recap][onsite]

### 2. Tell me about a cross-functional project where partner teams disagreed. How were decisions made?

**Answer**

Pick a project where the teams faced a real trade-off. Explain what each team needed, which evidence you brought, who made the decision, and what you personally did to implement it. Give an observed outcome and describe any trade-off that remained.

An FDE onsite recap describes follow-ups on conflict and competing priorities. [FDE onsite recap][onsite]

### 3. How would you react if Anthropic halted AI development over a safety concern and its equity lost its value?

**Answer**

Answer candidly about the financial trade-off. Explain what safety evidence and decision process would make a pause justified in your view, and how you would support the decision once made. Draw on an actual trade-off if you have one.

Company-wide culture question paraphrased from an applicant account reported by Axios. [Axios hiring coverage][axios]

### 4. Describe an ethical dilemma you faced. What did you do?

**Answer**

Choose an example with two real obligations in tension. Describe who could be affected, what you knew at the time, what advice you sought, and what you decided. Explain what happened and what you would do differently with hindsight.

Company-wide culture question described in Axios reporting. [Axios hiring coverage][axios]

## Practice based on reported exercises

### 5. Add a read-only order lookup tool to a starter Claude agent. How would you wire and test it?

**Answer**

Define a small input schema with an order ID and a precise description. Dispatch from an allowlist, validate the arguments, and use the caller’s identity to check access. Preserve the assistant turn and return a result tied to the tool-use ID. Test a valid lookup, a malformed ID, and an inaccessible order.

The reported exercise involved adding tools to an existing agent loop. The order lookup is an original example. [Glassdoor FDE candidate report][glassdoor]

### 6. A starter agent searches repeatedly before giving an answer. How would you improve it during a coding screen?

**Answer**

Save a failing trace and establish how many tool calls a correct answer takes. Give the search tool clearer usage instructions and return a bounded result with an explicit empty status. Compare before-and-after runs for answer quality, call count, and latency, then enforce a deadline and turn limit.

An applicant shared an invitation describing tool and prompt changes to improve an agent. [Agent-coding invitation account][invitation]

### 7. An interviewer plays a customer asking for an assistant that resolves every support ticket. How would you run the discussion?

**Answer**

Ask for representative tickets, who can authorize a resolution, and how reopened cases affect the business. Propose a pilot that finds policy sources and drafts replies for one ticket class. Define the baseline, approval step, and the evidence required before expanding scope.

The customer role-play and ML design exercise were reported. The ticket scenario is original. [Glassdoor FDE candidate report][glassdoor]

### 8. A Python notebook drops valid rows whose amounts are zero. How would you debug and fix it?

**Answer**

Reproduce with rows for zero, a missing value, and a positive amount. Inspect the filtering predicate for a truthiness check. If the parser represents missing values as `None`, use `amount is not None`. If working with a pandas column that can contain `NaN` or `pd.NA`, use `amounts.notna()`. Verify the row counts and rerun the notebook from a clean kernel.

Notebook bug fixing was reported. The zero-value bug is an original exercise. [Glassdoor FDE candidate report][glassdoor]

### 9. Given a cloud capacity dataset, how would you decide whether to add capacity or redistribute work?

**Answer**

Validate time zones, units, missing intervals, and how utilization is measured. Compare peak and sustained utilization by pool and time window, then align it with queue wait and failures. If compatible pools have spare capacity at the same times, test redistribution first and compare queue wait, cost, and error rates.

An FDE onsite recap describes a capacity analysis exercise. This decision prompt is original. [FDE onsite recap][onsite]

### 10. How would you query the fraction of tickets resolved within one day for each customer?

**Answer**

Define the denominator as every ticket created at least one day before the reporting time. Use one row per ticket, group by customer, and count timely resolutions as a fraction of that denominator. Include unresolved tickets in the denominator and use a fixed reporting timestamp for a reproducible result.

For a SQLite example, store `created_at` and `resolved_at` as Unix seconds and bind `:as_of` to a fixed Unix timestamp in seconds.

```sql
SELECT customer_id,
       AVG(CASE
             WHEN resolved_at >= created_at
              AND resolved_at <= created_at + 86400 THEN 1.0
             ELSE 0.0
           END) AS fraction_resolved_within_24h
FROM tickets
WHERE created_at <= :as_of - 86400
GROUP BY customer_id
```

SQL was reported at an FDE onsite. This query is an original exercise. [FDE onsite recap][onsite]

## Claude API, agents, and MCP

### 11. What happens when Claude returns `tool_use` for a client-side tool?

**Answer**

Keep the assistant message with its tool requests. Execute authorized client tool calls and put a matching `tool_result` block for every call at the start of the next user message. Match results with `tool_use_id` and return a structured error for rejected or failed calls before asking Claude to continue.

[Claude tool-call handling][tool-calls]

### 12. How would you decide between a fixed Claude workflow and an agent?

**Answer**

Use a fixed sequence for tasks with known steps, such as extracting fields and placing exceptions in a review queue. Test an agent when the next step depends on intermediate evidence. Require measurable improvement in task completion that justifies the extra cost, latency, and failure modes.

[Anthropic’s agent design guide][agents]

### 13. How would you design an MCP server for a customer’s incident knowledge base?

**Answer**

Expose bounded search and fetch tools with source identifiers, pagination, and predictable result shapes. Authenticate each caller, authorize at the document layer, and constrain returned fields. Test empty results, revoked access, and upstream timeouts before connecting it to the assistant.

### 14. When does an existing MCP server make sense for a Claude integration?

**Answer**

Choose MCP when a customer already has a maintained connector or needs the tools to work across multiple hosts. A direct client tool is a reasonable fit for one small integration with application-specific authorization or state. Compare operating ownership and identity propagation for both.

[Claude MCP connector documentation][mcp]

### 15. When would you introduce a sub-agent?

**Answer**

Use one for a bounded task with an independent context or tool set, such as researching separate policy collections. Give it access only to its assigned sources and have it return structured evidence. Benchmark it against a single-agent baseline to see whether the gain outweighs extra calls and coordination.

### 16. What would you package as an Agent Skill for a customer’s case-review workflow?

**Answer**

Package the repeatable review procedure, examples of admissible evidence, and the expected output format. Version it with a small case suite. Keep authoritative policies in their source system and enforce access and approvals in the application so updates to the skill cannot grant permissions.

### 17. How would you use Claude prompt caching in a multi-tenant application?

**Answer**

Place stable instructions and tool definitions in a reusable prefix and put variable request data later. Measure cache reads, cache creation, and end-to-end cost under realistic traffic. Check the selected platform’s cache isolation and make sure any customer-specific context only reaches authorized requests.

[Claude prompt caching documentation][caching]

### 18. How would you distinguish valid structured output from a correct business result?

**Answer**

Check the shape with the supported schema mechanism and handle incomplete or refused responses. Then enforce business rules in application code. An invoice can match its schema and still have totals that do not reconcile or refer to the wrong vendor.

[Claude structured outputs documentation][structured-outputs]

### 19. How would you prevent concurrent tool calls from corrupting a business workflow?

**Answer**

Run independent reads in parallel with a bounded pool. Serialize writes that update the same record, or require an expected version and reject stale changes. Tie retries to durable operation IDs and test a timeout after a write commits.

### 20. How would you preserve important facts when a long Claude session needs compaction?

**Answer**

Keep confirmed decisions, source IDs, and operation status in application state. Summarize exploratory conversation for the next turn, then reload authoritative facts before acting. Use long-session tests where the user corrects an earlier detail or changes the scope.

## Evaluations, safety, and security

### 21. What would go in the first acceptance eval for a Claude support assistant?

**Answer**

Build a set from approved samples covering common tasks, missing evidence, policy exceptions, and costly mistakes. Record the expected resolution, supporting sources, and whether the case requires escalation. Agree on baseline performance and which failures block release.

[Anthropic’s guide to agent evaluations][evals]

### 22. How would you grade a multi-step agent with several valid solution paths?

**Answer**

Check the end state and hard constraints, such as verified case status, permissions, and number of writes. Use the trace to diagnose how a run failed. Use a calibrated rubric for subjective qualities such as the usefulness of an escalation summary.

[Anthropic’s guide to agent evaluations][evals]

### 23. How would you determine whether a new model improved an existing deployment?

**Answer**

Replay both versions on the same pinned inputs and tool fixtures. Inspect paired differences by task type and risk level, including retries, latency, and cost per successful task. Require the release to meet agreed gates for critical failures before running a limited online comparison.

### 24. How would you measure whether an LLM grader is trustworthy?

**Answer**

Have domain reviewers independently label a sample across task types and risk levels. Compare grader judgments with adjudicated labels, inspect disagreements, and check for length or ordering effects. Recalibrate whenever the rubric, model, or workload changes materially.

### 25. How would you protect a Claude workflow from untrusted instructions in retrieved content?

**Answer**

Treat documents and tool responses as untrusted input and restrict tools to those required for the workflow. Enforce authorization and destination rules server side, require approval for sensitive effects, and run benign adversarial fixtures to verify that retrieved text cannot confer permissions.

### 26. How would you stage a launch for an agent that can change customer records?

**Answer**

Start with recommendations and simulated effects, then move to a restricted cohort with approval-bound writes. Record the requested action, approved change, and actual result. Expand after reviewing live evidence against the agreed safety and quality gates, with a switch to suspend writes.

### 27. When should the assistant escalate to a human?

**Answer**

Escalate when required evidence is missing, authoritative sources conflict, or the action falls outside delegated policy. Give the reviewer the relevant source excerpts, proposed action, and reason for escalation. Measure unnecessary escalations alongside missed ones.

### 28. How would you verify that revoked access also disappears from RAG results?

**Answer**

Use a staging account to exercise retrieval, quotes, cached answers, and exports before and after revocation. Apply source permissions at query time and invalidate derived caches. Measure time to enforcement and deny results if permission state is unavailable.

### 29. How would you investigate an agent that succeeds on the benchmark but fails for a live cohort?

**Answer**

Compare the cohort’s request types, data freshness, application version, identities, and tool errors with benchmark coverage. Replay a de-identified sample using the versions from the incident. Add representative cases to evaluation and keep incident cases for regression checks.

### 30. How would you assess an AI pilot that saves time but adds expensive review work?

**Answer**

Measure the total labor per completed task, including review, rework, and escalation. Compare with the existing process for equivalent cases and account for quality or risk changes. Report the range and identify which task slices deliver net savings.

## Enterprise deployment and troubleshooting

### 31. Design a Claude assistant that answers policy questions with citations from approved documents.

**Answer**

Index documents with versions, section metadata, and access rules. Retrieve relevant passages for each caller and return citations that resolve to those passages. Abstain when approved evidence is missing or conflicting. Test source recall, citation support, and access isolation independently.

### 32. How would you scope a Claude pilot when customer security has not approved production data?

**Answer**

Use representative synthetic or explicitly approved data to test the workflow and operator experience. Document where production data would flow, which controls need approval, and which quality conclusions require real samples. Put approval and representative evaluation on the release plan.

### 33. How would you choose a Claude platform or cloud deployment path for a customer?

**Answer**

Compare approved regions, network access, identity, data handling, model and feature availability, and operational ownership for the exact platform. Turn hard requirements into acceptance checks. Test the required tool and evaluation paths before committing to a design.

### 34. How would you handle rate limiting in a multi-tenant Claude application?

**Answer**

Budget concurrency and tokens per tenant so one surge cannot starve the rest. Respect `retry-after` when present, use bounded retries for transient throttling, and separate interactive and batch traffic. Surface quota or spend-cap conditions that require intervention.

[Claude API rate limits][rate-limits] and [API errors][api-errors]

### 35. A feature’s p95 latency doubles after you add tools. How do you find the bottleneck?

**Answer**

Split the request into queue wait, model turns, and tool spans. Compare slow and fast traces from equivalent workloads, including tool round trips and result size. Test smaller responses or parallel independent reads where the traces support them. Recheck task quality and p95 together.

### 36. How would you choose a Claude model for a high-volume document pipeline?

**Answer**

Benchmark candidates on a fixed set of ordinary and difficult documents. Compare validated field accuracy, review rate, end-to-end latency, and cost per accepted document. If two tiers serve different cases well, test routing and include the cost and errors from escalations.

### 37. A case-update tool times out after submitting a change. What should the application do?

**Answer**

Treat the outcome as unknown. Query by operation ID or check the authoritative record before retrying. Keep the same idempotency key if the backend supports it. If the outcome cannot be verified safely, send the case to an operator with the evidence gathered.

### 38. How would you roll back a prompt and tool-schema release in a customer environment?

**Answer**

Version prompts, schemas, and tool implementations together. Deploy compatible readers or keep the previous execution path available while old work drains. Revert routing for affected cohorts, reconcile any operations that already committed, and verify recovery on completed customer workflows.

### 39. What would you capture in production traces for a Claude deployment?

**Answer**

Record correlation and provider request IDs, release versions, token usage, per-tool timings, and redacted outcomes. Keep raw content behind customer-approved access and retention controls. Verify operators can distinguish retrieval, model, and tool failures from these signals.

### 40. What should a customer demonstrate before you hand off the deployment?

**Answer**

Ask the customer’s on-call engineer to diagnose a test alert, disable a risky operation, and roll back a release using the runbook. Confirm ownership of credentials, evaluation data, deployment approvals, and escalation. Assign remaining gaps to named owners.

## Customer judgment and leadership

### 41. How would you present a production project to an Anthropic interview panel?

**Answer**

Begin with the user workflow, baseline, and stakes. Draw the key system boundary, explain a decision you owned and the alternative you considered, and report an outcome you measured. Include a real failure or limitation and what you changed afterward.

A project presentation appears in one public FDE onsite recap. [FDE onsite recap][onsite]

### 42. How would you pick a first use case when a customer asks to deploy Claude across five departments?

**Answer**

Compare candidate tasks on user value, data readiness, consequences of failure, and time to measure success. Pick a bounded workflow with a committed owner and a clear baseline. Agree on the evidence that would justify extending it to a second department.

### 43. A sponsor asks to remove review to meet a deadline. What would you say?

**Answer**

Describe the exact effect the review prevents and show a representative failing case. Propose an on-time release with a narrower cohort or smaller set of actions. State the evidence and approval needed to expand, and escalate unresolved risk through the release owner.

### 44. How would you tell a customer that their requested fine-tune is premature?

**Answer**

Ask which failures they expect it to solve and reproduce those cases. If the problem is missing or outdated facts, compare improved retrieval or source data with the current baseline first. Revisit tuning when a well-defined behavior still fails with the right context and enough examples are available.

### 45. How would you report a field problem to Anthropic’s Product and Engineering teams?

**Answer**

Send a minimal reproducible example, the application and model versions, expected and actual behavior, and measured customer impact. Describe the workaround and whether other deployments show the same failure. Remove customer-identifying data unless sharing it has been approved.

### 46. How would you turn a one-customer integration into a pattern other teams can use?

**Answer**

Identify the repeated operations and define a stable interface that can accommodate different identities and data sources. Keep customer policy in configuration owned by the customer. Validate reuse with a second deployment and measure which implementation work it saved.

### 47. Tell me about a time your deployment plan changed after discovering a hidden dependency.

**Answer**

Use a real example. Explain how you surfaced the dependency, what delivery risk it created, and which options you presented. Describe the change you proposed, how stakeholders agreed to it, and how you made that kind of dependency visible earlier on later projects.

### 48. A pilot meets technical quality goals, but adoption remains low. How would you respond?

**Answer**

Observe users doing the real work and map where they abandon the assistant. Compare time to a usable result and required context switches against their existing process. Test the smallest integration or workflow improvement and measure repeat usage and completed tasks.

### 49. How would you deliver difficult news after a failed Claude rollout?

**Answer**

Lead with affected workflows and the current mitigation. Explain what the team knows, what it is checking, and when the next update will arrive. After recovery, share how you verified data and outputs and what will change before the next rollout.

### 50. What would you do in the first month of a new Anthropic customer engagement?

**Answer**

Meet the sponsor, operators, and security owners. Observe the workflow, establish a baseline, and agree on one candidate use case and its risk boundaries. Build a thin end-to-end slice with customer engineers, review it on representative cases, and leave the next decision and its evidence with named owners.

[fde-role]: https://job-boards.greenhouse.io/anthropic/jobs/5302966008
[ai-guidance]: https://www.anthropic.com/candidate-ai-guidance
[onsite]: https://www.reddit.com/r/OfferEngineering/comments/1upc38m/anthropic_jun_2026_forward_deployed_engineerfde/
[axios]: https://www.axios.com/2026/08/24/scoop-anthropic-candidates-face-blunt-money-question
[glassdoor]: https://www.glassdoor.co.in/Interview/Anthropic-Interview-E8109027-RVW103221295.htm
[invitation]: https://www.reddit.com/r/Anthropic/comments/1wy1bd7/agent_coding_interview/
[tool-calls]: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
[agents]: https://www.anthropic.com/research/building-effective-agents
[mcp]: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector
[caching]: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
[structured-outputs]: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
[evals]: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
[rate-limits]: https://platform.claude.com/docs/en/api/rate-limits
[api-errors]: https://platform.claude.com/docs/en/api/errors
