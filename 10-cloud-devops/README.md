# Cloud and DevOps

Deployment questions: containers, CI, infrastructure as code, environments, secrets, observability, and getting a build running inside a customer's cloud or VPC.

These are original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions. Labels outside those five company folders point at the shared others guide.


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

[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#amazon]: ../20-company-specific/others/README.md
[#google]: ../20-company-specific/others/README.md
[#microsoft]: ../20-company-specific/others/README.md
