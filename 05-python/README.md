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

## Collections, algorithms and complexity

### 11. When should you use a list or tuple?

**Answer**

Lists are mutable ordered sequences; tuples fix their element references but may contain mutable objects. Use named records for meaningful fields. Choose semantics before micro-optimizing.

**Tags:** #Sequences #CompanyUnverified #AmazonRelevant

### 12. What ordering do dictionaries and sets guarantee?

**Answer**

Dicts preserve insertion order; updating a key does not move it, but reinsertion does. Sets have no general ordering contract. Sort explicitly for deterministic reports.

**Tags:** #MappingOrder #CompanyUnverified #AmazonRelevant

### 13. How do collection operations scale?

**Answer**

Typical list indexing is O(1), membership O(n), append amortized O(1). Dict and set lookup is expected O(1), with worse cases possible. Include hashing, equality and output costs.

**Tags:** #Complexity #CompanyUnverified #AmazonRelevant

### 14. When is a comprehension appropriate?

**Answer**

Use comprehensions for readable materialized transformations; loops for validation and branching; generators for lazy consumption. Laziness changes when exceptions and side effects occur.

**Tags:** #Comprehensions #CompanyUnverified #AmazonRelevant

### 15. How do sorted and list.sort differ?

**Answer**

`sorted` returns a new list; `list.sort` mutates and returns None. Both are stable. Define missing-value handling and tie-breakers. Consider a heap for top-k instead of sorting everything.

**Tags:** #Sorting #CompanyUnverified #AmazonRelevant

### 16. When should you use deque?

**Answer**

Efficient operations at both ends suit queues and sliding windows. List front removal shifts elements. A bounded deque discards old entries; use a synchronized queue for worker coordination and backpressure.

**Tags:** #Deque #CompanyUnverified #AmazonRelevant

### 17. When is a heap useful?

**Answer**

`heapq` supports a min-heap with O(log n) push/pop and O(n) heap construction. Use a sequence tie-breaker for incomparable payloads. A heap is not a sorted sequence; priority changes need explicit handling.

**Tags:** #Heaps #CompanyUnverified #AmazonRelevant

### 18. How do Counter and defaultdict help?

**Answer**

Counter counts hashable values; defaultdict creates missing values on indexing. Grouping may retain all records. A missing-key indexing operation can mutate a defaultdict; define invalid-key policy.

**Tags:** #CollectionsUtilities #CompanyUnverified #AmazonRelevant

### 19. How do you remove duplicates in order?

**Answer**

Track seen business keys and yield first occurrences. Expected O(n) time and O(u) memory for u distinct keys. Define first versus latest wins and durable deduplication for replayable imports.

**Tags:** #Deduplication #CompanyUnverified #AmazonRelevant

### 20. When should you scan, index or sort?

**Answer**

One lookup may favor a scan; repeated lookups justify an index; ordered output may justify sorting. Include index construction, duplicate policy and memory. Avoid accidental overwrites in dictionary-based joins.

**Tags:** #AlgorithmSelection #CompanyUnverified #AmazonRelevant

## Functions, decorators and iteration

### 21. How do positional-only and keyword-only arguments work?

**Answer**

`/` marks positional-only parameters; `*` introduces keyword-only parameters; args and kwargs collect extras. Use named consequential options such as `overwrite=False`. Validate forwarded keywords.

**Tags:** #FunctionSignatures #CompanyUnverified #AmazonRelevant

### 22. How are arguments passed?

**Answer**

Parameters bind to supplied objects. Rebinding a parameter does not rebind the caller's name; mutating a shared object affects the caller. Test both results and input preservation.

**Tags:** #ArgumentPassing #CompanyUnverified #AmazonRelevant

### 23. What is late binding?

**Answer**

Closures retain enclosing bindings, so loop-created callbacks may observe the final loop value. Use a factory or intentional default capture. Test callbacks after the loop completes.

**Tags:** #Closures #CompanyUnverified #AmazonRelevant

### 24. How do decorators change behavior?

**Answer**

A decorator returns the replacement bound to a decorated name. Use `functools.wraps`, preserve return and failure semantics, and await async operations before measuring them. Avoid blanket retry decorators for writes.

**Tags:** #Decorators #DellTechnologies #CandidateReportedAdapted

### 25. When should you cache results?

**Answer**

Cache reusable results with complete keys, including tenant context where needed. Bound entries and define freshness. `lru_cache` is not a byte limit or exactly-once mechanism; concurrent misses may duplicate computation.

