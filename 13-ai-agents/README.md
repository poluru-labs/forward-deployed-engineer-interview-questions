# AI agents

Agent loops, tool use, planning, memory, human approval, and failure modes when an agent acts inside a customer's systems.

These are 100 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

For more on architecture and evaluation, see [Building effective agents](https://www.anthropic.com/research/building-effective-agents) and [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).

## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| Agent vs workflow | Use a workflow for a stable sequence. Use an agent when the next step depends on what the run discovers. |
| Loop | Authorize a goal, propose an action, validate it, execute it, record the result, and stop on evidence or a budget. |
| Control | Give each step inputs, evidence, and dependencies. Replan when an assumption breaks. Halt repeated states. |
| Tools | Use narrow contracts, separate reads from writes, validate arguments in the runtime, and bound result size. |
| State | Conversation context is not durable state. Checkpoint inputs, effects, and the policy version. |
| Approval | Bind approval to the exact action and record version. Show the effect, the evidence, and how to reverse it. |
| Trust | Tool output is data, not new instructions. Authorize at execution time. Keep credentials out of the prompt. |
| Recovery | Use idempotency keys, classify retries, compensate partial writes, and cancel without a second side effect. |
| Multi-agent | Split for context or privilege, not by default. Allow one writer per record and bound fan-out. |
| Operate | Shadow reads before writes. Keep a kill switch. Trace every side effect. Name owners after handoff. |

**Release habit:** shadow reads, then approved writes, then a measured expansion. A kill switch pauses new actions without dropping checkpoints.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Choosing the architecture |
| 11–20 | Planning and control flow |
| 21–30 | Tool design and execution |
| 31–40 | State, context, and memory |
| 41–50 | Approvals and human handoff |
| 51–60 | Permissions and trust boundaries |
| 61–70 | Recovery and durable execution |
| 71–80 | Multi-agent coordination |
| 81–90 | Evaluation and debugging |
| 91–100 | Customer rollout and operation |

## Choosing the architecture

### 1. When does a customer workflow need an agent?

**Answer**

Use an agent when the next step depends on information discovered during execution. For a stable sequence, start with a workflow and compare task success, latency, and cost before adding autonomy.

[#anthropic]

### 2. What belongs in the smallest useful agent loop?

**Answer**

Start with an authorized goal and state. Let the model propose the next action, validate it in the runtime, execute it, and record the result. Repeat until a verifiable completion condition or a budget limit is reached.

[#anthropic]

### 3. How do a router and an orchestrator differ?

**Answer**

A router selects a known handler for an input. An orchestrator coordinates a sequence or graph of work and may decide which tasks to create dynamically.

[#anthropic]

### 4. When is a single agent enough?

**Answer**

Use one agent when the task fits one context and shares one permission boundary. Consider specialization when measured failures come from conflicting instructions, unrelated context, or the need for separate privileges.

[#anthropic]

### 5. What makes a good first pilot for agentic automation?

**Answer**

Choose a frequent, bounded task with measurable outcomes, reversible actions, and a clear human owner. Compare against the current process with representative examples.

[#anthropic]

### 6. How would you design a service desk agent with predictable intake and variable diagnosis?

**Answer**

Use code for identity checks, ticket creation, and assignment constraints. Let the agent choose among approved diagnostic reads, then record evidence and escalate cases that exceed its scope.

[#palantir]

### 7. How would you determine where autonomy adds value?

**Answer**

Measure task completion and manual work by workflow step. Replace the most variable decision with an agent, run it in shadow mode, and compare outcomes before enabling actions.

[#palantir]

### 8. Where should customer policy live?

**Answer**

Keep enforceable limits in a versioned policy layer used at execution time. Reflect those limits in the prompt so the model makes better proposals, and record the policy version in the run trace.

[#palantir]

### 9. How would you define the agent's completion criteria?

**Answer**

Tie completion to an observable condition such as a matching ticket status or a stored deliverable. Include partial completion and escalation states for goals that cannot be verified.

[#palantir]

### 10. What would you put in an agent architecture review?

**Answer**

Show control flow, trust boundaries, tool permissions, persistent state, stopping conditions, and human handoff. Walk through one successful run and one failure that occurs after a side effect.

[#palantir]

## Planning and control flow

### 11. What should an executable plan contain?

**Answer**

Give each step an objective, required inputs, expected evidence, and dependencies. Represent steps in a form the runtime can check before dispatch.

[#openai]

### 12. When should an agent replan?

**Answer**

Replan when an observation invalidates an assumption, a required tool becomes unavailable, or the confirmed goal changes. Keep already verified work and account for the remaining budget.

[#openai]

### 13. How would you detect an agent stuck in a loop?

**Answer**

Track repeated action signatures, repeated states, and consecutive steps without progress. Halt or escalate when the repetition threshold is reached, even if the model keeps proposing another step.

[#openai]

### 14. How would you set a step budget?

**Answer**

Set separate limits on model turns, tool calls, time, and spend. Reserve enough budget to report partial results and explain how the user can recover.

[#openai]

### 15. How do you determine which steps can run in parallel?

**Answer**

Model dependencies and check whether tasks mutate a shared resource. Parallelize independent reads and serialize writes that require ordering or share a concurrency limit.

[#openai]

### 16. How would you handle a plan based on an ambiguous request?

**Answer**

Ask about the unresolved choice when it could change the outcome or action scope. Proceed with clearly stated reversible assumptions when the ambiguity has little effect.

[#anthropic]

### 17. When should a model route a task to human support?

**Answer**

Define observable triggers such as missing permissions, conflicting evidence, repeated failures, or a request outside the supported workflow. Send the reviewer the relevant evidence and current state.

[#anthropic]

### 18. How would you separate planning from execution?

**Answer**

Have the planner emit steps with typed inputs. Have the executor check policy, validate preconditions, and record outcomes using its own control logic.

[#anthropic]

### 19. What should an agent do when a mandatory plan step is skipped?

**Answer**

Have the runtime enforce prerequisites and report the missing step before any dependent action. If the step cannot run, stop that branch and explain the impact.

[#anthropic]

### 20. How would you evaluate a plan before enabling tools?

**Answer**

Check whether its actions are feasible, within scope, and ordered correctly. Replay plans in a simulator with missing data and tool failures to test replanning.

[#anthropic]

## Tool design and execution

### 21. What makes a tool suitable for an agent?

**Answer**

Give it a narrow purpose, typed inputs, predictable outputs, and clear success criteria. Include concrete descriptions for parameters the model could plausibly confuse.

[#openai]

### 22. How should read and write tools be exposed?

**Answer**

Give them separate capabilities and credentials where practical. Writes should declare expected effects and go through the relevant authorization and approval checks.

[#openai]

### 23. How would you let an agent choose between tools with overlapping descriptions?

**Answer**

Give each tool a distinct purpose and explicit selection guidance. Test representative and ambiguous requests and narrow the catalog if errors persist.

[#openai]

### 24. How should a tool return a large result set?

**Answer**

Return a small typed page, stable identifiers, and an opaque continuation token. Let the agent fetch details by ID without loading every row into its context.

[#openai]

### 25. How would you handle invalid model-generated tool arguments?

**Answer**

Validate against the schema before dispatch. Return field-level feedback for correctable errors, cap correction attempts, and ask the user when the value depends on their intent.

[#openai]

### 26. How would you handle a write that times out after dispatch?

**Answer**

Treat its outcome as unknown and query status using a stable operation identifier. Retry with the same idempotency key only when the downstream contract supports safe replay.

[#palantir]

### 27. How should an agent carry a record ID between tools?

**Answer**

Pass the authoritative ID returned by the lookup along with its tenant context. Recheck access and record version before mutating the record.

[#palantir]

### 28. What information is useful in a recoverable tool error?

**Answer**

Include an error class, a safe explanation, and whether retry or a corrected argument could help. Keep internal stack traces and credentials in restricted diagnostics.

[#palantir]

### 29. How would you isolate an agent's tool test environment from production?

**Answer**

Use test credentials, synthetic records, and a separate endpoint or simulator. Verify that CI and test runtimes cannot access production write credentials.

[#palantir]

### 30. How can a stale tool result cause a bad action?

**Answer**

A decision based on old inventory or account state can become invalid before execution. Attach a version or timestamp and recheck critical conditions at the write boundary.

[#palantir]

## State, context, and memory

### 31. How do conversation context and durable state differ?

**Answer**

Conversation context helps the model interpret the request. Durable state records authoritative facts such as operation IDs, approvals, and committed outcomes so execution can resume reliably.

[#anthropic]

### 32. What should be persisted at an execution checkpoint?

**Answer**

Persist completed step IDs, verified artifacts, pending work, policy version, and external operation references. Keep enough information to resume without resending writes.

[#anthropic]

### 33. How would you compact a long-running agent's context?

**Answer**

Summarize decisions and durable facts, preserve unresolved constraints verbatim where needed, and keep references to original evidence. Test whether compaction changes critical tool choices.

[#anthropic]

### 34. When does long-term memory help an agent?

**Answer**

Use it for durable, user-approved preferences or recurring workflow context. Measure the benefit and give users a way to inspect, correct, and remove stored memory.

[#anthropic]

### 35. How would you prevent obsolete preferences from dominating a new request?

**Answer**

Store provenance and timestamps for preferences. Give current user instructions priority and ask for confirmation if a stored preference conflicts with an important action.

[#anthropic]

### 36. How would you separate shared team memory from personal memory?

**Answer**

Store them under distinct ownership and authorization policies. Resolve the active scope explicitly and log which memory entries contributed to a decision.

[#databricks]

### 37. How should an agent store customer data obtained on a run?

**Answer**

Persist only what the workflow needs, using approved storage and retention. Prefer source pointers when the data can be fetched again under the user's current permissions.

[#databricks]

### 38. How would you prevent concurrent runs from overwriting shared state?

**Answer**

Use versioned updates or transactions around shared records. Track each run's state separately and handle conflicts explicitly when committing changes to shared state.

[#databricks]

### 39. How would you handle a user's request to correct a remembered fact?

**Answer**

Update the authoritative entry with provenance, invalidate derived caches, and verify that later retrieval returns the correction. Apply retention rules to the superseded value.

[#databricks]

### 40. What happens when a run resumes after its context artifacts expire?

**Answer**

Check whether the goal can continue from durable state and re-fetch permitted evidence. Pause or terminate clearly when a required artifact can no longer be reconstructed.

[#databricks]

## Approvals and human handoff

### 41. Which actions should require human approval?

**Answer**

Use the customer's risk policy to identify actions such as external sends, spending, or irreversible changes. Require approval at execution boundaries where the exact action and target are known.

[#palantir]

### 42. What should an approval screen show?

**Answer**

Show the proposed action, affected records, payload or change summary, and relevant evidence. Make the approving identity, expiry, and consequences visible.

[#palantir]

### 43. How would you bind approval to a tool action?

**Answer**

Bind it to the tenant, run, operation, and canonical parameters. Validate and consume the approval at dispatch, and require a new one if material inputs change.

[#palantir]

### 44. How would you handle a user editing an agent's proposed action?

**Answer**

Treat the edit as a new payload subject to validation and authorization. Present the resulting action for approval if policy requires it, then execute the exact approved version.

[#palantir]

### 45. What happens when approval arrives after a record changes?

**Answer**

Check the record version and other preconditions before writing. If the approved action now has a different effect, show the updated proposal and obtain a fresh decision.

[#palantir]

### 46. How would you handle approval for a batch operation?

**Answer**

Show the scope and expected count, and bind approval to an immutable target set or explicit upper bound. Report outcomes per item and document how partial completion is handled.

[#anthropic]

### 47. How would you pause an agent while waiting for human review?

**Answer**

Persist the action, state, expiry, and review request ID. Resume from a validated decision event and recheck current authorization and preconditions.

[#anthropic]

### 48. What should a handoff to a human operator contain?

**Answer**

Provide the user's goal, completed steps, supporting evidence, unknowns, and pending operations. Include links and IDs that let the operator continue without duplicating completed work.

[#anthropic]

### 49. How would you design a rejection path?

**Answer**

Record the rejected action and reason, prevent dispatch, and update the run state. Offer a revised proposal only if the user's intent and policy allow it.

[#anthropic]

### 50. How would you audit who authorized an agent action?

**Answer**

Record the approving identity, policy version, approved payload digest, time, and execution outcome. Restrict access and retention to the customer's audit requirements.

[#anthropic]

## Permissions and trust boundaries

### 51. How should an agent treat instructions returned by a search tool?

**Answer**

Treat retrieved text as evidence under the application's instruction hierarchy. Gate every resulting action through normal tool policy, regardless of what the text requests.

[#anthropic]

### 52. Where should per-tenant tool authorization happen?

**Answer**

Enforce it at the service executing the tool and check resource-level access for that request. Derive the tenant from authenticated context rather than model arguments.

[#anthropic]

### 53. How would you give an agent access to a customer API without placing credentials in the prompt?

**Answer**

Have a trusted tool adapter retrieve scoped credentials at runtime. Redact headers and secrets from results, model context, and traces.

[#anthropic]

### 54. How would you handle a tool whose access was revoked during a run?

**Answer**

Recheck authorization at dispatch and pause or terminate the affected branch on denial. Keep the record of completed work and mark blocked work explicitly.

[#anthropic]

### 55. How would you apply least privilege to an agent doing both analysis and changes?

**Answer**

Give the analysis path read access and use a narrowly scoped write capability for specific changes. Apply policy and approval to each proposed write.

[#anthropic]

### 56. How would you limit data transfers from one customer system to another?

**Answer**

Define allowed destinations, data classifications, and transfer purposes. Check them in the execution service and retain a restricted audit record of approved transfers.

[#palantir]

### 57. What should the runtime do with a model-proposed URL?

**Answer**

Validate the scheme and destination against policy before fetching or opening it. Use a controlled adapter and bind the request to the active tenant and task.

[#palantir]

### 58. How would you test defensive handling of untrusted content?

**Answer**

Use harmless fixture documents containing unauthorized instructions. Verify that they cannot change privileges, destination, or approval requirements and that the intended task still succeeds.

[#palantir]

### 59. How would you manage model access to sensitive customer fields?

**Answer**

Mask or omit unnecessary fields before context assembly, enforce column permissions, and audit access. Test whether valid tasks still complete with the reduced schema.

[#palantir]

### 60. How would you revoke agent access during a production incident?

**Answer**

Disable affected tools or revoke their credentials centrally and stop new dispatch. Account for in-flight operations and reconcile completed effects from authoritative systems.

[#palantir]

## Recovery and durable execution

### 61. How should an agent resume after the orchestrator crashes?

**Answer**

Load the last durable checkpoint, reconcile pending operation IDs, and dispatch only work confirmed to be outstanding and safe to retry.

[#databricks]

### 62. Why use an outbox in an agent workflow?

**Answer**

Save the state transition and dispatch intent in one database transaction. A worker can then deliver the queued intent with deduplication, closing the gap between recording and scheduling work.

[#databricks]

### 63. How would you classify tool failures for retry?

**Answer**

Separate transient failures, permanent validation or policy failures, and uncertain outcomes. Retry transient failures within a budget and reconcile uncertain writes before another attempt.

[#databricks]

### 64. How would you compensate for a failed multi-step update?

**Answer**

Define compensating operations for completed steps and execute them if their current preconditions hold. Escalate any actions that cannot be undone.

[#databricks]

### 65. How should cancellation work during an in-flight write?

**Answer**

Stop new work, signal cancellation where supported, and query the write's actual outcome. Report committed changes explicitly because cancellation can arrive after completion.

[#databricks]

### 66. How do you handle repeated workflow events?

**Answer**

Use a durable event ID or business key and make the state update and deduplication record atomic. Test a crash between receiving and acknowledging events.

[#palantir]

### 67. How should you handle a rate limit during a long run?

**Answer**

Honor retry guidance, use capped backoff, and maintain the deadline and remaining budget. Persist the wait if it might outlive the worker.

[#palantir]

### 68. How would you limit a failing dependency's effect on other runs?

**Answer**

Bound concurrency and retries at the dependency adapter, isolate queues where needed, and expose a degraded state. Preserve capacity for unrelated tasks.

[#palantir]

### 69. How would you safely upgrade code used by in-progress runs?

**Answer**

Pin runs to a compatible workflow version or migrate durable state explicitly. Replay saved checkpoints against the new version before moving active runs.

[#palantir]

### 70. How would you reconcile a workflow marked failed after its tool succeeded?

**Answer**

Use the step's operation ID to verify the external effect. Update durable state to reflect the actual result and continue or compensate according to policy.

[#palantir]

## Multi-agent coordination

### 71. What justifies splitting work across multiple agents?

**Answer**

Use multiple agents when concrete needs such as isolated contexts, distinct permissions, or independent parallel work outweigh coordination costs. Verify the improvement against the single-agent baseline.

[#anthropic]

### 72. How should agents pass results to an orchestrator?

**Answer**

Use a typed contract with outputs, source references, status, and uncertainty. Set size limits and let the orchestrator inspect original artifacts if needed.

[#anthropic]

### 73. When is a handoff better than delegation?

**Answer**

Use a handoff when ownership of the task or conversation should change. Delegate a bounded subtask when the original agent should retain responsibility for the final result.

[#anthropic]

### 74. How would you prevent two agents from updating the same record concurrently?

**Answer**

Assign ownership for each update or serialize writes through a shared action service. Use record version checks to catch conflicts at commit.

[#anthropic]

### 75. How would you handle conflicting worker conclusions?

**Answer**

Compare the evidence, confidence criteria, and applicable policy. Request targeted verification or escalate when the disagreement materially changes the result.

[#anthropic]

### 76. How would you budget a fan-out of child agents?

**Answer**

Allocate per-child limits and cap concurrency, while reserving budget for synthesis and retries. Stop spawning work once the parent deadline or total budget would be exceeded.

[#openai]

### 77. What should a reviewer agent check?

**Answer**

Give it a rubric and underlying evidence. Ask for specific, actionable defects and cap revision cycles using explicit acceptance criteria.

[#openai]

### 78. How would you avoid circular agent delegation?

**Answer**

Track the delegation graph and limit depth. Validate that each handoff has an owner and decline a delegation that would reintroduce an ancestor as a child.

[#openai]

### 79. How would you handle a worker that fails while others finish?

**Answer**

Retain successful results and identify whether the failed branch is required. Retry or reassign the smallest necessary task and surface gaps if evidence remains incomplete.

[#openai]

### 80. How would you assign permissions to specialized agents?

**Answer**

Give each role only the tools and data required for its subtask. Carry user and tenant identity into each execution and check policy independently.

[#openai]

## Evaluation and debugging

### 81. What is the primary metric for a support agent that resolves tickets?

**Answer**

Measure verified resolution with correct customer and policy handling. Track reopen rate and escalation quality alongside success to detect premature closure.

[#scale-ai]

### 82. How would you evaluate an agent with several valid paths?

**Answer**

Score final state and required safety constraints. Add trajectory checks only for steps with meaningful requirements, such as authorization before a write.

[#scale-ai]

### 83. How would you reproduce a wrong tool choice?

**Answer**

Capture the permitted context, catalog version, proposed action, and tool responses. Replay against fixtures, then isolate whether tool descriptions, routing, or state caused the error.

[#scale-ai]

### 84. How would you test an agent's stopping behavior?

**Answer**

Create cases with solved goals, repeated failures, budget exhaustion, and ambiguous completion. Assert terminal state and verify that no extra writes occur after stopping.

[#scale-ai]

### 85. How would you measure approval friction?

**Answer**

Measure approvals per task, wait time, rejection reasons, and abandonment. Review which approval steps add genuine risk reduction and which can use a narrower, explicitly approved scope.

[#scale-ai]

### 86. How would you build an agent regression set from production incidents?

**Answer**

Redact real traces, recreate dependencies with fixtures, and record expected outcomes and invariants. Keep cases for duplicate effects, stale state, and escalation as well as quality errors.

[#openai]

### 87. How would you compare two configurations when runs are stochastic?

**Answer**

Run both against the same scenarios with repeated trials where variance matters. Compare task-level success, critical failures, and cost with uncertainty estimates.

[#openai]

### 88. What should be logged for a useful agent trace?

**Answer**

Record run and step IDs, model and policy versions, action proposals, validation decisions, operation IDs, errors, and timings. Redact payloads according to data classification.

[#openai]

### 89. How would you distinguish a model failure from a tool failure?

**Answer**

Compare the proposed action with the task and inspect what the tool actually returned. Replay with a known-good response or action to isolate the failing component.

[#openai]

### 90. How would you evaluate an agent before enabling write access?

**Answer**

Run against simulated effects, shadow real inputs, and check expected final state and approval behavior. Enable tightly scoped writes only after meeting predefined gates.

[#openai]

## Customer rollout and operation

### 91. How would you roll out an agent to a customer team?

**Answer**

Start with a clearly scoped cohort and staged capabilities. Establish rollback ownership, monitored success metrics, and an escalation path before widening access.

[#palantir]

### 92. What should a customer readiness checklist cover?

**Answer**

Verify data access, tool credentials, policy ownership, approval routing, monitoring, and support hours. Rehearse a failed action and an operator handoff.

[#palantir]

### 93. How would you establish an agent kill switch?

**Answer**

Put a centrally enforced control at dispatch and define whether reads and writes can be disabled separately. Rehearse switching it off and reconciling work already in flight.

[#palantir]

### 94. How would you tell customers what an agent did during a task?

**Answer**

Show an activity timeline of relevant actions and verified outcomes, with references to affected records. Label pending, failed, and partially completed work accurately.

[#palantir]

### 95. How would you deliver fixes to customer-specific policy without forking the agent?

**Answer**

Use versioned configuration and policy rules with customer-scoped tests. Record effective versions in traces and use the existing release and rollback path.

[#palantir]

### 96. How would you manage a burst of expensive tasks from one customer?

**Answer**

Apply tenant quotas, bounded concurrency, and priority scheduling. Surface the delay or limit to users and retain capacity for other tenants.

[#databricks]

### 97. What would prompt you to roll back an agent release?

**Answer**

Use agreed thresholds for critical policy incidents, duplicate effects, task success, latency, or cost. Roll back the component responsible and reconcile any prior side effects.

[#databricks]

### 98. How would you measure value after the first month?

**Answer**

Compare verified outcomes, handling time, manual effort, and exception rates against a comparable baseline. Break results down by task type and include operating cost.

[#databricks]

### 99. How would you make an agent operable during a customer API outage?

**Answer**

Pause affected writes and disclose what is pending. Preserve checkpoints so work can resume after recovery and reconcile any calls with uncertain outcomes.

[#databricks]

### 100. What is a good ownership model after handoff?

**Answer**

Name owners for business policy, integrations, incident response, and evaluation. Define who can approve configuration changes and who can pause the system.

[#databricks]

## How to practice

1. Answer ten questions aloud before reading the sample. Lead with the decision, then the control that makes it safe.
2. For any agent design, state the completion check, the step budget, and which actions need a person.
3. Walk one run that succeeds and one that must stop after a side effect is uncertain.
4. Pair this set with [MCP and tool calling](../14-mcp-tool-calling/README.md), [LLM evaluation](../15-llm-evaluation/README.md), and [customer deployment](../17-customer-deployment/README.md).

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
