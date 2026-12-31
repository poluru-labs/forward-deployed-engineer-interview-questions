# Full-stack engineering for Forward Deployed Engineers

A practical interview and delivery guide for engineers who own customer workflows across the browser, API, data, integrations and production environment. The goal is a working, secure vertical slice that users can adopt and the customer can operate.

This collection contains 100 practice questions, not a frequency ranking. Answers use a first-person architect/FDE voice; examples are hypothetical, not personal achievements. JavaScript, TypeScript, React, Node.js and SQL are illustrative choices rather than mandatory technologies.

## Attribution

Company relevance is an editorial study recommendation, not proof of interview origin. There are 97 unverified prompts and three candidate-reported prompts (12, 31 and 91). Candidate reports do not independently establish an FDE interview or interviewer identity. Source links and attribution details are retained from the supplied material, which reports a review date of November 15, 2026; they have not been independently revalidated in this revision.

- `#CompanyUnverified #AmazonRelevant`: broad relevance to [Amazon software development topics](https://www.amazon.jobs/content/en-gb/how-we-hire/interview-prep/software-development-topics) and [front-end preparation](https://www.amazon.jobs/content/en/how-we-hire/university/front-end-engineer).
- `#Amazon #CandidateReportedAdapted`, `#Ubiquiti #CandidateReported`, `#AVBMarketing #CandidateReportedAdapted`: candidate-reported attribution only; see individual entries.

## Architecture playbook

1. Identify the user, business decision, workflow and measurable acceptance criteria.
2. Confirm identity, data access, integration contracts and target environment constraints.
3. Define authoritative state, API contracts and UI states before choosing infrastructure.
4. Build one vertical slice and validate it with representative users and data.
5. Exercise denial, timeout, concurrency, retry and recovery paths.
6. Deploy with compatible changes, observe outcomes and transfer ownership.

```mermaid
flowchart LR
    U[Customer user] --> UI[Accessible web UI]
    UI --> API[API or BFF]
    ID[Enterprise identity provider] --> API
    API --> S[Domain service]
    S --> DB[(Authoritative database)]
    S --> O[Transactional outbox]
    O --> W[Background workers]
    W --> E[Customer systems]
    API --> T[Telemetry]
    W --> T
```

## Quick cheatsheet

| Area | Architecture rule |
| --- | --- |
| UI | Model pending, empty, error, success and stale states; preserve accessibility. |
| TypeScript | Validate external data at runtime; static types are not a trust boundary. |
| React | Keep state minimal; Effects synchronize external systems. |
| API | Define deadlines, status semantics, authorization and idempotency. |
| Data | Protect invariants with constraints and suitable transactions. |
| Security | Enforce tenant and resource permissions on every relevant server path. |
| Reliability | Bound concurrency, retries, queue growth and external effects. |
| Delivery | Verify actual customer connectivity and mixed-version compatibility. |
| Operations | Measure task completion, not just HTTP success. |

HTTP reminders: `200` success; `201` created; `202` accepted, not completed; `204` no body; `400` invalid request; `401` authentication required; `403` refused; `404` missing or undisclosed; `409` conflict; `429` rate limit; `5xx` server failure.

Capacity example: 864,000 requests/day averages 10 requests/s. Assuming a 10x peak and 50 KB responses, peak payload egress is 5 MB/s before overhead. Estimate storage as records × bytes × retention, plus indexes, replicas and backups. In stable conditions, average in-flight work is arrival rate × average time in system. Validate all assumptions with representative load tests.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Web and browser foundations |
| 11–20 | JavaScript, TypeScript and asynchronous work |
| 21–30 | React and frontend state |
| 31–40 | Backend services and runtime |
| 41–50 | APIs and client-server integration |
| 51–60 | Databases and data correctness |
| 61–70 | Authentication and application security |
| 71–80 | Testing, debugging and performance |
| 81–90 | Delivery, deployment and operations |
| 91–100 | Practical full-stack and FDE scenarios |
