# Security and compliance

Access control, data residency, audit logs, secrets, SSO, and the compliance constraints that shape what you can deploy for an enterprise customer.

These are 25 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| Least privilege | Name the actions, resources, and principals. Give each workload its own identity, then prove an allowed call and a denied call. |
| People and SSO | Map jobs to roles, time-bound contractor access, and test how fast a group removal ends a session. |
| Service access | Enforce the caller's permissions before a powerful service account runs the query. Record both identities. |
| Tenant data | Check region, deletion across stores, and what telemetry is allowed to contain. |
| Secrets | Rotate with an overlap. Prefer workload identity to a stored key. Scope download links and break-glass access. |
| Egress | Deny by default, allow named destinations, and log what leaves. |
| Audit | Record who, what, which tenant, and the result. Show that the control operated during the review period. |
| Exceptions | Write the risk, the expiry, the approver, and the compensating control. |
| AI boundaries | Treat retrieved text as data. Enforce document permissions at retrieval. Approve consequential tool actions. |
| Exposure | Contain the path, preserve logs, trace tenant and identity, and verify the fix before you reopen access. |

**Operating habit:** every new permission has an owner, an expiry or a review, and a test that the wrong caller is denied.

## Study map

| Questions | Focus |
| --- | --- |
| 1–5 | Identity and authorization |
| 6–10 | Tenant isolation and data handling |
| 11–15 | Secrets and infrastructure |
| 16–20 | Auditability and assurance |
| 21–25 | AI application security and response |
## Identity and authorization

### 1. How would you give a new enterprise deployment least-privilege access?

**Answer**

List the actions, resources, and principals each workflow needs. Give each workload its own narrowly scoped identity. In staging, verify the intended action succeeds and unrelated actions fail.

