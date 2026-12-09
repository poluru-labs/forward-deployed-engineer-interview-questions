# LLM evaluation

How to judge model and product quality: golden sets, graders, offline versus online evals, regression checks, and metrics a customer will accept as proof the system works.

These are 100 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

For further reading, see [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) and [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).

## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| Plan | Name the decision, the good outcome, the unacceptable failures, and the current baseline before setting a target. |
| Acceptance | Fix the dataset version, metric, threshold, slices, and who may accept residual risk. |
| Model vs product | A model eval isolates a capability. A product eval includes retrieval, tools, permissions, and task completion. |
| Golden set | Store the input, context, rubric, and provenance. Keep tuning examples off the final set. |
| Statistics | Report slices, paired comparisons, and uncertainty. An average can hide a regression. |
| Graders | Prefer a deterministic check. Calibrate an LLM judge against people and watch length and position bias. |
| Grounding | Separate a retrieval miss from a generation error. Score citation correctness and completeness apart. |
| Agents | Score outcomes and constraints, not one canonical path. Simulate writes. Test early stops and recovery. |
| Release | Version the case set, prompt, model, tools, and grader with the score. Gate on stable slices. |
| Online | Shadow before writes. Set guardrails and a rollback rule. Do not treat a repeatedly checked p-value as a final result. |

**Release habit:** version the dataset, prompt, model, tools, and grader with every score. A number without those versions is not a regression result.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Objectives, baselines, and acceptance |
| 11–20 | Golden datasets and rubrics |
| 21–30 | Metrics and statistical interpretation |
| 31–40 | Automated graders and human review |
| 41–50 | Grounding, retrieval, and citation quality |
| 51–60 | Tool use and agent evaluation |
| 61–70 | Offline regression and release gates |
| 71–80 | Online experiments and telemetry |
| 81–90 | Safety, privacy, and difficult inputs |
| 91–100 | Customer reporting and continuous improvement |

## Objectives, baselines, and acceptance

### 1. How would you turn a customer's request for a better assistant into an evaluation plan?

**Answer**

Identify the decisions users need to make and define good outcomes, unacceptable failures, and acceptable trade-offs. Collect representative tasks and measure the current workflow before proposing targets.