**Tags:** #Memoization #CompanyUnverified #AmazonRelevant

### 26. When should you use lambda, partial or named functions?

**Answer**

Lambda suits a short expression; partial binds arguments; named functions clarify complex logic. Bound mutable objects are not copied. Process workers often require importable callables.

**Tags:** #Callables #CompanyUnverified #AmazonRelevant

### 27. How does a generator relate to an iterator?

**Answer**

An iterator yields successive values via `next` until StopIteration. A generator suspends at `yield` and resumes on demand. Generators are single-pass iterators; define resource ownership and early-close behavior.

**Tags:** #Generators #Reddit #CandidateReportedAdapted

### 28. What are the tradeoffs of laziness?

**Answer**

Lazy evaluation postpones work and can avoid materialization. It also defers errors and may retain resources. A later sort still materializes input; inspect every stage before claiming bounded memory.

**Tags:** #LazyEvaluation #NVIDIA #CandidateReportedAdapted

### 29. What does yield from do?

**Answer**

It delegates iteration and participates in the generator protocol. It does not automatically recursively flatten data. Define container types and cleanup, especially for strings and nested records.

**Tags:** #GeneratorDelegation #CompanyUnverified #AmazonRelevant

### 30. How do you batch a single-pass iterable?

**Answer**

Use one iterator and `itertools.islice` with a positive size. Accept or reject the final partial batch explicitly. Batching bounds that layer, not queued tasks or retained results. Use stable record identities for retries.

**Tags:** #Batching #CompanyUnverified #AmazonRelevant

## Classes, resource management and exceptions

### 31. How do class and instance attributes differ?

**Answer**

Class attributes may be shared; instance attributes belong to an object. Initialize mutable connector state per instance. Descriptors affect lookup; shared state requires ownership and synchronization.

**Tags:** #ClassState #CompanyUnverified #AmazonRelevant

### 32. What do __new__ and __init__ do?

**Answer**

`__new__` returns an object; normal construction then initializes it with `__init__`, which must return None. Separate failure-prone connection setup from ordinary construction when useful.

**Tags:** #ObjectConstruction #CompanyUnverified #AmazonRelevant

### 33. How do instance, class and static methods differ?

**Answer**

Instance methods bind self; class methods bind cls; static methods bind neither. Use class methods for alternative constructors and module-level helpers when no class relationship is needed.

**Tags:** #MethodBinding #CompanyUnverified #AmazonRelevant

### 34. When should you use a dataclass?

**Answer**

Dataclasses generate common record methods. Use default_factory for mutable fields and choose equality and freezing intentionally. Frozen is not recursively immutable; annotations do not validate JSON.

**Tags:** #Dataclasses #CompanyUnverified #AmazonRelevant

### 35. How do inheritance, composition and super work?

**Answer**

Inheritance expresses substitutability; composition injects collaborators. `super` follows method resolution order, not simply an immediate parent. Prefer small integration adapters over deep unrelated hierarchies.

**Tags:** #ObjectOrientedDesign #CompanyUnverified #AmazonRelevant

### 36. When should you use properties and special methods?

**Answer**

Properties provide attribute-like access; special methods implement established protocols. Avoid hidden network calls in properties and credentials in repr. Use explicit methods for expensive operations.

**Tags:** #PythonProtocols #CompanyUnverified #AmazonRelevant

### 37. How do you preserve exception context?

**Answer**

Catch specific recoverable errors, use else for successful protected work and finally for cleanup. Bare raise preserves the current exception; `raise DomainError(...) from exc` chains causes. Never return from finally to hide failure.

**Tags:** #Exceptions #DellTechnologies #CandidateReportedAdapted

### 38. How do context managers manage resources?

**Answer**

`with` establishes entry and exit behavior, including exceptional exits. Use contextlib and ExitStack for multiple acquisitions. Entry failures need their own cleanup; suppression must be intentional.

**Tags:** #ContextManagers #CompanyUnverified #AmazonRelevant

### 39. How do you design custom exceptions?

**Answer**

Model failures callers can distinguish and act on. Preserve causes and safe structured context. Avoid catching BaseException indiscriminately, which can interfere with cancellation and shutdown.

**Tags:** #ExceptionDesign #CompanyUnverified #AmazonRelevant

### 40. Why can memory grow despite garbage collection?

**Answer**

Reachable objects remain live through caches, tasks, globals and tracebacks. CPython uses reference counting and cycle collection, but allocators and native libraries can retain process memory. Measure retention and bound ownership.

