# AI and ML fundamentals

Core model concepts interviewers expect before RAG and agents: tokens, context windows, embeddings, fine-tuning versus prompting, evaluation basics, and where models fail on real data.

These are 100 original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions. Labels outside those five company folders point at the shared others guide.


## Quick cheatsheet

| Topic | Remember |
| --- | --- |
| Problem type | Classification labels a class, ranking orders items, regression predicts a number, and generation writes new content. |
| Baseline | Beat the customer's current rule, or a simple model, on the same cases and the same decision. |
| Data | Keep one customer, and later time, out of the test set. Reject features that exist only after the outcome. |
| Metrics | Choose precision or recall from the cost of the error. A new base rate changes precision. Slice the score before you trust the average. |
| Context | Budget tokens for instructions, evidence, and output. Token count is not character count. |
| Generation | Lower the temperature for extraction. Fluency and perplexity are separate from whether the answer is supported. |
| Embeddings | Use the similarity the model was trained with. Test real abbreviations and antonyms before you switch models. |
| Adaptation | Prompt when the model can already do it, retrieve when the fact is in documents, and fine-tune when the behavior must stick. |
| Evaluation | Grade the required facts, not the wording. Check a model judge for length and position bias. |
| Production | Separate a change in inputs from a change in the correct outcome. Shadow a new model before it affects a decision. |

**Release habit:** version the data, the features, and the model with every score. A held-out gain that misses the customer's slice is not a ship decision.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Learning problems and baselines |
| 11–20 | Data quality and dataset design |
| 21–30 | Metrics, thresholds, and calibration |
| 31–40 | Tokens and context windows |
| 41–50 | Transformers and generation |
| 51–60 | Embeddings and representation learning |
| 61–70 | Prompting, adaptation, and model selection |
| 71–80 | Evaluating generative models |
| 81–90 | Inference and performance |
| 91–100 | Monitoring and failure analysis |

## Learning problems and baselines

### 1. How would you tell whether a customer workflow calls for classification, ranking, regression, or generation?

**Answer**

Match the output to the decision: a class is classification, an ordered list is ranking, a number is regression, and new text is generation. Confirm it with the action the user takes, not with the model someone hopes to use.

