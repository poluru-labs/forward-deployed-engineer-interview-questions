# RAG architecture

Retrieval-augmented generation: chunking, embeddings, vector search, hybrid retrieval, citations, freshness, and debugging answers that look fluent but are wrong.

These are original practice questions. Company hashtags suggest interview preparation themes and do not identify confirmed interview questions.

## Architecture and requirements

1. When would you choose RAG for a customer workflow over a model that answers from its training data? [#palantir]
2. How would you decide between full-document prompting and retrieval for a small, frequently updated corpus? [#palantir]
3. How would you map a customer support workflow into retrieval, context assembly, generation, and review stages? [#palantir]
4. How would you decide between a single retrieval request and a multi-step retrieval workflow? [#palantir]
5. What would you measure to establish a baseline before adding RAG to an existing search product? [#palantir]
6. How would you model separate latency, freshness, and answer-quality targets for a policy assistant? [#openai]
7. How would you choose between building a shared retrieval service and embedding retrieval in each application? [#openai]
8. How would you choose which document repositories to connect in a first deployment? [#openai]
9. How would you design RAG for a workflow where a missing answer is less costly than a wrong one? [#openai]
10. How would you decide when a customer question should be answered by a structured database query? [#openai]

## Ingestion and document parsing

11. How would you build an ingestion job that can safely replay duplicate change events? [#databricks]
12. How would you parse PDFs that mix scanned pages, ordinary text, tables, and repeated headers? [#databricks]
13. How would you preserve section paths and page references through a document parsing pipeline? [#databricks]
14. How would you deduplicate mirrored files while maintaining a usable citation for each source? [#databricks]
15. What checks would you run to catch OCR errors in document IDs and numerical values? [#databricks]
16. How would you process a document that only partially parses without presenting the indexed content as complete? [#scale-ai]
17. How would you detect changed documents when a source exposes timestamps but no stable revision identifier? [#scale-ai]
18. How would you handle inconsistent metadata from several customer repositories? [#scale-ai]
19. How would you validate that all expected documents were indexed after a large backfill? [#scale-ai]
20. How would you recover when an ingestion worker succeeds at parsing but fails during indexing? [#scale-ai]

## Chunking and document structure

21. How would you choose chunk boundaries for policy documents with deeply nested headings? #microsoft
22. How would you tune chunk size and overlap using labeled customer queries? #microsoft
23. How would you store a list or table so retrieval can recover an item along with its column or section context? #microsoft
24. When would you retrieve a short child chunk and pass its parent section to the model? #microsoft
25. How would you keep important definitions available for chunks that reference them later in a document? #microsoft
26. How would you detect whether overlap is causing near-identical chunks to crowd out diverse evidence? [#databricks]
27. How would you chunk source code while preserving signatures, comments, and useful file context? [#databricks]
28. How would you index FAQs when standalone questions and full answers match different user phrasing? [#databricks]
29. How would you preserve meaningful chunk identifiers when a paragraph is inserted near the top of a document? [#databricks]
30. How would you test whether semantic chunking helped because of its boundaries or because its chunks were longer? [#databricks]

## Embeddings and vector indexing

31. How would you choose an embedding model for queries written in one language and documents written in another? #google
32. How would you estimate vector index storage and query memory requirements as the corpus grows? #google
33. How would you select a similarity metric that fits the way an embedding model was trained? #google
34. How would you benchmark approximate nearest-neighbor retrieval against an exact-search baseline? #google
35. How would you tune an approximate index to balance retrieval recall, latency, and memory? #google
36. How would you evaluate whether metadata filters reduce recall in an approximate index? [#databricks]
37. How would you embed documents during a backfill without delaying new or updated documents? [#databricks]
38. How would you migrate between embedding models whose outputs have different dimensions? [#databricks]
39. How would you decide between a shared vector index and separate indexes for large tenants? [#databricks]
40. How would you debug vector search that clusters documents by template instead of subject? [#databricks]

## Search, query rewriting, and reranking

41. When would keyword search outperform dense retrieval for customer queries? #microsoft
42. How would you combine sparse and dense rankings when their scores have incompatible scales? #microsoft
43. How would you measure the quality contribution of a reranker separately from the initial retriever? #microsoft
44. How would you set candidate and reranking limits under a fixed latency budget? #microsoft
45. How would you rewrite follow-up questions while preserving identifiers and explicit user constraints? #microsoft
46. When would you split a multi-part question into several searches and combine the results? #google
47. How would you ensure exact matches for error codes remain visible after semantic reranking? #google
48. How would you use retrieval metadata such as recency or document type without burying relevant results? #google
49. How would you test whether expanding a query with synonyms increases useful coverage or adds noise? #google
50. How would you keep results diverse when several repositories contain versions of the same policy? #google

## Context assembly, grounding, and citations

51. How would you select source passages when the retrieved evidence exceeds the generation budget? [#openai]
52. How would you order evidence when a query depends on both a rule and its exception? [#openai]
53. How would you attach citations to individual claims that depend on different source passages? [#openai]
54. How would you validate that a citation supports the exact statement it accompanies? [#openai]
55. How should the assistant respond when two authoritative documents give conflicting guidance? [#openai]
56. How would you represent citations for a table cell so users can locate the supporting row and column? [#anthropic]
57. How would you handle a query whose answer requires combining facts from several sources? [#anthropic]
58. How would you test whether an answer depends on its supplied context or the model's prior knowledge? [#anthropic]
59. How would you design an abstention response when the evidence answers only part of the question? [#anthropic]
60. How would you present evidence excerpts when a cited passage is available but its original document link has moved? [#anthropic]

## Freshness, versions, and operations

61. How would you define and measure the delay from a source edit to its availability in answers? [#databricks]
62. How would you remove deleted source content from the index, cache, and stored snippets? [#databricks]
63. How would you support questions about a policy as it stood on a specific date? [#databricks]
64. How would you rebuild an index while production queries continue to use the previous version? [#databricks]
65. How would you keep cached answers from serving citations to superseded content? [#databricks]
66. What would you compare during a shadow evaluation of a new index build? [#palantir]
67. How would you reconcile webhooks with scheduled scans when source events can be delayed or lost? [#palantir]
68. How would you monitor ingestion lag separately for large tenants with different update rates? [#palantir]
69. How would you prioritize indexing when a source has a rate limit and a backlog of both edits and deletions? [#palantir]
70. How would you make an index rollback respect deletions that arrived after the previous build? [#palantir]

## Permissions and tenant isolation

71. How would you align retrieval permissions with the source system's document-level access controls? [#palantir]
72. When should the system check permissions during search, context assembly, and citation access? [#palantir]
73. How would you test that a tenant filter applies to keyword results, dense results, and reranked results? [#palantir]
74. How would you invalidate cached retrieval results after a user loses access to a collection? [#palantir]
75. How would you prevent search logs and traces from exposing passages to unauthorized support users? [#palantir]
76. How would you handle group membership changes when the identity provider and search index update at different speeds? #microsoft
77. How would you enforce access rules for a chunk that refers to a related document with different permissions? #microsoft
78. How would you keep instruction-like text from retrieved documents from overriding application policy? #microsoft
79. How would you scope document connector credentials so each connector can read only approved collections? #microsoft
80. How would you verify that citation previews enforce the same authorization as the underlying document? #microsoft

## Evaluation and failure diagnosis

81. How would you assemble a benchmark with answerable, unanswerable, and ambiguous queries? [#scale-ai]
82. How would you measure retrieval quality for queries that require two documents to answer? [#scale-ai]
83. When would you use recall at k, mean reciprocal rank, or normalized discounted cumulative gain? [#scale-ai]
84. How would you determine whether a wrong answer came from ingestion, retrieval, reranking, or generation? [#scale-ai]
85. How would you use answers generated from labeled evidence to estimate the benefit of improving retrieval? [#scale-ai]
86. How would you assess citation coverage for answers that contain both factual claims and recommendations? [#anthropic]
87. How would you investigate a fluent answer backed by a retrieved passage that is topically related but factually irrelevant? [#anthropic]
88. How would you evaluate abstentions when human reviewers disagree about answerability? [#anthropic]
89. How would you detect a quality regression that appears only on long documents or in one language? [#anthropic]
90. How would you turn an unexpected production answer into a reproducible regression case? [#anthropic]

## Latency, cost, and production trade-offs

91. How would you divide the latency budget among retrieval, reranking, context assembly, and generation? [#openai]
92. How would you tell which stage causes high tail latency in a multi-step retrieval pipeline? [#openai]
93. How would you reduce context tokens while preserving supporting evidence for every claim? [#openai]
94. How would you choose what to cache when users often ask similar questions with different access rights? [#openai]
95. How would you design a degraded mode when dense retrieval is temporarily unavailable? [#openai]
96. How would you control cost for queries that can trigger many retrieval calls across several data sources? #google
97. How would you trace a single answer across the embedding, search, reranking, and generation spans? #google
98. How would you run an online experiment without mixing results from different index versions for the same user? #google
99. What would you monitor to distinguish rising usage from an expensive change in query behavior? #google
100. How would you decide whether better retrieval, faster generation, or a smaller model offers the most value for a live deployment? #google

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