**Tags:** #MemoryManagement #CompanyUnverified #AmazonRelevant

## Typing, files, serialization and numeric data

### 41. What do type hints enforce?

**Answer**

Static tools use annotations to detect incompatible operations; Python does not automatically enforce them at runtime. Parse and validate external data before creating typed internal models.

**Tags:** #TypeHints #CompanyUnverified #AmazonRelevant

### 42. How do Any, object and Optional differ?

**Answer**

Any largely bypasses static checking; object requires narrowing for specific operations; Optional means T or None, not an omitted argument. Preserve missing versus explicit null in update APIs.

**Tags:** #TypingSemantics #CompanyUnverified #AmazonRelevant

### 43. Protocol or abstract base class?

**Answer**

Protocol supports structural typing; ABC supports explicit abstract contracts and shared behavior. Runtime-checkable protocols do not comprehensively validate signatures or semantics. Contract-test provider adapters.

**Tags:** #Interfaces #CompanyUnverified #AmazonRelevant

### 44. How do you process large text files?

**Answer**

Use context managers, explicit encoding and streaming. Bound record size as well as batch size. Define rejection and early termination policies; a single enormous line can still exhaust memory.

**Tags:** #FileIO #CompanyUnverified #AmazonRelevant

### 45. Why use a CSV parser?

**Answer**

CSV supports quoted delimiters and embedded newlines. Use csv with newline='' and explicit encoding; validate headers, extra columns and types. Consider spreadsheet formula interpretation on export.

**Tags:** #CSV #CompanyUnverified #AmazonRelevant

### 46. What should JSON validation cover?

**Answer**

Validate size, nesting, schema, ranges and cross-field rules. Python json defaults permit some nonstandard numbers and repeated keys; configure strict behavior if needed. Log safe field paths rather than payloads.

**Tags:** #JSON #CompanyUnverified #AmazonRelevant

### 47. How should timestamps be handled?

**Answer**

Use aware datetimes for instants and zoneinfo for business zones. Define ambiguous/nonexistent local time policy. Use monotonic clocks for elapsed time; a local day need not be 24 hours.

**Tags:** #Datetime #CompanyUnverified #AmazonRelevant

### 48. When should you use Decimal?

**Answer**

Float approximates binary fractions; Decimal supports decimal arithmetic under a precision and rounding context. Construct from agreed text, define quantization and units, and test rounding boundaries.

**Tags:** #NumericPrecision #CompanyUnverified #AmazonRelevant

### 49. Why is untrusted pickle unsafe?

**Answer**

Unpickling can execute code. Use validated interchange formats at trust boundaries. Version schemas for interoperability; signing alone does not make arbitrary producers trustworthy.

**Tags:** #SerializationSecurity #CompanyUnverified #AmazonRelevant

### 50. How do you prevent misleading partial files?

**Answer**

Write a temporary file on the destination filesystem, close and validate it, then replace the target. Clean failures. Atomic visibility differs from crash durability, which may require file and directory synchronization.

**Tags:** #AtomicOutput #CompanyUnverified #AmazonRelevant

## Threads, processes and asyncio

### 51. What does the GIL mean for concurrency?

**Answer**

GIL-enabled CPython limits simultaneous Python-bytecode execution within an interpreter. Threads still help I/O and native code may release the lock. Optional free-threaded builds change assumptions; neither model guarantees application invariants.

**Tags:** #GIL #AlphaGrepSecurities #CandidateReportedAdapted

### 52. Threads, processes or asyncio?

**Answer**

Threads suit blocking I/O; asyncio suits cooperative async I/O; processes suit appropriate CPU work. Benchmark startup, serialization, memory and native-library behavior. Bound handoffs between stages.

**Tags:** #ConcurrencyChoices #CompanyUnverified #AmazonRelevant

### 53. How do you protect shared state?

**Answer**

Protect complete read-modify-write invariants with locks or use ownership/message passing. Do not infer safety from individual dict operations or the GIL. Use consistent lock ordering and avoid unnecessary I/O under locks.

**Tags:** #ThreadSafety #CompanyUnverified #AmazonRelevant

### 54. What makes multiprocessing portable?

**Answer**

Workers have separate ordinary memory and require explicit communication. Use importable functions and an import-safe main guard. Start-method defaults vary by platform and version; do not inherit live connections blindly.

**Tags:** #Multiprocessing #CompanyUnverified #AmazonRelevant

### 55. What happens when an async function is called?

**Answer**

