# AI and ML fundamentals

Core model concepts interviewers expect before RAG and agents: tokens, context windows, embeddings, fine-tuning versus prompting, evaluation basics, and where models fail on real data.

These are original practice questions. Company hashtags suggest interview preparation themes and do not identify confirmed interview questions.

## Learning problems and baselines

1. How would you tell whether a customer workflow calls for classification, ranking, regression, or generation? #google
2. What would you use as a baseline for a model that routes customer support tickets? #google
3. How do supervised, unsupervised, and self-supervised learning differ in the signals they use? #google
4. How would you explain overfitting using a model's training and validation curves? #google
5. When would you choose logistic regression over a larger model for document triage? #google
6. How does reinforcement learning differ from supervised learning when feedback arrives after a sequence of decisions? [#databricks]
7. What would you examine if two models with similar validation scores produce errors on different examples? [#databricks]
8. How would you define the target label when some workflow outcomes are never recorded? [#databricks]
9. How would you test whether an ML workflow improves on the customer's existing rules? [#databricks]
10. What would you measure to verify that a predictive model changes the downstream decision it was built to support? [#databricks]

## Data quality and dataset design

11. How would you split a dataset when records from the same customer show up repeatedly? [#scale-ai]
12. How would you detect target leakage in a model that predicts delivery delays? [#scale-ai]
13. How would you handle inconsistent labels across two teams that annotate the same task? [#scale-ai]
14. Which label distribution would you preserve when building an evaluation set for a rare event? [#scale-ai]
15. How would you sample data to evaluate a model used across regions with different input patterns? [#scale-ai]
16. How would you detect duplicates or near-duplicates across training and evaluation splits? [#databricks]
17. What would you include in annotation guidelines for borderline cases and missing context? [#databricks]
18. How would you estimate whether collecting more labels or fixing existing labels would help more? [#databricks]
19. How would you version a dataset so a training run can be reproduced after records are corrected? [#databricks]
20. How would you evaluate whether synthetic training data improves performance on real customer records? [#databricks]

## Metrics, thresholds, and calibration

21. When would you prefer precision, recall, or an F-score for a human review queue? #google
22. How would you set a classification threshold if false negatives cost five times as much as false positives? #google
23. Why can precision change when a model moves to a customer with a different base rate? #google
24. How would you explain the difference between ROC AUC and average precision for a rare-event classifier? #google
25. What would you inspect when aggregate accuracy improves but one important customer segment gets worse? #google
26. How would you check whether a classifier's predicted probabilities are calibrated? [#scale-ai]
27. How would you estimate uncertainty in an evaluation score when the test set has few positive cases? [#scale-ai]
28. How would you compare two models fairly when both are tested on the same examples? [#scale-ai]
29. How would you design an abstention threshold when the human review team has limited daily capacity? [#scale-ai]
30. When can an offline metric improve while the customer outcome deteriorates after launch? [#scale-ai]

## Tokens and context windows

31. How would you explain why two strings with the same character count can have different token counts? [#openai]
32. How would you budget a model's context window across instructions, history, retrieved evidence, and output? [#openai]
33. How would you debug structured outputs that get cut off on longer requests? [#openai]
34. Why might a model miss a detail in the middle of a prompt that fits entirely in its context window? [#openai]
35. How would you test token usage for multilingual input and code-heavy documents? [#openai]
36. How would you choose between truncating, summarizing, and selectively carrying forward conversation history? [#anthropic]
37. How would you detect that a summarization step dropped a constraint the user still expects to apply? [#anthropic]
38. How would you estimate the effect of longer prompts on latency and throughput using representative customer inputs? [#anthropic]
39. How would you split a task that requires comparing documents whose combined length exceeds the model's context window? [#anthropic]
40. How would you manage context across a long workflow where different steps need different pieces of source evidence? [#anthropic]

## Transformers and generation

41. What information does self-attention let a token use when building its representation? #google
42. How does the training objective of a causal language model differ from that of a masked language model? #google
43. What is the difference between an encoder used for classification and a decoder used for text generation? #google
44. How does a key-value cache reduce repeated work during autoregressive generation? #google
45. What determines first-token latency versus the rate of subsequent token generation? #google
46. How do temperature and top-p sampling change the distribution from which a token is sampled? [#openai]
47. How would you investigate different outputs across repeated calls made with identical settings? [#openai]
48. How would you choose decoding settings for creative drafting versus structured field extraction? [#openai]
49. What does perplexity measure, and why might it fail to predict performance on a customer workflow? [#openai]
50. How would you evaluate whether a model's fluent answer reflects the information it was given? [#openai]

## Embeddings and representation learning

51. What should be close together in an embedding space designed for semantic similarity? #google
52. How do cosine similarity, dot product, and Euclidean distance differ for normalized vectors? #google
53. How would you evaluate embeddings for support tickets that use internal product abbreviations? #google
54. How would you choose between a multilingual embedding model and separate models per language? #google
55. How can the choice of positive and negative pairs change a contrastively trained model's behavior? #google
56. How would you use labeled pairs to check whether an embedding model confuses antonyms with synonyms? [#databricks]
57. How would you assess what is lost when embedding dimensions are reduced? [#databricks]
58. How would you use embeddings to identify near-duplicate records while minimizing false merges? [#databricks]
59. How would you decide whether to reuse a general embedding model or train one for a specialized domain? [#databricks]
60. What checks would you run before replacing an embedding model whose vectors feed several downstream features? [#databricks]

## Prompting, adaptation, and model selection

61. When would you solve a behavior gap with prompting, retrieval, or fine-tuning? [#openai]
62. How would you choose few-shot examples for an extraction task with many optional fields? [#openai]
63. How would you compare a parameter-efficient adapter with full fine-tuning for a narrow task? [#openai]
64. How would you validate a fine-tuned model on customer examples absent from its training data? [#openai]
65. How would you diagnose a model that follows demonstrations while ignoring an explicit formatting requirement? [#openai]
66. How would you determine whether a fine-tune improved a target task while degrading unrelated capabilities? [#anthropic]
67. How would you decide whether a smaller model can replace a larger model on a specific workflow? [#anthropic]
68. How would you design a regression suite for a system prompt used by multiple customers? [#anthropic]
69. How would you detect whether a training set teaches unwanted shortcuts through formatting artifacts? [#anthropic]
70. How would you measure whether preference tuning improves behavior the customer's reviewers actually value? [#anthropic]

## Evaluating generative models

71. How would you build a set of test cases for a document summarizer with several valid outputs per input? [#scale-ai]
72. How would you score a structured extraction when an optional value is missing from the source? [#scale-ai]
73. How would you evaluate factual consistency separately from writing quality? [#scale-ai]
74. How would you test whether an LLM judge favors longer answers or answers from the same model family? [#scale-ai]
75. How would you calibrate an automated grading rubric using independent human reviewers? [#scale-ai]
76. How would you handle reviewer disagreement when a prompt itself is ambiguous? [#anthropic]
77. How would you compare models on multilingual tasks when annotator availability differs by language? [#anthropic]
78. How would you combine automated schema checks with human review for a release decision? [#anthropic]
79. How would you distinguish memorization from generalization when a model performs well on a benchmark? [#anthropic]
80. How would you choose failure categories that lead to actionable fixes after a model evaluation? [#anthropic]

## Inference and performance

81. How would you benchmark a model using the customer's real distribution of prompt and output lengths? [#openai]
82. What trade-offs does dynamic batching introduce for throughput and tail latency? [#openai]
83. How would you test the effect of quantization on both task accuracy and memory usage? [#openai]
84. What would make you choose synchronous online inference over an asynchronous batch job? [#openai]
85. How would you estimate peak capacity for a model endpoint with strict latency requirements? [#openai]
86. How would you compare a hosted API and self-hosted inference under the same reliability target? #microsoft
87. How would you cache deterministic preprocessing when many inference requests share the same source documents? #microsoft
88. How would you handle quota exhaustion without silently using a fallback that fails the task's quality requirements? #microsoft
89. How would you choose retry behavior for a generation request that already streamed partial output? #microsoft
90. How would you attribute inference costs to heterogeneous requests across different customer tenants? #microsoft

## Monitoring and failure analysis

91. How would you distinguish changes in incoming data from changes in the relationship between inputs and outcomes? [#databricks]
92. How would you monitor a classifier when production labels arrive weeks after prediction? [#databricks]
93. How would you investigate a spike in invalid outputs after a model version changes? [#databricks]
94. How would you catch a model that performs worse for a customer segment with low traffic? [#databricks]
95. How would you audit a suspected training-serving skew caused by different preprocessing? [#databricks]
96. How would you structure a shadow deployment that evaluates a new model without changing customer decisions? [#scale-ai]
97. How would you decide whether to retrain, adjust a threshold, or fix a broken upstream feed? [#scale-ai]
98. What model and data provenance would you record so a production prediction can be reproduced? [#scale-ai]
99. How would you review incidents where a model confidently returned a wrong answer even though the input was valid? [#scale-ai]
100. How would you set up a feedback loop so human overrides inform evaluation without introducing misleading labels? [#scale-ai]

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
