# Scale AI

## 50 Forward Deployed Engineer interview questions and answers

Questions 1–12 paraphrase prompts, follow-ups and topics from two public interview accounts. Questions 13–50 are original practice exercises. All answers are illustrative. Use your own experience for behavioral questions. The numbering follows a study order because the reports provide no reliable frequency ranking.

| Questions | Focus |
| --- | --- |
| 1–12 | [Reported interview topics](#reported-interview-topics) |
| 13–20 | [Coding and debugging practice](#coding-and-debugging-practice) |
| 21–30 | [Data quality and expert review practice](#data-quality-and-expert-review-practice) |
| 31–40 | [Model and agent evaluation practice](#model-and-agent-evaluation-practice) |
| 41–50 | [Customer deployment and ownership practice](#customer-deployment-and-ownership-practice) |

## Reported interview topics

The [Aced interview account][aced] describes an end-to-end project discussion (question 1). The [Frontend101 account][frontend] covers questions 2–12, including a customer pilot and stakeholder roleplay. Interview formats can vary by team.

### 1. Walk me through something you built end to end.

**Answer**

I owned a review queue for support agents. I watched agents reconcile two spreadsheets, built an importer and a screen that showed the source beside each draft, then piloted it with one shift. When agents kept reopening completed cases, I traced the problem to duplicate imports and added a stable case ID. I tracked reopen rates after rollout.

### 2. How do you handle travel and rapid prototyping with a customer?

**Answer**

Give your real availability. For example, “I can spend the first week onsite and return for launch. I’d use the first visit to shadow operators, collect representative cases and demo one workflow before leaving. Between visits, I’d schedule short reviews with the operator who owns acceptance.”

### 3. How would you turn documents into searchable chunks under an embedding API quota?

**Answer**

Split by heading, then by token limit. Keep the source version, section, permissions and chunk position. Batch by token count and throttle against both request and token budgets. For rate limits, honor the server’s retry delay when present, otherwise use capped exponential backoff with jitter. Publish a document version only after every required chunk is indexed.

### 4. How do you resume an import after bad records and partial batch failures?

**Answer**

Give each item a stable key and persist its outcome. Quarantine malformed inputs with a reason, record successful writes and retry transient failures only. If the worker crashes between a write and its checkpoint, an upsert using the same key prevents duplicates. Reconcile successful, pending and quarantined counts against the input.

### 5. How would you parse a streamed model response that can request tools?

**Answer**

Separate text events from tool events. Buffer argument fragments by call ID and parse only when the call is complete. Validate the tool name, argument schema and user permissions before execution. On an incomplete stream, discard uncommitted calls and return a fixed message explaining that the action was never submitted.

### 6. A customer has SQL tables, file drops and an unreliable API. How would you deliver a pilot in 30 days?

**Answer**

In week one, agree on one decision and map a sample case across all three sources. In week two, deliver a read-only view using snapshots. In week three, add incremental updates, reconciliation and failure alerts. In week four, run alongside the existing process, test recovery and decide with operators whether to expand.

### 7. What would you ask business and engineering leads in the first 48 hours?

**Answer**

Ask the business lead to replay the last difficult case. Who made the decision, what did a mistake cost and how long did it take? Ask engineering which source wins when fields conflict, how identifiers change and who grants access. Leave with a sample input, an agreed output and named owners for unresolved dependencies.

### 8. What can wait until after a day-14 pilot?

**Answer**

For a supervised pilot, use a scheduled export, one team and manual exception review. Keep access controls, traceability and a way to stop the pilot from day one. Before unattended production, demonstrate recovery from an interrupted load, alert the right owner on stale data and rehearse rollback.

### 9. How would you integrate Scale with a customer’s isolated legacy environment?

**Answer**

First establish which connections and data transfers the customer permits. For a private network, run a connector near the source with a scoped service identity. For a disconnected environment, agree on an approved offline exchange or flag the dependency as blocked. Map sign-in groups to application roles and expose last successful sync time in the UI.

### 10. A VP asks why the deployment slipped. What do you say?

**Answer**

“We missed Friday’s launch because our test feed omitted cancellations. I should have verified that earlier. Launching now could put closed cases back in the queue. We can continue the read-only pilot today. Tomorrow at noon I’ll share the replay results and confirm whether we can enable writes.”

### 11. Tell me about a time you shipped with incomplete requirements.

**Answer**

A team asked for a quality dashboard but disagreed about what counted as an error. I built a view of disputed cases with the original evidence and both reviewers’ decisions. After one calibration session, we agreed on three error categories and shipped a weekly report with links back to each case.

### 12. How did you respond when a customer requested an unsafe shortcut?

**Answer**

A sponsor wanted to skip review to clear a backlog. I showed two cases where the draft changed a customer commitment. We automated routing and formatting while keeping commitments subject to approval. We measured queue age and incorrect commitments together before considering further automation.

## Coding and debugging practice

The [Aced account][aced] mentions algorithms and debugging in a large repository. The exercises below use original data-processing scenarios.

### 13. How would you start debugging a failing test in a large unfamiliar repository?

**Answer**

Run the smallest failing test and write down the first unexpected value. Trace one input from the test fixture through the public entry point. Compare it with a nearby passing case, change one variable and repeat. Add a regression test at the boundary where the behavior diverges.

### 14. A job says it processed 10,000 rows, but reviewers see 9,800. Where do you look?

**Answer**

Compare distinct IDs at ingestion, validation, persistence and display using the same snapshot and permissions. If 150 rows repeat existing IDs and 50 failed validation, the counts reconcile. If all 10,000 persisted, inspect queue filters and pagination before replaying anything.

### 15. Given timestamped annotations, how do you keep the latest revision per task and reviewer?

**Answer**

Use a dictionary keyed by task and reviewer. Compare UTC timestamps and use a numeric revision as the tie-breaker. Assume each revision identifies one immutable record. One pass takes expected O(n) time and O(k) memory for k distinct pairs.

```python
def latest_reviews(rows):
    latest = {}
    for row in rows:
        key = (row["task_id"], row["reviewer_id"])
        version = (row["timestamp"], row["revision"])
        if key not in latest or version > latest[key][0]:
            latest[key] = (version, row)
    return {key: row for key, (_, row) in latest.items()}
```

### 16. How would you merge overlapping reviewer activity intervals?

**Answer**

Sort intervals by start time. Extend the current end when the next interval overlaps, otherwise emit the current interval and start another. For [1, 5], [3, 7] and [9, 10], the total active duration is seven time units. Sorting dominates at O(n log n).

### 17. How would you sample 100 records uniformly from a stream of unknown length?

**Answer**

Keep the first 100 records. For record i, counting from one, draw an integer uniformly from 1 through i. If it is at most 100, replace that slot. Each record has probability 100/i of being retained after i ≥ 100 records. For a shorter stream, return every record.

### 18. How would you find tasks that have fewer than two independent reviews in SQL?

**Answer**

Start from tasks so unreviewed items survive. Join only completed reviews and count distinct reviewers. A second submission from the same person must still count as one.

```sql
SELECT t.id
FROM tasks AS t
LEFT JOIN reviews AS r
  ON r.task_id = t.id AND r.status = 'completed'
GROUP BY t.id
HAVING COUNT(DISTINCT r.reviewer_id) < 2;
```

### 19. How do you prevent two reviewers from claiming the same exclusive task?

**Answer**

Use one conditional update that assigns the reviewer only if the task is available. Check the affected row count. If it is zero, request another task. For abandoned work, use an expiring lease and require its current token when submitting a result.

### 20. A queue receives 120 tasks per minute and processes 100. How much capacity clears an hour of backlog in 30 minutes?

**Answer**

The backlog grows by 20 per minute, reaching 1,200 tasks. Clearing it in 30 minutes requires 40 extra completions per minute above incoming traffic. Target at least 160 per minute, then allow headroom for retries and uneven arrivals.

## Data quality and expert review practice

[Scale’s enterprise evaluation overview][eval] describes combining automated checks with human evaluation. These exercises focus on how to collect and maintain reliable human judgments.

### 21. How would you translate “helpful answer” into a labeling rubric?

**Answer**

Ask experts for an excellent answer, a misleading one and a borderline one. Separate factual support, completeness and clarity. Define an observable test for each. For a return request, an answer must state eligibility and the next step. A friendly answer with a fabricated deadline fails factual support.

### 22. How would you choose between a preference comparison and an absolute score?

**Answer**

Use a blinded pairwise comparison to decide which draft reviewers prefer. Use an absolute rubric to decide if either draft is safe to send. Include a tie option and a separate acceptability flag so the better of two poor drafts still fails the release check.

### 23. How do you onboard subject-matter experts to a new labeling project?

**Answer**

Have experts independently label the same small batch, including ambiguous cases. Compare justifications before revealing the reference decisions. Revise unclear instructions and repeat on unseen examples. Track performance separately for ordinary cases and expensive mistakes.

### 24. Two experts disagree on the correct label. Who decides?

**Answer**

Check whether both saw the same evidence and policy version. If the policy is clear, a designated adjudicator records a decision and rationale. If the policy is silent, mark the case unresolved and ask the policy owner. Keep the original votes for later analysis.

### 25. Can 95% reviewer agreement still indicate poor labels?

**Answer**

Yes. If 95 of 100 examples are routine, a reviewer who always picks routine agrees with a perfect reviewer 95% of the time and misses every exception. Inspect agreement by class and measure exception recall against independently adjudicated examples.

### 26. How would you build a reference set for quality checks?

**Answer**

Sample across languages, task types and difficulty levels. Have experts resolve each item with evidence and record the policy version. Keep a private audit subset separate from training examples. Retire ambiguous or outdated items and version replacements so scores remain interpretable.

### 27. How would you spend a limited expert review budget?

**Answer**

Reserve a random sample for estimating overall quality. Spend the remaining budget on high-impact errors, new categories and model disagreements. Report those groups separately. A high error rate in the targeted queue does not estimate the error rate across all traffic.

### 28. What if a reviewer suddenly starts completing tasks twice as fast?

**Answer**

Compare task mix, input length and UI changes before interpreting the speed increase. Blindly audit a sample from both periods. If quality held steady, identify what helped. If a specific error increased, isolate the affected batch and recalibrate on that error.

### 29. A policy change invalidates old labels. Would you relabel everything?

**Answer**

Identify the changed rule and query for cases where it could affect the decision. Relabel those cases under the new version and audit a random sample of excluded cases for misses. Preserve the old labels so historical evaluations can still be reproduced.

### 30. How do you stop near-duplicate examples from leaking into evaluation?

**Answer**

Group records by source document, conversation or customer case before splitting. Check for copied templates and paraphrases across groups. Assign each cluster to a single split, then audit the closest cross-split pairs. Keep later production examples for a separate time-based check.

## Model and agent evaluation practice

These exercises draw on [Scale’s enterprise evaluation approach][eval] and [ToolComp][tools], a benchmark for tasks that require multiple dependent tool calls.

### 31. How would you evaluate a support assistant before deployment?

**Answer**

Replay representative tickets against the current workflow and the assistant. Score policy correctness, evidence support and whether an agent could use the draft. Time the entire review, including corrections. Agree on a maximum critical error rate and a minimum time saving before seeing results.

### 32. How do you distinguish retrieval failures from generation failures?

**Answer**

For each failed answer, check whether the necessary evidence appeared in the retrieved passages. Rerun with an expert-selected passage. If the answer improves, investigate indexing and ranking. If it still fails, inspect conflicting context, instructions and how the model used the evidence.

### 33. What is the difference between retrieval hit rate and recall at five?

**Answer**

Hit rate asks whether the first five results contain any relevant passage. Recall asks what fraction of all relevant passages they contain. If a question needs three passages and the top five include one, that query scores a hit and one-third recall.

### 34. How do you check whether a citation supports an answer?

**Answer**

Split the answer into factual claims and open each cited passage. Check dates, conditions and exceptions. A policy allowing a refund within 30 days for unopened products does not support an unconditional 30-day refund promise. Mark unsupported claims even when the citation points to the right document.

### 35. When would you trust an automated model grader?

**Answer**

Compare its decisions with blinded expert labels on a held-out set. Break disagreements down by language, answer length and severity. Swap answer order in pairwise tests to measure position bias. Use the grader for cases where it meets the agreed error tolerance and route uncertain cases to people.

### 36. A model wins 54 of 100 comparisons. Would you ship it?

**Answer**

Assuming independent comparisons with no ties, an approximate 95% interval for the win rate is 44% to 64%. That leaves substantial uncertainty about whether it beats the baseline. Review critical failures and collect more representative comparisons before making a preference-based launch decision.

### 37. Overall accuracy improves while a small language group gets worse. What do you do?

**Answer**

Check sample sizes and review the newly failed cases with fluent experts. If the regression is material, keep that group on the previous version while fixing it. Publish both traffic-weighted results and results per language so the largest group cannot hide the decline.

### 38. How would you test a workflow that needs several dependent tool calls?

**Answer**

Create a fixture where a customer lookup returns an account ID needed to retrieve orders. Check that the selected order belongs to that account and that the final answer reflects its status. Accept equivalent valid call sequences. Include missing accounts and multiple matching orders.

### 39. An agent gives the right answer after taking the wrong action. How should it score?

**Answer**

Score the final response and side effects separately. If the task was to preview a change and the agent committed it, fail the task even if the preview text is accurate. Compare the system state before and after execution and retain the tool trace for diagnosis.

### 40. How do you turn production feedback into a reliable regression suite?

**Answer**

Capture the failing input, relevant context and expected outcome after removing unnecessary customer data. Have an expert confirm the error, add a minimal reproducer and tag the failure category. Keep a separate untouched test set for measuring generalization after repeated fixes.

## Customer deployment and ownership practice

[Scale’s forward deployed engineering role][role] includes integrating agents with enterprise systems and operating them in production. These questions explore decisions an engineer might face during a deployment.

### 41. Why Scale AI for forward deployed engineering?

**Answer**

I want to work where expert judgment changes what software does in production. At Scale, the combination of enterprise integrations and evaluation interests me. I’d like to take a recurring customer complaint, turn it into a measurable test and own the engineering change through rollout.

### 42. When would you use a deterministic workflow instead of an agent?

**Answer**

Use ordinary code for fixed rules such as checking a return window. Use a model where the input requires interpretation, such as extracting a reason from a long message. Validate the extracted fields and let the rules engine decide eligibility. Route ambiguous cases to an operator.

### 43. How do you keep enterprise search results within a user’s permissions?

**Answer**

Resolve the signed-in user and tenant on the server. Restrict retrieval to authorized records before supplying context to the model. Include permission scope in cache keys and invalidate stale access decisions. Test with two users asking the same question before and after access changes.

### 44. How would you handle a timeout after an agent submits a write?

**Answer**

Treat the outcome as unknown. Look up the original operation using a stable request ID. If the service supports idempotency, retry with that same key. Otherwise reconcile with the destination or request human review before resubmitting. Tell the user that confirmation is pending.

### 45. How would you keep model costs under control without sacrificing quality?

**Answer**

Measure cost per accepted result, including retries and human correction. If a $100 run yields 80 accepted outputs, the unit cost is $1.25. Compare a cheaper routing strategy on the same cases and check whether extra review time or critical errors erase the savings.

### 46. What would you monitor after launching a customer-facing agent?

**Answer**

Track completion rate, human overrides, tool errors, data freshness, tail latency and cost per successful task. Segment by workflow and deployed version. Pair operational alerts with sampled expert review because an agent can return fast, successful responses containing incorrect decisions.

### 47. A new release doubles response time. How do you find the cause?

**Answer**

Compare traces for similar inputs before and after release. Separate queue time, retrieval, model generation and tool calls. If tool calls rose from two to six, check for repeated lookups or retry loops. Roll back the affected change and verify that both latency and answer quality recover.

### 48. How would you roll out a new model to a risk-sensitive customer?

**Answer**

Replay past cases, then run the candidate in shadow mode with writes disabled. Compare outputs with the current version before exposing a small supervised group. Agree on stop conditions, retain the prior configuration and rehearse rollback with the customer’s operator.

### 49. The pilot scores well, but agents rarely use it. What would you investigate?

**Answer**

Observe a full shift and measure where users abandon the workflow. If they must copy ticket IDs between screens, embed the draft in their existing queue. Compare repeat use and handling time for eligible tickets, and interview agents who still bypass the feature.

### 50. How do you decide what to hand off to Scale’s product team after a deployment?

**Answer**

Separate customer-specific rules from reusable capabilities. Keep a customer’s escalation policy in configuration. If several deployments need replayable tool traces, provide a minimal example, frequency, operational cost and acceptance tests to the product team. Document ownership and support procedures for the live deployment.

[aced]: https://www.aced.io/experiences/scale-ai-forward-deployed-engineer-interview-f232b4?returnPath=%2Fguides%2Fscale-ai-forward-deployed-engineer-interview%2Fexperiences
[frontend]: https://www.frontend101.com/blog/scale-ai-forward-deployed-engineer-interview-experience
[eval]: https://scale.com/evaluation/enterprise
[tools]: https://labs.scale.com/leaderboard/tool_use_enterprise
[role]: https://scale.com/careers/4694861005
