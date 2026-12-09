# MCP and tool calling

Model Context Protocol and tool-calling interviews: tool schemas, permissions, server design, and connecting a model to customer tools without giving it unbounded access.

These are original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions.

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

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
