# MCP and tool calling

Model Context Protocol and tool-calling interviews: tool schemas, permissions, server design, and connecting a model to customer tools without giving it unbounded access.

These are 100 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

Protocol examples use revision [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25). Check the revision supported by the client and server before applying version-specific details.

## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| Roles | The host owns the user and policy. The client holds the connection. The server publishes capabilities. |
| Vs function calling | The model proposes a call. MCP discovers and executes it under host control. |
| Primitives | Tools are operations. Resources are readable URIs. Prompts are reusable templates. |
| Lifecycle | Negotiate the protocol version and capabilities, then send `notifications/initialized`. Disconnect on an unsupported version. |
| Transport | Use stdio for a local process and Streamable HTTP for a remote server. A stdio server must not write logs to stdout. |
| Schemas | Treat the schema as a contract. Validate arguments again on the server. Version changes that break callers. |
| Auth | Authenticate the caller and authorize the operation. A session id is not an authorization decision. |
| Execution | Separate protocol errors from tool errors. Idempotency keys outlive JSON-RPC request ids. |
| Safety | Treat tool text and descriptions as untrusted. Confirm a write against the exact arguments. |
| Production | Trace correlation, version, tool identity, auth outcome, and latency. Roll back a compatible build and keep idempotency records. |

**Release habit:** pin the protocol revision, validate arguments on the server, and authorize every call in the host even when the model and the server both accept the schema.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Architecture and protocol boundaries |
| 11–20 | Lifecycle, messages, and discovery |
| 21–30 | Transports and infrastructure |
| 31–40 | Tool schemas and result contracts |
| 41–50 | Authorization and tenant isolation |
| 51–60 | Execution, errors, and retries |
| 61–70 | Host policy and tool-use safety |
| 71–80 | Integration adapters and server design |
| 81–90 | Testing and release compatibility |
| 91–100 | Production support and observability |

## Architecture and protocol boundaries

### 1. What problem does MCP solve?

**Answer**

It standardizes how an AI application connects to external capabilities such as tools, resources, and prompt templates. The application still controls the model, permissions, and user experience.

