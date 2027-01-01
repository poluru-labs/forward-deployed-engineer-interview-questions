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


## Questions and answers

## Objects, values, scope and language basics

### 1. What is dynamic typing?

**Answer**

Objects have runtime types; names can be rebound. Operations are checked against the actual objects. Annotate internal interfaces and validate incoming JSON separately. Test mixed-type fields rather than assuming annotations enforce them.

**Tags:** #DynamicTyping #CompanyUnverified #AmazonRelevant

### 2. How do assignment, aliasing and mutability interact?

**Answer**

Assignment shares an object reference. Mutating a shared list affects aliases; rebinding a name does not. A shallow copy separates only the outer container. Document whether functions mutate caller-owned records.

**Tags:** #ObjectModel #CompanyUnverified #AmazonRelevant

### 3. How do equality and identity differ?

**Answer**

`==` invokes equality behavior; `is` tests identity. Use `is None`, not identity comparisons for strings or numbers. Equal hashable objects must have equal hashes; do not rely on CPython interning.

**Tags:** #EqualityAndIdentity #CompanyUnverified #AmazonRelevant

### 4. Why are mutable defaults dangerous?

**Answer**

Defaults are evaluated when the definition executes. A default list can retain data across calls and tenants. Use `None` or a distinct sentinel and allocate per call. Test repeated invocations.

**Tags:** #DefaultArguments #CompanyUnverified #AmazonRelevant

### 5. How do shallow and deep copies differ?

**Answer**

A shallow copy shares nested references; `copy.deepcopy` recursively copies supported objects and tracks cycles and shared references. Choose based on ownership; do not blindly copy sockets, files or large datasets.

**Tags:** #Copying #DellTechnologies #CandidateReportedAdapted

### 6. What makes an object hashable?

**Answer**

Its hash must remain stable over its lifetime, and equal objects must have equal hashes. Tuples require hashable elements. Mutable identity-based objects can be hashable; avoid mutable business fields in custom hashes.

**Tags:** #Hashability #CompanyUnverified #AmazonRelevant

### 7. When should you check None explicitly?

**Answer**

Empty, zero and false are falsy but may be valid business values. `supplied or default` can discard zero. Use explicit missing-value checks and distinguish absent fields from null.

**Tags:** #Truthiness #CompanyUnverified #AmazonRelevant

### 8. How does Python resolve names?

**Answer**

Ordinary function lookup follows local, enclosing, global and built-in scopes. Assignment normally creates a local binding; `nonlocal` and `global` change binding rules. Reading before local assignment can raise `UnboundLocalError`. Class and comprehension scopes have additional rules.

**Tags:** #Scope #CompanyUnverified #AmazonRelevant

### 9. What is a language guarantee versus a CPython detail?

**Answer**

Insertion order of dictionaries is a language guarantee; reference counting and bytecode layout are implementation details. Use context managers instead of relying on destruction timing. Confirm runtime and build for concurrency claims.

**Tags:** #PythonImplementations #CompanyUnverified #AmazonRelevant

### 10. How do str and bytes differ?

**Answer**

`str` represents Unicode text; `bytes` contains byte values. Encode and decode explicitly at boundaries. Avoid silently ignoring decoding errors, especially for identifiers. Code points are not necessarily user-perceived characters.

**Tags:** #TextAndBytes #CompanyUnverified #AmazonRelevant
