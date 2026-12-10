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

[fde-role]: https://job-boards.greenhouse.io/anthropic/jobs/5302966008
[ai-guidance]: https://www.anthropic.com/candidate-ai-guidance
[onsite]: https://www.reddit.com/r/OfferEngineering/comments/1upc38m/anthropic_jun_2026_forward_deployed_engineerfde/
[axios]: https://www.axios.com/2026/08/24/scoop-anthropic-candidates-face-blunt-money-question
[glassdoor]: https://www.glassdoor.co.in/Interview/Anthropic-Interview-E8109027-RVW103221295.htm
[invitation]: https://www.reddit.com/r/Anthropic/comments/1wy1bd7/agent_coding_interview/
