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

[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#amazon]: ../20-company-specific/others/README.md
[#google]: ../20-company-specific/others/README.md
[#microsoft]: ../20-company-specific/others/README.md