It creates a coroutine that must be awaited or scheduled. Await does not necessarily yield if work is already complete. Blocking synchronous work stalls the loop; use async clients or suitable offloading.

**Tags:** #Coroutines #CompanyUnverified #AmazonRelevant

### 56. How do TaskGroup and gather differ?

**Answer**

TaskGroup (3.11+) owns tasks and cancels siblings on ordinary child failure, reporting exception groups. gather has different propagation semantics. Neither bounds task creation. Choose fail-together versus independent outcomes.

**Tags:** #StructuredConcurrency #CompanyUnverified #AmazonRelevant

### 57. How do you bound async memory?

**Answer**

A semaphore bounds active work, not the number of waiting tasks. Use fixed workers and bounded queues; also bound connections and output retention. Propagate failures so producers do not hang.

**Tags:** #BoundedConcurrency #CompanyUnverified #AmazonRelevant

### 58. How do cancellation and timeouts work?

**Answer**

Clean up in finally and normally propagate cancellation. A timeout does not prove remote effects stopped. Reconcile uncertain writes and enforce a total deadline across retries.

**Tags:** #AsyncCancellation #CompanyUnverified #AmazonRelevant

### 59. How do you offload blocking work?

**Answer**

Use asyncio.to_thread for suitable blocking I/O or an appropriate process executor for CPU work. Bound backlog and verify thread safety. Cancelling an awaiter does not necessarily stop an active thread.

**Tags:** #AsyncOffloading #CompanyUnverified #AmazonRelevant

### 60. How does backpressure help?

**Answer**

Bounded queues prevent producers from indefinitely outrunning consumers. Define acknowledgement, termination, overload and failure policies. In-memory queues are not durable; replayable sources or durable brokers may be necessary.

**Tags:** #ProducerConsumer #CompanyUnverified #AmazonRelevant

## APIs, databases and customer data pipelines

### 61. What makes an HTTP client production-ready?

**Answer**

Reuse scoped clients, verify TLS, configure connect/read/write/pool limits, validate status and schemas, and close streamed responses. Per-read timeout is not a total deadline. Redact diagnostics.

**Tags:** #HTTPClients #CompanyUnverified #AmazonRelevant

### 62. How do you retry safely?

**Answer**

Retry only appropriate transient failures with bounded attempts, jitter, Retry-After and a total deadline. Do not repeat authorization or validation errors. For uncertain writes use supported idempotency keys or reconciliation.

**Tags:** #Retries #CompanyUnverified #AmazonRelevant

### 63. How do you consume paginated APIs reliably?

**Answer**

Follow the cursor contract, preserve filters, detect repeated cursors and understand snapshot consistency. Checkpoint after durable processing. Changing offset-based collections can skip or repeat records.

**Tags:** #Pagination #CompanyUnverified #AmazonRelevant

### 64. How do you make imports restartable?

**Answer**

Use stable identities, durable checkpoints and transactional effects where possible. Otherwise design replay-safe writes and reconciliation. Test crashes on both sides of commit; distinguish rejected and pending records.

**Tags:** #RestartableImports #CompanyUnverified #AmazonRelevant

### 65. When should you use pandas?

**Answer**

Use pandas for labeled tabular joins, grouping and vectorized operations when memory permits. Prefer streaming standard-library tools for simple or constrained jobs. Validate types, missing values and intermediate allocation costs.

**Tags:** #DataWrangling #CompanyUnverified #AmazonRelevant

### 66. How do you prevent incorrect joins?

**Answer**

Define normalized keys, tenant scope, cardinality and null policy. Validate uniqueness and reconcile unmatched counts and totals. pandas null-key matching differs from ordinary SQL; use merge validation.

**Tags:** #DataJoins #CompanyUnverified #AmazonRelevant

### 67. How do you write safe database code?

**Answer**

Parameterize values, allowlist dynamic identifiers, use transactions and database constraints. Manage connections and test rollback/conflicts. ORM usage does not guarantee safe queries or atomic read-modify-write behavior.

**Tags:** #DatabaseAccess #CompanyUnverified #AmazonRelevant

### 68. How do you preserve customer data meaning?

**Answer**

Separate parsing, normalization, schema and domain validation. Preserve leading zeros, units and provenance. Quarantine invalid records with actionable errors instead of silently substituting plausible defaults.

**Tags:** #DataValidation #CompanyUnverified #AmazonRelevant

### 69. How do you monitor a pipeline?

**Answer**

