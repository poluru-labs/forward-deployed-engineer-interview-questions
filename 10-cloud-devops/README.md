# Cloud and DevOps

Deployment questions: containers, CI, infrastructure as code, environments, secrets, observability, and getting a build running inside a customer's cloud or VPC.

These are 100 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions. Labels outside those five company folders point at the shared others guide.


## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| Artifacts | Ship one immutable digest. Pin base images, lock dependencies, and record the commit and build inputs. |
| Runtime | Run as non-root. Separate startup from liveness. Size memory for the peak, not the average. |
| Delivery | Test fast on every change. Promote the same artifact. Refuse an older release. Gate a thin canary on real successes. |
| Schema changes | Expand, then migrate, then contract, so a rollback does not require an emergency restore. |
| Infrastructure as code | Separate shared state from customer state. Import live resources before the first apply. Review every replacement. |
| Orchestration | Requests reserve capacity and limits contain bursts. Scale workers on queue age, not only on CPU. |
| Networks | Prefer a private endpoint for one service. Translate overlapping address ranges. Allowlist the address you measured. |
| Identity | Use short-lived workload identity. Keep secrets out of images, logs, and state. Separate deploy rights from runtime rights. |
| Signals | Page on a symptom a person must act on. Split queue wait, processing, and downstream time. |
| Recovery | Take backup frequency from the recovery point objective and the restore path from the recovery time objective. Practice the restore. |
| Customer clouds | Confirm access, quotas, and a rollback owner before the first deploy. Ship an offline bundle when there is no egress. |

**Release habit:** promote one digest, inject configuration at deploy time, and keep a rollback the previous schema can still run.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Containers and build artifacts |
| 11–20 | CI/CD and release safety |
| 21–30 | Infrastructure as code |
| 31–40 | Kubernetes and workload orchestration |
| 41–50 | Networking and private connectivity |
| 51–60 | Identity, secrets, and artifact trust |
| 61–70 | Observability and incident response |
| 71–80 | Reliability and disaster recovery |
| 81–90 | Capacity, scaling, and cost |
| 91–100 | Customer environments and handoff |

## Containers and build artifacts

### 1. How would you containerize a service that builds successfully on laptops but fails in CI?

**Answer**

Pin the base image, system packages, and user so CI matches the laptop toolchain. Compare the failing layer with a local build that uses the same Dockerfile and CPU architecture.