[#palantir]

### 2. How would you model access for employees, contractors, and customer administrators?

**Answer**

Map job functions to roles and use attributes such as tenant or project to limit scope. Give contractors time-bound access, keep administrative roles separate, and define who approves and reviews each assignment.

[#palantir]

### 3. A customer uses single sign-on. How do you keep group access accurate?

**Answer**

Map authoritative identity-provider groups to application roles and assign an owner to each mapping. Use provisioning events where supported, reconcile group membership regularly, and test how quickly removals affect sessions and tokens.

[#databricks]

### 4. An analytics app accesses customer data through a powerful service account. How would you preserve user-level restrictions?

**Answer**

Enforce the caller's tenant and resource permissions at a trusted layer before each query. Prefer delegated credentials or data-layer policies where available, and keep the authenticated user and effective service identity in the audit record.

[#databricks]

### 5. How would you authorize an agent to act on a user's behalf?

**Answer**

Carry the verified caller identity into the tool authorization layer and evaluate the specific action and resource at execution time. Require explicit approval for high-impact actions and bind it to the user, operation, arguments, and expiry.

[#anthropic]

## Tenant isolation and data handling

### 6. How would you verify tenant isolation in a shared application?

**Answer**

Create fixtures for two tenants and test through the same APIs and workers used in production. Cover direct reads, search, exports, and background jobs. Confirm every data access path derives tenant scope from authenticated context.

[#palantir]

### 7. A customer requires data to remain in one region. What would you check?

**Answer**

Draw the data flow for ingestion, inference, storage, backups, telemetry, and support access. Validate where each component processes and stores data, including third-party services and failover, and record any handling the customer must review.

[#openai]

### 8. How would you honor a deletion request when data exists in several systems?

**Answer**

Use lineage to find primary records, replicas, indexes, exports, and backups. Track deletion or expiration for each copy, define how restores respect prior deletions, and verify completion against the agreed retention policy.

[#databricks]

### 9. How would you share examples with a labeling vendor while minimizing exposure?

**Answer**

Agree on permitted fields, access scope, retention, and return or deletion procedures. Replace direct identifiers where possible, check whether free text still identifies people, and share through an auditable channel with scoped access.

[#scale-ai]

### 10. How would you keep sensitive customer content out of application telemetry?

**Answer**

Use structured logs with an explicit field allowlist. Record correlation IDs, timings, and outcomes, and make any approved content sampling scoped and short-lived. Test the logging path with representative sensitive test fixtures.

[#openai]

## Secrets and infrastructure

### 11. How would you rotate a credential used by several production services?

**Answer**

Inventory consumers and establish how each refreshes credentials. Roll out the new credential, verify every consumer has switched, then revoke the old one. Use an overlap window when supported and track failures during the change.

[#palantir]

### 12. How should a pipeline authenticate to cloud storage?

**Answer**

Use a dedicated workload identity with short-lived credentials scoped to the required operations and storage paths. Separate environments and validate both the successful access path and denied access outside the pipeline's scope.

[#databricks]

### 13. How would you scope a temporary link for downloading customer data?

**Answer**

Limit it to the intended object and operation with a short expiry. Authorize the recipient before issuance, track issuance and access, and use an authenticated download flow if the link must be individually revocable.

[#scale-ai]

### 14. How would you design emergency administrative access?

**Answer**

Limit eligibility and require time-bound elevation with strong authentication. Record who requested and used access and what they changed. Test the mechanism periodically and review use after the emergency.

[#palantir]

### 15. A customer asks for network egress to be restricted. How would you approach the change?

**Answer**

Inventory external dependencies with their owners and required destinations. Validate the allowlist in a representative environment and monitor blocked traffic during rollout. Review exceptions with the customer and assign each one an owner.

[#anthropic]

## Auditability and assurance

### 16. What should an audit event for a sensitive action capture?

**Answer**

Capture the actor, tenant, target, action, timestamp, outcome, and request correlation ID. Record delegated identities and the relevant policy or approval reference when applicable. Restrict write and read access to audit records.

[#palantir]

### 17. How would you show that a control actually operated during a review period?

**Answer**

Agree on the control objective, population, and review period. Provide repeatable evidence such as policy versions, review records, and sampled events. Explain any gaps or exceptions and identify their owners.

[#openai]

### 18. A customer asks for an exception to a security control. What belongs in the decision record?

**Answer**

Document the affected scope, business need, risks, compensating controls, accountable approver, and expiration date. Set a review before expiry and record how the exception will be removed.

[#scale-ai]

### 19. How would you grant vendor support temporary access to a production workspace?

**Answer**

Use approved, time-limited access tied to a support case, scoped to the minimum diagnostic resources. Record the sponsor and activity, and confirm that access expires and any approved data handling obligations are completed.

[#databricks]

### 20. How would you verify deprovisioning across an enterprise integration?

**Answer**

Disable a test user at the authoritative source and check the application, connected tools, active sessions, API tokens, and cached permissions. Measure the delay for each path and assign owners for gaps.

[#palantir]

## AI application security and response

### 21. How would you protect an assistant from unsafe instructions in retrieved documents?

**Answer**

Treat retrieved content as untrusted data. Apply permission checks and parameter validation outside the model, limit available tools, and require approval for consequential actions. Test with benign adversarial fixtures that exercise those boundaries.

[#openai]

### 22. How would you secure a RAG index when source document permissions change?

**Answer**

Attach source authorization metadata to indexed records and enforce it at retrieval time. Update or invalidate affected records and caches after permission changes, and deny access when the system cannot determine whether a user is authorized.

[#anthropic]

### 23. How would you make potentially sensitive model outputs safer to display or export?

**Answer**

Apply destination-specific policies, use deterministic checks for known sensitive fields, and route uncertain cases to review when warranted. Verify that downloads, API responses, and rendered views all enforce the same access rules.

[#anthropic]

### 24. How would you respond if a tool may have exposed a customer record to the wrong user?

**Answer**

Restrict the affected path, preserve relevant logs with controlled access, and trace the scope by tenant, identity, and operation. Coordinate notifications through the incident process and verify the corrected authorization behavior before restoring access.

[#openai]

### 25. How would you threat-model a document workflow before a customer pilot?

**Answer**

Map data, identities, permissions, and trust boundaries from upload through review and export. Prioritize scenarios by impact and likelihood, assign controls and owners, and turn the most serious risks into release checks.

[#scale-ai]

## How to practice

1. For each control, name the allowed caller, the denied caller, and the log line that proves which one ran.
2. Walk one record from upload to export and mark every place a permission can go stale.
3. Pair this set with [customer deployment](../17-customer-deployment/README.md), [MCP and tool calling](../14-mcp-tool-calling/README.md), and [cloud and DevOps](../10-cloud-devops/README.md).

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