[#google]

### 2. What would you use as a baseline for a model that routes customer support tickets?

**Answer**

Start with the customer's current rules or a simple model on a few obvious fields, scored on the same tickets. A larger model has to beat that baseline on the decision, not only on a training loss.

[#google]

### 3. How do supervised, unsupervised, and self-supervised learning differ in the signals they use?

**Answer**

Supervised learning uses labeled targets. Unsupervised learning finds structure without labels, and self-supervised learning builds its own signal from the input, such as predicting a missing piece.

[#google]

### 4. How would you explain overfitting using a model's training and validation curves?

**Answer**

Overfitting is training loss still falling while validation loss flattens or rises. The model is memorizing the training set instead of learning a rule that holds on new examples.

[#google]

### 5. When would you choose logistic regression over a larger model for document triage?

**Answer**

Choose logistic regression when the rule is simple, the data is small, and a reviewer needs an explainable score. Use a larger model when that baseline misses cases that depend on unstructured text.

[#google]

### 6. How does reinforcement learning differ from supervised learning when feedback arrives after a sequence of decisions?

**Answer**

Supervised learning corrects each prediction against a known label. Reinforcement learning scores a sequence after the outcome, so credit has to be assigned across the steps that led there.

[#databricks]

### 7. What would you examine if two models with similar validation scores produce errors on different examples?

**Answer**

Compare the errors example by example. Different mistakes are different blind spots, so a targeted data fix or a combination may beat picking the higher average.

[#databricks]

### 8. How would you define the target label when some workflow outcomes are never recorded?

**Answer**

Define the label from the outcome you can observe, and record when it is missing instead of inventing success. If the missing cases are not random, keep them out of a metric that assumes every outcome is known.

[#databricks]

### 9. How would you test whether an ML workflow improves on the customer's existing rules?

**Answer**

Run the rules and the model on the same recent cases and compare the decision the customer cares about, including errors and review time. A higher model score is not an improvement if the rules already decide correctly.

[#databricks]

### 10. What would you measure to verify that a predictive model changes the downstream decision it was built to support?

**Answer**

Measure how often the downstream decision changes and whether that change is correct. If users ignore the prediction, the model is not affecting the workflow it was built for.

[#databricks]

## Data quality and dataset design

### 11. How would you split a dataset when records from the same customer show up repeatedly?

**Answer**

Split by customer, or by time within a customer, so one customer's records are not in both train and test. A random row split leaks that customer's patterns into the score.

[#scale-ai]

### 12. How would you detect target leakage in a model that predicts delivery delays?

**Answer**

Look for features that exist only after the outcome, such as an arrival scan or a status written at delivery. If the model can see them, the offline score will not survive contact with live data.

[#scale-ai]

### 13. How would you handle inconsistent labels across two teams that annotate the same task?

**Answer**

Measure agreement, review the disagreements, and write one rule for borderline cases. Until both teams use that rule, do not treat either label set as the only ground truth.

[#scale-ai]

### 14. Which label distribution would you preserve when building an evaluation set for a rare event?

**Answer**

Keep the real rarity in the evaluation set, or report a separate score on a sample that matches production. A balanced test set makes precision look unlike the live queue.

[#scale-ai]

### 15. How would you sample data to evaluate a model used across regions with different input patterns?

**Answer**

Sample inside each region and keep a slice large enough to score that region alone. One global sample can hide a region whose inputs the model has barely seen.

[#scale-ai]

### 16. How would you detect duplicates or near-duplicates across training and evaluation splits?

**Answer**

Normalize text and find exact and near duplicates with hashes, shingles, or embeddings. Remove or group matches that cross the split so the test set is not a copy of training.

[#databricks]

### 17. What would you include in annotation guidelines for borderline cases and missing context?

**Answer**

Show the borderline case, say what to do when context is missing, and require an "insufficient" mark instead of a guess. Store that rule next to the label.

[#databricks]

### 18. How would you estimate whether collecting more labels or fixing existing labels would help more?

**Answer**

Relabel a sample and see how far the score moves, then compare that with more labels of the current quality. If the labels are noisy, collecting more of them will not fix the error.

[#databricks]

### 19. How would you version a dataset so a training run can be reproduced after records are corrected?

**Answer**

Point the training run at immutable record ids and a label revision. A later correction creates a new dataset version; the old run keeps the ids it actually used.

[#databricks]

### 20. How would you evaluate whether synthetic training data improves performance on real customer records?

**Answer**

Score a real holdout that was not used to design the synthetic data. Keep synthetic examples in training only if that holdout improves, and report the real-data result on its own.

[#databricks]

## Metrics, thresholds, and calibration

### 21. When would you prefer precision, recall, or an F-score for a human review queue?

**Answer**

Prefer precision when a false alarm wastes review time, and recall when a miss is expensive. Use an F-score only after you have said which of those errors matters more.

[#google]

### 22. How would you set a classification threshold if false negatives cost five times as much as false positives?

**Answer**

Choose the threshold from expected cost, not from 0.5. If a miss costs five times a false alarm, lower the threshold until the saved misses are worth the extra reviews, and check that the team can handle them.

[#google]

### 23. Why can precision change when a model moves to a customer with a different base rate?

**Answer**

Precision falls when positives are rarer, even if the model and the threshold stay the same. More of the flagged cases are then false alarms, so quote precision at the new customer's base rate.

[#google]

### 24. How would you explain the difference between ROC AUC and average precision for a rare-event classifier?

**Answer**

ROC AUC summarizes true and false positive rates across thresholds and can look strong when positives are rare. Average precision follows precision as recall changes and tracks that rare class more directly.

[#google]

### 25. What would you inspect when aggregate accuracy improves but one important customer segment gets worse?

**Answer**

Break the score down by the segment you promised to serve before you ship. An overall gain can come from an easy majority while that segment gets worse.

[#google]

### 26. How would you check whether a classifier's predicted probabilities are calibrated?

**Answer**

Bin predicted probabilities and compare each bin's average probability with the fraction of positives in the bin. A calibrated 0.2 bin contains positives about 20 percent of the time.

[#scale-ai]

### 27. How would you estimate uncertainty in an evaluation score when the test set has few positive cases?

**Answer**

Use a confidence interval or a bootstrap over the test cases, and expect a wide interval when positives are few. Report the interval with the score so a small sample is not treated as exact.

[#scale-ai]

### 28. How would you compare two models fairly when both are tested on the same examples?

**Answer**

Compare both models on the same examples, and use a paired comparison when you care about the difference. Two different samples mix model quality with case mix.

[#scale-ai]

### 29. How would you design an abstention threshold when the human review team has limited daily capacity?

**Answer**

Set the threshold so cases above it fit the team's daily capacity, and send the uncertain band to review or abstain. Also measure the misses that remain in the abstained slice.

[#scale-ai]

### 30. When can an offline metric improve while the customer outcome deteriorates after launch?

**Answer**

The offline set can miss a traffic shift, a label that is not the business outcome, or users who ignore the prediction. Check the live decision and its result, not only the held-out score.

[#scale-ai]

## Tokens and context windows

### 31. How would you explain why two strings with the same character count can have different token counts?

**Answer**

Tokenizers split on a learned vocabulary, not on characters. A common word may be one token, while a rare name or another script becomes many.

[#openai]

### 32. How would you budget a model's context window across instructions, history, retrieved evidence, and output?

**Answer**

Reserve tokens for the instruction, the output, and a margin, then split what remains between history and evidence. If that exceeds the window, cut by an explicit rule instead of silently truncating the answer.

[#openai]

### 33. How would you debug structured outputs that get cut off on longer requests?

**Answer**

See whether generation hit the output limit before the structure closed. Raise the output budget, shorten the input, or request a smaller structure and validate it.

[#openai]

### 34. Why might a model miss a detail in the middle of a prompt that fits entirely in its context window?

**Answer**

Models can underuse a detail placed in the middle of a long prompt even when the prompt fits. Put the critical constraint at the start or the end, and test with that detail moved to the middle.

[#openai]

### 35. How would you test token usage for multilingual input and code-heavy documents?

**Answer**

Count tokens on real samples in each language and on code, not from English character length. Code and some scripts cost more tokens per character and change both price and what fits.

[#openai]

### 36. How would you choose between truncating, summarizing, and selectively carrying forward conversation history?

**Answer**

Truncate only turns that cannot matter later. Summarize when you need the gist and can check that constraints survived, and copy an exact id, number, or user rule forward unchanged.

[#anthropic]

### 37. How would you detect that a summarization step dropped a constraint the user still expects to apply?

**Answer**

Diff the constraints before and after the summary, or keep them in a field that every later step receives. Test with a constraint that appears once and must still bind the final answer.

[#anthropic]

### 38. How would you estimate the effect of longer prompts on latency and throughput using representative customer inputs?

**Answer**

Measure latency and tokens on a sample of real prompts at each length, including the tail. Quote the customer's length mix, because longer prompts occupy the model longer and lower throughput.

[#anthropic]

### 39. How would you split a task that requires comparing documents whose combined length exceeds the model's context window?

**Answer**

Extract the needed facts from each part that fits, then combine those facts in a later call. Do not depend on one call that would have to drop one of the documents.

[#anthropic]

### 40. How would you manage context across a long workflow where different steps need different pieces of source evidence?

**Answer**

Keep source evidence outside the prompt and load only what the current step needs, with ids so a later step can fetch more. A transcript of every source will crowd out the step that still needs one fact.

[#anthropic]

## Transformers and generation

### 41. What information does self-attention let a token use when building its representation?

**Answer**

Self-attention builds a token's next representation from other tokens in the same context, weighted by relevance. It does not see tokens the mask excludes, such as future tokens in a causal model.

[#google]

### 42. How does the training objective of a causal language model differ from that of a masked language model?

**Answer**

A causal language model predicts the next token from previous tokens. A masked model predicts hidden tokens from both sides, so it is not trained to continue a document the way a generator is.

[#google]

### 43. What is the difference between an encoder used for classification and a decoder used for text generation?

**Answer**

An encoder reads the whole input and produces a representation, which fits classification. A decoder emits one token at a time, each conditioned on the tokens already produced.

[#google]

### 44. How does a key-value cache reduce repeated work during autoregressive generation?

**Answer**

The cache stores keys and values for tokens already processed, so the next token does not recompute them. That saves work as the output grows, and it spends memory to do it.

[#google]

### 45. What determines first-token latency versus the rate of subsequent token generation?

**Answer**

First-token latency includes reading the prompt and any queueing before generation starts. Later tokens are limited by how fast each new token is produced, which depends on the model, the cache, and the batch.

[#google]

### 46. How do temperature and top-p sampling change the distribution from which a token is sampled?

**Answer**

Temperature below 1 concentrates probability on likely tokens, and a higher temperature flattens it. Top-p then keeps the smallest set of tokens whose probabilities sum to p and samples inside that set.

[#openai]

### 47. How would you investigate different outputs across repeated calls made with identical settings?

**Answer**

Check temperature, any seed, and whether a tool or retrieval result changed between calls. Different samples are expected when sampling is on; if it is off and outputs still differ, look for a changing prompt or a nondeterministic server.

[#openai]

### 48. How would you choose decoding settings for creative drafting versus structured field extraction?

**Answer**

Use low temperature or greedy decoding for extraction so the format stays stable. Raise temperature only for drafting, and still validate every field that must be exact.

[#openai]

### 49. What does perplexity measure, and why might it fail to predict performance on a customer workflow?

**Answer**

Perplexity measures how surprised the model is by the next token. A fluent, low-perplexity model can still miss a required field, a citation, or a decision that token likelihood does not capture.

[#openai]

### 50. How would you evaluate whether a model's fluent answer reflects the information it was given?

**Answer**

Compare each claim with the supplied context and mark claims the context does not support. If the answer stays the same when the context is removed, it is coming from prior knowledge rather than from what you provided.

[#openai]

## Embeddings and representation learning

### 51. What should be close together in an embedding space designed for semantic similarity?

**Answer**

Texts that should count as similar for the task belong near each other, and unrelated texts should not. The space is only as good as the pairs you treat as similar.

[#google]

### 52. How do cosine similarity, dot product, and Euclidean distance differ for normalized vectors?

**Answer**

For normalized vectors, cosine similarity and dot product rank neighbors the same way, and Euclidean distance reverses that ranking. If the vectors are not normalized, the dot product also favors a longer vector.

[#google]

### 53. How would you evaluate embeddings for support tickets that use internal product abbreviations?

**Answer**

Build a test from real tickets that use those abbreviations and check whether the right ticket is near the query. Add aliases or adapt the model when a general embedding misses an internal short name.

[#google]

### 54. How would you choose between a multilingual embedding model and separate models per language?

**Answer**

Use one multilingual model when queries and documents cross languages and a test shows it ranks the right document. Use a separate model when one language is poorly served and you can route by language.

[#google]

### 55. How can the choice of positive and negative pairs change a contrastively trained model's behavior?

**Answer**

The model pulls positives together and pushes negatives apart. Easy negatives teach little, close-but-wrong negatives teach the boundary, and a negative that is actually a paraphrase teaches the wrong one.

[#google]

### 56. How would you use labeled pairs to check whether an embedding model confuses antonyms with synonyms?

**Answer**

Score labeled synonym pairs and antonym pairs for the same query. Synonyms should rank closer; if antonyms win, the embedding is matching topic rather than meaning.

[#databricks]

### 57. How would you assess what is lost when embedding dimensions are reduced?

**Answer**

Compare the downstream retrieval or classification score before and after reduction, not only reconstruction error. Keep the smaller vectors only when that score stays inside the loss you can accept.

[#databricks]

### 58. How would you use embeddings to identify near-duplicate records while minimizing false merges?

**Answer**

Tune the threshold on labeled true duplicates and lookalikes, and review the uncertain band before any merge. A lower threshold finds more duplicates and also merges records that should stay apart.

[#databricks]

### 59. How would you decide whether to reuse a general embedding model or train one for a specialized domain?

**Answer**

Start with a general model and measure it on the domain's queries. Train or adapt one when names, abbreviations, or document types systematically miss and you have pairs from the real task.

[#databricks]

### 60. What checks would you run before replacing an embedding model whose vectors feed several downstream features?

**Answer**

Re-embed a sample, compare neighbor overlap and the downstream metric, and shadow the new model before you switch. A new dimension or similarity will break indexes and features that assume the old vectors.

[#databricks]

## Prompting, adaptation, and model selection

### 61. When would you solve a behavior gap with prompting, retrieval, or fine-tuning?

**Answer**

Prompt when the model can already do the task and needs a clearer instruction or example. Retrieve when the fact lives in customer documents, and fine-tune when the behavior must hold and prompting plus retrieval still fails.

[#openai]

### 62. How would you choose few-shot examples for an extraction task with many optional fields?

**Answer**

Include a common case, a case with many missing fields, and a case with a rare field. Too many similar examples waste context and can push the model to fill fields that are empty.

[#openai]

### 63. How would you compare a parameter-efficient adapter with full fine-tuning for a narrow task?

**Answer**

Use an adapter when the task is narrow, the base model must stay put, and the quality gap is acceptable. Full fine-tuning is justified when evaluation shows the adapter cannot learn the behavior and you can pay the training and regression cost.

[#openai]

### 64. How would you validate a fine-tuned model on customer examples absent from its training data?

**Answer**

Hold out examples by time or by account so they never enter training. Score that holdout, and do not use it to tune prompts until you have kept a separate final check.

[#openai]

### 65. How would you diagnose a model that follows demonstrations while ignoring an explicit formatting requirement?

**Answer**

The demonstrations are outweighing the instruction. Remove conflicting examples, put the format rule where the model will attend to it, and test a case that fails if the model copies the demo.

[#openai]

### 66. How would you determine whether a fine-tune improved a target task while degrading unrelated capabilities?

**Answer**

Run the target task and the unrelated tasks the customer still needs, before and after the fine-tune. Ship only if the target gain is real and the other tasks stay inside an agreed loss.

[#anthropic]

### 67. How would you decide whether a smaller model can replace a larger model on a specific workflow?

**Answer**

Compare quality, latency, and cost on the same workflow cases, including the important slices. Switch when the smaller model meets that bar, not when the averages merely look close.

[#anthropic]

### 68. How would you design a regression suite for a system prompt used by multiple customers?

**Answer**

Freeze a shared case set, including previous failures, and run it for every customer variant when the prompt changes. A pass on one customer's sample is not a pass for the shared prompt.

[#anthropic]

### 69. How would you detect whether a training set teaches unwanted shortcuts through formatting artifacts?

**Answer**

Remove the content and see whether formatting alone, such as a template or a length, still predicts the label. If it does, the model can learn that artifact instead of the task.

[#anthropic]

### 70. How would you measure whether preference tuning improves behavior the customer's reviewers actually value?

**Answer**

Have reviewers score the behavior they said they value, on the same cases, before and after. A preference-model win that those reviewers do not prefer is not an improvement for that customer.

[#anthropic]

## Evaluating generative models

### 71. How would you build a set of test cases for a document summarizer with several valid outputs per input?

**Answer**

Collect real documents and write a rubric of required facts, allowed omissions, and hard failures, with more than one acceptable summary. Do not demand one exact wording.

[#scale-ai]

### 72. How would you score a structured extraction when an optional value is missing from the source?

**Answer**

If the source lacks the value, the correct output is an empty field or an explicit "not present," not a guess. A fabricated value is wrong even when the JSON is valid.

[#scale-ai]

### 73. How would you evaluate factual consistency separately from writing quality?

**Answer**

Score whether each claim is supported by the source separately from grammar, tone, and structure. A polished summary that adds a fact fails, and an awkward summary that stays faithful does not.

[#scale-ai]

### 74. How would you test whether an LLM judge favors longer answers or answers from the same model family?

**Answer**

Swap which answer comes first, and compare a short correct answer with a long incorrect one, including the judge's own model family. Bias is a preference that follows position, length, or family instead of the rubric.

[#scale-ai]

### 75. How would you calibrate an automated grading rubric using independent human reviewers?

**Answer**

Have independent reviewers score a sample, fix the rubric where they disagree, and only then compare the grader with those agreed scores. Do not tune the grader on the items you use for the final check.

[#scale-ai]

### 76. How would you handle reviewer disagreement when a prompt itself is ambiguous?

**Answer**

If the prompt allows more than one valid answer, mark the item ambiguous and fix the prompt or accept both in the rubric. Do not force a single label the question does not support.

[#anthropic]

### 77. How would you compare models on multilingual tasks when annotator availability differs by language?

**Answer**

Report each language separately, and do not drop one because fewer annotators are available. Use one rubric, calibrate on a shared sample, and show the sample size instead of one pooled score.

[#anthropic]

### 78. How would you combine automated schema checks with human review for a release decision?

**Answer**

Fail the release automatically on schema violations, and use people for meaning, omissions, and unsafe content on a sample plus the automatic failures you do not understand. Both gates have to pass.

[#anthropic]

### 79. How would you distinguish memorization from generalization when a model performs well on a benchmark?

**Answer**

Check overlap with the benchmark, then retest with paraphrases and fresh customer cases. A large drop on fresh cases means the benchmark score was memorization.

[#anthropic]

### 80. How would you choose failure categories that lead to actionable fixes after a model evaluation?

**Answer**

Group failures by the change they imply, such as missing context, a bad instruction, a retrieval miss, or a bad label. Drop a category that does not change a design decision.

[#anthropic]

## Inference and performance

### 81. How would you benchmark a model using the customer's real distribution of prompt and output lengths?

**Answer**

Build the benchmark from the customer's own length mix, including the long tail, and report latency and quality by length bucket. A short-prompt benchmark will overstate capacity.

[#openai]

### 82. What trade-offs does dynamic batching introduce for throughput and tail latency?

**Answer**

Batching fills the accelerator and raises throughput, but a short request can wait behind a long one and stretch the tail. Bound the batch by wait time, not only by size.

[#openai]

### 83. How would you test the effect of quantization on both task accuracy and memory usage?

**Answer**

Compare task accuracy, memory, and latency before and after quantization on real cases. Accept it only when the quality loss stays inside the bar and the memory saving is large enough to matter.

[#openai]

### 84. What would make you choose synchronous online inference over an asynchronous batch job?

**Answer**

Use synchronous inference when a person or a request is waiting and the deadline is seconds. Use a batch job when the work can wait, is large, and can be retried without someone on the line.

[#openai]

### 85. How would you estimate peak capacity for a model endpoint with strict latency requirements?

**Answer**

From the latency target and the measured time per request on the peak length mix, find how many requests one replica can hold. Add queueing headroom, and load-test at that concurrency before you trust the estimate.

[#openai]

### 86. How would you compare a hosted API and self-hosted inference under the same reliability target?

**Answer**

Compare quality, timeout behavior, data handling, and who operates a failure, on the same cases. Self-host when residency or cost requires it and you can staff the reliability target.

[#microsoft]

### 87. How would you cache deterministic preprocessing when many inference requests share the same source documents?

**Answer**

Cache parsed documents or features by content hash so later requests reuse them. Do not cache a model output when the user, the permission, or the instruction differs.

[#microsoft]

### 88. How would you handle quota exhaustion without silently using a fallback that fails the task's quality requirements?

**Answer**

Queue the request, retry with a visible delay, or refuse it. Do not swap in a weaker model or skip a required check unless the caller is told and you record that the quality bar was missed.

[#microsoft]

### 89. How would you choose retry behavior for a generation request that already streamed partial output?

**Answer**

Retry only if the client discarded the partial output, or resume from a defined checkpoint, and keep one idempotency key. Do not run the request again and append a second answer onto the first stream.

[#microsoft]

### 90. How would you attribute inference costs to heterogeneous requests across different customer tenants?

**Answer**

Attribute tokens, accelerator time, and request counts to the tenant on each call. Weight by tokens or time, because a flat per-request price misstates tenants with long outputs.

[#microsoft]

## Monitoring and failure analysis

### 91. How would you distinguish changes in incoming data from changes in the relationship between inputs and outcomes?

**Answer**

Input drift is a change in the inputs. A changed relationship is the same kind of input starting to have a different correct outcome, so watch both even when the input mix looks stable.

[#databricks]

### 92. How would you monitor a classifier when production labels arrive weeks after prediction?

**Answer**

Track input drift and proxy signals now, and score accuracy on the delay with which labels actually arrive. Do not treat a label that is still in flight as a negative.

[#databricks]

### 93. How would you investigate a spike in invalid outputs after a model version changes?

**Answer**

Compare the invalid-output rate by model version on the same inputs. Inspect the failing payloads for a schema, prompt, or decoding change that shipped with that version.

[#databricks]

### 94. How would you catch a model that performs worse for a customer segment with low traffic?

**Answer**

Report that segment even when its traffic is low, and alert on a gap that persists rather than on one noisy day. A global average will hide it.

[#databricks]

### 95. How would you audit a suspected training-serving skew caused by different preprocessing?

**Answer**

Log the features used in training and the features built at serving for the same record, and diff them. A change in parsing, time zone, or null handling is skew even when the model file is the same.

[#databricks]

### 96. How would you structure a shadow deployment that evaluates a new model without changing customer decisions?

**Answer**

Run the new model on live inputs and store its output, but keep serving the current decision. Compare quality before the new model is allowed to affect a customer.

[#scale-ai]

### 97. How would you decide whether to retrain, adjust a threshold, or fix a broken upstream feed?

**Answer**

Fix the feed when inputs are wrong or missing. Move the threshold when ranking is fine but the cutoff no longer matches cost or capacity, and retrain when fresh labels show the relationship has changed.

[#scale-ai]

### 98. What model and data provenance would you record so a production prediction can be reproduced?

**Answer**

Record the model version, the feature or prompt version, the data snapshot, and the request id. Those are what you need to rebuild the input and run the same model again.

[#scale-ai]

### 99. How would you review incidents where a model confidently returned a wrong answer even though the input was valid?

**Answer**

Sample the cases, compare the input with the answer, and tag a missing source, a bad label, or a model error. High confidence is a reason to review the answer, not a reason to trust it.

[#scale-ai]

### 100. How would you set up a feedback loop so human overrides inform evaluation without introducing misleading labels?

**Answer**

Store the override, the reason, and whether it is a correction or a one-off exception. Use it in evaluation only after review, and do not train on an override that means "not now" rather than "the model was wrong."

[#scale-ai]

## How to practice

1. Start by naming the decision, the label, and the baseline the model has to beat.
2. When an average improves, name the slice that could still get worse.
3. Explain one leakage path and one drift path with a concrete feature.
4. Pair this set with [RAG architecture](../12-rag-architecture/README.md), [LLM evaluation](../15-llm-evaluation/README.md), and [databases](../09-databases/README.md).

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
[#google]: ../20-company-specific/others/README.md
[#microsoft]: ../20-company-specific/others/README.md
