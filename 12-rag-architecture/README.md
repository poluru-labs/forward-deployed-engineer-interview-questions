# RAG architecture

Retrieval-augmented generation: chunking, embeddings, vector search, hybrid retrieval, citations, freshness, and debugging answers that look fluent but are wrong.

These are 100 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions. Labels outside those five company folders point at the shared others guide.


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

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Architecture and requirements |
| 11–20 | Ingestion and document parsing |
| 21–30 | Chunking and document structure |
| 31–40 | Embeddings and vector indexing |
| 41–50 | Search, query rewriting, and reranking |
| 51–60 | Context assembly, grounding, and citations |
| 61–70 | Freshness, versions, and operations |
| 71–80 | Permissions and tenant isolation |
| 81–90 | Evaluation and failure diagnosis |
| 91–100 | Latency, cost, and production trade-offs |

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

## Chunking and document structure

### 21. How would you choose chunk boundaries for policy documents with deeply nested headings?

**Answer**

Split on heading boundaries that keep a rule and its exceptions together. Do not use a fixed character cut that slices a clause or merges unrelated sections.

[#microsoft]

### 22. How would you tune chunk size and overlap using labeled customer queries?

**Answer**

Score a grid of sizes and overlaps on labeled queries, and keep the setting that retrieves the supporting passage most often. A framework default is not evidence.

[#microsoft]

### 23. How would you store a list or table so retrieval can recover an item along with its column or section context?

**Answer**

Store the cell or list item with its column name, row header, and section path. The model should see that context with the item, not an orphan number.

[#microsoft]

### 24. When would you retrieve a short child chunk and pass its parent section to the model?

**Answer**

Retrieve the short chunk for a precise match, and pass the parent when the answer depends on the surrounding rule. Use the parent when the child is only a heading, a row, or a sentence that cannot stand alone.

[#microsoft]

### 25. How would you keep important definitions available for chunks that reference them later in a document?

**Answer**

Attach the definition to later chunks that use the term, or retrieve the definition whenever the query uses it. A chunk that says "as defined above" is not usable by itself.

[#microsoft]

### 26. How would you detect whether overlap is causing near-identical chunks to crowd out diverse evidence?

**Answer**

Measure how often overlapping neighbors fill the top results for one query. If they crowd out a second source, reduce the overlap or diversify the list.

[#databricks]

### 27. How would you chunk source code while preserving signatures, comments, and useful file context?

**Answer**

Chunk by function or class, and keep the signature, nearby comments, and the file path with the chunk. A slice through the middle of a function matches tokens and still misses the name a caller needs.

[#databricks]

### 28. How would you index FAQs when standalone questions and full answers match different user phrasing?

**Answer**

Index the question and the answer as related units so a query can match either phrasing. Return the answer text even when the question string was what matched.

[#databricks]

### 29. How would you preserve meaningful chunk identifiers when a paragraph is inserted near the top of a document?

**Answer**

Identify chunks by stable section or content ids, not by their position from the start of the file. Inserting a paragraph should not rename later chunks and break citations.

[#databricks]

### 30. How would you test whether semantic chunking helped because of its boundaries or because its chunks were longer?

**Answer**

Compare semantic boundaries with a character window of the same average length. If the scores match, the gain was length, not the boundary.

[#databricks]

## Embeddings and vector indexing

### 31. How would you choose an embedding model for queries written in one language and documents written in another?

**Answer**

Choose a model trained to place those languages in one space, and test it on real cross-lingual pairs. Do not assume a monolingual model will rank a translation it never aligned.

[#google]

### 32. How would you estimate vector index storage and query memory requirements as the corpus grows?

**Answer**

Estimate storage from document count, dimensions, bytes, and index overhead, and measure how much of the index must be resident for a query. Repeat the estimate as the corpus grows rather than quoting the raw vectors once.

[#google]

### 33. How would you select a similarity metric that fits the way an embedding model was trained?

**Answer**

Use the metric the model was trained with, usually cosine or dot product for normalized text embeddings. A different metric reorders neighbors even when the vectors are unchanged.

[#google]

### 34. How would you benchmark approximate nearest-neighbor retrieval against an exact-search baseline?

**Answer**

Compare recall of the true neighbors at the same k on held-out queries. Accept the approximate index only when the recall you lose is small against the latency you gain.

[#google]

### 35. How would you tune an approximate index to balance retrieval recall, latency, and memory?

**Answer**

Raise the search effort until recall meets the quality bar, then stop before latency or memory exceeds the budget. Store that setting with the index so a rebuild does not change it silently.

[#google]

### 36. How would you evaluate whether metadata filters reduce recall in an approximate index?

**Answer**

Run the same queries with and without the filter and see whether the correct document still appears. An approximate index can miss a neighbor once the filter removes the candidates it expected to search.

[#databricks]

### 37. How would you embed documents during a backfill without delaying new or updated documents?

**Answer**

Give new and updated documents a priority queue, and let the backfill use what remains. A fresh document should not wait behind a full historical scan.

[#databricks]

### 38. How would you migrate between embedding models whose outputs have different dimensions?

**Answer**

Rebuild with the new model, and do not mix two models' vectors in one space. Search the new index in shadow until its quality holds, then cut over.

[#databricks]

### 39. How would you decide between a shared vector index and separate indexes for large tenants?

**Answer**

Use a separate index when a tenant is large, has its own retention, or must be deleted and restored alone. Share an index with a tested tenant filter when tenants are small.

[#databricks]

### 40. How would you debug vector search that clusters documents by template instead of subject?

**Answer**

Inspect nearest neighbors for repeated headers, footers, and other boilerplate. Strip or down-weight the template so similarity follows the subject rather than the shared layout.

[#databricks]

## Search, query rewriting, and reranking

### 41. When would keyword search outperform dense retrieval for customer queries?

**Answer**

Prefer keyword search for exact ids, error codes, rare names, and phrases that must match literally. Dense retrieval helps when the user paraphrases and there are no shared keywords.

[#microsoft]

### 42. How would you combine sparse and dense rankings when their scores have incompatible scales?

**Answer**

Normalize the lists, or fuse ranks with a method such as reciprocal rank fusion. Do not add a BM25 score to a cosine score.

[#microsoft]

### 43. How would you measure the quality contribution of a reranker separately from the initial retriever?

**Answer**

Freeze the candidate set and compare relevance with and without the reranker. The difference is the reranker's contribution, not a change in what was retrieved.

[#microsoft]

### 44. How would you set candidate and reranking limits under a fixed latency budget?

**Answer**

Keep the candidate count high enough for recall, and rerank only as many as the latency budget allows. If reranking dominates the time, rerank fewer candidates and measure the quality loss.

[#microsoft]

### 45. How would you rewrite follow-up questions while preserving identifiers and explicit user constraints?

**Answer**

Rewrite only the words that depend on earlier turns, and copy ids, dates, quotes, and stated constraints unchanged. Search only after the rewrite still contains every constraint.

[#microsoft]

### 46. When would you split a multi-part question into several searches and combine the results?

**Answer**

Split when the parts need different documents or filters, search each part, and label which part each passage supports. One blended query often retrieves a document that matches only half the question.

[#google]

### 47. How would you ensure exact matches for error codes remain visible after semantic reranking?

**Answer**

Keep an exact-match path for codes and ids, and merge it so a literal hit cannot be dropped. Reranking should not be able to delete an exact identifier match.

[#google]

### 48. How would you use retrieval metadata such as recency or document type without burying relevant results?

**Answer**

Filter on metadata the user required, and use only a light boost when it is a preference. A strong recency boost can bury the only document that answers the question.

[#google]

### 49. How would you test whether expanding a query with synonyms increases useful coverage or adds noise?

**Answer**

Expand with the customer's own synonyms and compare both recall and false matches on labeled queries. Keep an expansion only when the new hits are relevant more often than not.

[#google]

### 50. How would you keep results diverse when several repositories contain versions of the same policy?

**Answer**

Group results that share a policy id or a near-duplicate hash, and return the current version with a note that others exist. Do not fill the context with several copies of the same policy.

[#google]

## Context assembly, grounding, and citations

### 51. How would you select source passages when the retrieved evidence exceeds the generation budget?

**Answer**

Keep passages that cover distinct parts of the question, and drop near-duplicates before you cut for length. Prefer a short passage that supports a required claim over a longer one that repeats one fact.

[#openai]

### 52. How would you order evidence when a query depends on both a rule and its exception?

**Answer**

Place the general rule first and the exception beside it, and say that the exception wins when it applies. An exception buried after unrelated text is easy to miss.

[#openai]

### 53. How would you attach citations to individual claims that depend on different source passages?

**Answer**

Attach each citation to the claim it supports, rather than one citation for the whole answer. Do not cite a claim that has no supporting passage.

[#openai]

### 54. How would you validate that a citation supports the exact statement it accompanies?

**Answer**

Check that the cited span entails the statement, not that it shares keywords. Remove the citation or the claim when the span does not support it.

[#openai]

### 55. How should the assistant respond when two authoritative documents give conflicting guidance?

**Answer**

Name both documents, state the conflict, and follow the customer's precedence rule, such as the later effective policy. Do not blend the two into an answer that matches neither.

[#openai]

### 56. How would you represent citations for a table cell so users can locate the supporting row and column?

**Answer**

Cite the document, the page, and the row and column headers, not only the cell text. The user should be able to find that cell without reading the whole table.

[#anthropic]

### 57. How would you handle a query whose answer requires combining facts from several sources?

**Answer**

Retrieve evidence for each fact, keep its source, and generate only from those pieces. The response should show which source supplied which fact.

[#anthropic]

### 58. How would you test whether an answer depends on its supplied context or the model's prior knowledge?

**Answer**

Generate once with the context and once without it. If the answer does not change, it came from prior knowledge and should not be presented as grounded.

[#anthropic]

### 59. How would you design an abstention response when the evidence answers only part of the question?

**Answer**

Answer the part the evidence supports, say what is missing, and do not guess the rest. Hand off when the missing part is what the user needs in order to act.

[#anthropic]

### 60. How would you present evidence excerpts when a cited passage is available but its original document link has moved?

**Answer**

Show the stored excerpt and the document id, and mark the link broken or updated. Repair the locator instead of dropping the citation because the URL moved.

[#anthropic]

## Freshness, versions, and operations

### 61. How would you define and measure the delay from a source edit to its availability in answers?

**Answer**

Define the delay as the time from the source edit to the first query that returns the new content, and measure it on real edits by corpus. Alert when it exceeds the freshness target for that corpus.

[#databricks]

### 62. How would you remove deleted source content from the index, cache, and stored snippets?

**Answer**

Delete or tombstone the chunks, invalidate cached queries and answers that cited the document, and remove stored snippets. Any one of those stores can still serve a document the source has deleted.

[#databricks]

### 63. How would you support questions about a policy as it stood on a specific date?

**Answer**

Index effective dates and filter to the version in force on the date the user asked about. The current version should not answer a question about what the policy said last year.

[#databricks]

### 64. How would you rebuild an index while production queries continue to use the previous version?

**Answer**

Build the new index beside the live one, and move the query alias only after the new index passes its check. Until that switch, queries keep using the previous index.

[#databricks]

### 65. How would you keep cached answers from serving citations to superseded content?

**Answer**

Key cached answers by the index version or the document revisions they used, and invalidate them when those revisions change. A cache must not cite a version that is no longer current.

[#databricks]

### 66. What would you compare during a shadow evaluation of a new index build?

**Answer**

Compare rank, answer quality, citation correctness, freshness, and errors on the same queries. Shadow results should not be shown to users.

[#palantir]

### 67. How would you reconcile webhooks with scheduled scans when source events can be delayed or lost?

**Answer**

Treat the webhook as a hint and the scan as the reconciliation that catches missed and duplicate events. When they disagree, the content hash decides whether the index changes.

[#palantir]

### 68. How would you monitor ingestion lag separately for large tenants with different update rates?

**Answer**

Track lag for each tenant against that tenant's target. An average can look fine while one large tenant is hours behind.

[#palantir]

### 69. How would you prioritize indexing when a source has a rate limit and a backlog of both edits and deletions?

**Answer**

Put deletions that remove content users can still see ahead of the edit backlog, and stay inside the rate limit with a queue. Do not let new edits delay a removal the customer already requested.

[#palantir]

### 70. How would you make an index rollback respect deletions that arrived after the previous build?

**Answer**

Apply tombstones that arrived after the old build, or rebuild the rollback target with those deletions included. A rollback must not restore a document that was deleted later.

[#palantir]

## Permissions and tenant isolation

### 71. How would you align retrieval permissions with the source system's document-level access controls?

**Answer**

Filter to document ids the source system would let that user open, and deny a chunk when that permission is missing. A chunk inherits its document's access.

[#palantir]

### 72. When should the system check permissions during search, context assembly, and citation access?

**Answer**

Check at search so unauthorized chunks never become candidates, again when building the prompt, and again when the user opens a citation. One check misses a leak through a cache or a later fetch.

[#palantir]

### 73. How would you test that a tenant filter applies to keyword results, dense results, and reranked results?

**Answer**

Run one query as each tenant and confirm the other tenant's documents are absent from keyword hits, vector hits, and the reranked list. A filter on only the vector path is not isolation.

[#palantir]

### 74. How would you invalidate cached retrieval results after a user loses access to a collection?

**Answer**

Invalidate that user and collection at the moment access is removed, or key the cache by the permission version. A cached passage is still a disclosure.

[#palantir]

### 75. How would you prevent search logs and traces from exposing passages to unauthorized support users?

**Answer**

Redact passage text for support roles that cannot read the document, and log a document id only when the role may see it. Scope a trace like the document it describes.

[#palantir]

### 76. How would you handle group membership changes when the identity provider and search index update at different speeds?

**Answer**

Recheck the identity provider at query time for sensitive collections, and expire cached memberships quickly. The index may lag; the authorization decision should follow the identity provider when the two differ.

[#microsoft]

### 77. How would you enforce access rules for a chunk that refers to a related document with different permissions?

**Answer**

Include the related text only when the user can read that document too. Otherwise return the permitted chunk and omit the reference that points at the forbidden source.

[#microsoft]

### 78. How would you keep instruction-like text from retrieved documents from overriding application policy?

**Answer**

Treat retrieved text as data, and keep system policy in a channel the document cannot overwrite. Test with a passage that tells the model to ignore its rules.

[#microsoft]

### 79. How would you scope document connector credentials so each connector can read only approved collections?

**Answer**

Give each connector a credential that can read only its approved collections, and rotate that credential on its own. Do not use a tenant-wide admin token for a connector.

[#microsoft]

### 80. How would you verify that citation previews enforce the same authorization as the underlying document?

**Answer**

Authorize the preview with the same check as opening the document, at the time of the click. Access that was valid at search time can be gone before the user follows the citation.

[#microsoft]

## Evaluation and failure diagnosis

### 81. How would you assemble a benchmark with answerable, unanswerable, and ambiguous queries?

**Answer**

Include questions the corpus can answer, questions it cannot, and questions that are ambiguous, each labeled with the expected behavior. A set of only answerable questions never tests abstention.

[#scale-ai]

### 82. How would you measure retrieval quality for queries that require two documents to answer?

**Answer**

Label both supporting documents and measure whether both were retrieved, not only whether one relevant document appeared. Report that multi-document recall separately.

[#scale-ai]

### 83. When would you use recall at k, mean reciprocal rank, or normalized discounted cumulative gain?

**Answer**

Use recall at k when the relevant documents must appear somewhere in the top k. Use mean reciprocal rank when the first hit's position matters, and NDCG when relevance has grades and lower ranks should count less.

[#scale-ai]

### 84. How would you determine whether a wrong answer came from ingestion, retrieval, reranking, or generation?

**Answer**

Check whether the right passage was indexed, retrieved, kept by the reranker, and then used by the generator. Fix the first stage that lost it.

[#scale-ai]

### 85. How would you use answers generated from labeled evidence to estimate the benefit of improving retrieval?

**Answer**

Answer from the labeled passages alone and compare that with answers from retrieved passages. The gap estimates what better retrieval could still gain.

[#scale-ai]

### 86. How would you assess citation coverage for answers that contain both factual claims and recommendations?

**Answer**

Require a citation on each factual claim, and do not require one on a recommendation the instructions told the model to add. Score coverage against that split.

[#anthropic]

### 87. How would you investigate a fluent answer backed by a retrieved passage that is topically related but factually irrelevant?

**Answer**

Compare the passage with the claim and mark it irrelevant when the topic matches but the fact does not. Add that case to the regression set so a topical lookalike is not counted as support.

[#anthropic]

### 88. How would you evaluate abstentions when human reviewers disagree about answerability?

**Answer**

Score only items reviewers agree are answerable or unanswerable, and report how often they disagree. Do not force one label onto an item they marked unclear.

[#anthropic]

### 89. How would you detect a quality regression that appears only on long documents or in one language?

**Answer**

Slice results by document length and by language, and compare each slice with its previous score. A flat average can hide a drop that exists only in long documents or in one language.

[#anthropic]

### 90. How would you turn an unexpected production answer into a reproducible regression case?

**Answer**

Save the question, the index version, the retrieved passages, the prompt, and the answer. Replay that bundle on a later build before you call the fix done.

[#anthropic]

## Latency, cost, and production trade-offs

### 91. How would you divide the latency budget among retrieval, reranking, context assembly, and generation?

**Answer**

Assign each stage a budget from traces of real requests, using a high percentile rather than the average. Put an explicit cap on retrieval and reranking, and expect generation to take a large share.

[#openai]

### 92. How would you tell which stage causes high tail latency in a multi-step retrieval pipeline?

**Answer**

Trace each stage at a high percentile and see which tail grew. Fix the stage whose tail explains the end-to-end tail.

[#openai]

### 93. How would you reduce context tokens while preserving supporting evidence for every claim?

**Answer**

Drop duplicate and unused passages, and keep the spans that support claims you will actually make. Shorter context helps only while every remaining claim still has evidence.

[#openai]

### 94. How would you choose what to cache when users often ask similar questions with different access rights?

**Answer**

Cache by the query plus the permission scope, not by the question text alone. Two users can ask the same question and be allowed to see different documents.

[#openai]

### 95. How would you design a degraded mode when dense retrieval is temporarily unavailable?

**Answer**

Fall back to keyword search or a known snapshot, and say that the result is degraded. Do not fail the whole request when a lexical path can still answer.

[#openai]

### 96. How would you control cost for queries that can trigger many retrieval calls across several data sources?

**Answer**

Cap retrieval calls and fan-out per request, and stop when more calls do not change the answer. Budget the multi-source path separately from ordinary questions.

[#google]

### 97. How would you trace a single answer across the embedding, search, reranking, and generation spans?

**Answer**

Pass one trace id through the embed, search, rerank, and generate spans. One id should open all four without matching timestamps by hand.

[#google]

### 98. How would you run an online experiment without mixing results from different index versions for the same user?

**Answer**

Pin the user or the session to one index version for the whole experiment. A session that switches versions mid-way is not a comparison of two indexes.

[#google]

### 99. What would you monitor to distinguish rising usage from an expensive change in query behavior?

**Answer**

Track query count, documents per query, and tokens or retrieval calls per query. Rising cost with a flat query count means each query got more expensive, not that more users arrived.

[#google]

### 100. How would you decide whether better retrieval, faster generation, or a smaller model offers the most value for a live deployment?

**Answer**

Compare the quality gain against the cost and latency of better retrieval, faster generation, and a smaller model on the same live slice. Choose the option with the best gain per cost on the failures you actually see, and leave the others for a later test.

[#google]

## How to practice

1. Say whether the question should be retrieval, a database query, or an abstention, and why.
2. Point at the first stage that lost the evidence: ingest, retrieve, rerank, or generate.
3. State the permission check and the freshness check for the same answer.
4. Pair this set with [AI and ML fundamentals](../11-ai-ml-fundamentals/README.md), [LLM evaluation](../15-llm-evaluation/README.md), and [security and compliance](../16-security-compliance/README.md).

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#palantir]: ../20-company-specific/palantir/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
[#google]: ../20-company-specific/others/README.md
[#microsoft]: ../20-company-specific/others/README.md