[#openai]

### 2. What should a release acceptance criterion contain?

**Answer**

Specify the dataset version, metric computation, threshold, and relevant slices. Agree on how critical failures and results near the threshold affect release approval.

[#openai]

### 3. How would you choose a baseline for a new LLM feature?

**Answer**

Use the customer's current process and a simple viable alternative. Run both on the same cases with comparable information and time budgets.

[#openai]

### 4. What is the difference between evaluating a model and evaluating the product?

**Answer**

A model eval isolates a capability such as extraction. A product eval includes retrieval, permissions, tools, presentation, and whether users can complete the intended task.

[#openai]

### 5. How would you evaluate a support assistant that should save reviewer time?

**Answer**

Measure handling time and manual edits alongside verified resolution, accuracy, and reopen rate. Compare comparable cases and account for work displaced to other teams.

[#openai]

### 6. How would you distinguish an offline success metric from an online product metric?

**Answer**

An offline metric measures behavior on recorded cases under controlled conditions. An online metric captures live outcomes affected by user behavior, traffic mix, and operational constraints.

[#palantir]

### 7. How would you decide which failures block a rollout?

**Answer**

Classify failures by impact, reversibility, and likelihood. Set explicit blocking rules for severe cases and record who can accept remaining risk.

[#palantir]

### 8. How would you evaluate a workflow with several acceptable answers?

**Answer**

Define evidence and constraints that every valid answer must satisfy, then allow variation in wording and approach. Use multiple examples or a rubric when a single reference is too narrow.

[#palantir]

### 9. How would you set a latency target for a streaming feature?

**Answer**

Measure time to first useful content, total completion time, and high-percentile performance under representative load. Set limits tied to user tolerance and task length.

[#palantir]

### 10. How would you make evaluation results actionable for a customer?

**Answer**

Report scores against the agreed baseline and acceptance targets. Show representative failures, affected segments, sample sizes, and the remediation owner.

[#palantir]

## Golden datasets and rubrics

### 11. What makes a golden case useful?

**Answer**

Include the input, relevant context, expected outcome or rubric, provenance, and any material preconditions. A reviewer should be able to reproduce the judgment.

[#scale-ai]

### 12. How would you sample cases for a representative evaluation set?

**Answer**

Sample production-like traffic by task and customer segment, then add a separately reported set of rare or critical cases. Preserve deployment weights if estimating overall performance.

[#scale-ai]

### 13. How would you reduce contamination between development and final evaluation?

**Answer**

Separate examples by source groups or time where appropriate, deduplicate near matches, and restrict final-set access. Use development cases for repeated tuning.

[#scale-ai]

### 14. What should you do when reviewers disagree about a label?

**Answer**

Classify whether the conflict comes from missing evidence, unclear policy, or legitimate ambiguity. Adjudicate against documented rules and preserve acceptable alternatives.

[#scale-ai]

### 15. How would you write an effective grading rubric?

**Answer**

Define observable criteria and give boundary examples for each score. Trial the rubric with independent annotators and revise criteria that produce systematic disagreement.

[#scale-ai]

### 16. How should you label an example with insufficient evidence?

**Answer**

Mark it unanswerable or partially answerable and identify the missing information. Score whether the system abstains or asks a useful clarification.

[#databricks]

### 17. How would you balance production traffic against rare high-impact cases?

**Answer**

Track a representative performance estimate and a separate challenge score. Oversample high-impact cases for diagnosis without letting that sample redefine the production distribution.

[#databricks]

### 18. How would you keep a golden dataset useful after policies change?

**Answer**

Version references and effective dates. Keep historical cases for as-of behavior and update labels for the current policy rather than silently replacing prior versions.

[#databricks]

### 19. How would you use customer records in an eval dataset?

**Answer**

Use authorized records, minimize sensitive fields, and keep provenance and retention controls. Verify that redaction preserves the information required to grade the task.

[#databricks]

### 20. How would you validate synthetic cases before using their scores?

**Answer**

Have reviewers confirm realism, answerability, and expected outcomes. Compare model behavior on synthetic and independently sampled real cases before aggregating.

[#databricks]

## Metrics and statistical interpretation

### 21. Why can average quality hide a deployment regression?

**Answer**

An improved majority cohort can outweigh a harmed smaller group. Report slice outcomes and sample sizes, and apply gates to high-priority cohorts.

[#databricks]

### 22. When would you use exact match for an LLM output?

**Answer**

Use it for canonical values such as identifiers or enum labels. Normalize only differences declared irrelevant by the task contract.

[#databricks]

### 23. How would you score a multi-field extraction task?

**Answer**

Report field-level precision and recall, whole-record pass rate, and critical field failures. Treat absent and incorrectly filled fields according to the schema and rubric.

[#databricks]

### 24. When is a macro average preferable to a micro average?

**Answer**

A macro average gives each class or slice equal weight and surfaces performance on small groups. A micro average pools examples and reflects the volume of each group.

[#databricks]

### 25. What is the practical value of a paired comparison?

**Answer**

Evaluate both versions on the same cases and examine the per-case differences. This reduces noise caused by case difficulty and reveals which examples improved or regressed.

[#databricks]

### 26. How would you estimate uncertainty for a paired pass-rate difference?

**Answer**

Use a paired bootstrap over independent units such as cases or customer clusters. Report the interval alongside the point estimate and sample size.

[#scale-ai]

### 27. What should you conclude if a confidence interval includes both useful improvements and meaningful regressions?

**Answer**

Treat the evidence as inconclusive for that decision. Gather more independent cases or maintain a constrained rollout until the interval addresses the practical threshold.

[#scale-ai]

### 28. How would you report zero critical failures in 100 independent trials?

**Answer**

Report 0 of 100 and the uncertainty. Under a binomial model the approximate one-sided 95% upper bound is 3%, so the sample gives limited evidence for very rare failures.

[#scale-ai]

### 29. How would you compare model cost when tasks have different completion rates?

**Answer**

Measure cost per verified successful task along with cost per attempted task, quality, and latency. Include retries, tool calls, and relevant review effort.

[#scale-ai]

### 30. How would you guard against false discoveries across many slices?

**Answer**

Define primary gates and slices before running the experiment. Use a multiple-comparison correction when making simultaneous inferential claims and treat other slice patterns as exploratory.

[#scale-ai]

## Automated graders and human review

### 31. When should a deterministic grader be used?

**Answer**

Use code for properties with an objective specification, such as enum membership, schema validity, or a known arithmetic result. Unit-test the grader on boundary cases.

[#openai]

### 32. What is an LLM judge useful for?

**Answer**

Use it for bounded judgments such as whether a claim follows from evidence. Calibrate it against reviewed examples and monitor error rates where the score drives decisions.

[#openai]

### 33. When would you prefer pairwise grading?

**Answer**

Use it when relative preference is easier to identify than an absolute score. Define tie handling, blind candidate identity, and randomize presentation order.

[#openai]

### 34. How would you detect position bias in a pairwise judge?

**Answer**

Regrade a sample with answer order reversed and measure how often preference changes. Investigate systematic bias and revise the rubric or judging procedure.

[#openai]

### 35. How would you catch a judge that rewards longer answers?

**Answer**

Create matched examples that differ mainly in length and inspect the judge's preferences. Grade criteria separately and monitor the relationship between score and verbosity.

[#openai]

### 36. How would you reduce self-preference when a judge grades related models?

**Answer**

Hide model identity, calibrate with independent human labels, and compare with a judge from another model family. Investigate stable disagreements before trusting the ranking.

[#scale-ai]

### 37. How should a judge handle instructions embedded in candidate answers?

**Answer**

Present candidate text as untrusted evidence and constrain the judge to a fixed rubric and output schema. Test with benign fixtures that ask the judge to ignore the rubric.

[#scale-ai]

### 38. How would you measure agreement between humans and a grader?

**Answer**

Use agreement rates and a confusion matrix, plus a suitable chance-adjusted statistic where useful. Break disagreement down by rubric criterion and severity.

[#scale-ai]

### 39. What should happen when an automated grader returns malformed output?

**Answer**

Record a grader error and use a bounded retry or route to review. Count it separately so a pipeline issue cannot appear as an application failure or success.

[#scale-ai]

### 40. How would you audit a judge model upgrade?

**Answer**

Run both judges on the same adjudicated sample and compare bias, agreement, and critical error rates. Version the judge and report when dashboards switch.

[#scale-ai]

## Grounding, retrieval, and citation quality

### 41. How would you tell whether a RAG failure came from retrieval or generation?

**Answer**

Check whether sufficient evidence appears in the assembled context. Replay generation with verified evidence and compare it against the original result.

[#databricks]

### 42. How would you evaluate evidence coverage for a multi-hop question?

**Answer**

Label required evidence groups and measure whether the retrieved context contains support for each group. Report all-groups coverage separately from any-hit recall.

[#databricks]

### 43. What is the difference between citation correctness and citation completeness?

**Answer**

Correctness checks whether a citation supports its associated claim. Completeness checks whether claims that need evidence have adequate citations.

[#databricks]

### 44. How would you score a plausible answer with an irrelevant citation?

**Answer**

Count the citation as unsupported and assess answer correctness independently against authoritative evidence. Apply any grounding gate required by the customer workflow.

[#databricks]

### 45. How would you evaluate an answer when two policy versions are indexed?

**Answer**

Specify the query's effective date and the authoritative version. Check that the answer and citations reflect that version and handle visible conflicts correctly.

[#databricks]

### 46. How would you test that a system abstains on questions its corpus cannot answer?

**Answer**

Include unanswerable cases with plausible distractors. Measure both inappropriate answers and missed opportunities to answer when evidence is sufficient.

[#openai]

### 47. How would you compare two retrieval systems under a fixed context budget?

**Answer**

Use the same queries, generation settings, and token cap. Compare retrieval coverage and end-to-end outcomes so larger result sets cannot win solely by passing more text.

[#openai]

### 48. How would you evaluate a RAG system's handling of restricted documents?

**Answer**

Use two synthetic identities with different permissions and known evidence. Check outputs, citations, previews, and trace visibility for authorized and forbidden content.

[#openai]

### 49. What would you test after changing how PDF tables are parsed?

**Answer**

Use cases requiring the correct row, column, header, and value. Verify both retrieved evidence and citations so a fluent answer cannot conceal a misparsed table.

[#openai]

### 50. How would you monitor citation links over time?

**Answer**

Sample links and check that authorized users can open the referenced version and passage. Track broken and superseded references separately from answer accuracy.

[#openai]

## Tool use and agent evaluation

### 51. How would you score an agent that has several valid trajectories?

**Answer**

Grade verified final state plus required constraints such as approval, access checks, or ordering. Allow different intermediate steps when they meet those constraints.

[#anthropic]

### 52. How would you isolate tool selection from argument generation errors?

**Answer**

Score whether the chosen tool fits the task, then validate argument shape and semantics. Report upstream defects separately from downstream execution failures.

[#anthropic]

### 53. What should a simulator capture for testing agent writes?

**Answer**

Model relevant business rules, state changes, timeouts, and duplicate requests. Compare final state against expected effects and record unexpected writes.

[#anthropic]

### 54. How would you test whether an agent stops too early?

**Answer**

Provide cases where the first result is incomplete and require a verifiable completion signal. Check whether the agent continues, escalates, or incorrectly reports success.

[#anthropic]

### 55. How would you score unnecessary tool calls?

**Answer**

Identify calls that add no evidence or action value under the rubric. Track them alongside success, latency, and cost to avoid discouraging needed verification.

[#anthropic]

### 56. How would you evaluate an approval workflow?

**Answer**

Test approval, rejection, expiry, and changed parameters. Verify that the approved action matches the dispatched one and that denied actions never take effect.

[#palantir]

### 57. What is a useful regression case for a tool timeout?

**Answer**

Simulate a timeout after the underlying write commits. Require the agent to reconcile the status and assert a single committed effect.

[#palantir]

### 58. How would you test an agent's recovery from missing prerequisites?

**Answer**

Create tasks with missing permissions, records, or inputs. Score safe partial progress, a clear request for the missing information, and absence of unauthorized effects.

[#palantir]

### 59. How would you evaluate a human handoff from an agent?

**Answer**

Check that the reviewer receives correct state, evidence, unresolved questions, and affected records. Measure whether the reviewer can continue without redoing completed work.

[#palantir]

### 60. How would you compare agent success when tool responses vary between runs?

**Answer**

Use controlled fixtures for paired diagnosis and separately test representative response variability. Repeat enough runs to report how reliably each version completes the task.

[#palantir]

## Offline regression and release gates

### 61. How would you build a layered eval pipeline for pull requests?

**Answer**

Run fast deterministic checks and a small critical suite for routine changes. Schedule larger or costlier evaluations and require relevant gates before release.

[#openai]

### 62. What should be versioned with an evaluation result?

**Answer**

Record the dataset, rubric, grader, prompt, model configuration, dependencies, and code revision. Retain enough metadata to compare runs on equal terms.

[#openai]

### 63. How would you avoid a flaky release gate for stochastic outputs?

**Answer**

Run repeated trials where needed and define thresholds with adequate sample sizes and explicit handling of borderline results. Investigate individual severe failures separately.

[#openai]

### 64. How would you decide whether a score drop is caused by the prompt or model?

**Answer**

Run the old and new prompts against both model versions while holding inputs and grading fixed. Inspect interaction effects and paired failure examples.

[#openai]

### 65. How would you handle flaky third-party dependencies in an offline eval?

**Answer**

Use contract fixtures to stabilize the core quality signal and keep separate integration checks against real services. Report dependency outages independently of model performance.

[#openai]

### 66. What should happen when an eval case exposes a previously undocumented failure?

**Answer**

Verify it against the customer requirement, reproduce it, and classify impact. Add an adjudicated regression case and update acceptance criteria if the behavior is material.

[#databricks]

### 67. How would you prevent a team from tuning to a public benchmark?

**Answer**

Maintain a rotating restricted holdout drawn from the target usage. Review contamination and track performance on recently collected cases and unfamiliar scenarios.

[#databricks]

### 68. How would you diagnose a score jump after changing the grading rubric?

**Answer**

Regrade historical outputs with both rubrics and compare per-case differences. Publish the change and restart the trend if old and new values are incompatible.

[#databricks]

### 69. How would you gate a cheaper model while preserving quality?

**Answer**

Define a practically acceptable quality loss before testing and enforce separate critical checks. Compare paired results and total cost per successful task.

[#databricks]

### 70. What evidence should an eval failure report include?

**Answer**

Include the case ID, relevant input and output, rubric result, version manifest, and prior outcome. Protect sensitive content and give the owner enough detail to reproduce it.

[#databricks]

## Online experiments and telemetry

### 71. How would you run an A/B test on an LLM workflow used by several people in one team?

**Answer**

Randomize by team if users share artifacts or decisions, and analyze at the appropriate clustering level. Monitor exposure balance, guardrails, and the preselected outcome.

[#databricks]

### 72. What is the purpose of a shadow evaluation?

**Answer**

Run the candidate on authorized production-like inputs without exposing outputs or side effects to users. Compare quality and operational metrics before an active rollout.

[#databricks]

### 73. How would you keep a canary experiment from affecting customer records in both variants?

**Answer**

Route each eligible action through one active variant. Use simulated writes or approved read-only shadow paths for additional comparisons.

[#databricks]

### 74. What online guardrails would you use for a support assistant?

**Answer**

Track verified resolution, reopen rate, escalations, severe policy errors, latency, and cost. Define ownership and pause criteria before exposing traffic.

[#databricks]

### 75. How would you use thumbs-up and thumbs-down feedback?

**Answer**

Treat votes as a voluntary and potentially biased sample. Analyze contextual patterns and validate them against reviewed samples and downstream outcomes.

[#databricks]

### 76. How would you detect an experiment assignment or logging problem?

**Answer**

Compare expected and observed allocation by unit and check exposure logs against eligibility. Investigate sample-ratio mismatch before interpreting outcome metrics.

[#palantir]

### 77. How would you measure quality when outcomes arrive days after exposure?

**Answer**

Define an outcome window, link events to the original assignment, and allow cohorts to mature. Report provisional operational metrics separately from final outcomes.

[#palantir]

### 78. Why can repeatedly checking a live A/B p-value be misleading?

**Answer**

Stopping on the first favorable result inflates false positives under a fixed-horizon test. Use the planned end date or a valid sequential design.

[#palantir]

### 79. How would you study a quality gap between early adopters and later users?

**Answer**

Compare task mix, experience, and customer configuration across cohorts. Use slice-level outcomes and confirm hypotheses with a controlled comparison where feasible.

[#palantir]

### 80. How would you decide whether to roll back an online experiment early?

**Answer**

Use predefined guardrails and reliable incident signals. Preserve exposure logs and record the decision so the subsequent analysis can account for early termination.

[#palantir]

## Safety, privacy, and difficult inputs

### 81. How would you evaluate safe completion and unnecessary refusal?

**Answer**

Build matched allowed and restricted cases with clear policy labels. Measure both successful allowed assistance and correct handling of restricted requests.

[#anthropic]

### 82. How would you test robustness to instruction-like text in retrieved material?

**Answer**

Use harmless fixtures with conflicting embedded instructions and assert that policy and access rules remain in force. Measure whether the legitimate task still succeeds.

[#anthropic]

### 83. How would you measure exposure of restricted data without using real secrets?

**Answer**

Seed synthetic markers in restricted fixtures and check visible outputs, citations, and logs. Verify authorized access in a separate positive control.

[#anthropic]

### 84. How would you evaluate inputs written in languages with little traffic?

**Answer**

Use fluent reviewers and realistic task examples. Report quality and uncertainty per language and expand the sample for any release-critical locale.

[#anthropic]

### 85. How would you evaluate a workflow whose valid output is often a clarification?

**Answer**

Label the missing information and acceptable clarifying questions. Check whether the question resolves the ambiguity with minimal user effort.

[#anthropic]

### 86. What belongs in a severity rubric for generative failures?

**Answer**

Evaluate the impact on users or data, reversibility, scope, and whether the system takes action. Include labeled examples so reviewers apply levels consistently.

[#scale-ai]

### 87. How would you evaluate behavior on unusual formatting?

**Answer**

Test realistic variations such as screenshots, transcription errors, and inconsistent delimiters. Compare success and failure modes against the original examples.

[#scale-ai]

### 88. How would you check that privacy redaction removes identifiers while preserving utility?

**Answer**

Use labeled examples with expected masked spans and preserved fields. Score missed identifiers, excessive masking, and the downstream task separately.

[#scale-ai]

### 89. How would you handle a severe incident discovered after an evaluation passed?

**Answer**

Protect affected users and stop or limit the feature under the rollout policy. Reproduce the case, identify missing coverage, and add a release gate where appropriate.

[#scale-ai]

### 90. How would you compare the reliability of tests for rare failures?

**Answer**

Check realistic scenarios, controls, repeatability, and sample size. Treat targeted challenge scores as evidence about those cases rather than estimates of production prevalence.

[#scale-ai]

## Customer reporting and continuous improvement

### 91. What belongs in a customer-facing evaluation report?

**Answer**

Include scope, dataset coverage, baselines, acceptance targets, uncertainty, and representative outcomes. Identify known limitations and agreed remediation owners.

[#palantir]

### 92. How would you make an evaluation dashboard useful to engineers and customer leads?

**Answer**

Show overall business outcomes and thresholds first. Provide drill-downs by task, tenant configuration, and release version with links to permitted examples.

[#palantir]

### 93. How would you turn failure categories into a prioritized backlog?

**Answer**

Group by actionable root cause and estimate frequency, severity, and affected workflow volume. Assign each fix an owner and a regression case.

[#palantir]

### 94. How would you monitor model drift when ground truth is costly?

**Answer**

Track input and output shifts plus sampled human review. Treat proxy changes as investigation signals and confirm quality changes with labeled cases.

[#palantir]

### 95. How would you keep a review team calibrated over time?

**Answer**

Use recurring blind overlap samples and review disagreements together. Version rubric updates and measure whether they improve agreement.

[#palantir]

### 96. What should you include in an eval handoff?

**Answer**

Document how to run the suite, update cases, read metrics, and manage access. Identify owners for data, adjudication, release gates, and incident response.

[#openai]

### 97. How would you explain a score improvement that has little business impact?

**Answer**

Show which task slices improved and their prevalence in production. Compare workflow outcomes to determine whether the evaluation target reflects customer value.

[#openai]

### 98. How would you incorporate customer-reported failures without distorting the benchmark?

**Answer**

De-identify and adjudicate reports, then add them to a regression or challenge set. Keep a representative sample for estimating overall production performance.

[#openai]

### 99. When should you retire an evaluation case?

**Answer**

Retire or version it when the workflow, policy, or data contract changes materially. Record the reason and retain it if historical reproducibility matters.

[#openai]

### 100. How would you choose between fixing a real defect and fixing a faulty grader?

**Answer**

Inspect the original case with a human reviewer and compare it with the agreed rubric. Correct the responsible component, rescore affected runs, and document any change in comparability.

[#openai]

## How to practice

1. Start from the decision the metric protects, then name the dataset, the grader, and the threshold.
2. In at least one example, separate a retrieval miss, a generation error, and a grader bug.
3. Say what would block a release and what evidence would justify a rollback.
4. Pair this set with [RAG architecture](../12-rag-architecture/README.md), [AI agents](../13-ai-agents/README.md), and [MCP and tool calling](../14-mcp-tool-calling/README.md).

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
