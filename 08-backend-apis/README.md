# Backend APIs

API design and implementation: REST and RPC contracts, auth, pagination, idempotency, webhooks, and integrating with systems the customer already runs.

These 32 exercises focus on the API portion of publicly reported interview prompts. A linked company hashtag identifies the reported parent prompt. The endpoint contracts, production constraints, and sample answers are practice material.

## API contracts for product workflows

### 1. How would you design a contacts API for incremental sync across a customer's devices?

**Answer**

Provide a paginated snapshot with a consistent starting point, then a changes endpoint with an opaque sync token. Include deletion tombstones and return an explicit resync response when a token expires. Authenticate per user and check ownership for every contact operation.

[#dropbox](https://frontendlead.com/discuss/t/dropbox-frontend-js-interview/720 "Dropbox frontend candidate account")

### 2. How would a restaurant reservation API prevent two users from claiming the same availability?

**Answer**

Use a short-lived hold with an expiry and confirm it in a transaction that enforces capacity. Scope idempotency keys to the submitting principal and operation. Return availability conflicts explicitly and make retries with the original key return the original outcome.

[#dropbox](https://www.frontendinterviewhandbook.com/companies/dropbox-front-end-interview-questions "Front End Interview Handbook Dropbox question list")

### 3. How would you design URL creation and redirect endpoints for a short-link service?

**Answer**

Use a unique code constraint and retry allocation on collision. Define whether aliases can be edited, then choose redirect and cache behavior that honors that policy. Separate redirection from asynchronous analytics so telemetry failures do not slow redirects.

[#amazon](https://www.hellointerview.com/guides/amazon/l6 "Hello Interview Amazon L6 interview guide")

### 4. How would you make a parcel locker API handle a retry during pickup?

**Answer**

Record a pickup attempt against the package and locker, and make the attempt replayable by ID. Give one-time codes a lifetime and consume them atomically. Track controller acknowledgments separately so a timeout does not automatically authorize another opening.

[#amazon](https://www.hellointerview.com/guides/amazon/l5 "Hello Interview Amazon L5 interview guide")

### 5. How would a parking API manage inventory across nearby garages?

**Answer**

Return estimates in search and treat a reservation as authoritative only after a transactional capacity check at the selected garage. Expire unused holds, distinguish arrival from reservation, and make check-in idempotent for a retried gate request.

[#amazon](https://www.hellointerview.com/guides/amazon/l5 "Hello Interview Amazon L5 interview guide")

### 6. How should a ride-matching API represent a booking that is still searching for a driver?

**Answer**

Return a ride ID and an initial state. Publish monotonic status updates and let clients fetch current status on reconnect. Match and claim drivers atomically, and define what happens when a rider cancels at the same time a driver accepts.

[#amazon](https://www.hellointerview.com/guides/amazon/l5 "Hello Interview Amazon L5 interview guide"), [#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide")

### 7. How would you design API endpoints for a large video upload that takes time to process?

**Answer**

Create an upload session and authorize bounded parts for direct storage upload. Idempotently finalize a verified upload and expose processing status separately from transfer progress. Publish playable renditions only after successful processing and expire abandoned sessions.

[#amazon](https://www.hellointerview.com/guides/amazon/l5 "Hello Interview Amazon L5 interview guide")

### 8. How would a collaborative document API handle duplicate updates and reconnects?

**Answer**

Give each operation a client-generated ID and persist it with an authoritative revision or causal metadata, depending on the collaboration protocol. Acknowledge duplicates consistently. On reconnect, stream changes from the client's checkpoint or fall back to a snapshot.

[#amazon](https://www.hellointerview.com/guides/amazon/l5 "Hello Interview Amazon L5 interview guide")

### 9. How would you expose message history and real-time delivery for a chat API?

**Answer**

Accept a sender-scoped message ID for retries and durably assign a conversation position. Provide cursor pagination for history and a reconnect cursor for real-time delivery. Apply conversation membership checks to both interfaces.

[#amazon](https://www.hellointerview.com/guides/amazon/manager "Hello Interview Amazon manager interview guide"), [#airbnb](https://www.hellointerview.com/guides/airbnb/g9 "Hello Interview Airbnb G9 interview guide")

### 10. How would a short-post API support deletion when feed caches still hold the post?

**Answer**

Write an authoritative deletion marker and publish invalidation events. Filter references to deleted posts during feed assembly until caches converge. Apply visibility checks to direct lookups and define the lifetime of tombstones before purging them.

[#amazon](https://www.hellointerview.com/guides/amazon/manager "Hello Interview Amazon manager interview guide")

### 11. How would you design an API for conflict-aware file sync and sharing?

**Answer**

Give each file an ID and a content revision. Require an expected revision for overwrites and expose conflicts so clients can retain both edits. Recheck sharing permissions when issuing a time-limited download URL and paginate file changes with a durable cursor.

[#meta](https://www.hellointerview.com/guides/meta/m1 "Hello Interview Meta manager interview guide")

## Asynchronous work, feeds, and aggregation

### 12. How would you expose an asynchronous code submission API?

**Answer**

Accept the submission, return a durable ID, and queue execution under resource limits. Separate infrastructure failure from a completed verdict. Allow status polling by the authorized submitter and make retry of submission creation safe.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide"), [#amazon](https://www.hellointerview.com/guides/amazon/manager "Hello Interview Amazon manager interview guide")

### 13. How would you expose a price-alert API that avoids repeated alerts for one price change?

**Answer**

Store the threshold, currency, and subscription state. Detect threshold crossings from versioned observations and use a stable notification identity per crossing. Publish through a durable queue and let consumers deduplicate retries.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide")

### 14. How would you accept bids for an auction when requests arrive concurrently at closing time?

**Answer**

Define closing against authoritative server time, and enforce bid eligibility and the minimum increment in one atomic operation. Record accepted bids in order and return the saved result for a retried bid ID. Retain a history for dispute review.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide")

### 15. How would you design seat-hold and checkout endpoints for a high-demand event?

**Answer**

Enforce one active claim per seat in the data store and give holds short expirations. Make checkout retries return the previously created order when appropriate. Confirm payment through a recoverable workflow and define how expiry races are reconciled.

[#google](https://www.hellointerview.com/guides/google/l5 "Hello Interview Google L5 interview guide"), [#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide"), [#amazon](https://www.hellointerview.com/guides/amazon/l6 "Hello Interview Amazon L6 interview guide")

### 16. How would you design an API for popular songs over a rolling time window?

**Answer**

Define the window, geography, and tie-breaking policy. Process play events with stable IDs and aggregate into time buckets. Serve a versioned ranked snapshot with its generation time and decide how late events revise published results.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide")

### 17. How would you accept advertising click events while avoiding inflated counts from repeated delivery?

**Answer**

Validate the event and assign or accept a stable event ID, then durably enqueue before acknowledging. Deduplicate within a documented retention window. Reconcile aggregated counts against stored source events and specify how late arrivals affect reports.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide")

### 18. How would you design a game leaderboard API with stable pagination during score updates?

**Answer**

Define the score update and tie rules. If pages must stay consistent, paginate against a ranked snapshot and encode its version in the cursor. Include a separate rank lookup so clients can find their own entry without paging through the whole board.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide"), [#google](https://www.hellointerview.com/guides/google/manager "Hello Interview Google manager interview guide")

### 19. How would you paginate a personalized feed when ranking can change between requests?

**Answer**

Decide whether scrolling needs a stable snapshot or may accept refreshed ranking. Bind the cursor to the chosen ranking context and deterministic tie-breaker. Deduplicate by item ID and recheck visibility on every page.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide")

### 20. How would you design a photo-post creation API that validates uploads before publication?

**Answer**

Create a draft linked to authorized upload sessions. Validate uploaded objects and prepare derivatives asynchronously. Publish the draft once required checks pass, and expose failed or pending states without revealing private uploads through public endpoints.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 interview guide")

### 21. How would delivery APIs handle a restaurant canceling while a courier is being assigned?

**Answer**

Define allowed order and assignment transitions and make contested writes conditional on the current revision. Emit durable events to release the courier and trigger compensation when necessary. Give clients a status endpoint to reconcile delayed updates.

[#meta](https://www.hellointerview.com/guides/meta/m1 "Hello Interview Meta manager interview guide")

## Infrastructure and integrations

### 22. How would clients receive changes to a distributed blocking list without missing a revision?

**Answer**

Publish versioned snapshots and ordered changes. Require a client that sees a gap to fetch a fresh snapshot, and apply snapshots atomically. Set a policy for how long a client may continue using stale data.

[#google](https://www.hellointerview.com/guides/google/l5 "Hello Interview Google L5 interview guide")

### 23. How would you expose cache invalidation without allowing a late read to put stale data back?

**Answer**

Use versioned cache values or generation numbers and compare on writes. Invalidate after a source commit and bound retention with TTLs. Specify behavior when the cache is down and protect the backing store from a sudden miss surge.

[#google](https://www.hellointerview.com/guides/google/manager "Hello Interview Google manager interview guide")

### 24. How would you build a monitoring ingestion API that distinguishes a dead host from lost telemetry?

**Answer**

Attach host identity, sequence, and observation time to reports and preserve collector receipt time. Alert on missing telemetry separately from explicit health failures. Use heartbeat deadlines that tolerate ordinary jitter and alert on gaps affecting entire collectors.

[#google](https://www.hellointerview.com/guides/google/l5 "Hello Interview Google L5 interview guide")

### 25. How would you expose trending hashtags without rescanning all posts on every request?

**Answer**

Aggregate normalized tags by event-time window and maintain ranked results per supported segment. Serve dated snapshots, bound the number of segments, and define spam filtering and late-event handling before comparing results.

[#google](https://www.hellointerview.com/guides/google/l5 "Hello Interview Google L5 interview guide")

### 26. How would you design a notification API when one provider is down and user preferences change?

**Answer**

Accept a durable notification request with an idempotency key, then dispatch by channel. Recheck preferences close to delivery, track each channel attempt, and retry transient failures under a deadline. Use a dead-letter queue and controlled replay for durable failures.

[#airbnb](https://www.hellointerview.com/guides/airbnb/g9 "Hello Interview Airbnb G9 interview guide")

### 27. How would a rental reservation API prevent overlapping bookings across a date range?

**Answer**

Store date ranges with clear boundary semantics and enforce non-overlap or equivalent day-level capacity atomically. Quote a price and policy version, make confirmation replay-safe, and return current availability when a quote can no longer be honored.

[#airbnb](https://www.hellointerview.com/guides/airbnb/g9 "Hello Interview Airbnb G9 interview guide")

### 28. How would you design a booking waitlist that gives the next eligible user a fair chance?

**Answer**

Define queue order and eligibility independently. When capacity opens, atomically issue one expiring offer and advance only after decline or timeout. Make acceptance conditional on the active offer ID and document how cancellations and exceptions affect fairness.

[#airbnb](https://www.hellointerview.com/guides/airbnb/g9 "Hello Interview Airbnb G9 interview guide")

### 29. How would a job API let workers retry safely after a crash?

**Answer**

Persist jobs before returning their IDs and let workers claim them through expiring leases. Use fencing tokens where a stale worker could overwrite a new result. Bound retries, preserve attempt history, and use idempotent job effects or an application-level deduplication key.

[#airbnb](https://www.hellointerview.com/guides/airbnb/g9 "Hello Interview Airbnb G9 interview guide")

### 30. How would you design delivery and replay for customer webhooks?

**Answer**

Persist events and deliveries with stable IDs, sign outbound requests, and retry transient failures with backoff. Expose observable attempt status and keep replay tied to the same event identity. Document which ordering guarantees apply so customers can reconcile out-of-order events.

[#stripe](https://codesnatch.io/community/interview-experiences/system-design-interview-at-stripe "Stripe webhook design candidate account")

### 31. How would a ledger API make posting a payment safe when the client does not receive a response?

**Answer**

Record balanced debit and credit entries in one durable transaction and associate them with a scoped unique idempotency key. Reject a reused key with different inputs and return the original result for an identical retry. Use compensating entries for corrections so the audit trail survives.

[#stripe](https://www.hacktherounds.com/blog/stripe-software-engineer-vo-5round-interview-experience-2026-offer "Stripe ledger design candidate account")

### 32. How would you add a call to an unfamiliar partner API and verify the integration?

**Answer**

Read its contract and reproduce one endpoint with a sandbox request or documented fixture. Validate status and response shape at the client boundary. Add timeouts, tests for malformed data and transient errors, and logs that preserve request IDs without storing secrets.

[#stripe](https://www.reddit.com/r/leetcode/comments/1mgcc99/stripe_integration_and_bug_bash_rounds_interview/ "Stripe integration round candidate account")
