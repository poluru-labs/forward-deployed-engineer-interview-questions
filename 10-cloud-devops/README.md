# Cloud and DevOps

Deployment questions: containers, CI, infrastructure as code, environments, secrets, observability, and getting a build running inside a customer's cloud or VPC.

These are original practice questions. Company hashtags suggest interview preparation themes and do not identify confirmed interview questions.

## Containers and build artifacts

1. How would you containerize a service that builds successfully on laptops but fails in CI? #amazon
2. What belongs in a multi-stage Docker build for a service that compiles native dependencies? #amazon
3. How would you make container builds reproducible six months after the original release? #amazon
4. What checks would you run before shipping an image to a customer whose hosts use ARM64? #amazon
5. How would you trace a deployed image back to its source commit and build inputs? #amazon
6. How would you shrink a model-serving image when most of its size comes from dependencies? #google
7. How would you design an image startup sequence that can distinguish slow initialization from a crash? #google
8. How should an application running as a non-root user handle a mounted volume it needs to write to? #google
9. How would you diagnose a container that gets killed in production even though average memory usage looks low? #google
10. How would you distribute large model artifacts so replicas can start without overwhelming object storage? #google

## CI/CD and release safety

11. Which CI checks would you run on every pull request, and which would you reserve for release candidates? #microsoft
12. How would you promote the same artifact through staging and production while changing environment configuration? #microsoft
13. How would you design automated rollout gates for a canary serving a small share of low-volume traffic? #microsoft
14. How would you roll back an application after a release performed a backward-incompatible schema change? #microsoft
15. How would you stop an older deployment from overwriting a newer one when two pipelines overlap? #microsoft
16. How would you give CI short-lived cloud credentials without putting a persistent cloud key in repository secrets? #amazon
17. How would you handle flaky integration tests that rely on a customer's test environment? #amazon
18. How would you verify image provenance before a deployment controller accepts the image? #amazon
19. How would you keep database migrations from running twice when two deployment jobs retry? #amazon
20. How would you release a change behind a feature flag that different customer accounts can adopt on different dates? #amazon

## Infrastructure as code

21. How would you divide Terraform state between shared infrastructure and customer-specific environments? #amazon
22. What would you do when an infrastructure plan detects drift caused by an emergency console fix? #amazon
23. How would you start managing an existing customer network with infrastructure as code while minimizing disruption? #amazon
24. How would you handle an infrastructure apply that creates some resources and then fails? #amazon
25. How would you refactor infrastructure modules without accidentally replacing persistent resources? #amazon
26. How would you structure reusable modules that support customer naming and tagging rules? #microsoft
27. How would you prevent a plan for a test environment from using production credentials? #microsoft
28. Which values would you keep out of infrastructure state, and how would workloads obtain them instead? #microsoft
29. How would you manage resource quotas and provider version upgrades across many environments? #microsoft
30. How would you review an infrastructure change that replaces a resource shared by several teams? #microsoft

## Kubernetes and workload orchestration

31. When would a managed container service be sufficient for a customer deployment, and when would you choose Kubernetes? #google
32. How would you set resource requests and limits for an API with bursty traffic and predictable background workers? #google
33. What should startup, readiness, and liveness probes measure for a service that loads a model on boot? #google
34. How would you debug a deployment where every replica remains pending after a capacity change? #google
35. How would you let a cluster drain a node without interrupting long-running requests? #google
36. How would you scale queue consumers when CPU usage is low but the oldest message keeps getting older? #amazon
37. What would you include in a Kubernetes upgrade rehearsal for a customer with admission policies? #amazon
38. How would you prevent a noisy workload from starving other tenants on a shared cluster? #amazon
39. How would you handle scheduled jobs that can overrun their next start time? #amazon
40. How would you design placement rules for GPU inference replicas when one availability zone has limited GPU supply? #amazon

## Networking and private connectivity

41. How would you choose between peering, private endpoints, and a VPN for a customer-hosted integration? #amazon
42. How would you trace a request from a customer's VPC to a managed API when public egress is disabled? #amazon
43. What would you check when an internal service resolves in one subnet but fails in another? #amazon
44. How would you connect two networks whose IP address ranges overlap? #amazon
45. How would you verify the actual source IP and DNS name a customer should allowlist? #amazon
46. How would you scope outbound access for workloads that must reach a small set of approved services? #microsoft
47. How would you diagnose intermittent TLS failures after a customer rotates its private certificate authority? #microsoft
48. How would you configure ingress timeouts for both streaming responses and short API calls? #microsoft
49. How would you investigate a load balancer that reports healthy targets while users see gateway timeouts? #microsoft
50. How would you test cross-zone network failure without disrupting customer traffic? #microsoft