[#anthropic]

### 2. How do the host, client, and server differ?

**Answer**

The host owns the application and user interaction. It uses an MCP client for a server connection, and the server publishes capabilities and implements operations.

[#anthropic]

### 3. How is MCP different from model-native function calling?

**Answer**

Function calling lets a model propose a named operation with arguments. MCP can supply the tool catalog and execute an approved call through a separate client-server protocol.

[#anthropic]

### 4. How do tools, resources, and prompts differ?

**Answer**

Tools expose callable operations. Resources expose readable content by URI, and prompts provide reusable message templates the host can offer to users.

[#anthropic]

### 5. When would you expose a document as a resource?

**Answer**

Use a resource when the host can address and read the document by URI. Use a tool when finding the document requires a search or business operation with arguments.

[#anthropic]

### 6. When is a direct API integration a better fit?

**Answer**

A direct integration is often simpler for one fixed application that already has a stable SDK and no need for discovery. MCP is useful when multiple hosts need the same capability contract.

[#openai]

### 7. When should one application connect to several MCP servers?

**Answer**

Split integrations when their owners, credentials, or release schedules differ. Have the host aggregate approved catalogs and preserve provenance for each discovered tool.

[#openai]

### 8. Can a tool name identify a tool across an entire host?

**Answer**

Names identify tools within a server's catalog. Use a stable server identity plus the original name for routing, and map that pair to a unique model-facing name.

[#openai]

### 9. What should the host decide before surfacing a server's tools?

**Answer**

Check server trust, user identity, enabled capabilities, and local policy. Show only eligible tools and enforce authorization again when executing a call.

[#openai]

### 10. How would you explain MCP to a customer whose APIs already work?

**Answer**

Wrap selected operations behind a standard discovery and invocation interface. Keep existing systems authoritative and reuse their access controls and business validation.

[#openai]

## Lifecycle, messages, and discovery

Protocol references include [lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle), [sampling](https://modelcontextprotocol.io/specification/2025-11-25/client/sampling), and [elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation).

### 11. What does initialization establish in MCP revision 2025-11-25?

**Answer**

The client and server exchange implementation information, agree on a mutually supported version, and announce capabilities. The client sends `notifications/initialized` after successful initialization.

[#anthropic]

### 12. How should a client handle an unsupported version returned by the server?

**Answer**

In the 2025-11-25 lifecycle, disconnect if the server's returned version is unsupported. Report both versions so an operator can choose a compatible pairing.

[#anthropic]

### 13. How can a client tell whether a server supports tools?

**Answer**

In the handshake revision, check for the server's `tools` capability before attempting discovery. Capability indicates protocol support and does not grant permission to use a specific tool.

[#anthropic]

### 14. How do JSON-RPC requests differ from notifications?

**Answer**

Requests have IDs and receive a result or error associated with that ID. Notifications have no request ID and receive no JSON-RPC response.

[#anthropic]

### 15. How does a client list and invoke MCP tools?

**Answer**

Call `tools/list` to discover tool names and schemas. Call `tools/call` with the exact server-side name and validated arguments after applying host policy.

[#anthropic]

### 16. How should a client handle paginated discovery?

**Answer**

Follow each returned cursor until the server stops returning one. Treat cursors as opaque and enforce page limits so discovery cannot monopolize the host.

[#openai]

### 17. What should happen when the server sends a tool-list change notification?

**Answer**

Refresh the affected catalog when the feature is available, update the model-facing mapping, and prevent removed tools from being dispatched. Recheck in-flight proposals against current policy.

[#openai]

### 18. How would you correlate overlapping requests?

**Answer**

Track outstanding request IDs within their connection and map each response to its pending operation. Keep trace IDs and business idempotency keys separate from protocol request IDs.

[#openai]

### 19. How would you use sampling and elicitation safely?

**Answer**

Honor only supported capabilities and enforce host controls. Sampling requests ask the host to run a model, while elicitation asks the host to obtain input from a user.

[#openai]

### 20. How would you test clients across protocol revisions?

**Answer**

Build a matrix of supported revisions, transports, and required features. Run discovery and round-trip tests for each supported pairing and explicit rejection tests for incompatible combinations.

[#openai]

## Transports and infrastructure

The transport details follow the [MCP transport specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports).

### 21. When would you choose stdio over Streamable HTTP?

**Answer**

Use stdio for a local subprocess with a host-controlled lifecycle. Use Streamable HTTP for a separately hosted service where many clients need network access.

[#anthropic]

### 22. Where should a stdio server write logs?

**Answer**

Write diagnostics to stderr or a separate logging destination. Reserve stdout for valid, newline-delimited MCP messages.

[#anthropic]

### 23. Can a Streamable HTTP tool response use ordinary JSON?

**Answer**

Yes. In the referenced revision, a POST carrying a request can return JSON or an SSE stream. A client needs to handle both response forms.

[#anthropic]

### 24. How does Streamable HTTP differ from the older HTTP plus SSE transport?

**Answer**

Streamable HTTP uses one MCP endpoint for POST and optional GET streaming. If supporting older clients, test their legacy endpoint and discovery behavior explicitly.

[#anthropic]

### 25. How would you deploy a stateful MCP HTTP server behind a load balancer?

**Answer**

For a revision and server that use session IDs, share session state across replicas or route a session consistently. Build recovery for lost sessions and authenticate every request.

[#anthropic]

### 26. When can an MCP server run without application session state?

**Answer**

When each request carries enough authenticated context and durable operations are stored separately. Confirm the client and selected protocol revision support the chosen deployment pattern.

[#palantir]

### 27. How do you distinguish a disconnected stream from a failed tool execution?

**Answer**

Inspect the durable operation status when available. A connection event describes delivery and may occur after a side effect has committed.

[#palantir]

### 28. What should an ingress test cover for Streamable HTTP?

**Answer**

Use an actual client to check streaming, idle timeouts, proxy buffering, and forwarding of required headers. Separately test disconnect and reconnection with a long-running request.

[#palantir]

### 29. Why validate the Origin header on an MCP HTTP endpoint?

**Answer**

Origin validation helps protect local and remote HTTP servers against unintended browser-origin requests, including DNS rebinding scenarios. Apply it alongside authentication.

[#palantir]

### 30. What should be in a customer's MCP connectivity checklist?

**Answer**

List the endpoint, protocol revisions, authentication method, DNS and TLS requirements, allowed routes, and streaming expectations. Include a discovery smoke test.

[#palantir]

## Tool schemas and result contracts

The wire contracts follow the [MCP tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools).

### 31. What belongs in a good MCP tool input schema?

**Answer**

Define types, required fields, bounds, and enums where appropriate. Describe units, identifier formats, and which inputs are conditional.

[#openai]

### 32. How would you model an optional field that can intentionally be cleared?

**Answer**

Distinguish omitted from explicit null, and define the resulting behavior in the schema and tool description. Test both cases because update and create semantics may differ.

[#openai]

### 33. Why should an MCP server validate arguments after model-side validation?

**Answer**

The server is the enforcement point for all clients. Validate shape, business rules, resource permissions, and any current-state constraints before applying effects.

[#openai]

### 34. How would you design the output for a lookup used by another tool?

**Answer**

Return stable IDs and typed fields in `structuredContent`, with an explicit output schema where practical. Let the caller distinguish zero, one, and multiple matches.

[#openai]

### 35. What if a tool declares an output schema?

**Answer**

The server must emit conforming structured results and the client should validate them. Include a serialized text representation when supporting clients that use legacy text content.

[#openai]

### 36. What should a no-results response look like?

**Answer**

Return a successful result with an empty collection and any useful search metadata. Keep it distinct from permission denial, execution failure, or a partial page.

[#databricks]

### 37. How would you return a tool result that is too large for the model?

**Answer**

Return a bounded summary, record IDs or authorized resource references, and a cursor for pagination. Keep truncation explicit so the model can request missing details.

[#databricks]

### 38. How would you evolve a required field without breaking old clients?

**Answer**

Introduce a backward-compatible alternative or publish a versioned tool when semantics must change. Keep tests for both contracts through the deprecation period.

[#databricks]

### 39. How can a description improve tool selection?

**Answer**

Describe the operation's purpose, required context, and key side effects. Test near-neighbor prompts where another tool name sounds equally plausible.

[#scale-ai]

### 40. What authority do tool annotations carry?

**Answer**

Treat annotations as hints about behavior. Use trusted policy, authorization, and verified handler behavior when deciding whether a call can execute.

[#databricks]

## Authorization and tenant isolation

For the HTTP authorization flow, see the [MCP authorization specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization).

### 41. How do authentication and authorization differ in an MCP integration?

**Answer**

Authentication identifies the caller. Authorization determines whether that caller may run the requested operation on the named resource at that time.

[#palantir]

### 42. How does an OAuth-protected MCP server validate a request?

**Answer**

Validate the bearer token according to its format, including expected issuer, expiration, intended resource, and scope. Apply the application's tenant and record-level policy after token validation.

[#palantir]

### 43. Why should a remote MCP server avoid forwarding its incoming access token to a downstream API?

**Answer**

The token was issued for the MCP server. Use a separate, appropriately scoped downstream credential or supported delegation flow for the downstream resource.

[#palantir]

### 44. Where should tenant identity come from?

**Answer**

Resolve it from trusted authenticated context and membership mappings. Treat model-provided tenant or resource identifiers as inputs requiring authorization checks.

[#palantir]

### 45. Why is an MCP session ID insufficient for authorization?

**Answer**

A session ID associates transport state with requests. Authenticate each request and verify that any session state belongs to the authenticated caller.

[#palantir]

### 46. How should a tool server deal with access revocation?

**Answer**

Recheck authorization when executing and invalidate permission-sensitive caches. Stop new operations for the revoked identity and reconcile any work already in progress.

[#anthropic]

### 47. What is the difference between an HTTP 401 and a 403 in this integration?

**Answer**

A 401 generally signals missing or invalid credentials. A 403 generally signals that the request is understood but lacks sufficient permission, and an OAuth scope challenge can describe what is needed.

[#anthropic]

### 48. How would you design discovery for tenants with different entitlements?

**Answer**

Publish an eligible catalog per caller or policy cohort, cache it with the relevant identity and policy version, and recheck authorization at each invocation.

[#anthropic]

### 49. How would you authenticate a local stdio integration?

**Answer**

Control launch through trusted configuration and use the host's approved local credential and process boundary. Keep credentials out of arguments, tool outputs, and stdout.

[#anthropic]

### 50. How should the server handle arbitrary downstream destinations in tool arguments?

**Answer**

Use approved destination identifiers mapped to server configuration where practical. Apply destination policy and authorized network egress restrictions before making requests.

[#anthropic]

## Execution, errors, and retries

For protocol behavior, see [tool errors](https://modelcontextprotocol.io/specification/2025-11-25/server/tools#error-handling), [cancellation](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/cancellation), and [progress](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/progress).

### 51. How do JSON-RPC errors differ from tool execution errors?

**Answer**

Protocol errors cover issues such as malformed call requests or unknown tools. Tool execution failures can be returned as a tool result with `isError: true` and safe corrective feedback.

[#databricks]

### 52. When should a host retry a failed tool call?

**Answer**

Retry transient failures within a bounded deadline when the operation is safe to repeat. Correct invalid inputs first and reconcile uncertain writes before retrying.

[#databricks]

### 53. Why is a JSON-RPC request ID insufficient for business idempotency?

**Answer**

It correlates messages within a protocol interaction. Persist a separate caller- and operation-scoped key that survives reconnects and prevents duplicate effects.

[#databricks]

### 54. How would you handle a retry with the same idempotency key and a changed payload?

**Answer**

Reject it as a conflict. Store the original payload fingerprint and return the original outcome for exact replays.

[#databricks]

### 55. What can cancellation guarantee for a tool call?

**Answer**

A cancellation signal asks the peer to stop work where possible. It cannot roll back a committed side effect, so check the authoritative operation outcome.

[#databricks]

### 56. How would you show progress for a slow operation?

**Answer**

Use progress notifications when supported and requested, and keep progress separate from the final result. For durable jobs, return an operation ID that can be queried later.

[#openai]

### 57. When should a tool use an asynchronous job contract?

**Answer**

Use it when the work regularly exceeds reasonable request deadlines or needs durable recovery. Return a stable job ID, status states, and any supported cancellation behavior.

[#openai]

### 58. How should a tool represent partial success?

**Answer**

Report per-item outcomes with stable identifiers, state whether retries are safe, and preserve the successful items. Give the caller enough information to retry only unresolved items.

[#openai]

### 59. How would you avoid a thundering herd after an upstream outage?

**Answer**

Use bounded retries with jitter, honor retry guidance, and cap concurrency per dependency. Preserve capacity for unrelated tools and tenants.

[#openai]

### 60. How would you debug an operation that succeeded but returned a tool failure?

**Answer**

Correlate the invocation with the authoritative system and inspect response serialization and transport delivery. Correct the recorded state before allowing any retry.

[#openai]

## Host policy and tool-use safety

### 61. What should a host validate before executing a model-proposed call?

**Answer**

Resolve the server and tool, check the input against the current schema, and enforce user permissions and approval policy. Dispatch only the validated arguments.

[#anthropic]

### 62. How should a host treat instructions embedded in a tool result?

**Answer**

Treat the result as external data with known provenance. Maintain the host's instruction hierarchy and apply the same checks to any suggested follow-up action.

[#anthropic]

### 63. How would you bind a user confirmation to an MCP tool call?

**Answer**

Include the resolved server, tool, canonical arguments, user, and expiry in the approval record. Require fresh confirmation if material details change.

[#anthropic]

### 64. What should a write tool preview show?

**Answer**

Show the affected resource, exact proposed change where feasible, expected effects, and any irreversible consequences. Support revalidation immediately before execution.

[#anthropic]

### 65. How should a host manage a server's optional user-input requests?

**Answer**

Require the appropriate negotiated support and use a trusted UI to explain purpose and destination. Keep secrets on a dedicated approved flow where required.

[#anthropic]

### 66. How do you keep returned customer records from leaking to another server?

**Answer**

Check data classification and permitted destinations when assembling cross-tool inputs. Minimize fields and maintain provenance as data moves between tools.

[#palantir]

### 67. Do tools advertised as read-only always require no review?

**Answer**

Review how sensitive the read is and who receives the result. A read may access confidential records or transfer data outside its approved boundary.

[#palantir]

### 68. How would you handle an untrusted tool description at discovery time?

**Answer**

Associate it with its server's trust level and keep it subordinate to host policy. Limit the tool catalog to approved servers and test description handling with harmless fixtures.

[#palantir]

### 69. How would you contain a compromised or malfunctioning integration?

**Answer**

Disable its catalog and dispatch centrally, revoke scoped credentials, and isolate affected tenants or routes. Reconcile in-flight writes and review the relevant logs.

[#palantir]

### 70. What would you audit for a sensitive tool invocation?

**Answer**

Record the actor, tenant, server and tool identity, policy decision, approval reference, and outcome. Redact sensitive arguments and use restricted retention.

[#palantir]

## Integration adapters and server design

### 71. How would you wrap an existing ticketing API as an MCP server?

**Answer**

Expose narrowly scoped operations for common ticket tasks, reuse existing authorization, and map downstream identifiers and errors to a stable contract.

[#palantir]

### 72. Where should business rules live when both a web UI and MCP can change records?

**Answer**

Enforce shared rules in the service that owns the records. Let both clients reuse that service and keep presentation-specific validation at the edges.

[#palantir]

### 73. How would you pass a user's identity to a downstream system?

**Answer**

Prefer supported user delegation or scoped service credentials with per-action authorization and attribution. Document how incoming identities map to downstream permissions.

[#palantir]

### 74. How would you handle pagination when an upstream API only supports offsets?

**Answer**

Translate offsets into bounded opaque cursors and explain consistency limits. Use stable sort keys or snapshots when returning mutable lists.

[#palantir]

### 75. How would you prevent a generic integration from creating unintended write paths?

**Answer**

Expose explicit domain operations with validated fields and bounded effects. Require review before enabling additional methods or broader resource scopes.

[#palantir]

### 76. How would you design an MCP tool around a vendor's unstable response shape?

**Answer**

Normalize it into your own contract and isolate vendor-specific parsing in the adapter. Keep fixtures for missing fields, new enum values, and transient responses.

[#scale-ai]

### 77. How would a server integrate with a customer's private data warehouse?

**Answer**

Use an approved private route and constrained database roles. Expose business-level queries with validated filters, bounded outputs, and tenant policy checks.

[#databricks]

### 78. How would you keep a long-running export usable across restarts?

**Answer**

Persist the job and its ownership in durable storage. Return a stable ID and authorize status and download requests independently.

[#databricks]

### 79. How would you choose between one general search tool and several domain search tools?

**Answer**

Test whether callers need distinct filters, authorization, or output contracts. Use a shared search tool only when those differences can be represented clearly.

[#scale-ai]

### 80. What belongs in an adapter's configuration rather than its tool arguments?

**Answer**

Keep endpoint identities, credential references, and approved destination mappings in configuration. Expose only the business parameters the caller needs to choose.

[#databricks]

## Testing and release compatibility

### 81. What would a tool contract test assert?

**Answer**

Check input acceptance and rejection, structured output, error classes, and visible effects. Run it independently of the model so failures have a clear owner.

[#openai]

### 82. How would you test discovery with more tools than one page?

**Answer**

Use a fixture catalog spanning several pages and verify that the client collects all accessible tools once. Test cursor expiry and unexpected repeats.

[#openai]

### 83. How would you validate tool selection quality?

**Answer**

Use labeled requests for common actions, adjacent tools, and cases requiring no action. Measure selection, argument correctness, and downstream outcomes separately.

[#scale-ai]

### 84. How would you test tool isolation across tenants?

**Answer**

Use two synthetic tenants with distinct permissions and records. Verify both discovery filtering and invocation denial when an unauthorized resource is requested.

[#openai]

### 85. How would you test an MCP server behind a proxy?

**Answer**

Exercise normal and streaming calls through production-like routing. Check forwarded headers, deadlines, origin validation, and the client's handling of interrupted responses.

[#openai]

### 86. Which cases belong in an error compatibility suite?

**Answer**

Cover rejected protocol versions, unknown tools, invalid arguments, business failures, rate limits, and ambiguous timeouts. Verify that clients surface actionable distinctions.

[#anthropic]

### 87. How would you roll out a tool schema change?

**Answer**

Publish a versioned or compatible schema, rehearse representative clients against it, and stage by cohort. Monitor argument validation and per-tool success before retiring old behavior.

[#anthropic]

### 88. How would you verify that a server's documented read operation has no write side effects?

**Answer**

Inspect the downstream permissions and test against fixtures that record attempted mutations. Also verify that retries leave system state unchanged.

[#anthropic]

### 89. How would you detect when a host caches an older catalog indefinitely?

**Answer**

Change the fixture catalog while the connection is active and test discovery refresh, reconnect, and expiry. Assert removed tools cannot execute.

[#anthropic]

### 90. How would you build a reliable MCP demo for a customer?

**Answer**

Use a pinned client and server pairing with seeded data, restricted credentials, and a known workflow. Rehearse setup, success, expected denial, and cleanup.

[#anthropic]

## Production support and observability

### 91. What should be included in an MCP trace?

**Answer**

Capture correlation IDs, client and protocol version, tool identity, authorization outcome, downstream latency, and result class. Keep payload logging governed by data policy.

[#databricks]

### 92. How would you distinguish protocol health from application health?

**Answer**

Track connection and discovery success separately from tool execution and downstream outcomes. Add a harmless round-trip that verifies both layers.

[#databricks]

### 93. How would you troubleshoot a tool that is present in discovery but missing from the model's tool list?

**Answer**

Check host filtering, feature flags, tool name mapping, and schema conversion. Compare the server catalog with the model-facing catalog for that caller.

[#databricks]

### 94. What metrics reveal that the model is struggling with a schema?

**Answer**

Track argument validation errors by field, repeated corrections, and abandoned invocations. Compare those metrics before and after schema or description changes.

[#scale-ai]

### 95. How would you debug a rise in insufficient-scope errors after deployment?

**Answer**

Compare requested scopes, issued token claims, server policy, and affected cohorts against the prior release. Verify the scope upgrade or rollback on a test caller.

[#databricks]

### 96. How would you handle a noisy tenant hitting an expensive tool?

**Answer**

Apply per-tenant quotas and concurrency caps, and protect downstream capacity. Return retry guidance and track cost by operation and tenant.

[#palantir]

### 97. What makes a useful customer handoff for a private MCP server?

**Answer**

Document endpoints, transport and version support, auth and rotation, ownership, and failure modes. Provide smoke checks and escalation contacts.

[#palantir]

### 98. How would you monitor slow sessions that hold many open streams?

**Answer**

Track concurrent streams, lifetimes, idle closures, and resource use. Set bounded connection limits and test reconnect behavior through the customer proxy.

[#palantir]

### 99. How would you roll back a remote MCP server release?

**Answer**

Restore a client-compatible build, verify permissions and schema compatibility, and preserve durable job and idempotency records. Check any state changes from the removed release.

[#palantir]

### 100. What evidence shows that an MCP deployment is ready for production?

**Answer**

Demonstrate representative client compatibility, access enforcement, controlled failures, audit coverage, and recovery from a broken connection. Record owners and agreed service metrics.

[#palantir]

## How to practice

1. Sketch the host, client, and server before naming a transport or a schema.
2. For each tool, state the input contract, the authorization check, and the result the model is allowed to see.
3. Describe one denied call and one retried call that reuses an idempotency key.
4. Pair this set with [AI agents](../13-ai-agents/README.md), [LLM evaluation](../15-llm-evaluation/README.md), and [security and compliance](../16-security-compliance/README.md).

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
