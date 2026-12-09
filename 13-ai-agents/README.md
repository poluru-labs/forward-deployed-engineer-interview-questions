# AI agents

Agent loops, tool use, planning, memory, human approval, and failure modes when an agent acts inside a customer's systems.

These are original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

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

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
