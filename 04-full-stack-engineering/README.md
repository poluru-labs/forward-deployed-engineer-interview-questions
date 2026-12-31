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

## Questions and answers

## Web and browser foundations (1–10)

### 1. Full-stack ownership: how do you approach it?

**Answer**

**Approach:** I own the customer journey from accessible UI through API, persistence, deployment and support.

**Practical example and tradeoff:** A working approval screen is incomplete if its API ignores permissions.

**Verification:** Measure successful approvals and verify denied access in the target environment.

**Tags:** #FullStackOwnership #CompanyUnverified #AmazonRelevant

### 2. Browser request lifecycle: how do you approach it?

**Answer**

**Approach:** I trace DNS, connection reuse, TLS, HTTP, HTML parsing, resource discovery, layout and paint, followed by application requests.

**Practical example and tradeoff:** A slow page may be waiting on a proxy rather than application code.

**Verification:** Use a network waterfall and correlated server traces.

**Tags:** #BrowserRequestLifecycle #CompanyUnverified #AmazonRelevant

### 3. Rendering strategies: how do you approach it?

**Answer**

**Approach:** I select CSR, SSR, static generation or a hybrid by route, based on freshness, personalization, interaction and cost.

**Practical example and tradeoff:** Public documentation can be static while an authenticated dashboard uses dynamic rendering.

**Verification:** Test hydration, cache isolation and initial content latency.

**Tags:** #RenderingStrategies #CompanyUnverified #AmazonRelevant

### 4. Semantic HTML: how do you approach it?

**Answer**

**Approach:** I use native buttons, links, headings, landmarks and labeled controls before custom widgets.

**Practical example and tradeoff:** A clickable card may need a link and a separate action button.

**Verification:** Verify keyboard behavior and accessible names.

**Tags:** #SemanticHtml #CompanyUnverified #AmazonRelevant

### 5. Responsive layouts: how do you approach it?

**Answer**

**Approach:** I use grid, flexbox and content-driven breakpoints, preserving essential actions at narrow widths.

**Practical example and tradeoff:** A dashboard can stack secondary panels without hiding approvals.

**Verification:** Test zoom, localization, overflow and touch targets.

**Tags:** #ResponsiveLayouts #CompanyUnverified #AmazonRelevant

### 6. Accessible forms: how do you approach it?

**Answer**

**Approach:** I associate labels and errors with controls, preserve input and announce meaningful submission outcomes.

**Practical example and tradeoff:** An error summary helps users navigate a rejected multi-field form.

**Verification:** Test keyboard submission, server rejection and focus recovery.

**Tags:** #AccessibleForms #CompanyUnverified #AmazonRelevant

### 7. Critical rendering path: how do you approach it?

**Answer**

**Approach:** I identify blocking resources, main-thread work, layout and paint before optimizing.

**Practical example and tradeoff:** Defer nonessential scripts and prioritize the actual largest content element when evidence supports it.

**Verification:** Compare traces on representative devices and networks.

**Tags:** #CriticalRenderingPath #CompanyUnverified #AmazonRelevant

### 8. Progressive enhancement: how do you approach it?

**Answer**

**Approach:** I establish a useful baseline and add richer interactions where supported.

**Practical example and tradeoff:** A conventional form can retain server validation while JavaScript improves feedback.

**Verification:** Test slow connections and script failures; document workflows that require JavaScript.

**Tags:** #ProgressiveEnhancement #CompanyUnverified #AmazonRelevant

### 9. Browser storage: how do you approach it?

**Answer**

**Approach:** I choose cookies, Web Storage or IndexedDB by lifetime, size and access requirements; none is an authorization authority.

**Practical example and tradeoff:** IndexedDB can hold approved offline drafts; JavaScript-readable credentials are exposed to script injection.

**Verification:** Test logout, expiry and local cleanup.

**Tags:** #BrowserStorage #CompanyUnverified #AmazonRelevant

### 10. UI state modeling: how do you approach it?

**Answer**

**Approach:** I distinguish initial loading, refresh, empty, error and success states.

**Practical example and tradeoff:** An unavailable search service must not appear as an empty result.

**Verification:** Test cancellation, retry and stale responses.

**Tags:** #UiStateModeling #CompanyUnverified #AmazonRelevant


## JavaScript, TypeScript and asynchronous work (11–20)

### 11. Scope and closures: how do you approach it?

**Answer**

**Approach:** I reason about lexical bindings and the lifetime of captured references.

**Practical example and tradeoff:** A delayed callback may retain an earlier render snapshot.

**Verification:** Test changing inputs and listener cleanup.

**Tags:** #ScopeAndClosures #CompanyUnverified #AmazonRelevant

### 12. Browser event loop: how do you approach it?

**Answer**