[#amazon]

### 2. What belongs in a multi-stage Docker build for a service that compiles native dependencies?

**Answer**

Compile native dependencies in a builder stage, then copy only the runtime binary and required libraries into the final image. Leave compilers and package caches out of the artifact you ship.

[#amazon]

### 3. How would you make container builds reproducible six months after the original release?

**Answer**

Pin base-image digests, lock dependency versions, and record the build arguments. Rebuild from that lockfile and Dockerfile rather than from a floating tag.

[#amazon]

### 4. What checks would you run before shipping an image to a customer whose hosts use ARM64?

**Answer**

Build and run an ARM64 image in CI, including native extensions, before you publish it. Confirm the manifest lists the customer's architecture and that the entrypoint starts on that CPU.

[#amazon]

### 5. How would you trace a deployed image back to its source commit and build inputs?

**Answer**

Stamp the image with the commit SHA, lockfile hash, and build id, and store that metadata in the registry and on the running workload. Support should be able to resolve a digest without guessing which pipeline produced it.

[#amazon]

### 6. How would you shrink a model-serving image when most of its size comes from dependencies?

**Answer**

Split model weights from the code image, or prune unused libraries and use a smaller runtime base. Measure the cold-start size after the split, not the uncompressed build context.

[#google]

### 7. How would you design an image startup sequence that can distinguish slow initialization from a crash?

**Answer**

Use a startup probe for the long initialization and a liveness probe that fails only when the process stops making progress. A slow load should delay readiness without causing a restart loop.

[#google]

### 8. How should an application running as a non-root user handle a mounted volume it needs to write to?

**Answer**

Run as non-root and mount the volume with a group the process can write to. Fix ownership in the security context instead of making the volume world-writable or starting the app as root.

[#google]

### 9. How would you diagnose a container that gets killed in production even though average memory usage looks low?

**Answer**

Inspect memory peaks, page cache, and the OOM limit rather than the average. A short spike or a missing limit can kill the container while the mean still looks safe.

[#google]

### 10. How would you distribute large model artifacts so replicas can start without overwhelming object storage?

**Answer**

Download large artifacts once to a node or shared cache and let replicas read from there. Stagger or range the fetches so a scale-out does not stampede object storage.

[#google]

## CI/CD and release safety

### 11. Which CI checks would you run on every pull request, and which would you reserve for release candidates?

**Answer**

Run lint, unit tests, and a fast image build on every pull request. Save integration tests, release-artifact scans, and deploy dry runs for the release candidate.

[#microsoft]

### 12. How would you promote the same artifact through staging and production while changing environment configuration?

**Answer**

Promote one immutable image digest and inject environment config at deploy time. Do not rebuild the artifact just to change a setting.

[#microsoft]

### 13. How would you design automated rollout gates for a canary serving a small share of low-volume traffic?

**Answer**

Gate promotion on error rate, latency, and a minimum number of successful requests, and extend the bake time when traffic is too thin to judge. Automatic rollback should use those same signals.

[#microsoft]

### 14. How would you roll back an application after a release performed a backward-incompatible schema change?

**Answer**

Prefer expand-and-contract migrations so the previous application can still run. If a breaking schema change already shipped, restore the previous schema and data before you roll the app back.

[#microsoft]

### 15. How would you stop an older deployment from overwriting a newer one when two pipelines overlap?

**Answer**

Record a monotonic release version and refuse to apply an older one. Overlapping pipelines must compare that version before they write.

[#microsoft]

### 16. How would you give CI short-lived cloud credentials without putting a persistent cloud key in repository secrets?

**Answer**

Give CI a provider role via OIDC and let the job assume short-lived credentials. The repository should store the role identifier, not a long-lived access key.

[#amazon]

### 17. How would you handle flaky integration tests that rely on a customer's test environment?

**Answer**

Quarantine tests that fail without a product change, and keep a deterministic suite as the merge gate. Treat the customer environment as an owned integration signal, not as the only check.

[#amazon]

### 18. How would you verify image provenance before a deployment controller accepts the image?

**Answer**

Require an image signature and a digest that matches the signed build record before the controller accepts it. Reject moving tags and unsigned images.

[#amazon]

### 19. How would you keep database migrations from running twice when two deployment jobs retry?

**Answer**

Make each migration idempotent and take a lease so only one job applies a version. A retry should see that version as already applied and exit cleanly.

[#amazon]

### 20. How would you release a change behind a feature flag that different customer accounts can adopt on different dates?

**Answer**

Read the flag from account configuration at runtime, with a default and an audit of who enabled it. Ship the code once, and let each account turn the behavior on when that account is ready.

[#amazon]

## Infrastructure as code

### 21. How would you divide Terraform state between shared infrastructure and customer-specific environments?

**Answer**

Keep shared platform state in one state file and give each customer environment its own state and identity. A bad plan for one customer must not be able to change another customer's resources.

[#amazon]

### 22. What would you do when an infrastructure plan detects drift caused by an emergency console fix?

**Answer**

Import the console fix into code, then plan again and confirm the only diff is that fix. Do not apply a plan that would revert the emergency change or refresh unrelated resources.

[#amazon]

### 23. How would you start managing an existing customer network with infrastructure as code while minimizing disruption?

**Answer**

Import the live resources and generate config that matches them before the first apply. The first plan should show no replacement of live network resources.

[#amazon]

### 24. How would you handle an infrastructure apply that creates some resources and then fails?

**Answer**

Stop, read the partial state, and rerun a plan before you try again. Import or delete orphaned resources so the next apply converges instead of creating duplicates.

[#amazon]

### 25. How would you refactor infrastructure modules without accidentally replacing persistent resources?

**Answer**

Use move operations when you rename, and confirm the plan updates persistent resources in place. Review every force-new attribute before you apply.

[#amazon]

### 26. How would you structure reusable modules that support customer naming and tagging rules?

**Answer**

Pass names, tags, and regions in as variables and keep one customer's account ids out of the module. Validate required tags so every stack emits the customer's labels.

[#microsoft]

### 27. How would you prevent a plan for a test environment from using production credentials?

**Answer**

Separate credentials, backends, and workspaces by environment, and deny production roles in the test pipeline. A test plan should display the test account id before anyone applies it.

[#microsoft]

### 28. Which values would you keep out of infrastructure state, and how would workloads obtain them instead?

**Answer**

Keep passwords, keys, and tokens out of state. Have workloads read them at runtime from a secret manager with their own identity.

[#microsoft]

### 29. How would you manage resource quotas and provider version upgrades across many environments?

**Answer**

Pin provider versions in the repo and upgrade one non-production environment first. Watch quotas in the plan, and request increases before an apply that needs more capacity.

[#microsoft]

### 30. How would you review an infrastructure change that replaces a resource shared by several teams?

**Answer**

Show the replacement, name the teams that share the resource, and apply only in a window with a rollback. A shared change needs each owner's approval, not only the author's.

[#microsoft]

## Kubernetes and workload orchestration

### 31. When would a managed container service be sufficient for a customer deployment, and when would you choose Kubernetes?

**Answer**

Use a managed container service for a few services with simple scaling and less cluster work. Choose Kubernetes when you need custom scheduling, GPUs, mixed workloads, or the customer already runs a cluster.

[#google]

### 32. How would you set resource requests and limits for an API with bursty traffic and predictable background workers?

**Answer**

Set requests from the normal working set so the scheduler reserves enough, and set limits at the burst you are willing to stop. Give the API headroom for spikes, and let background work queue instead of reserving the peak.

[#google]

### 33. What should startup, readiness, and liveness probes measure for a service that loads a model on boot?

**Answer**

Let the startup probe cover model load, the readiness probe mean a real request can be served, and the liveness probe fail only when the process is stuck. Loading should not look like a deadlock.

[#google]

### 34. How would you debug a deployment where every replica remains pending after a capacity change?

**Answer**

Compare requests with allocatable CPU, memory, GPU, and ports, then check taints, affinity, and quotas. Pending usually means nothing can satisfy the pod spec, not that the image failed to start.

[#google]

### 35. How would you let a cluster drain a node without interrupting long-running requests?

**Answer**

Fail readiness as soon as shutdown starts, and set a termination grace period long enough for in-flight work. The load balancer should stop sending requests before the process exits.

[#google]

### 36. How would you scale queue consumers when CPU usage is low but the oldest message keeps getting older?

**Answer**

Scale on queue depth and oldest-message age, not on CPU. Low CPU with a growing backlog means you need more consumers or the handler is blocked elsewhere.

[#amazon]

### 37. What would you include in a Kubernetes upgrade rehearsal for a customer with admission policies?

**Answer**

Rehearse the version jump on a cluster that copies the customer's admission policies, node pools, and add-ons. Confirm workloads still schedule, and write down policy exceptions before the production window.

[#amazon]

### 38. How would you prevent a noisy workload from starving other tenants on a shared cluster?

**Answer**

Give each tenant requests, limits, and a quota, and move noisy burst jobs to their own pool when they need it. A limit stops one workload from taking the node others were scheduled onto.

[#amazon]

### 39. How would you handle scheduled jobs that can overrun their next start time?

**Answer**

Forbid overlapping runs or guard the job with a lock, and skip or delay the next start if a run overruns. Do not stack copies of a job that is still working.

[#amazon]

### 40. How would you design placement rules for GPU inference replicas when one availability zone has limited GPU supply?

**Answer**

Spread GPU replicas across zones that have supply, and keep a smaller fallback where the scarce zone is full. Do not require every replica in the zone that cannot grow, and surface a full zone as a scheduling failure.

[#amazon]

## Networking and private connectivity

### 41. How would you choose between peering, private endpoints, and a VPN for a customer-hosted integration?

**Answer**

Use a private endpoint when the customer should reach one managed service without joining your whole network. Use peering for many private services on both sides, and a VPN when ranges are small and no endpoint exists.

[#amazon]

### 42. How would you trace a request from a customer's VPC to a managed API when public egress is disabled?

**Answer**

Follow DNS, the private endpoint or proxy, security groups, and the route that stays on the private network. With public egress disabled, the usual faults are a missing endpoint, a wrong private zone, or a route to a public address.

[#amazon]

### 43. What would you check when an internal service resolves in one subnet but fails in another?

**Answer**

Compare routes, resolver rules, and network policy in both subnets. The name can resolve to an address that only one subnet can route.

[#amazon]

### 44. How would you connect two networks whose IP address ranges overlap?

**Answer**

Put a NAT or proxy between the networks so each side keeps its own addresses. Peering cannot succeed while both sides claim the same range.

[#amazon]

### 45. How would you verify the actual source IP and DNS name a customer should allowlist?

**Answer**

Measure the egress address and the DNS name the customer actually connects to, including load-balancer and endpoint names. Have them allowlist that address, not an internal pod address.

[#amazon]

### 46. How would you scope outbound access for workloads that must reach a small set of approved services?

**Answer**

Deny outbound traffic by default and allow only approved hosts and ports, preferably through a proxy that logs the destination. Workloads should not be able to open arbitrary connections.

[#microsoft]

### 47. How would you diagnose intermittent TLS failures after a customer rotates its private certificate authority?

**Answer**

Confirm the new private CA is in the trust store of every workload and that servers present a chain it signed. Intermittent failures usually mean some pods or nodes still have the old bundle.

[#microsoft]

### 48. How would you configure ingress timeouts for both streaming responses and short API calls?

**Answer**

Give the streaming route a longer idle timeout and the ordinary API route a short request timeout. One global timeout either cuts streams or holds dead API calls too long.

[#microsoft]

### 49. How would you investigate a load balancer that reports healthy targets while users see gateway timeouts?

**Answer**

Compare the health-check path, the balancer-to-target timeout, and whether the target accepts the balancer's source. A shallow health check can pass while the real request times out.

[#microsoft]

### 50. How would you test cross-zone network failure without disrupting customer traffic?

**Answer**

Shift or block traffic only for a synthetic client or a non-production zone, and watch errors without failing production zones. Do not pull a production route until that test path is isolated.

[#microsoft]

## Identity, secrets, and artifact trust

### 51. How would you give a customer-operated workload temporary access to a deployment artifact in another account?

**Answer**

Let the customer workload assume a role that can read only that artifact for the deploy window. Do not copy a long-lived key into the customer's account.

[#microsoft]

### 52. How would you rotate a database credential while existing connections are serving traffic?

**Answer**

Add the new credential, accept both during the overlap, refresh clients, and remove the old one after connections drain. Watch authentication errors before you delete the old secret.

[#microsoft]

### 53. How would you keep build-time secrets out of image layers and CI logs?

**Answer**

Pass secrets through a mount or a short-lived build input that is absent from layer history, and mask CI logs. Scan the image and the job log for the secret before you publish.

[#microsoft]

### 54. How would you separate the permissions of a deployment pipeline from those of the running service?

**Answer**

Let the pipeline publish and deploy, and give the running service only the permissions it needs at runtime. The service identity should not be able to change its own deployment.

[#microsoft]

### 55. How would you show a customer which workloads can retrieve each production secret?

**Answer**

List each secret, the identities that can read it, and the workloads those identities belong to. Show the customer that inventory instead of a shared admin credential.

[#microsoft]

### 56. How would you handle certificate renewal for a service deployed in a disconnected environment?

**Answer**

Deliver renewed certificates through the customer's approved offline channel and reload them without a public CA check. Track expiry inside the environment so renewal starts before the certificate expires.

[#palantir]

### 57. How would you diagnose an authorization failure that appears after switching from a static token to workload identity?

**Answer**

Compare the workload token's audience, subject, and permissions with what the static token was allowed to do. The usual gap is a missing trust relationship or a scope the static token had implicitly.

[#palantir]

### 58. How would you distribute signed images and software bills of materials through a customer-controlled registry?

**Answer**

Sign images in the pipeline and store signatures and SBOMs in the customer registry. Their admission policy should verify the signature against your key before a node pulls the image.

[#palantir]

### 59. How would you scope a time-limited support role for production incident response?

**Answer**

Issue a role that expires, is limited to named break-glass actions, and audits every use. Remove it when the incident ends and review what it accessed.

[#palantir]

### 60. How would you revoke a compromised deployment credential and verify that pipelines have switched to the replacement?

**Answer**

Revoke the old credential, confirm new jobs assume the replacement, and check that no runner still has the old secret cached. Evidence is a successful new deploy and a failed attempt with the old credential.

[#palantir]

## Observability and incident response

### 61. What service-level indicators would you define for an integration that submits jobs and completes them asynchronously?

**Answer**

Measure acceptance, time to completion, success rate, and the age of the oldest unfinished job. A response that only says accepted is not yet a successful outcome.

[#google]

### 62. How would you separate queue wait, processing time, and downstream latency in telemetry?

**Answer**

Stamp enqueue, start, and downstream-return times and turn them into separate metrics or spans. One duration hides whether you are waiting, working, or blocked on another system.

[#google]

### 63. How would you propagate a correlation ID across HTTP requests, jobs, and third-party callbacks?

**Answer**

Copy the incoming request id onto queue messages and require callbacks to return it. Log that id at each hop so one search reconstructs the job.

[#google]

### 64. How would you start triage when p99 latency rises while p50 stays stable?

**Answer**

Break the tail down by route, dependency, and payload size. A stable median with a worse tail usually means a slow dependency, a hot partition, or a few expensive requests.

[#google]

### 65. How would you decide whether a metric should page someone or appear only on a dashboard?

**Answer**

Page on symptoms a person must act on within minutes, such as a burned error budget or a stuck queue. Put diagnostic detail on a dashboard so it does not wake someone who cannot act.

[#google]

### 66. How would you trace slow first-token delivery through a gateway, model server, and streaming client?

**Answer**

Trace gateway arrival, model-server queueing, and time to the first streamed token. The trace should show whether the delay is network, scheduling, or token generation.

[#openai]

### 67. How would you troubleshoot regional error spikes when a centralized telemetry pipeline is delayed?

**Answer**

Keep a local error count and a recent sample in the region so triage does not wait on the central pipeline. Compare those local signals with the delayed aggregate before you close the incident.

[#openai]

### 68. How would you make production logs useful for support while keeping customer content out of them?

**Answer**

Log identifiers, status codes, and timings, and leave prompts, documents, and secrets out of the line. Support should find the request without reading customer content.

[#openai]

### 69. Which signals would you use to distinguish a capacity shortage from a dependency timeout storm?

**Answer**

A capacity shortage shows saturation: high CPU, full queues, or throttled scaling as load rises. A timeout storm shows errors to one dependency while local resources still have headroom.

[#openai]

### 70. How would you reconstruct an incident timeline when an emergency change happened outside the normal pipeline?

**Answer**

Pull deploy records, audit logs, and manual change tickets into one timeline by time and resource id. Mark the emergency change even though it bypassed the pipeline, and name who made it.

[#openai]

## Reliability and disaster recovery

### 71. How would you translate a customer's recovery time and recovery point objectives into a backup design?

**Answer**

Set backup frequency from the recovery point objective and the restore path from the recovery time objective, including who may restore. A daily snapshot does not meet a five-minute data-loss target.

[#amazon]

### 72. What would you verify during a restore exercise beyond whether the database starts?

**Answer**

Restore into a clean environment and run a read, a write, and an application smoke test. Confirm the restored point, and confirm that secrets and network access work too.

[#amazon]

### 73. How would you decide between active-passive and active-active deployments for a stateful service?

**Answer**

Use active-passive when one writer must own the state and failover can take minutes. Use active-active only when conflicting writes are resolvable and the other region must serve immediately.

[#amazon]

### 74. How would you keep asynchronous writes from being lost or applied twice during failover?

**Answer**

Give every write a stable idempotency key, and have the new primary reconcile anything the old one acknowledged but did not replicate. Do not let both sides accept the same write during the handoff.

[#amazon]

### 75. What would you measure to confirm that cross-region replication is ready for a planned cutover?

**Answer**

Measure replication lag, the unreplicated backlog, and a target-region read that sees a recent write. Cut over only when lag stays inside the recovery point objective under production load.

[#amazon]

### 76. How would you choose timeout and retry budgets across multiple dependent services?

**Answer**

Give each hop a timeout inside the caller's remaining deadline, and retry only operations that are safe to repeat. The retries together must fit the user-facing budget.

[#google]

### 77. How would you keep a failed downstream service from exhausting the upstream connection pool?

**Answer**

Cap concurrent calls and fail fast when the downstream error rate is high, so callers release connections. A bulkhead beats a pool of workers stuck until timeout.

[#google]

### 78. How would you drain a queue safely when a release changes the message format?

**Answer**

Ship a consumer that understands both message formats, drain or rewrite the old messages, then remove the old parser. Do not delete the queue while old messages still need the previous code.

[#google]

### 79. How would you rehearse recovery from a zone outage during normal working hours?

**Answer**

Fail a non-production zone, or a prepared production slice, during the day when the owning team is present. Confirm traffic shifts, alerts fire, and the restore steps match the runbook.

[#google]

### 80. How would you restore a deleted infrastructure dependency when its name is referenced by several applications?

**Answer**

Restore the dependency with the same identity, or update every reference in one reviewed change. Search config, state, and DNS for the old name before you call the applications reattached.

[#google]

## Capacity, scaling, and cost

### 81. How would you load test a service whose traffic arrives in short bursts at predictable times?

**Answer**

Replay the production burst shape and the quiet period before it, not a flat average. A steady test misses the queueing that appears only at the peak.

[#amazon]

### 82. How would you determine whether to scale the API, the workers, or a shared data store first?

**Answer**

Find which stage is saturated and which delay dominates the user path: API CPU, worker backlog, or the data store. Scale that stage, then remeasure before you scale the others.

[#amazon]

### 83. How would you estimate cloud spend per tenant when data transfer and compute are billed separately?

**Answer**

Attribute compute from workload identity and data transfer from each flow's source and destination, then assign both to the tenant. An account total is not a per-tenant cost.

[#amazon]

### 84. How would you choose between on-demand and interruptible instances for replayable jobs?

**Answer**

Use interruptible capacity for jobs that checkpoint and can restart, and on-demand capacity for work that cannot stop. Mix them when you need a baseline that always finishes.

[#amazon]

### 85. How would you handle autoscaling when a downstream API has a fixed request quota?

**Answer**

Scale workers only up to the downstream quota, and queue or shed the rest. More replicas calling a capped API add errors without adding throughput.

[#amazon]

### 86. How would you size an inference pool when requests vary widely in input and output length?

**Answer**

Measure input and output size on real requests, and size the pool for the slow tail rather than the mean prompt. Long outputs hold a replica, so concurrency is not the same as request rate.

[#databricks]

### 87. How would you find the source of a sudden increase in inter-region data transfer costs?

**Answer**

Group transfer cost by source, destination, and resource. A sudden inter-region bill usually comes from a new replica placement, a replication job, or clients reading across regions.

[#databricks]

### 88. How would you schedule batch workloads so interactive requests retain predictable latency?

**Answer**

Give interactive traffic its own capacity and limit batch concurrency to what remains. Pause or delay batch work when interactive latency exceeds its target.

[#databricks]

### 89. How would you test whether a smaller replica count could still meet the service's recovery target?

**Answer**

Run a failover test at the smaller replica count and measure recovery time and errors under load. Spare CPU in steady state does not prove the survivors can absorb a zone loss.

[#databricks]

### 90. How would you set cloud cost alerts that account for expected increases during a customer rollout?

**Answer**

Alert on spend above a baseline that already includes the planned rollout, by account and by service. A flat threshold pages during onboarding and can miss a spike in a quiet account.

[#databricks]

## Customer environments and handoff

### 91. What would you check before the first deployment into a customer's cloud account?

**Answer**

Confirm access, quotas, network paths, identity, approved regions, and who can roll back. Do not deploy until a smoke test and a named customer owner are agreed.

[#palantir]

### 92. How would you package a release for a customer whose environment has no outbound internet access?

**Answer**

Ship a versioned offline bundle of images, manifests, and signatures with checksums and an install order. Assume the environment cannot pull from a public registry.

[#palantir]

### 93. How would you smoke-test a customer deployment using only synthetic data?

**Answer**

Run health checks and a scripted user path against synthetic records in a test tenant. Prove wiring and permissions without reading customer data.

[#palantir]

### 94. How would you coordinate a rollout when app, network, and database changes have separate owners?

**Answer**

Give each owner an entry and exit check, and pause if a dependency is not ready. One person should be able to decide whether the combined rollout continues.

[#palantir]

### 95. What would you include in a runbook so a customer can handle routine upgrades after handoff?

**Answer**

Document the upgrade command, the backup, the health check, the rollback, and who to call. Leave out tools the customer will not have after handoff.

[#palantir]

### 96. How would you reproduce a customer deployment failure when you cannot access the environment directly?

**Answer**

Ask for sanitized logs, the artifact digest, the config, and a timeline, and replay that digest in a lab with the same settings. Start the diagnosis before anyone shares a production login.

[#microsoft]

### 97. How would you support customer-specific settings without maintaining a fork for each customer?

**Answer**

Keep one codebase and put customer differences in versioned flags, limits, and endpoints. Fork only when the difference cannot be expressed as configuration.

[#microsoft]

### 98. How would you detect when a customer installation is behind on upgrades without collecting application data?

**Answer**

Have the installation report its version and a heartbeat, not its business data. Compare that version with the supported set and alert when it falls behind.

[#microsoft]

### 99. How would you plan a migration from a vendor-hosted service to a customer-managed deployment with minimal downtime?

**Answer**

Run the customer-managed stack in parallel, replicate until it is current, and cut traffic in a short window with a tested rollback. Decommission the hosted service only after the new path meets the objective.

[#microsoft]

### 100. What evidence would you gather before asking a customer to sign off on operational readiness?

**Answer**

Show a successful deploy and rollback, dashboards, alert routes, a restore test, owners, and open risks. Sign-off should rest on that evidence, not on a statement that the installer finished.

[#microsoft]

## How to practice

1. Answer ten questions aloud. Name the artifact, the identity, and the rollback before you name a product.
2. For a production failure, separate saturation, a bad deploy, and a dependency timeout.
3. Walk one customer account that cannot pull images from the public internet.
4. Pair this set with [databases](../09-databases/README.md), [security and compliance](../16-security-compliance/README.md), and [customer deployment](../17-customer-deployment/README.md).

[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#amazon]: ../20-company-specific/others/README.md
[#google]: ../20-company-specific/others/README.md
[#microsoft]: ../20-company-specific/others/README.md