## Identity, secrets, and artifact trust

51. How would you give a customer-operated workload temporary access to a deployment artifact in another account? #microsoft
52. How would you rotate a database credential while existing connections are serving traffic? #microsoft
53. How would you keep build-time secrets out of image layers and CI logs? #microsoft
54. How would you separate the permissions of a deployment pipeline from those of the running service? #microsoft
55. How would you show a customer which workloads can retrieve each production secret? #microsoft
56. How would you handle certificate renewal for a service deployed in a disconnected environment? [#palantir]
57. How would you diagnose an authorization failure that appears after switching from a static token to workload identity? [#palantir]
58. How would you distribute signed images and software bills of materials through a customer-controlled registry? [#palantir]
59. How would you scope a time-limited support role for production incident response? [#palantir]
60. How would you revoke a compromised deployment credential and verify that pipelines have switched to the replacement? [#palantir]

## Observability and incident response

61. What service-level indicators would you define for an integration that submits jobs and completes them asynchronously? #google
62. How would you separate queue wait, processing time, and downstream latency in telemetry? #google
63. How would you propagate a correlation ID across HTTP requests, jobs, and third-party callbacks? #google
64. How would you start triage when p99 latency rises while p50 stays stable? #google
65. How would you decide whether a metric should page someone or appear only on a dashboard? #google
66. How would you trace slow first-token delivery through a gateway, model server, and streaming client? [#openai]
67. How would you troubleshoot regional error spikes when a centralized telemetry pipeline is delayed? [#openai]
68. How would you make production logs useful for support while keeping customer content out of them? [#openai]
69. Which signals would you use to distinguish a capacity shortage from a dependency timeout storm? [#openai]
70. How would you reconstruct an incident timeline when an emergency change happened outside the normal pipeline? [#openai]

## Reliability and disaster recovery

71. How would you translate a customer's recovery time and recovery point objectives into a backup design? #amazon
72. What would you verify during a restore exercise beyond whether the database starts? #amazon
73. How would you decide between active-passive and active-active deployments for a stateful service? #amazon
74. How would you keep asynchronous writes from being lost or applied twice during failover? #amazon
75. What would you measure to confirm that cross-region replication is ready for a planned cutover? #amazon
76. How would you choose timeout and retry budgets across multiple dependent services? #google
77. How would you keep a failed downstream service from exhausting the upstream connection pool? #google
78. How would you drain a queue safely when a release changes the message format? #google
79. How would you rehearse recovery from a zone outage during normal working hours? #google
80. How would you restore a deleted infrastructure dependency when its name is referenced by several applications? #google

## Capacity, scaling, and cost

81. How would you load test a service whose traffic arrives in short bursts at predictable times? #amazon
82. How would you determine whether to scale the API, the workers, or a shared data store first? #amazon
83. How would you estimate cloud spend per tenant when data transfer and compute are billed separately? #amazon
84. How would you choose between on-demand and interruptible instances for replayable jobs? #amazon
85. How would you handle autoscaling when a downstream API has a fixed request quota? #amazon
86. How would you size an inference pool when requests vary widely in input and output length? [#databricks]
87. How would you find the source of a sudden increase in inter-region data transfer costs? [#databricks]
88. How would you schedule batch workloads so interactive requests retain predictable latency? [#databricks]
89. How would you test whether a smaller replica count could still meet the service's recovery target? [#databricks]
90. How would you set cloud cost alerts that account for expected increases during a customer rollout? [#databricks]

## Customer environments and handoff

91. What would you check before the first deployment into a customer's cloud account? [#palantir]
92. How would you package a release for a customer whose environment has no outbound internet access? [#palantir]
93. How would you smoke-test a customer deployment using only synthetic data? [#palantir]
94. How would you coordinate a rollout when app, network, and database changes have separate owners? [#palantir]
95. What would you include in a runbook so a customer can handle routine upgrades after handoff? [#palantir]
96. How would you reproduce a customer deployment failure when you cannot access the environment directly? #microsoft
97. How would you support customer-specific settings without maintaining a fork for each customer? #microsoft
98. How would you detect when a customer installation is behind on upgrades without collecting application data? #microsoft
99. How would you plan a migration from a vendor-hosted service to a customer-managed deployment with minimal downtime? #microsoft
100. What evidence would you gather before asking a customer to sign off on operational readiness? #microsoft

[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
