# Python — Forward Deployed Engineer Interview Guide

A curated set of 100 interview questions covering Python fundamentals, integration engineering, production reliability, and customer delivery. This is a study selection, not a frequency ranking. Examples target Python 3.11+; confirm interpreter, build, platform, and dependencies before deployment.

## Attribution

All questions are practice material, not verified company interview questions. The seven candidate-reported adaptations supplied in the original draft retain their attribution below. Reports have not been independently reverified for this revision. `#AmazonRelevant` denotes editorial relevance only, not company authorship. Examples are illustrative, not personal achievements.

## Quick cheatsheet

| Area | Engineering rule |
| --- | --- |
| Objects | Assignment binds names; it does not copy objects. |
| Collections | Dicts preserve insertion order; sets have no ordering contract. Hash lookup is expected O(1). |
| Typing | Static annotations do not validate external data. |
| Iteration | Lazy output does not imply bounded total memory. |
| Concurrency | Bound workers, queues, connections, retries and retained results independently. |
| APIs | Set deadlines, validate responses and reconcile uncertain writes. |
| Data | Define identity, schema, cardinality, units and rejection policy. |
| Security | Least privilege, approved secrets, TLS and tenant isolation. |
| Delivery | Reproducible artifacts, measurable acceptance, rollback and operational ownership. |

**Interview framework:** clarify constraints → explain semantics → choose an approach → discuss complexity and failure modes → verify with tests and operational evidence.

## Study map

| Questions | Domain |
| --- | --- |
| 1–10 | Language and object model |
| 11–20 | Collections and algorithms |
| 21–30 | Functions and iteration |
| 31–40 | Classes and exceptions |
| 41–50 | Typing and data formats |
| 51–60 | Concurrency |
| 61–70 | Integrations and pipelines |
| 71–80 | Testing and diagnostics |
| 81–90 | Packaging and delivery |
| 91–100 | Coding and FDE scenarios |