Track received, accepted, rejected, duplicate and committed counts, lag, duration and business totals. Use correlation IDs and safe logs. Alert on missing work and reconciliation failures, not just process errors.

**Tags:** #PipelineObservability #CompanyUnverified #AmazonRelevant

### 70. How do you manage temporary pipeline output?

**Answer**

Use scoped storage, permissions, disk limits and cleanup. Publish only validated output. Define resumable artifacts and lifecycle; temporary storage is not automatically durable or suitable for sensitive data.

**Tags:** #PipelineResources #CompanyUnverified #AmazonRelevant

## Testing, debugging and performance

### 71. What should integration tests cover?

**Answer**

Test transformations, permissions, invariants, real dependency contracts and critical workflows. Include duplicate input, partial failure and restart. Coverage is not proof of business correctness.

**Tags:** #TestingStrategy #CompanyUnverified #AmazonRelevant

### 72. How do fixtures and scopes affect isolation?

**Answer**

Fixtures provide reusable setup and teardown. Broad scopes can share contaminated state. Isolate records and clean partially acquired resources. Use real integration checks for critical contracts.

**Tags:** #PytestFixtures #CompanyUnverified #AmazonRelevant

### 73. Where should you patch a dependency?

**Answer**

Patch the name where the code under test looks it up, not necessarily its defining module. Use specifications or dependency injection. Mocks cannot establish that real provider contracts match assumptions.

**Tags:** #Mocking #CompanyUnverified #AmazonRelevant

### 74. Parameterized or property-based tests?

**Answer**

Parameterized tests cover explicit cases; property-based tests explore invariants. For batching, flattening must reconstruct input and every batch must respect the bound. Include explicit invalid-size tests.

**Tags:** #TestCases #CompanyUnverified #AmazonRelevant

### 75. How do you test async and time-dependent code?

**Answer**

Use events, controlled clocks and explicit completion instead of arbitrary sleeps. Test cancellation and cleanup; ensure no pending tasks leak. Avoid assertions requiring precise scheduler timing.

**Tags:** #AsyncTesting #CompanyUnverified #AmazonRelevant

### 76. How do you design useful logs?

**Answer**

Use named loggers, structured event context, correlation IDs and appropriate levels. Applications own handlers. Redact secrets, bound volume and preserve useful exceptions without repeatedly logging the same failure.

**Tags:** #Logging #CompanyUnverified #AmazonRelevant

### 77. How do you find bottlenecks?

**Answer**

Reproduce representative workload, separate CPU, network, database and allocation costs, then profile. Change one factor and compare correctness, latency and memory. Eliminate unnecessary round trips before tuning loops.

**Tags:** #Profiling #CompanyUnverified #AmazonRelevant

### 78. How do timeit, cProfile and tracemalloc differ?

**Answer**

timeit measures small repeated fragments; cProfile attributes call activity and time; tracemalloc tracks Python allocations. Combine with process metrics for native memory and end-to-end behavior.

**Tags:** #DiagnosticTools #CompanyUnverified #AmazonRelevant

### 79. When does vectorization help?

**Answer**

Native array operations can reduce Python iteration overhead and sometimes release the GIL. Account for conversions and intermediates. Verify precision, nulls, ordering and realistic workload performance.

**Tags:** #Vectorization #CompanyUnverified #AmazonRelevant

### 80. How do you investigate growing memory?

**Answer**

Compare allocation snapshots, object retention, tasks and process RSS across repeated workloads. Bound caches and close resources. Garbage collection cannot remove reachable objects; investigate native allocations when needed.

**Tags:** #MemoryDebugging #CompanyUnverified #AmazonRelevant

## Packaging, configuration, security and delivery

### 81. How do modules and packages affect structure?

**Answer**

Modules provide namespaces; packages organize imports, including namespace packages. Avoid network calls at import time and circular dependencies. Test installed artifacts and avoid shadowing dependency names.

**Tags:** #Imports #CompanyUnverified #AmazonRelevant

### 82. Why isolate Python environments?

**Answer**

venv isolates project installations; use the intended interpreter and python -m pip. It does not lock dependencies, reproduce OS libraries or sandbox security. Verify a clean target-platform install.

**Tags:** #VirtualEnvironments #DellTechnologies #CandidateReportedAdapted

### 83. What belongs in pyproject.toml?

**Answer**

Declare build requirements, metadata, supported Python versions, dependencies, entry points and tool settings as appropriate. Distinguish package compatibility ranges from application lockfiles. Test clean builds and installs.