**Attribution:** Adapted from the March 25, 2026 [Amazon front-end candidate report](https://www.glassdoor.com/Interview/Amazon-Interview-Questions-E6036.htm?filter.jobTitleExact=Software+Engineer+-+Front+End). Not independently verified.

**Approach:** I distinguish synchronous execution, tasks and microtask checkpoints; rendering opportunities are not guaranteed after every callback.

**Practical example and tradeoff:** A resolved promise reaction normally precedes a subsequently processed timer in a simple script.

**Verification:** Trace long tasks and avoid unbounded microtask chains.

**Tags:** #BrowserEventLoop #Amazon #CandidateReportedAdapted

### 13. Promises and async/await: how do you approach it?

**Answer**

**Approach:** I use awaits for dependencies and initiate independent operations together where appropriate.

**Practical example and tradeoff:** An async function still blocks during synchronous computation.

**Verification:** Test rejection handling and ensure promises are awaited or explicitly handled.

**Tags:** #PromisesAndAsyncAwait #CompanyUnverified #AmazonRelevant

### 14. Promise.all versus allSettled: how do you approach it?

**Answer**

**Approach:** I choose aggregate failure or individual outcomes according to business semantics.

**Practical example and tradeoff:** Independent import validations may need all outcomes; required dependencies may fail the aggregate.

**Verification:** Bound concurrency explicitly; neither method cancels already started work.

**Tags:** #PromiseAllVersusAllsettled #CompanyUnverified #AmazonRelevant

### 15. Debounce versus throttle: how do you approach it?

**Answer**

**Approach:** I debounce quiet-period interactions and throttle sustained activity.

**Practical example and tradeoff:** Search suggestions benefit from debounce; scroll updates may need frame scheduling.

**Verification:** Test final-call behavior, cleanup and response ordering.

**Tags:** #DebounceVersusThrottle #CompanyUnverified #AmazonRelevant

### 16. Cancellation and stale results: how do you approach it?

**Answer**

**Approach:** I combine AbortSignal where supported with request identity checks.

**Practical example and tradeoff:** An earlier search response must not replace a newer result.

**Verification:** Test out-of-order responses; reconcile uncertain mutations rather than assuming abort undoes them.

**Tags:** #CancellationAndStaleResults #CompanyUnverified #AmazonRelevant

### 17. TypeScript guarantees: how do you approach it?

**Answer**

**Approach:** I use strict static types and runtime validation at trust boundaries.

**Practical example and tradeoff:** External JSON can violate a declared interface.

**Verification:** Test malformed payloads and configuration; enforce business invariants separately.

**Tags:** #TypescriptGuarantees #CompanyUnverified #AmazonRelevant

### 18. Unknown, any and narrowing: how do you approach it?

**Answer**

**Approach:** I prefer unknown for untrusted values and narrow using actual evidence.

**Practical example and tradeoff:** A schema validator is safer than casting parsed JSON.

**Verification:** Test custom guards against missing and invalid properties.

**Tags:** #UnknownAnyAndNarrowing #CompanyUnverified #AmazonRelevant

### 19. Discriminated unions: how do you approach it?

**Answer**

**Approach:** I model valid alternatives using a shared status field and exhaustive handling.

**Practical example and tradeoff:** A job can be pending, completed or failed with distinct payloads.

**Verification:** Test each transition and validate incoming states at runtime.

**Tags:** #DiscriminatedUnions #CompanyUnverified #AmazonRelevant

### 20. Object identity and mutation: how do you approach it?

**Answer**

**Approach:** I update owned structures deliberately and recognize that shallow copies retain nested references.

**Practical example and tradeoff:** Copying an array does not copy its objects.

**Verification:** Test shared-reference behavior and avoid unnecessary deep copies.

**Tags:** #ObjectIdentityAndMutation #CompanyUnverified #AmazonRelevant


## React and frontend state (21–30)

### 21. Props and state: how do you approach it?

**Answer**

**Approach:** I treat props and state as immutable render inputs and keep one source of truth.

**Practical example and tradeoff:** Shared selection belongs at the nearest appropriate owner.

**Verification:** Test parent updates and avoid unsynchronized prop copies.

**Tags:** #PropsAndState #CompanyUnverified #AmazonRelevant

### 22. State snapshots: how do you approach it?

**Answer**

**Approach:** I use functional updates when new state depends on prior state.

**Practical example and tradeoff:** Calling setCount does not change the current handler snapshot.

**Verification:** Test batched increments with pure updater functions.

**Tags:** #StateSnapshots #CompanyUnverified #AmazonRelevant

### 23. Effects: how do you approach it?

**Answer**

**Approach:** I use Effects to synchronize external systems with complete dependencies and symmetric cleanup.

**Practical example and tradeoff:** Changing rooms disconnects the old subscription before establishing the new one.

**Verification:** Test remounting and development setup-cleanup cycles.

**Tags:** #Effects #CompanyUnverified #AmazonRelevant

### 24. Local state, context and stores: how do you approach it?

**Answer**

**Approach:** I keep state local unless shared ownership or lifecycle warrants context or a store; remote data has separate freshness needs.

**Practical example and tradeoff:** A modal rarely needs global state.

**Verification:** Profile update fan-out and test tenant changes.

**Tags:** #LocalStateContextAndStores #CompanyUnverified #AmazonRelevant

### 25. List keys: how do you approach it?

**Answer**

**Approach:** I use stable sibling identifiers to preserve component identity.

**Practical example and tradeoff:** Index keys can attach an unsaved edit to the wrong reordered row.

**Verification:** Test insertion, deletion and reordering.

**Tags:** #ListKeys #CompanyUnverified #AmazonRelevant

### 26. Controlled and uncontrolled inputs: how do you approach it?

**Answer**

**Approach:** I choose state-driven or DOM-owned inputs according to validation and interaction needs.

**Practical example and tradeoff:** Interdependent fields may benefit from controlled inputs.

**Verification:** Test defaults, reset and server errors; avoid switching modes accidentally.

**Tags:** #ControlledAndUncontrolledInputs #CompanyUnverified #AmazonRelevant

### 27. Server data fetching: how do you approach it?

**Answer**

**Approach:** I key queries by tenant, identity scope and relevant parameters, and invalidate after mutations.

**Practical example and tradeoff:** A tenant switch must not display cached data from another tenant.

**Verification:** Test freshness, races, logout and permission changes.

**Tags:** #ServerDataFetching #CompanyUnverified #AmazonRelevant

### 28. React performance: how do you approach it?

**Answer**

**Approach:** I profile before memoizing, reduce rendered work and move state closer to its owner.

**Practical example and tradeoff:** Virtualization or smaller subscriptions may outperform blanket memoization.

**Verification:** Measure interaction latency and verify dependency correctness.

**Tags:** #ReactPerformance #CompanyUnverified #AmazonRelevant

### 29. Optimistic updates: how do you approach it?

**Answer**

**Approach:** I predict only reversible, appropriate outcomes and reconcile with authoritative responses.

**Practical example and tradeoff:** A preference toggle is different from confirming payment.

**Verification:** Test overlapping mutations and prevent older rollback from overwriting newer changes.

**Tags:** #OptimisticUpdates #CompanyUnverified #AmazonRelevant

### 30. Hydration mismatches: how do you approach it?

**Answer**

**Approach:** I make initial server and client rendering deterministic.

**Practical example and tradeoff:** Time, random values and browser-only state can produce different markup.

**Verification:** Test SSR and hydration with personalized cache boundaries.

**Tags:** #HydrationMismatches #CompanyUnverified #AmazonRelevant


## Backend services and runtime (31–40)

### 31. Node.js event loop: how do you approach it?

**Answer**

**Attribution:** Attributed to a December 12, 2023 Ubiquiti full-stack TypeScript interview in this [candidate listing](https://www.glassdoor.com/Interview/typescript-full-stack-developer-interview-questions-SRCH_KO0%2C31.htm). Not independently verified.

**Approach:** I distinguish event-loop callbacks from OS I/O, worker-pool work and explicit worker threads.

**Practical example and tradeoff:** Long synchronous computation delays unrelated callbacks.

**Verification:** Measure event-loop delay and avoid universal claims about timer ordering across contexts.

**Tags:** #NodeJsEventLoop #Ubiquiti #CandidateReported

### 32. Backend layers: how do you approach it?

**Answer**

**Approach:** I separate transport mapping, use-case logic and persistence with explicit authorization and transaction boundaries.

**Practical example and tradeoff:** Approval rules belong in a shared domain operation, not duplicated controllers.

**Verification:** Test invariants independently and through the real API.

**Tags:** #BackendLayers #CompanyUnverified #AmazonRelevant

### 33. Middleware ordering: how do you approach it?

**Answer**

**Approach:** I establish request context, enforce size limits, authenticate and apply resource-specific authorization at appropriate stages.

**Practical example and tradeoff:** A route cannot assume identity before authentication runs.

**Verification:** Test malformed requests and asynchronous error propagation.

**Tags:** #MiddlewareOrdering #CompanyUnverified #AmazonRelevant

### 34. Input validation: how do you approach it?

**Answer**

**Approach:** I validate structure, bounds and allowed fields, then enforce business rules against authoritative state.

**Practical example and tradeoff:** Extra JSON fields must not grant administrative roles.

**Verification:** Test unknown properties, invalid references and denied actions.

**Tags:** #InputValidation #CompanyUnverified #AmazonRelevant

### 35. Backend errors: how do you approach it?

**Answer**

**Approach:** I map expected failures to stable status codes and safe error details with correlation IDs.

**Practical example and tradeoff:** An external mutation timeout may leave an uncertain result.

**Verification:** Test retry guidance and ensure stack traces remain private.

**Tags:** #BackendErrors #CompanyUnverified #AmazonRelevant

### 36. CPU-heavy work: how do you approach it?

**Answer**

**Approach:** I move suitable computation to bounded workers or asynchronous jobs.

**Practical example and tradeoff:** Large exports should not monopolize the request event loop.

**Verification:** Measure memory, queue age and overload behavior.

**Tags:** #CpuHeavyWork #CompanyUnverified #AmazonRelevant

### 37. Streams and backpressure: how do you approach it?

**Answer**

**Approach:** I process large payloads incrementally and propagate backpressure and cleanup.

**Practical example and tradeoff:** A CSV export need not materialize every row in memory.

**Verification:** Test slow clients, partial transfers and connection limits.

**Tags:** #StreamsAndBackpressure #CompanyUnverified #AmazonRelevant

### 38. Connection pools: how do you approach it?

**Answer**

**Approach:** I size pools against total database capacity across replicas.

**Practical example and tradeoff:** Twenty replicas with twenty connections each may exhaust a database budget.

**Verification:** Measure acquisition waits and release connections on every path.

**Tags:** #ConnectionPools #CompanyUnverified #AmazonRelevant

### 39. Graceful shutdown: how do you approach it?

**Answer**

**Approach:** I stop accepting work, drain within a deadline and make unfinished jobs recoverable.

**Practical example and tradeoff:** A crash after committing an effect but before acknowledgement causes redelivery.

**Verification:** Test forced termination and idempotent recovery.

**Tags:** #GracefulShutdown #CompanyUnverified #AmazonRelevant

### 40. Configuration: how do you approach it?

**Answer**

**Approach:** I validate environment configuration at startup and separate secrets from public settings.

**Practical example and tradeoff:** Frontend build variables are visible in delivered bundles.

**Verification:** Test promotion across environments and missing configuration.

**Tags:** #Configuration #CompanyUnverified #AmazonRelevant


## APIs and client-server integration (41–50)

### 41. HTTP API contracts: how do you approach it?

**Answer**

**Approach:** I define schemas, authorization, errors, pagination, compatibility and mutation semantics.

**Practical example and tradeoff:** An import returns a job ID with explicit terminal states.

**Verification:** Test success, partial failure and older clients.

**Tags:** #HttpApiContracts #CompanyUnverified #AmazonRelevant

### 42. Fetch response handling: how do you approach it?

**Answer**

**Approach:** I distinguish network errors, HTTP status, parsing and schema failures.

**Practical example and tradeoff:** A fulfilled fetch can contain a 500; a 204 has no response body.

**Verification:** Test aborts and malformed responses.

**Tags:** #FetchResponseHandling #CompanyUnverified #AmazonRelevant

### 43. CORS: how do you approach it?

**Answer**

**Approach:** I configure permitted origins, methods, headers and credentials; CORS is browser response-access enforcement, not authentication.

**Practical example and tradeoff:** A CLI request may work while a browser preflight fails.

**Verification:** Inspect OPTIONS and credentialed origin policy; test CSRF separately.

**Tags:** #Cors #CompanyUnverified #AmazonRelevant

### 44. Pagination, filtering and sorting: how do you approach it?

**Answer**

**Approach:** I apply validated filters and stable ordering before pagination in the authorized query.

**Practical example and tradeoff:** A cursor can use a timestamp plus unique ID.

**Verification:** Test mutations between pages and reset cursors when filters change.

**Tags:** #PaginationFilteringAndSorting #CompanyUnverified #AmazonRelevant

### 45. Safe mutation retries: how do you approach it?

**Answer**

**Approach:** I persist scoped idempotency keys, request fingerprints and outcomes atomically where possible.

**Practical example and tradeoff:** A lost create response must not produce a second order.

**Verification:** Test concurrent duplicates, conflicting payloads and expiry.

**Tags:** #SafeMutationRetries #CompanyUnverified #AmazonRelevant

### 46. Long-running jobs: how do you approach it?

**Answer**

**Approach:** I durably accept work and expose authorized status, progress and terminal states.

**Practical example and tradeoff:** An outbox can close the gap between job persistence and enqueueing.

**Verification:** Test worker crashes, cancellation and partial failures.

**Tags:** #LongRunningJobs #CompanyUnverified #AmazonRelevant

### 47. Third-party APIs: how do you approach it?

**Answer**

**Approach:** I isolate adapters, set deadlines and bound retries with jitter and quota awareness.

**Practical example and tradeoff:** A remote write timeout requires idempotency or reconciliation.

**Verification:** Test outages, malformed responses and degraded UI behavior.

**Tags:** #ThirdPartyApis #CompanyUnverified #AmazonRelevant

### 48. Webhooks: how do you approach it?

**Answer**

**Approach:** I verify authenticity, validate payloads and durably accept before acknowledgement.

**Practical example and tradeoff:** Duplicate or out-of-order events require deduplication and version checks.

**Verification:** Test replay, missed events and reconciliation.

**Tags:** #Webhooks #CompanyUnverified #AmazonRelevant

### 49. Contract evolution: how do you approach it?

**Answer**

**Approach:** I share explicit transport schemas or generated clients without exposing internal models.

**Practical example and tradeoff:** An additive server change can precede a client rollout.

**Verification:** Run compatibility checks against older clients.

**Tags:** #ContractEvolution #CompanyUnverified #AmazonRelevant

### 50. Polling, SSE and WebSockets: how do you approach it?

**Answer**

**Approach:** I select transport by freshness, direction and proxy constraints.

**Practical example and tradeoff:** SSE can stream job progress; bidirectional collaboration may need WebSockets.

**Verification:** Test reconnect, resume and authorization revocation.

**Tags:** #PollingSseAndWebsockets #CompanyUnverified #AmazonRelevant


## Databases and data correctness (51–60)

### 51. Database selection: how do you approach it?

**Answer**

**Approach:** I choose by access patterns, invariants, relationships and operational skills.

**Practical example and tradeoff:** A relational store often fits approval workflows with transactions.

**Verification:** Benchmark representative queries and test restore procedures.

**Tags:** #DatabaseSelection #CompanyUnverified #AmazonRelevant

### 52. Business data modeling: how do you approach it?

**Answer**

**Approach:** I define entities, lifecycle states, ownership and constraints.

**Practical example and tradeoff:** Separate approval requests, reviewer decisions and audit events.

**Verification:** Test invalid transitions and tenant-scoped relationships.

**Tags:** #BusinessDataModeling #CompanyUnverified #AmazonRelevant

### 53. Normalization and denormalization: how do you approach it?

**Answer**

**Approach:** I avoid duplicated mutable facts unless a measured read need warrants them.

**Practical example and tradeoff:** A historical shipping address is a distinct business fact.

**Verification:** Define freshness and repair for derived copies.

**Tags:** #NormalizationAndDenormalization #CompanyUnverified #AmazonRelevant

### 54. Indexes: how do you approach it?

**Answer**

**Approach:** I align indexes with filters, joins and ordering using query plans.

**Practical example and tradeoff:** A tenant plus timestamp index may support recent-record queries.

**Verification:** Measure read gains against write and storage cost.

**Tags:** #Indexes #CompanyUnverified #AmazonRelevant

### 55. N+1 queries: how do you approach it?

**Answer**

**Approach:** I detect per-record round trips and use joins or batching where suitable.

**Practical example and tradeoff:** Joining multiple collections can multiply rows excessively.

**Verification:** Measure query count, returned bytes and authorization scope.

**Tags:** #N1Queries #CompanyUnverified #AmazonRelevant

### 56. Transactions: how do you approach it?

**Answer**

**Approach:** I choose transaction boundaries and isolation to protect business invariants.

**Practical example and tradeoff:** A transaction alone may not prevent a lost read-modify-write update.

**Verification:** Test concurrent operations and external-effect reconciliation.

**Tags:** #Transactions #CompanyUnverified #AmazonRelevant

### 57. Lost updates: how do you approach it?

**Answer**

**Approach:** I use atomic version checks or appropriate locks.

**Practical example and tradeoff:** A stale editor receives a conflict instead of overwriting another edit.

**Verification:** Test concurrent updates and meaningful merge behavior.

**Tags:** #LostUpdates #CompanyUnverified #AmazonRelevant

### 58. Schema migrations: how do you approach it?

**Answer**

**Approach:** I expand, backfill, switch and contract in compatible stages.

**Practical example and tradeoff:** Dropping a column can break old workers during rollout.

**Verification:** Test mixed versions, locks and data recovery.

**Tags:** #SchemaMigrations #CompanyUnverified #AmazonRelevant

### 59. Database caching: how do you approach it?

**Answer**

**Approach:** I cache measured expensive reads with explicit freshness and isolation.

**Practical example and tradeoff:** A cached stock count cannot authorize a reservation.

**Verification:** Test cache loss, stampedes and permission revocation.

**Tags:** #DatabaseCaching #CompanyUnverified #AmazonRelevant

### 60. Customer data imports: how do you approach it?

**Answer**

**Approach:** I validate schema, business meaning, duplicates and references with provenance.

**Practical example and tradeoff:** A dry run can expose spreadsheet mapping errors.

**Verification:** Reconcile accepted and rejected records and test idempotent replay.

**Tags:** #CustomerDataImports #CompanyUnverified #AmazonRelevant


## Authentication and application security (61–70)

### 61. Authentication versus authorization: how do you approach it?

**Answer**

**Approach:** I establish identity and enforce action-resource-tenant permissions server-side.

**Practical example and tradeoff:** A guessed record ID must not grant access.

**Verification:** Test denied reads, writes, exports and background jobs.

**Tags:** #AuthenticationVersusAuthorization #CompanyUnverified #AmazonRelevant

### 62. Sessions and JWTs: how do you approach it?

**Answer**

**Approach:** I compare opaque sessions and signed tokens by revocation, expiry, audience and exposure.

**Practical example and tradeoff:** Signed JWT claims are not necessarily encrypted or current.

**Verification:** Test token validation and permission changes.

**Tags:** #SessionsAndJwts #CompanyUnverified #AmazonRelevant

### 63. Secure session lifecycle: how do you approach it?

**Answer**

**Approach:** I use protected transport, appropriate cookie attributes, rotation, expiry and invalidation.

**Practical example and tradeoff:** HttpOnly limits script reading but does not prevent malicious script actions.

**Verification:** Test logout, renewal, fixation and CSRF controls.

**Tags:** #SecureSessionLifecycle #CompanyUnverified #AmazonRelevant

### 64. CSRF: how do you approach it?

**Answer**

**Approach:** I protect cookie-authenticated mutations using appropriate tokens, origin checks and cookie policy.

**Practical example and tradeoff:** Unreadable cross-origin responses do not prove requests cannot be sent.

**Verification:** Test cross-site submissions and avoid mutations through safe HTTP methods.

**Tags:** #Csrf #CompanyUnverified #AmazonRelevant

### 65. XSS: how do you approach it?

**Answer**

**Approach:** I use context-aware escaping, safe DOM APIs and maintained sanitization for approved rich HTML.

**Practical example and tradeoff:** Framework escaping does not make arbitrary HTML insertion safe.

**Verification:** Test untrusted stored content and use CSP as defense in depth.

**Tags:** #Xss #CompanyUnverified #AmazonRelevant

### 66. SQL injection and mass assignment: how do you approach it?

**Answer**

**Approach:** I parameterize values and allowlist dynamic identifiers and writable fields.

**Practical example and tradeoff:** A valid JSON role field must not change privileges.

**Verification:** Test rejected fields and query construction.

**Tags:** #SqlInjectionAndMassAssignment #CompanyUnverified #AmazonRelevant

### 67. Tenant isolation: how do you approach it?

**Answer**

**Approach:** I derive tenant scope from trusted identity and propagate it through data, caches, files and jobs.

**Practical example and tradeoff:** A filtered browser table is not a security boundary.

**Verification:** Test cross-tenant identifiers, search and cache collisions.

**Tags:** #TenantIsolation #CompanyUnverified #AmazonRelevant

### 68. Secrets: how do you approach it?

**Answer**

**Approach:** I keep credentials server-side with scoped access, rotation and revocation.

**Practical example and tradeoff:** A browser environment variable cannot hide an API secret.

**Verification:** Scan artifacts and test credential rotation.

**Tags:** #Secrets #CompanyUnverified #AmazonRelevant

### 69. Secure uploads: how do you approach it?

**Answer**

**Approach:** I authorize, limit and validate files and isolate untrusted processing.

**Practical example and tradeoff:** Uploaded objects remain quarantined until required checks finish.

**Verification:** Test oversized files, parser failures and unauthorized downloads.

**Tags:** #SecureUploads #CompanyUnverified #AmazonRelevant

### 70. Sensitive customer data: how do you approach it?

**Answer**

**Approach:** I minimize approved data access and use synthetic or de-identified fixtures when feasible.

**Practical example and tradeoff:** Debug traces should not contain full sensitive payloads.

**Verification:** Review retention, access and cleanup with customer owners.

**Tags:** #SensitiveCustomerData #CompanyUnverified #AmazonRelevant


## Testing, debugging and performance (71–80)

### 71. Testing strategy: how do you approach it?

**Answer**

**Approach:** I choose the lowest-cost layer that credibly verifies behavior, with real integration coverage and critical browser journeys.

**Practical example and tradeoff:** An approval feature needs denied transitions and concurrency tests.

**Verification:** Prioritize risk rather than test counts.

**Tags:** #TestingStrategy #CompanyUnverified #AmazonRelevant

### 72. Component testing: how do you approach it?

**Answer**

**Approach:** I test user-observable behavior using roles, labels and meaningful interactions.

**Practical example and tradeoff:** A failed save should preserve input and show actionable feedback.

**Verification:** Verify pending, error and recovery states.

**Tags:** #ComponentTesting #CompanyUnverified #AmazonRelevant

### 73. Reliable browser tests: how do you approach it?

**Answer**

**Approach:** I isolate state, use resilient locators and wait for observable conditions.

**Practical example and tradeoff:** Fixed sleeps hide timing assumptions.

**Verification:** Capture traces and investigate recurring flaky tests.

**Tags:** #ReliableBrowserTests #CompanyUnverified #AmazonRelevant

### 74. Mocking dependencies: how do you approach it?

**Answer**

**Approach:** I use test doubles for focused deterministic cases and separately verify real contracts.

**Practical example and tradeoff:** Simulate a timeout in UI tests and validate the actual adapter in integration tests.

**Verification:** Review fixtures when contracts change.

**Tags:** #MockingDependencies #CompanyUnverified #AmazonRelevant

### 75. Cross-layer debugging: how do you approach it?

**Answer**

**Approach:** I trace a reproducible user action through browser, API, database and dependencies.

**Practical example and tradeoff:** A blank table may reflect denied access rather than rendering failure.

**Verification:** Locate the first divergence and add a regression test.

**Tags:** #CrossLayerDebugging #CompanyUnverified #AmazonRelevant

### 76. Frontend performance: how do you approach it?

**Answer**

**Approach:** I measure LCP, INP, CLS and workflow-specific timings in lab and field data.

**Practical example and tradeoff:** A fast initial page can still have slow search interactions.

**Verification:** Compare representative devices and networks before and after changes.

**Tags:** #FrontendPerformance #CompanyUnverified #AmazonRelevant

### 77. Large tables: how do you approach it?

**Answer**

**Approach:** I use server filtering and pagination or virtualization when warranted.

**Practical example and tradeoff:** Virtualization does not fix an unindexed query.

**Verification:** Test keyboard navigation, selection and screen-reader behavior.

**Tags:** #LargeTables #CompanyUnverified #AmazonRelevant

### 78. Backend bottlenecks: how do you approach it?

**Answer**

**Approach:** I inspect latency distributions, traces, CPU, memory, pool waits and query plans.

**Practical example and tradeoff:** More replicas can worsen a saturated database.

**Verification:** Retest comparable load and tail latency after targeted changes.

**Tags:** #BackendBottlenecks #CompanyUnverified #AmazonRelevant

### 79. HTTP caching: how do you approach it?

**Answer**

**Approach:** I distinguish public versioned assets from private responses and configure validators and variation.

**Practical example and tradeoff:** No-cache permits storage with revalidation; no-store prohibits storage.

**Verification:** Test shared-cache isolation and rollout behavior.

**Tags:** #HttpCaching #CompanyUnverified #AmazonRelevant

### 80. Memory leaks: how do you approach it?

**Answer**

**Approach:** I identify retained references, unbounded caches and missing lifecycle cleanup.

**Practical example and tradeoff:** A listener can retain an unmounted component.

**Verification:** Inspect heap trends over repeated operations and verify bounded growth.

**Tags:** #MemoryLeaks #CompanyUnverified #AmazonRelevant


## Delivery, deployment and operations (81–90)

### 81. Repository architecture: how do you approach it?

**Answer**

**Approach:** I separate client, server, contracts and domain modules by ownership and release needs.

**Practical example and tradeoff:** A monorepo can simplify coordinated changes but does not guarantee modularity.

**Verification:** Verify reproducible setup and prevent server-only imports in browser code.

**Tags:** #RepositoryArchitecture #CompanyUnverified #AmazonRelevant

### 82. Continuous integration: how do you approach it?

**Answer**

**Approach:** I run type checks, static checks, tests, builds and risk-based contract or migration checks.

**Practical example and tradeoff:** A frontend build cannot prove API compatibility.

**Verification:** Protect CI secrets and promote the reviewed artifact.

**Tags:** #ContinuousIntegration #CompanyUnverified #AmazonRelevant

### 83. Containers: how do you approach it?

**Answer**

**Approach:** I package runtime dependencies reproducibly with explicit resource and security configuration.

**Practical example and tradeoff:** A locally working image may fail under customer network policy.

**Verification:** Test runtime identity, startup, shutdown and storage assumptions.

**Tags:** #Containers #CompanyUnverified #AmazonRelevant

### 84. Health checks: how do you approach it?

**Answer**

**Approach:** I distinguish readiness, liveness and startup behavior.

**Practical example and tradeoff:** A temporary dependency outage should not cause fleet-wide restart loops.

**Verification:** Test initialization, draining and degraded dependencies.

**Tags:** #HealthChecks #CompanyUnverified #AmazonRelevant

### 85. Compatible deployments: how do you approach it?

**Answer**

**Approach:** I deploy additive contracts before dependent clients and remove old paths after usage evidence.

**Practical example and tradeoff:** Old browser tabs may survive a backend rollout.

**Verification:** Test mixed versions and migration recovery.

**Tags:** #CompatibleDeployments #CompanyUnverified #AmazonRelevant

### 86. Production observability: how do you approach it?

**Answer**

**Approach:** I track task completion, errors, latency, saturation, queue age and dependencies.

**Practical example and tradeoff:** HTTP success can coexist with failed background jobs.

**Verification:** Define actionable alerts, owners and privacy-safe correlation IDs.

**Tags:** #ProductionObservability #CompanyUnverified #AmazonRelevant

### 87. Feature flags: how do you approach it?

**Answer**

**Approach:** I separate deployment from activation with explicit targeting, defaults and cleanup.

**Practical example and tradeoff:** A client flag cannot enforce backend authorization.

**Verification:** Test important combinations and unavailable flag service behavior.

**Tags:** #FeatureFlags #CompanyUnverified #AmazonRelevant

### 88. Incident response: how do you approach it?

**Answer**

**Approach:** I prioritize safe mitigation, preserve evidence and communicate verified impact.

**Practical example and tradeoff:** Rollback may be unsafe after irreversible data changes.

**Verification:** Verify workflow recovery and reconcile failed jobs before closure.

**Tags:** #IncidentResponse #CompanyUnverified #AmazonRelevant

### 89. Restricted enterprise deployment: how do you approach it?

**Answer**

**Approach:** I validate identity, network routes, proxies, certificates and approved artifacts early.

**Practical example and tradeoff:** A local demo cannot establish production connectivity.

**Verification:** Run a thin slice in the target environment and document blocked dependencies.

**Tags:** #RestrictedEnterpriseDeployment #CompanyUnverified #AmazonRelevant

### 90. Operational handoff: how do you approach it?

**Answer**

**Approach:** I deliver architecture, runbooks, access ownership, recovery steps and known limitations.

**Practical example and tradeoff:** A receiving engineer should be able to perform a routine release.

**Verification:** Rehearse a representative incident and confirm support ownership.

**Tags:** #OperationalHandoff #CompanyUnverified #AmazonRelevant


## Practical full-stack and FDE scenarios (91–100)

### 91. Master-detail API interaction: how do you approach it?

**Answer**

**Attribution:** Adapted only from the table-to-detail interaction in the June 30, 2021 AVB Marketing entry in this [candidate listing](https://www.glassdoor.com/Interview/typescript-full-stack-developer-interview-questions-SRCH_KO0%2C31.htm). Not independently verified.

**Approach:** I use stable row IDs, accessible selection and authorized detail requests with explicit UI states.

**Practical example and tradeoff:** Rapid selection can produce out-of-order responses.

**Verification:** Cancel or ignore stale requests; test denied access, deletion and dialog focus if applicable.

**Tags:** #MasterDetailApiInteraction #AVBMarketing #CandidateReportedAdapted

### 92. Searchable customer table: how do you approach it?

**Answer**

**Approach:** I implement one vertical slice from accessible filters to validated API and indexed query.

**Practical example and tradeoff:** URL query state supports navigation and sharing.

**Verification:** Test pagination resets, empty results, authorization and rapid searches.

**Tags:** #SearchableCustomerTable #CompanyUnverified #AmazonRelevant

### 93. Asynchronous CSV import: how do you approach it?

**Answer**

**Approach:** I authorize uploads, register durable jobs and process bounded batches with row-level errors.

**Practical example and tradeoff:** Explicit partial success differs from atomic whole-file acceptance.

**Verification:** Reconcile counts, test replay and secure error reports and file retention.

**Tags:** #AsynchronousCsvImport #CompanyUnverified #AmazonRelevant

### 94. Multi-reviewer approval: how do you approach it?

**Answer**

**Approach:** I model reviewer decisions, versions and allowed transitions with authoritative checks.

**Practical example and tradeoff:** Parallel approvals can race to finalize a request.

**Verification:** Test concurrent decisions, changed permissions and reliable notification handoff.

**Tags:** #MultiReviewerApproval #CompanyUnverified #AmazonRelevant

### 95. Streamed AI chat: how do you approach it?

**Answer**

**Approach:** I authorize conversations, stream typed events and distinguish partial, stopped and completed output.

**Practical example and tradeoff:** A stopped display does not guarantee remote tools stopped.

**Verification:** Test reconnect, safe rendering, quality, tool authorization and cost limits.

**Tags:** #StreamedAiChat #CompanyUnverified #AmazonRelevant

### 96. Duplicate orders: how do you approach it?

**Answer**

**Approach:** I combine pending UI feedback with durable server idempotency and database constraints.

**Practical example and tradeoff:** A lost response after creation can cause a retry.

**Verification:** Test double clicks, multiple tabs and payment reconciliation.

**Tags:** #DuplicateOrders #CompanyUnverified #AmazonRelevant

### 97. Slow UI with fast API: how do you approach it?

**Answer**

**Approach:** I align browser and backend timing boundaries and inspect sequential calls, payload parsing and rendering.

**Practical example and tradeoff:** A fast handler may serve an oversized response.

**Verification:** Measure actual task completion before and after a targeted fix.

**Tags:** #SlowUiWithFastApi #CompanyUnverified #AmazonRelevant

### 98. Offline field application: how do you approach it?

**Answer**

**Approach:** I persist approved local drafts and queue permitted operations with stable IDs and conflict rules.

**Practical example and tradeoff:** Scarce-resource reservations may require online authority.

**Verification:** Test disconnection at each transition, local cleanup and sync status.

**Tags:** #OfflineFieldApplication #CompanyUnverified #AmazonRelevant

### 99. One-week customer pilot: how do you approach it?

**Answer**

**Approach:** I agree on one valuable workflow, acceptance criteria and access constraints before building a thin slice.

**Practical example and tradeoff:** Mocks accelerate isolated development but do not validate customer integrations.

**Verification:** Reserve time for user feedback, deployment and a documented production gap review.

**Tags:** #OneWeekCustomerPilot #CompanyUnverified #AmazonRelevant

### 100. Definition of done: how do you approach it?

**Answer**

**Approach:** I verify the agreed workflow across UI, API, data, security, deployment and support.

**Practical example and tradeoff:** A merged change is not evidence of adoption.

**Verification:** Confirm acceptance, operational ownership, limitations and measurable task success.

**Tags:** #DefinitionOfDone #CompanyUnverified #AmazonRelevant


## Implementation patterns

### Race-safe search in React

```tsx
useEffect(() => {
  const controller = new AbortController();
  let active = true;
  setResult({ status: 'loading' });
  async function load() {
    try {
      const response = await fetch(`/api/customers?q=${encodeURIComponent(query)}`, {
        signal: controller.signal,
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = CustomerListSchema.parse(await response.json());
      if (active) setResult({ status: 'success', data });
    } catch (error) {
      if (active && !controller.signal.aborted) setResult({ status: 'error' });
    }
  }
  void load();
  return () => { active = false; controller.abort(); };
}, [query, tenantId]);
```

Illustrative fragment: the application supplies the schema, state types and authorized tenant context. The server must independently enforce tenant scope. Clear previous tenant data at the identity boundary.

### Atomic optimistic concurrency

```sql
UPDATE approval_requests
SET status = $1, version = version + 1
WHERE tenant_id = $2 AND id = $3 AND version = $4
  AND status = $5
RETURNING id, status, version;
```

Use parameterized values, trusted tenant context and validated transitions. Zero rows may mean missing, denied or conflicting state; map the outcome without leaking protected record existence.

### Asynchronous import lifecycle

```mermaid
stateDiagram-v2
    [*] --> Accepted
    Accepted --> Processing
    Processing --> Completed
    Processing --> PartialSuccess
    Processing --> Failed
    Processing --> CancelRequested
    CancelRequested --> Cancelled
    CancelRequested --> Completed
```

Cancellation is a request, not proof that committed effects were undone. Define terminal states and reconciliation before exposing retry controls.

## Production readiness checklist

- [ ] Acceptance criteria reflect the actual customer task.
- [ ] Keyboard access, focus, labels and error recovery are verified.
- [ ] Server authorization and cross-tenant denial tests pass.
- [ ] Contracts cover stale responses, retries and concurrent changes.
- [ ] Database invariants and external effects are protected or reconciled.
- [ ] Customer identity, network and deployment constraints are tested.
- [ ] Migrations and rollback or roll-forward procedures are rehearsed.
- [ ] Telemetry covers user outcomes without exposing sensitive data.
- [ ] Support owner, runbook, recovery targets and known limitations are agreed.

## Technical references

- [MDN: microtasks](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide), [Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch), [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)
- [TypeScript narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [React state snapshots](https://react.dev/learn/state-as-a-snapshot), [Effects](https://react.dev/reference/react/useEffect)
- [Node.js event loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html), [CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Testing Library principles](https://testing-library.com/docs/guiding-principles/), [Playwright best practices](https://playwright.dev/docs/best-practices), [Web Vitals](https://web.dev/articles/vitals)

## Continue learning

[System design](../03-system-design/README.md) · [JavaScript and TypeScript](../06-javascript-typescript/README.md) · [React frontend](../07-react-frontend/README.md) · [Backend APIs](../08-backend-apis/README.md) · [Databases](../09-databases/README.md) · [Customer deployment](../17-customer-deployment/README.md)
