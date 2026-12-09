# AI and ML fundamentals

Core model concepts interviewers expect before RAG and agents: tokens, context windows, embeddings, fine-tuning versus prompting, evaluation basics, and where models fail on real data.

These are original interview practice questions. Company hashtags are study labels that link to the company-specific guides. They are not verified interview questions. Labels outside those five company folders point at the shared others guide.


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

[#anthropic]: ../20-company-specific/anthropic/README.md
[#databricks]: ../20-company-specific/databricks/README.md
[#openai]: ../20-company-specific/openai/README.md
[#scale-ai]: ../20-company-specific/scale-ai/README.md
[#google]: ../20-company-specific/others/README.md
[#microsoft]: ../20-company-specific/others/README.md