**Tags:** #ProjectMetadata #CompanyUnverified #AmazonRelevant

### 84. How do you reproduce installations?

**Answer**

Resolve transitive dependencies with a chosen lock workflow, approved sources and integrity checks. Validate target interpreter/platform and native libraries. Direct pins alone are insufficient; separate library ranges from deployment locks.

**Tags:** #DependencyManagement #CompanyUnverified #AmazonRelevant

### 85. How do wheels and source distributions differ?

**Answer**

Wheels are built artifacts; source distributions may need compilers and build dependencies. Verify interpreter, ABI and platform compatibility. Offline delivery needs approved compatible artifacts and runtime smoke tests.

**Tags:** #DistributionFormats #CompanyUnverified #AmazonRelevant

### 86. What makes a CLI usable?

**Answer**

Provide help, validated arguments, meaningful exit codes, machine-readable stdout and diagnostics on stderr. Define configuration precedence, dry-run semantics and noninteractive behavior. Test interrupted and failed runs.

**Tags:** #CLI #CompanyUnverified #AmazonRelevant

### 87. How do you handle configuration and secrets?

**Answer**

Validate settings at startup, use approved secret stores, least privilege and rotation. Environment values are strings: bool('false') is true. Parse explicit tokens; never log complete secret-bearing configuration.

**Tags:** #ConfigurationSecurity #CompanyUnverified #AmazonRelevant

### 88. How do you invoke subprocesses safely?

**Answer**

Use an argument sequence without a shell where possible, allowlist executable and options, set timeouts and check exit status. Bound captured output and protect credentials. Avoid assuming shell=False prevents every argument-injection risk.

**Tags:** #Subprocesses #CompanyUnverified #AmazonRelevant

### 89. How do you deliver into restricted environments?

**Answer**

Confirm OS, architecture, runtime, certificates, proxies, native libraries and approved artifact sources. Test offline installation early. Do not disable TLS or bypass policy; revise scope if dependencies cannot be reached.

**Tags:** #RestrictedDeployment #CompanyUnverified #AmazonRelevant

### 90. How do you make a service maintainable?

**Answer**

Define configuration, resource limits, readiness, graceful shutdown, telemetry, rollback and support ownership. Another engineer should install, operate and recover it. Separate pilot assumptions from production guarantees.

**Tags:** #ProductionOwnership #CompanyUnverified #AmazonRelevant

## Practical coding and FDE scenarios

Examples are independent Python 3.11+ snippets, not complete production applications.

### 91. Implement stable deduplication by business key.

**Answer**

First occurrence wins. Expected O(n) time and O(u) memory for distinct keys. Test repeated keys, empty input and unhashable keys. Durable replay requires external state.

```python
def unique_by(records, key):
    seen = set()
    for record in records:
        identity = key(record)
        if identity not in seen:
            seen.add(identity)
            yield record
```

**Tags:** #DeduplicationExercise #CompanyUnverified #AmazonRelevant

### 92. Batch a single-pass iterable.

**Answer**

O(n) time, O(size) batching memory. Validation occurs when iteration starts. Test empty input, invalid size and incomplete final batches.

```python
from itertools import islice

def batches(items, size):
    if size <= 0:
        raise ValueError('size must be positive')
    iterator = iter(items)
    while batch := tuple(islice(iterator, size)):
        yield batch
```

**Tags:** #BatchingExercise #CompanyUnverified #AmazonRelevant

### 93. Read JSON Lines with safe error context.

**Answer**

The caller owns the stream. This example skips blank lines and fails fast on malformed records. Add record-size limits and schema validation in production.

```python
import json

def json_objects(lines):
    for number, line in enumerate(lines, 1):
        if not line.strip():
            continue
        try:
            value = json.loads(line)
        except json.JSONDecodeError:
            raise ValueError(f'invalid JSON on line {number}') from None
        if not isinstance(value, dict):
            raise ValueError(f'expected object on line {number}')
        yield value
```

**Tags:** #JSONLinesExercise #CompanyUnverified #AmazonRelevant

### 94. Count frequent error codes.

**Answer**

Counting is expected O(n) with O(u) distinct-key state; top-k selection adds cost. Define missing-code and tie policies. Test zero limit and duplicates.

```python
from collections import Counter

def frequent_codes(records, limit):
    if limit < 0:
        raise ValueError('limit must be nonnegative')
    return Counter(r['code'] for r in records).most_common(limit)
```

**Tags:** #AggregationExercise #CompanyUnverified #AmazonRelevant

