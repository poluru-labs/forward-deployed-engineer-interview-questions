# RAG architecture

Retrieval-augmented generation: chunking, embeddings, vector search, hybrid retrieval, citations, freshness, and debugging answers that look fluent but are wrong.

These are original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions. Labels outside those five company folders point at the shared others guide.


## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| When to retrieve | Use RAG for private or changing documents that must be cited. Query a database for a structured value. Abstain when a wrong answer costs more than a missing one. |
| Ingestion | Make replays idempotent. Keep page, section, and source ids. Do not mark a partial parse as a complete document. |
| Chunks | Split on boundaries that keep a rule together. Store a table cell with its headers. Keep chunk ids stable when the file grows. |
| Indexes | Use the embedding's trained metric. Do not mix vectors from two models. Give a fresh document priority over a backfill. |
| Search | Use keywords for an exact code and dense search for a paraphrase. Fuse ranks, not raw scores. Keep an exact id match visible. |
| Grounding | Cite the span that supports the claim. Say when sources conflict. An answer that survives without the context is not grounded. |
| Freshness | Measure the delay from edit to answer. Tombstone a delete in the index, the cache, and stored snippets. Filter a policy question by effective date. |
| Access | Check document permissions at search, at context assembly, and when a citation is opened. Cache by permission scope. |
| Diagnosis | Find the first stage that lost the passage: ingest, retrieve, rerank, or generate. |
| Cost | Cap fan-out. Trace embed, search, rerank, and generate with one id. Pin an experiment to one index version. |

**Release habit:** shadow a new index, compare citations on the same queries, and switch only when freshness and permissions still hold.

## Architecture and requirements

### 1. When would you choose RAG for a customer workflow over a model that answers from its training data?

**Answer**

Use RAG when the answer must come from the customer's current or private documents and should be cited. Answer from the model alone for general knowledge that does not need that corpus.

[#palantir]

### 2. How would you decide between full-document prompting and retrieval for a small, frequently updated corpus?

**Answer**

Put the whole document in the prompt when it fits, changes often, and an index would be stale immediately. Retrieve when the corpus exceeds the context budget or the answer is spread across many documents.

[#palantir]

### 3. How would you map a customer support workflow into retrieval, context assembly, generation, and review stages?

**Answer**

Retrieve candidate articles, assemble the passages that fit, generate a cited draft, and send low-confidence or policy-sensitive cases to a person. Tie each stage to the tool the support agent already uses.

[#palantir]

### 4. How would you decide between a single retrieval request and a multi-step retrieval workflow?

**Answer**

Use one retrieval call when a single query can find the evidence. Add steps when you first need an identifier, or a second search that depends on what the first pass returned.

[#palantir]

### 5. What would you measure to establish a baseline before adding RAG to an existing search product?

**Answer**

Measure today's search success, time to answer, and how often the right document is opened, on the same questions RAG will see. That baseline is what the new path has to beat.

[#palantir]

### 6. How would you model separate latency, freshness, and answer-quality targets for a policy assistant?

**Answer**

Set separate targets for reply latency, how old a policy may be, and whether the answer is grounded. A fast stale answer can still fail the policy, so one blended score hides the miss.

[#openai]

### 7. How would you choose between building a shared retrieval service and embedding retrieval in each application?

**Answer**

Build a shared retrieval service when many applications must share permissions, freshness, and evaluation. Keep retrieval inside one application when the corpus and the access rules are specific to it and unlikely to be reused.

[#openai]

### 8. How would you choose which document repositories to connect in a first deployment?

**Answer**

Connect the repository that answers the first workflow and that you can permission and refresh. Add sources after you can see which documents the answers actually use.

[#openai]

### 9. How would you design RAG for a workflow where a missing answer is less costly than a wrong one?

**Answer**

Abstain or hand off when the evidence is weak, and treat a confident wrong answer as worse than a refusal. Set that threshold from the cost of a mistake, not from how often you want the bot to reply.

[#openai]

### 10. How would you decide when a customer question should be answered by a structured database query?

**Answer**

Query the database when the user wants a structured value with a known schema, such as a status or a count. Use RAG for policies and prose that do not have a reliable field.

[#openai]

## Ingestion and document parsing

### 11. How would you build an ingestion job that can safely replay duplicate change events?

**Answer**

Key each change by source and revision, and ignore a replay you have already indexed. Store the outcome so a duplicate event cannot create a second copy or move a document backward.

[#databricks]

### 12. How would you parse PDFs that mix scanned pages, ordinary text, tables, and repeated headers?

**Answer**

OCR scanned pages, extract text from digital pages, parse tables as tables, and drop repeated headers and footers. Keep the page number so a citation can point at the original page.

[#databricks]

### 13. How would you preserve section paths and page references through a document parsing pipeline?

**Answer**

Store the heading path and page number on every chunk as the parser walks the outline. The citation should show section and page without guessing from the chunk text alone.

[#databricks]

### 14. How would you deduplicate mirrored files while maintaining a usable citation for each source?

**Answer**

Index one copy and attach every source location a user may need to open. Deduplication should not erase a citation path that some users still have.

[#databricks]

### 15. What checks would you run to catch OCR errors in document IDs and numerical values?

**Answer**

Check patterns, checksums, and a second extraction for ids and amounts, and review pages whose OCR confidence is low. Do not index a doubtful number as if it were exact.

[#databricks]

### 16. How would you process a document that only partially parses without presenting the indexed content as complete?

**Answer**

Index the parsed portion, mark the document partial, and stop the assistant from treating it as complete. Show the failed pages so someone can repair them.

[#scale-ai]

### 17. How would you detect changed documents when a source exposes timestamps but no stable revision identifier?

**Answer**

Hash the content and compare it with the stored hash when the timestamp is missing or untrusted. The same hash is not a new revision, even if the timestamp moved.

[#scale-ai]

### 18. How would you handle inconsistent metadata from several customer repositories?

**Answer**

Map each source into a common schema, keep the raw value, and queue fields that conflict or do not map. Do not drop a document because two repositories name one field differently.

[#scale-ai]

### 19. How would you validate that all expected documents were indexed after a large backfill?

**Answer**

Compare the source inventory with indexed ids, by collection and by count. A successful job status is not enough when a source id is missing.

[#scale-ai]

### 20. How would you recover when an ingestion worker succeeds at parsing but fails during indexing?

**Answer**

Keep the parsed output for a retry and do not mark the document indexed. Retry with the same document id so success replaces the failure instead of inserting a duplicate.

[#scale-ai]

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
[#google]: ../20-company-specific/others/README.md
[#microsoft]: ../20-company-specific/others/README.md
