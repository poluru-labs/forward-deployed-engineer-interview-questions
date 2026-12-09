# LLM evaluation

How to judge model and product quality: golden sets, graders, offline versus online evals, regression checks, and metrics a customer will accept as proof the system works.

These are original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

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

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