### 95. Parse a configuration port.

**Answer**

Missing input defaults to 8080; malformed or out-of-range input fails. Python int accepts whitespace and some non-ASCII digits; use a stricter grammar if required.

```python
def parse_port(raw: str | None) -> int:
    if raw is None:
        return 8080
    try:
        port = int(raw)
    except ValueError:
        raise ValueError('port must be an integer') from None
    if not 1 <= port <= 65535:
        raise ValueError('port out of range')
    return port
```

**Tags:** #ConfigurationExercise #CompanyUnverified #AmazonRelevant

### 96. Implement a resource context manager.

**Answer**

Use built-in open directly for ordinary files; this illustrates a custom lifecycle. Test cleanup on both success and failure.

```python
from contextlib import contextmanager

@contextmanager
def managed_text(path):
    stream = open(path, encoding='utf-8')
    try:
        yield stream
    finally:
        stream.close()
```

**Tags:** #ResourceExercise #CompanyUnverified #AmazonRelevant

### 97. Implement a timing decorator that preserves ordinary failures.

**Answer**

Measure elapsed time using a monotonic clock. The diagnostic callback is best effort; ordinary callback exceptions must not mask the business result. This is a synchronous wrapper, not an async or generator timer.

```python
from functools import wraps
from time import perf_counter

def timed(record):
    def decorate(fn):
        @wraps(fn)
        def wrapped(*args, **kwargs):
            start = perf_counter()
            try:
                return fn(*args, **kwargs)
            finally:
                try:
                    record(fn.__name__, perf_counter() - start)
                except Exception:
                    pass  # Explicit best-effort telemetry policy.
        return wrapped
    return decorate
```

**Tags:** #DecoratorExercise #CompanyUnverified #AmazonRelevant

### 98. Join orders to customers without silently overwriting duplicate keys.

**Answer**

Expected O(customers + orders) time and O(customers) index memory. This left join preserves unmatched orders. Production keys must include tenant scope where relevant.

```python
def join_orders(orders, customers):
    index = {}
    for customer in customers:
        identity = customer['id']
        if identity in index:
            raise ValueError('duplicate customer identifier')
        index[identity] = customer
    for order in orders:
        yield order, index.get(order['customer_id'])
```

**Tags:** #JoinExercise #CompanyUnverified #AmazonRelevant

### 99. Implement bounded asynchronous workers.

**Answer**

Fixed workers and a bounded queue limit active and pending work. Results remain O(n); sorting costs O(n log n). The source must not block the loop. An operation must not independently cancel its worker; ordinary failures propagate through TaskGroup. Add deadlines and durable effect handling for production.

```python
import asyncio

async def bounded_map(items, operation, *, workers=4, buffer=8):
    if workers <= 0 or buffer <= 0:
        raise ValueError('workers and buffer must be positive')
    queue = asyncio.Queue(maxsize=buffer)
    stop = object()
    results = []

    async def produce():
        for index, item in enumerate(items):
            await queue.put((index, item))
        for _ in range(workers):
            await queue.put(stop)

    async def consume():
        while True:
            entry = await queue.get()
            try:
                if entry is stop:
                    return
                index, item = entry
                results.append((index, await operation(item)))
            finally:
                queue.task_done()

    async with asyncio.TaskGroup() as group:
        for _ in range(workers):
            group.create_task(consume())
        group.create_task(produce())
    results.sort(key=lambda pair: pair[0])
    return [value for _, value in results]
```

**Tags:** #AsyncWorkerExercise #CompanyUnverified #AmazonRelevant

### 100. Deliver a Python integration pilot in one week.

**Answer**

Agree on one workflow, measurable acceptance criteria, access and deployment constraints. Validate the riskiest dependency first. Build a thin end-to-end slice, then add validation, replay safety, telemetry and customer feedback. Reserve time for target-environment installation, recovery and handoff. Report measured outcomes and remaining production gaps, not just completed code.

**Tags:** #FDEPilot #CompanyUnverified #AmazonRelevant

## Advanced FDE extension topics

