# Databricks

Databricks solutions and field-engineering loops: lakehouse design, Spark and SQL workloads, and deploying data and AI products on a customer's platform.

## 50 Forward Deployed Engineer interview questions and answers

Databricks describes its FDE work as building production data, AI, and application systems with customers. Its AI FDE posting also emphasizes applied ML, GenAI evaluation, and production rollouts. [Databricks Senior FDE posting][role] and [Databricks AI FDE posting][ai-role]

Questions 1–9 paraphrase prompts shared in public Databricks FDE candidate reports. Questions 10–12 are original exercises based on reported interview formats. Questions 13–50 are original practice based on the role and platform. The numbering follows a study order.

| Questions | Focus |
| --- | --- |
| 1–9 | [Publicly reported Databricks FDE prompts](#publicly-reported-databricks-fde-prompts) |
| 10–12 | [Practice based on reported interview formats](#practice-based-on-reported-interview-formats) |
| 13–22 | [Lakehouse design and data governance](#lakehouse-design-and-data-governance) |
| 23–30 | [Spark, SQL, and streaming](#spark-sql-and-streaming) |
| 31–40 | [Applied ML, GenAI, and serving](#applied-ml-genai-and-serving) |
| 41–50 | [Customer deployment and ownership](#customer-deployment-and-ownership) |

## Publicly reported Databricks FDE prompts

### 1. Why do you want to join Databricks as a Forward Deployed Engineer?

**Answer**

Connect the role to a delivery choice you’ve made. For example, describe how you turned a recurring reporting delay into a governed pipeline users could operate. Explain why you want to keep building alongside customers and which part of Databricks’ platform would have helped in that situation.

[Aced FDE candidate report][aced-a]

### 2. How would you introduce yourself to the recruiter?

**Answer**

Give a short account of the work you do now, one project that shows relevant technical depth, and what you want to own next. Include a concrete outcome and state which pieces you personally built. Keep the example close to the job’s focus, such as full-stack delivery, data engineering, or applied AI.

[Aced FDE candidate report][aced-b]

### 3. Which accomplishment are you proudest of, and why?

**Answer**

Pick a project with a clear starting problem and a result you can substantiate. Explain a decision you owned, what made it hard, and how your work changed the outcome for users. Include what the project taught you about delivering in a customer environment.

[Aced FDE candidate report][aced-b]

### 4. Given a case study, which metrics would you look at first?

**Answer**

Identify the decision the metrics should inform and define the unit of analysis, time window, and baseline. For a delivery-delay example, start with late-delivery rate and p90 delay by region and carrier. Check coverage and volume so small or incomplete segments do not dominate the conclusions. The delivery example illustrates the method.

[Aced FDE online assessment report][aced-b]

### 5. How do you decide which trade-offs to prioritize?

**Answer**

Ask which outcome matters most and which constraints are fixed. Compare options on measurable effects such as freshness, cost, or operator effort. For a reversible decision, run a bounded trial. For a change that affects durable data, bring migration and rollback evidence to the person who owns the decision.

[Aced FDE technical interview report][aced-b]

### 6. How would you use city traffic data to improve travel times?

**Answer**

Ask whether the city wants to help a control center intervene or help travelers reroute. For the control center, pilot one corridor. Check coverage and freshness of sensor feeds, aggregate speeds by segment and time, and build an operator view with incident context. Compare p90 travel time and spillover onto nearby roads against matched periods or corridors.

[Aced FDE decomposition interview report][aced-a]

### 7. Describe a customer-facing project and how you acted on user feedback.

**Answer**

Explain what users were trying to do, what they showed you during a demo or field visit, and which change you made as a result. Include feedback you deferred and how you explained that decision. Close with what users did differently and the evidence you have.

[Aced FDE final-round report][aced-a]

### 8. Tell me about a system you owned from discovery through production.

**Answer**

Walk through discovery, design, implementation, rollout, and handoff. Name the parts you drove and where partners owned decisions. Use one production issue to show how you stayed accountable after launch. Finish with adoption or reliability evidence and who operates it today.

[Aced FDE final-round report][aced-a]

### 9. When did you have to deliver very quickly, and how did you protect quality?

**Answer**

Name the deadline, why it mattered, and what you removed from scope. Explain the safeguards you kept, such as reconciliation on critical data or a reversible cutover. State what shipped, what users could do with it, and how the team handled what was deferred.

[Aced FDE final-round report][aced-a]

## Practice based on reported interview formats

### 10. How would you write SQL to return the latest valid order event for each order?

**Answer**

Filter invalid rows before ranking, then use `ROW_NUMBER()` partitioned by `order_id` and ordered by event time with stable tie-breakers. Clarify whether any event can supersede another and how equal timestamps are resolved. The query below assumes non-null timestamps, non-null and unique event IDs within each order, and that a greater event ID wins any remaining tie.

```sql
WITH ranked_events AS (
  SELECT order_id, event_id, event_at, ingested_at,
         ROW_NUMBER() OVER (
           PARTITION BY order_id
           ORDER BY event_at DESC, ingested_at DESC, event_id DESC
         ) AS row_num
  FROM order_events
  WHERE is_valid = TRUE
)
SELECT order_id, event_id, event_at, ingested_at
FROM ranked_events
WHERE row_num = 1
ORDER BY order_id
```

An FDE candidate described a short SQL screen. The order-event problem is original. [Aced FDE technical screen report][aced-a]

### 11. In a notebook, how would you count valid events per device when files contain duplicates?

**Answer**

Clarify the expected output and the identity of a duplicate. For a small fixture, validate mandatory fields, use a set of `(device_id, event_id)` pairs and a dictionary of counts, and report invalid records separately. Test empty input, missing fields, duplicate pairs, and the same event ID on different devices. For larger inputs, use a distributed deduplication and aggregation.

An FDE candidate described practical notebook coding without sharing the underlying task. [Aced FDE coding report][aced-a]

### 12. How would you build and evaluate a first churn model in a live coding exercise?

**Answer**

Define churn and the time the prediction will be made. Split chronologically, build all features from information available at prediction time, and fit a simple logistic-regression baseline. Report precision and recall at the contact capacity the business can handle. Keep a later cohort untouched until final evaluation.

An AI FDE applicant reported being briefed on applied data science and traditional ML. This is an original exercise. [AI FDE applicant account][ai-report]

## Lakehouse design and data governance

### 13. How would you explain the Databricks lakehouse to a customer with separate BI and ML stacks?

**Answer**

Draw the path from sources to shared governed tables, then show how SQL users, pipelines, and ML jobs consume them with compute sized for each workload. Use one example, such as order history feeding BI and a forecasting model. Explain which copies and access policies the proposed design could consolidate.

### 14. When would you use bronze, silver, and gold layers?

**Answer**

Keep source-shaped records and ingestion metadata in bronze for replay, enforce types and deduplicate in silver, and publish business-facing tables in gold. Document freshness and ownership at each boundary. For a small workflow, create a separate layer only when it protects a distinct data contract.

### 15. What does Delta Lake’s transaction log give you during a deployment?

**Answer**

It records table changes and lets readers work from a consistent snapshot while writers commit new versions. Use table history to identify which write changed the data and time travel to compare available versions. Check retention and recovery requirements before relying on any older snapshot.

[Delta table history][history]

### 16. How would you make a Delta `MERGE` safe to rerun?

**Answer**

Deduplicate the source to one authoritative change per target key. Compare source version or sequence to the target before applying updates and handle deletions explicitly. Reapply the identical batch and verify there is no second business effect. Persist sequence information for deleted keys if stale events can arrive afterward.

[Delta `MERGE` documentation][merge]

### 17. How would you handle an upstream schema change during ingestion?

**Answer**

Agree on additive and breaking changes at the ingestion boundary. With Auto Loader, choose a schema evolution mode deliberately and monitor the rescued data column when configured. Version downstream mappings for breaking changes, replay held records, and reconcile counts and key fields before publishing.

[Auto Loader schema evolution][auto-loader]

### 18. How would you design Unity Catalog permissions for engineering, analytics, and production jobs?

**Answer**

Assign access through groups and workload identities. Separate environments and give workloads only the catalog, schema, and object privileges needed for their tasks. Provide analytics access via approved tables or views, and verify grants using representative user and runner identities.

### 19. How would you let regional analysts query one table without exposing other regions or sensitive fields?

**Answer**

Use governed views or Unity Catalog row filters and column masks supported by the chosen compute and access pattern. Base the policy on authoritative group membership or an entitlement table. Test denied rows, redacted fields, and service-account access through the actual consumption paths.

[Unity Catalog row filters and column masks][filters]

### 20. How would you find which reports a breaking column change would affect?

**Answer**

Trace column and table lineage to downstream datasets, jobs, and dashboards. Check scheduled exports and external consumers separately where lineage capture is incomplete. Ask owners to validate the inventory and run old and new contracts in parallel before removing the original column.

[Unity Catalog lineage][lineage]

### 21. How would you migrate a customer’s existing warehouse workload to Databricks SQL?

**Answer**

Inventory queries, data dependencies, permissions, and dashboard service levels. Move a representative slice first, including a complex report and a high-volume transformation. Compare results and performance under equivalent workload conditions, then phase cutover with a reconciliation check and a rollback path.

### 22. What checks would you put on a gold revenue table?

**Answer**

Define the grain and enforce required keys, expected freshness, and reconciliation to the approved source. Check totals by currency and period so conversion or late-record errors remain visible. Fail the publish step for material mismatches and route exceptions to a named owner.

## Spark, SQL, and streaming

### 23. A Spark join that used to finish in minutes now takes an hour. Where do you start?

**Answer**

Compare input volumes and execution plans, then inspect task duration, shuffle reads, spills, and key distribution in the slow stage. Determine whether the bottleneck is skew, a changed join strategy, or extra data. Test one targeted fix on a representative run and compare both runtime and cost.

### 24. When would you broadcast a Spark join input?

**Answer**

Broadcast a reliably small side when sending it to executors is cheaper than shuffling both sides. Check the post-filter size, expected memory overhead, and plan. Re-evaluate once the dimension grows or if the join type restricts which side can be broadcast.

### 25. What is Adaptive Query Execution, and how would you verify its impact?

**Answer**

Spark can use statistics collected during execution to revise parts of a query plan. Compare the final physical plan and stage metrics for representative data. Look for changes in shuffle partition sizes, join strategy, or skew handling and verify the measured runtime improvement.

[Databricks Adaptive Query Execution][aqe]

### 26. A Delta query reads a large fraction of the table for a selective predicate. How would you investigate?

**Answer**

Check the query profile for scan bytes and file pruning. Verify filter types, relevant statistics, and file layout. If common filters justify changing the layout, benchmark liquid clustering on representative requests and include the maintenance cost in the decision.

[Databricks SQL query profile][query-profile] and [liquid clustering][clustering]

### 27. How would you handle late and duplicate events in Structured Streaming?

**Answer**

Measure event lateness and agree on a window the business can tolerate. Define a stable event key, keep deduplication state bounded where appropriate, and retain source events for repair. Route arrivals outside the real-time correction policy through a tested backfill path.

### 28. What does a Structured Streaming checkpoint protect, and does it make external writes exactly once?

**Answer**

A checkpoint tracks query progress and stores state used by stateful operations. Keep a durable location per query and check which changes can reuse it. For external writes, verify the sink’s guarantees and use a durable idempotency key or transactional commit so retries of a batch do not repeat its effects.

[Databricks Structured Streaming checkpoints][checkpoints]

### 29. How would you combine a historical backfill with a live pipeline?

**Answer**

Choose a source sequence boundary and define which path owns each record around it. Run the backfill with bounded capacity and merge using stable keys and versions. Reconcile overlap, gaps, and deletions before switching consumers to the unified result.

### 30. Why can a left join inflate a dashboard metric, and how would you fix it?

**Answer**

A matching record on the left is repeated for every match on the right. Measure cardinality at the expected reporting grain and find the actual one-to-many relationship. Aggregate the right side to the needed grain or resolve which dimension version applies before joining. Verify totals before and after.

## Applied ML, GenAI, and serving

### 31. How would you avoid point-in-time leakage when building features on Databricks?

**Answer**

Give each training example a prediction timestamp and use only feature values available by then. Join on entity key with point-in-time logic, including any source arrival delay. Test a record with a future feature update and confirm the historical training row keeps the earlier value.

[Databricks point-in-time feature joins][point-in-time]

### 32. What would you log in MLflow before a customer signs off on a model?

**Answer**

Record the data version, features, code and environment versions, parameters, and evaluation cohort definitions. Add slice metrics, the decision threshold, and the model artifact. Make sure another engineer can trace a production version to the exact approved evidence.

### 33. How would you design a retrieval-augmented generation system over customer policy documents?

**Answer**

Maintain versioned chunks and metadata in Delta, then index through Databricks AI Search where it fits the environment. Apply document entitlements at retrieval and test them with identities from different user groups. Return resolvable source citations and measure retrieval recall, answer support, and index freshness separately.

[Databricks AI Search indexes][ai-search]

### 34. How do you decide between retrieval, prompt changes, and fine-tuning?

**Answer**

Look at failure cases with the evidence shown to the model. Improve retrieval for missing or stale facts, change instructions when the contract is unclear, and evaluate fine-tuning when a repeatable behavior still fails in the presence of correct context. Compare each change on the same held-out cases.

### 35. What would you measure before releasing an MLflow-evaluated customer assistant?

**Answer**

Use approved cases with expected outputs or sources, and track groundedness, task success, escalation, latency, and cost. Use deterministic checks for hard constraints and calibrate subjective scorers on human-reviewed examples. Gate release on critical failures and inspect meaningful slices separately.

[MLflow GenAI evaluation API][mlflow]

### 36. How would you use a trace to diagnose a wrong answer in a RAG application?

**Answer**

Follow the request through query construction, retrieval, reranking, context assembly, and generation. Identify the first point where the supporting evidence was lost, or confirm that the model ignored evidence still present. Add a regression case for that stage and rerun the end-to-end check.

### 37. How would you roll out a new model on a serving endpoint?

**Answer**

Pin the serving artifacts and compare old and new models on representative inputs. Where the endpoint and workflow support it, use bounded live traffic and monitor quality, latency, errors, and cost. Keep the previous model deployable and rehearse a traffic rollback.

[Databricks Model Serving][model-serving]

### 38. How would you debug a model that looks good offline but deteriorates after deployment?

**Answer**

Compare online inputs, predictions, and eventual labels with the training and evaluation cohorts. Check feature freshness, preprocessing differences, and changes in how users select cases. Reproduce an affected request from approved telemetry, then correct the failing component and validate on the impacted slice.

### 39. How would you pilot a governed natural-language-to-SQL experience with Databricks Genie?

**Answer**

Start with one business domain, approved tables, metric definitions, and example queries. Test on representative questions against validated SQL results, including ambiguous wording and requests outside the user’s permissions. Use review feedback to improve business rules before broadening access.

[Databricks Genie documentation][genie]

### 40. How would you authorize actions exposed by a Databricks-backed agent?

**Answer**

Give the execution service a narrow tool set and check the end user’s allowed resources and actions server side. Require confirmation for consequential writes and tie approval to the exact proposed change. Log the actor, operation, and outcome, and test safe behavior when permission or approval is missing.

## Customer deployment and ownership

### 41. A customer asks you to put an operations dashboard on Databricks in four weeks. What do you scope first?

**Answer**

Identify the operator’s decision, the freshness it needs, and the source owner. Trace one metric through a thin end-to-end build with representative data. Agree to acceptance criteria for accuracy, freshness, and access, then stage extra metrics behind the first delivery milestone.

### 42. How would you choose an identity model for a Databricks App?

**Answer**

Use the app’s identity for narrowly scoped shared resources where every authorized app user may see the same result. Use delegated user authorization where results must reflect the individual’s grants. Test with two users who have different access and verify how the specific app and compute path enforce it.

[Databricks Apps authorization][app-auth]

### 43. How would you promote a notebook prototype into a maintainable production workflow?

**Answer**

Pull core logic into testable modules, declare dependencies and tasks, and parameterize environment references. Version the deployment configuration in source control and use Declarative Automation Bundles where appropriate. Run a small staging job and verify execution permissions before enabling the production schedule.

[Databricks Declarative Automation Bundles][bundles]

### 44. A customer’s morning data refresh misses its deadline. How would you recover and communicate?

**Answer**

Find the last successful dataset version and check whether the delay starts at source arrival, scheduling, compute, or processing. Give users the affected reports, last trustworthy refresh time, and the next update. Recover from a known checkpoint and reconcile the final outputs before clearing the incident.

### 45. How would you reduce the cost of a customer workload without breaking its SLA?

**Answer**

Attribute usage to the job or warehouse and measure cost per successful unit of work. Inspect idle time, retries, scans, and skew. Test a change such as better pruning or revised compute sizing on a comparable workload, then verify both the cost and delivery-time distributions.

[Databricks billable usage system table][billing]

### 46. How would you handle an intermittent write failure after a customer deployment?

**Answer**

Correlate failures with release versions, identities, and concurrent writers. Inspect transaction history and verify whether the write actually committed before offering a retry. Reproduce the failure condition using approved staging data, then test that the fix preserves idempotency during partial failure.

### 47. How would you run a parallel cutover from the customer’s legacy job?

**Answer**

Define the system of record for each cutover phase. Run equivalent inputs through both pipelines and reconcile at the business grain, including late data and deletions. Agree on the go-live threshold, the latest safe rollback point, and who decides. Verify downstream consumers after routing changes.

### 48. What would you hand over so a customer can operate a Databricks deployment independently?

**Answer**

Give the customer owners for code, data contracts, alerts, permissions, and release approvals. Include runbooks, architecture, known failure modes, and a recovery procedure. Observe their on-call engineer diagnose a test alert and rerun a failed job before closing the handoff.

### 49. How would you push back if a sponsor asks you to bypass Unity Catalog controls for a demo?

**Answer**

Ask what the demo needs to prove and identify the specific data or operation blocked. Offer a scoped view, approved synthetic data, or a controlled demonstration run by an authorized user. Record any formal exception with the accountable owner and expiry before using it.

### 50. How would you turn a one-off deployment lesson into something useful across Databricks customer teams?

**Answer**

Capture the recurring problem, a de-identified reproduction, and the observed cost to delivery. Document the supported pattern and its assumptions, then validate it with a second customer scenario. Share product gaps with the owning team and use adoption or time saved to judge whether the artifact helps.

[role]: https://www.databricks.com/company/careers/professional-services-operations/senior-forward-deployed-engineer-sr-fde-8876680002
[ai-role]: https://www.databricks.com/company/careers/professional-services-operations/-ai-forward-deployed-engineer---germany-8930374002
[aced-a]: https://www.aced.io/experiences/databricks-forward-deployed-engineer-interview-51f23a
[aced-b]: https://www.aced.io/experiences/databricks-forward-deployed-engineer-interview-b8b38c
[ai-report]: https://www.reddit.com/r/cscareerquestionsuk/comments/1vhctj7/anyone_been_through_interviews_for_ai_fde_at/
[history]: https://docs.databricks.com/aws/en/tables/history
[merge]: https://docs.databricks.com/aws/en/delta/merge
[auto-loader]: https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema
[filters]: https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/
[lineage]: https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage
[aqe]: https://docs.databricks.com/aws/en/optimizations/aqe
[query-profile]: https://docs.databricks.com/aws/en/sql/user/queries/query-profile
[clustering]: https://docs.databricks.com/aws/en/tables/clustering
[checkpoints]: https://docs.databricks.com/aws/en/structured-streaming/checkpoints
[point-in-time]: https://docs.databricks.com/aws/en/machine-learning/feature-store/time-series
[ai-search]: https://docs.databricks.com/aws/en/ai-search/create-ai-search
[mlflow]: https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html
[model-serving]: https://docs.databricks.com/aws/en/machine-learning/model-serving/
[genie]: https://docs.databricks.com/aws/en/genie/
[app-auth]: https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth
[bundles]: https://docs.databricks.com/aws/en/dev-tools/bundles
[billing]: https://docs.databricks.com/aws/en/admin/system-tables/billing