| Topic | What to demonstrate |
| --- | --- |
| FastAPI | Request/response models, dependency injection, lifespan-managed clients, authorization, error mapping and OpenAPI contracts. Async endpoints must not block the loop. |
| Pydantic | Runtime validation, strict/coercive parsing choices, schema versioning and safe validation diagnostics. |
| SQLAlchemy | Scoped sessions, transaction ownership, connection pooling, migrations and avoiding N+1 queries. |
| AI/RAG | Versioned ingestion, chunk provenance, retrieval evaluation, access-filtered search, token budgets and safe failure behavior. |
| MCP and agents | Typed tool contracts, least privilege, approval for consequential actions, bounded execution and auditable tool results. Treat tool output as untrusted data. |
| Observability | OpenTelemetry traces, latency percentiles, error rates, queue lag and business reconciliation. Avoid sensitive or high-cardinality labels. |
| Supply chain | Approved indexes, dependency scanning, SBOM, artifact integrity and target-platform testing. |
| Multi-tenancy | Tenant-scoped identities, caches, queries, credentials and tests for cross-tenant access. |

## Reference architecture: customer ingestion service

```mermaid
flowchart LR
    A[Customer API or file] --> B[Authenticated connector]
    B --> C[Schema and domain validation]
    C --> D[Bounded processing workers]
    C --> E[Restricted quarantine]
    D --> F[Transactional destination]
    F --> G[Durable checkpoint]
    D --> H[Metrics and traces]
    G --> I[Reconciliation report]
```

Commit effects and checkpoints atomically where possible; otherwise use replay-safe writes and reconciliation. The diagram represents logical responsibilities, not mandatory separate services.

### Suggested project structure

```text
customer-integration/
  pyproject.toml
  README.md
  src/customer_integration/
    config.py
    models.py
    connectors.py
    validation.py
    pipeline.py
    repository.py
    cli.py
  tests/
    unit/
    integration/
  docs/
    runbook.md
    data-contract.md
```

### Verification examples

```python
# Run after defining the corresponding independent examples.
assert list(unique_by([1, 2, 1], lambda x: x)) == [1, 2]
assert list(batches(range(5), 2)) == [(0, 1), (2, 3), (4,)]
assert parse_port(None) == 8080
assert parse_port('65535') == 65535
```

## Production readiness checklist

- [ ] Confirm Python version, build, platform and approved dependencies.
- [ ] Document schemas, identity, null semantics and join cardinality.
- [ ] Bound memory, record sizes, concurrency, queues, connections and retry budgets.
- [ ] Test timeout, duplicate delivery, cancellation, partial commit and restart.
- [ ] Verify tenant isolation, secret rotation, TLS and redacted diagnostics.
- [ ] Build and install a reproducible artifact in the target environment.
- [ ] Establish baseline, acceptance target, reconciliation and operational owner.
- [ ] Document rollback, recovery, support and known limitations.

## Technical references

- [Python language reference](https://docs.python.org/3/reference/)
- [Python standard library](https://docs.python.org/3/library/)
- [Typing](https://docs.python.org/3/library/typing.html)
- [Asyncio tasks](https://docs.python.org/3.11/library/asyncio-task.html)
- [Free-threaded CPython](https://docs.python.org/3.14/howto/free-threading-python.html)
- [Multiprocessing](https://docs.python.org/3.14/library/multiprocessing.html)
- [Python Packaging User Guide](https://packaging.python.org/)
- [pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)
- [HTTPX timeouts](https://www.python-httpx.org/advanced/timeouts/)
- [pandas merging](https://pandas.pydata.org/docs/user_guide/merging.html)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Pydantic](https://docs.pydantic.dev/)

### Interview provenance supplied in the original draft

| Questions | Reported source |
| --- | --- |
| 5, 24, 37, 82 | [Dell candidate report](https://www.glassdoor.com/Interview/What-is-Python-and-why-is-it-popular-in-data-processing-and-analysis-Explain-the-differences-between-Python-2-and-Python-QTN_6681000.htm) |
| 27, 28 | [First-person Reddit and NVIDIA interview account](https://jonolson.substack.com/p/yield-the-most-asked-interview-question) |
| 51 | [AlphaGrep candidate report](https://www.glassdoor.sg/Interview/They-asked-me-about-the-Global-Interpreter-Lock-GIL-in-Python-QTN_8641427.htm) |
| Other 93 | Unverified origin; [Amazon broad interview preparation topics](https://www.amazon.jobs/content/en/how-we-hire/interview-prep/software-development-topics) provide thematic relevance only. |

## Continue studying

[Full-stack engineering](../04-full-stack-engineering/README.md) · [Backend APIs](../08-backend-apis/README.md) · [Databases](../09-databases/README.md) · [Customer deployment](../17-customer-deployment/README.md) · [Production troubleshooting](../18-production-troubleshooting/README.md)

Relative links assume the repository layout supplied in the original draft.
