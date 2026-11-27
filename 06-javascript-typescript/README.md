# JavaScript and TypeScript

Language questions for frontend and Node services: types, async behavior, modules, and the runtime differences that show up when code moves from a demo into a customer deployment.

This curated set of 100 questions covers JavaScript, TypeScript, and practical Forward Deployed Engineer scenarios. “Top 100” means broad preparation coverage, not a measured frequency ranking. JavaScript examples use modern ECMAScript; TypeScript examples assume TypeScript 5.x-compatible syntax and strict checking. Confirm the compiler, browser, Node.js version, and module configuration in the actual customer environment. Example workloads and outcomes are hypothetical.

## Company hashtags and attribution

Each question includes a topic and company-status hashtags. **A relevance tag does not establish that a company asked the question.** Unknown origins remain explicitly unverified.

| Hashtags | Meaning |
| --- | --- |
| `#CompanyUnverified #AmazonRelevant` | Original practice question with unverified company origin. Relevance is an editorial inference from Amazon's broad [software-development topics](https://www.amazon.jobs/content/en/how-we-hire/interview-prep/software-development-topics) and [front-end preparation guide](https://www.amazon.jobs/content/en/how-we-hire/university/front-end-engineer), not attribution of this prompt. |
| `#Genpact #CandidateReportedAdapted` | Questions 2, 8, 11, and 93 adapt language topics or a coding prompt in a [Genpact Angular Developer candidate report][genpact-report]. The original closure and hoisting topic is expanded into separate study questions here. |
| `#Goodlord #CandidateReportedAdapted` | Question 61 adapts the generics topic in a [Goodlord Frontend Engineer candidate report][goodlord-report]. |
| `#Alteryx #CandidateReportedAdapted` | Question 91 adapts the debounce exercise in an [Alteryx Software Engineering Manager candidate report][alteryx-report]. |
| `#AntGroup #CandidateReportedAdapted` | Question 92 adapts the throttle exercise and comparison in an [Ant Group Front End Engineer candidate report][ant-report]. |
| `#Ayvo #CandidateReportedAdapted` | Question 94 adapts the generic stack/queue exercise in an [Ayvo Fullstack Engineer candidate report][ayvo-report]. |

Sources reviewed November 18, 2026. There are 92 questions with unverified company origins and eight reported topic or prompt adaptations drawn from five reports. Candidate reports are not independent verification, official company answers, or proof of use in FDE interviews. No individual interviewer identities are established. Added examples, follow-ups, and implementation choices are original preparation material; technical references support concepts rather than company attribution.

## Quick cheatsheet

| Area | Remember |
| --- | --- |
| Bindings | `let` and `const` are block-scoped; `const` prevents rebinding, not object mutation. |
| Equality | `===` avoids coercive equality. Objects compare by identity; `Object.is` and collection-key equality have different numeric edge cases. |
| Missing values | `??` defaults only for nullish values; `||` also replaces valid falsy values. Optional chaining does not validate a schema. |
| Closures | Functions retain lexical bindings. Delayed execution can observe changed bindings or retain unwanted resources. |
| `this` | Ordinary functions depend on invocation; arrows capture surrounding `this`. |
| Objects | Assignment shares object references. Spread copies only the outer structure. |
| Collections | Use `Map` for explicit key-value semantics and `Set` for identity/value deduplication under their equality rules. |
| Async | Async functions return promises; `await` does not make synchronous computation nonblocking. |
| Event loop | Promise reactions use microtasks. Timers schedule eligible callbacks, not exact execution times. Browser and Node scheduling are not identical. |
| Promise groups | `all`: all required; `allSettled`: inspect all outcomes; `race`: first settlement; `any`: first fulfillment. None inherently limits concurrency. |
| Cancellation | Use supported abort signals and cleanup. Stopping a wait does not prove a remote side effect never occurred. |
| Types | TypeScript checks development-time contracts; validate untrusted runtime data. |
| Special types | Prefer `unknown` at unvalidated boundaries; `any` bypasses protection; `never` describes an impossible value. |
| Unions | Use discriminants and exhaustive handling to model alternatives and state transitions. |
| Generics | Preserve relationships between inputs and outputs; constrain only the capabilities required. |
| Assertions | `as` and `!` change checking assumptions, not runtime values or validation. |
| Readonly | Static readonly restrictions and shallow runtime freezing are different mechanisms; neither automatically creates deep immutability. |
| Compiler settings | Review `strict`, `noUncheckedIndexedAccess`, and `exactOptionalPropertyTypes` deliberately; `strict` does not include every additional check. |
| Modules | Match type resolution, emitted modules, package metadata, and runtime resolution. TypeScript path aliases are not automatically runtime rewrites. |
| Production | Bound work, enforce permissions server-side, protect secrets, measure real tasks, and define deployment and recovery ownership. |

**Complexity reminders:** a nested scan can be O(n × m); building a lookup index can reduce repeated scans at an extra memory cost. Hash-based collections commonly offer efficient average lookup, but ECMAScript does not promise a specific hash-table implementation or universal O(1) operation. State assumptions and count retained tasks, buffers, and output as well as input.

**Answer pattern:** explain the rule → show an example → identify a tradeoff or failure → describe verification. For output questions, name the runtime and execution context before predicting scheduling behavior.

## Study map

| Questions | Focus |
| --- | --- |
| 1–10 | Values, bindings, scope, and coercion |
| 11–20 | Functions, objects, and prototypes |
| 21–30 | Collections, iteration, and modules |
| 31–40 | Promises, scheduling, and cancellation |
| 41–50 | Browser and Node.js runtime behavior |
| 51–60 | TypeScript fundamentals and narrowing |
| 61–70 | Generics and type transformations |
| 71–80 | Contracts, compiler settings, and tooling |
| 81–90 | Testing, security, performance, and delivery |
| 91–100 | Practical coding and FDE scenarios |

## Questions and detailed answers

### Values, bindings, scope, and coercion (1–10)

#### 1. What is the difference between JavaScript and TypeScript?

Tags: #LanguageFoundations #CompanyUnverified #AmazonRelevant

JavaScript defines runtime behavior, while TypeScript adds static analysis and type-oriented syntax to help describe and check programs. Most type information is erased before execution. Some TypeScript constructs can require transformation or create runtime output, so “all TypeScript is simply removed” is too broad.

I use TypeScript to improve interfaces, refactoring, and feedback, while still validating external inputs and testing behavior. A successful type check does not prove permissions, business rules, or API responses are correct. I confirm the actual compiler and runtime pipeline rather than assuming every environment accepts the same source syntax directly.

#### 2. How do var, let, and const differ?

Tags: #VariableBindings #Genpact #CandidateReportedAdapted

**Attribution:** Adapted from the binding-declaration topic in the [Genpact Angular Developer candidate report][genpact-report]. Examples and follow-ups are added here.

`var` is function- or script-scoped in its applicable context, while `let` and `const` use lexical block scope. `let` allows rebinding; `const` requires initialization and prevents rebinding. Neither makes the contents of an assigned object inherently immutable. Declaration initialization and early-access behavior also differ.

For ordinary new code, I use `const` when the binding should remain the same and `let` when reassignment is intentional. I examine loop closures and module context before predicting output. Replacing every declaration mechanically can change behavior, so a migration needs tests around the affected scope and lifetime.

#### 3. What are JavaScript's primitive values and object values?

Tags: #ValueTypes #CompanyUnverified #AmazonRelevant

Primitive categories include undefined, null, booleans, strings, numbers, bigints, and symbols. Objects include arrays, functions, and many built-in structured values. Assignment copies a value; when that value identifies an object, multiple bindings can refer to the same object and observe its mutations.

I avoid saying that primitive variables are “passed by value” while objects use variable-level pass-by-reference. Reassigning an object parameter does not reassign the caller's binding. This distinction matters for customer records, shared configuration, and callbacks that retain references to objects later modified elsewhere.

#### 4. How do strict equality, Object.is, and collection-key equality differ?

Tags: #Equality #CompanyUnverified #AmazonRelevant

Strict equality compares without the coercive conversion rules of loose equality, and objects compare by identity. `Object.is` differs from strict equality for NaN and signed zero: it recognizes NaN as the same value and distinguishes positive and negative zero. Map and Set use SameValueZero-style equality, treating NaN keys as equal and the two zeros as equivalent.

I choose according to the contract instead of assuming one operation is universal deep comparison. Two separate record objects with identical fields are distinct keys. For deduplication, I often need an explicit domain identifier rather than applying a Set to freshly constructed objects.

#### 5. When should you use nullish coalescing instead of logical OR?

Tags: #DefaultValues #CompanyUnverified #AmazonRelevant

`value ?? fallback` uses the fallback only when the value is null or undefined. `value || fallback` also uses it for other falsy values, including zero, false, and an empty string. The correct choice depends on which inputs represent absence in the domain.

For a configuration flag or numeric threshold, zero or false may be valid and should not disappear through a broad fallback. I distinguish missing, explicit null, and empty input when processing partial updates. Optional chaining helps access nullable paths but does not decide whether the resulting value is valid business data.

#### 6. Why is implicit coercion a source of bugs?

Tags: #Coercion #CompanyUnverified #AmazonRelevant

Operators and contexts can convert values according to language rules, which may differ from the business interpretation. For example, string concatenation and numeric addition can share an operator, while a nonempty string containing the word false remains truthy. I parse external values explicitly and validate the result.

I also check finite ranges, empty text, and invalid numeric conversions rather than trusting a conversion alone. A form or environment variable supplies text even when the intended value is numeric. Clear boundary parsing is more maintainable than relying on readers to mentally evaluate a chain of coercive expressions.

#### 7. How do lexical scope and the temporal dead zone work?

Tags: #LexicalScope #CompanyUnverified #AmazonRelevant

Lexical scope determines which bindings code can access from its source nesting. A lexical binding exists within its scope before initialization but cannot be accessed during its temporal dead zone. An inner declaration can therefore shadow an outer value even before the inner initialization line executes.

I trace the binding, not merely the variable name, when explaining an early-access error. Functions called during initialization can also trigger such access indirectly. This matters in module cycles and initialization code, where moving a line can expose a previously hidden dependency on execution order.

#### 8. What does hoisting describe, and what does it not mean?

Tags: #Hoisting #Genpact #CandidateReportedAdapted

**Attribution:** Adapted from the hoisting topic in the [Genpact candidate report][genpact-report]. It shares an original reported topic with question 11; these are separate study expansions.

Hoisting is an explanatory term for observable declaration behavior before ordinary statement execution reaches a declaration. It does not mean the engine literally moves source text. Function declarations, var bindings, lexical declarations, and imports have different initialization and access rules.

For example, a var read can produce undefined before its assignment, while a lexical binding accessed too early throws. A function expression assigned to a variable is not equivalent to an initialized function declaration. I identify the declaration form and surrounding strict, module, or block context before explaining a result instead of applying one vague rule to every declaration.

#### 9. What is the difference between undefined, a missing property, and null?

Tags: #MissingData #CompanyUnverified #AmazonRelevant

A property can be absent, present with undefined, or present with null. Ordinary property access can return undefined for both absence and an explicitly undefined value, so I use an appropriate own-property check when the distinction matters. Null is often an application-chosen explicit empty value, not an automatic validation policy.

For an update API, absence might mean leave unchanged while null means clear the field. Serialization can alter distinctions too, especially between object properties and array elements. I define the wire contract and parse it explicitly rather than assuming every in-memory state survives JSON unchanged.

#### 10. What numeric limitations should you discuss in JavaScript?

Tags: #Numbers #CompanyUnverified #AmazonRelevant

Number uses binary floating-point representation, so many decimal fractions are approximate and integers beyond the safe range cannot all be represented exactly. BigInt supports integer arithmetic beyond that range but is not a drop-in replacement for every Number operation or serialization path.

I choose a numeric model based on units, required precision, rounding, and interoperability. For money, integer minor units or a suitable decimal approach may fit the agreed rules. I validate NaN, infinities, and ranges at boundaries and avoid assuming that formatting a rounded string fixes earlier computational errors.

### Functions, objects, and prototypes (11–20)

#### 11. What is a closure, and how does it affect delayed callbacks?

Tags: #Closures #Genpact #CandidateReportedAdapted

**Attribution:** Adapted from the closure topic in the [Genpact candidate report][genpact-report]. The delayed-callback explanation is an added follow-up.

A closure combines a function with access to its lexical environment. It retains access to bindings rather than automatically freezing every value at creation. This enables factories, encapsulated state, and callbacks, but can also produce unexpected results when shared bindings change before the callback runs.

For example, var-based loop callbacks can observe the final shared loop value, while lexical loop declarations can provide per-iteration bindings. Closures can also retain large objects or subscriptions longer than intended. I explain the captured binding and its lifecycle instead of claiming that closures are only nested functions or only arrow functions.

#### 12. How do ordinary functions and arrow functions differ?

Tags: #FunctionForms #CompanyUnverified #AmazonRelevant

Arrow functions capture surrounding `this` and do not create their own arguments binding. They are not constructors. Ordinary functions have invocation-dependent `this` behavior and can support constructor use when the function form permits it. Choosing an arrow changes semantics, not just syntax length.

For object methods that need the receiving object, an ordinary method may fit better. For a callback that should retain its enclosing receiver, an arrow can help. I test extracted methods and event handlers because passing a function reference can lose the original receiver even if a direct method call worked.

#### 13. How do call, apply, and bind affect this?

Tags: #ThisBinding #CompanyUnverified #AmazonRelevant

`call` invokes an ordinary callable with an explicit receiver and separate arguments, while `apply` accepts an argument collection. `bind` creates a callable with a bound receiver and optionally initial arguments. Arrow functions do not acquire a new receiver through these methods because their this binding is lexical.

I inspect whether the API expects a callback or an immediate result before choosing one. Bound callbacks also have a distinct identity, which matters when removing listeners. I retain the same function reference for registration and cleanup instead of creating a new bound function at each point.

#### 14. What is prototypal inheritance?

Tags: #Prototypes #CompanyUnverified #AmazonRelevant

Property lookup can follow an object's prototype chain when the property is not found directly on that object. Class syntax builds on this model while adding specific semantics, including strict method execution and private-field mechanisms. Instance properties and prototype methods have different ownership and sharing behavior.

I distinguish an own property from an inherited one when iterating or validating data. I avoid modifying built-in prototypes in customer code because it can affect unrelated components. Understanding the chain also helps explain method extraction, shared methods, and why an object with a particular shape is not necessarily an instance of a particular class.

#### 15. How do shallow copies, deep clones, and immutable updates differ?

Tags: #Copying #CompanyUnverified #AmazonRelevant

Spread and common assignment helpers copy selected outer properties, retaining references to nested objects. An immutable update creates the changed path deliberately while preserving appropriate shared structure. Deep cloning recursively copies supported data according to the chosen mechanism and may have significant cost or unsupported values.

I do not use JSON round-tripping as a universal clone because it changes or rejects important values and cannot preserve arbitrary object behavior. A structured-clone mechanism has its own supported-type and transfer rules. I choose based on ownership and data semantics rather than assuming every object should be duplicated completely.

#### 16. What do property descriptors and Object.freeze control?

Tags: #PropertyDescriptors #CompanyUnverified #AmazonRelevant

Descriptors specify behaviors such as writability, enumerability, configurability, or getter/setter access. `Object.freeze` restricts the object's own property configuration and data-property writes, but does not recursively freeze nested objects or every internal state of every built-in type. Strictness can affect how prohibited writes are reported.

I distinguish preventing extension, sealing, freezing, and TypeScript readonly checking. For customer configuration, freezing an outer object alone does not protect a nested array from mutation. If deep immutability is required, I need an explicit data model and enforcement strategy rather than relying on one shallow call.

#### 17. How do destructuring, rest, and spread differ?

Tags: #Destructuring #CompanyUnverified #AmazonRelevant

Destructuring extracts values through a pattern, rest collects remaining values or properties, and spread expands supported inputs into a new context. Their details depend on arrays, iterables, objects, and call expressions. Default destructuring values apply to undefined, not to every falsy value or explicit null.

I use these features to clarify data flow, not hide assumptions about untrusted input. Object spread is shallow and can overwrite earlier properties, which matters when combining customer input with trusted fields. Server-side field allowlisting is still necessary; a concise merge is not an authorization policy.

#### 18. How do getters, setters, and Proxy change ordinary-looking operations?

Tags: #Metaprogramming #CompanyUnverified #AmazonRelevant

Getters and setters can execute code during property access or assignment. A Proxy can intercept supported operations through traps, subject to language invariants. These mechanisms are useful for specific abstractions but can make apparently simple reads perform expensive work or fail unexpectedly.

I document meaningful side effects and avoid hiding remote calls behind innocuous property access unless the API makes that contract clear. Copying or inspecting an object can interact with accessors, so I do not assume such operations are always passive. Clear explicit methods are often easier to debug across customer integration boundaries.

#### 19. How do default parameters and rest parameters behave?

Tags: #FunctionParameters #CompanyUnverified #AmazonRelevant

Default parameter expressions are evaluated when a call needs that default, unlike Python's function-definition-time default behavior. Passing undefined triggers the default; passing null does not. Rest parameters collect additional arguments into an actual array and can make a variadic contract clearer than the arguments object.

I avoid confusing a default with input validation. A provided malformed value bypasses the fallback and still needs checking. I also consider dependencies between parameter initializers and use a simpler body-level parsing step when configuration rules become complex or need actionable errors.

#### 20. How should JavaScript error handling preserve useful context?

Tags: #ErrorHandling #CompanyUnverified #AmazonRelevant

I catch failures where I can recover, translate them into a stable contract, or add meaningful context. A rejection or thrown value is not guaranteed to be an Error object, so boundary handling should account for unknown values. I preserve an appropriate cause when wrapping and keep sensitive payloads out of messages.

Cleanup belongs in finally or a suitable resource-lifecycle mechanism, but returning or throwing there can replace the original outcome. I avoid broad catch blocks that convert processing failure into an empty success result. Callers need to distinguish invalid input, denied access, unavailable dependencies, and unexpected internal defects.

### Collections, iteration, and modules (21–30)

#### 21. When should you choose Map instead of an object?

Tags: #Map #CompanyUnverified #AmazonRelevant

Map provides explicit key-value operations, supports object keys without string coercion, and exposes size and insertion-order iteration. Plain objects fit structured records and property-oriented APIs. I choose based on the contract rather than assuming one container is always faster.

For arbitrary external keys, I consider prototype-related hazards and whether an object with no prototype is appropriate. Map keys still compare objects by identity, so equivalent newly parsed records will not match automatically. Serialization and shared-state behavior also differ, and an integration may need an explicit conversion to a wire schema rather than exposing the container directly.

#### 22. What do Set and WeakMap provide?

Tags: #SetAndWeakMap #CompanyUnverified #AmazonRelevant

Set models distinct values under its equality semantics, while WeakMap associates values with permitted weak keys without requiring those keys to remain reachable solely through the mapping. Weak collections have deliberate observability restrictions, such as lacking ordinary enumeration, because garbage-collection timing is not an application contract.

I use a Set for explicit deduplication and a WeakMap for suitable object-associated metadata. Neither automatically deduplicates records by business identity. I avoid building logic that depends on exactly when an entry is collected; resource cleanup such as closing a socket should be explicit rather than delegated to uncertain garbage-collection timing.

#### 23. How do map, filter, reduce, and forEach differ?

Tags: #ArrayMethods #CompanyUnverified #AmazonRelevant

`map` produces transformed elements, `filter` selects elements, `reduce` accumulates a result, and `forEach` iterates for side effects without returning the mapped result. I choose the operation that makes intent clear and use a straightforward loop when branching or error handling becomes difficult to read.

I do not assume these methods await async callbacks. An async callback in map creates an array of promises, while async forEach does not provide a completion promise for the whole loop. I also remember sparse-array behavior and avoid repeatedly copying an ever-growing accumulator when that introduces unnecessary quadratic work.

#### 24. What is the difference between for...in and for...of?

Tags: #Iteration #CompanyUnverified #AmazonRelevant

`for...in` iterates enumerable string property keys, including inherited keys unless filtered. `for...of` consumes an iterable's values through its iteration protocol. Arrays, Maps, and many other objects support value iteration, while an arbitrary plain object is not automatically iterable.

For records, I often use explicit own-entry operations to make ownership clear. For arrays, I do not treat for-in as a safe substitute for ordinary element iteration. In a customer-data parser, inherited properties or extra named array properties can produce surprising results if the wrong iteration mechanism is chosen.

#### 25. How do iterators and generators support streaming processing?

Tags: #Generators #CompanyUnverified #AmazonRelevant

An iterator produces successive iteration results, and a generator function creates a resumable iterator through yield. This can defer work and avoid materializing unused results. It does not make the entire downstream pipeline bounded if later stages retain all items or sort the full collection.

I define single-pass behavior, early termination, and resource cleanup. Async iteration adds awaiting but still needs backpressure and failure semantics. For a customer import, a generator that yields records can simplify composition, yet record-size limits, database buffers, and accumulated deduplication state still determine actual memory use.

#### 26. How do you sort reliably without accidentally changing caller-owned input?

Tags: #Sorting #CompanyUnverified #AmazonRelevant

Array sort mutates the array, and its default ordering is not a general numeric comparison. I supply an appropriate comparator and choose a copying approach when callers expect input preservation. Newer copying methods require runtime support or an agreed transformation strategy.

I define missing-value placement, locale-sensitive rules, and tie-breaking where needed. A stable sort preserves equal-key order, but that does not make uncertain input order a meaningful domain policy. I verify representative identifiers and numbers rather than accepting a result that only looks correct for a few single-digit examples.

#### 27. What information can JSON serialization lose or change?

Tags: #JSON #CompanyUnverified #AmazonRelevant

JSON supports a narrower data model than arbitrary JavaScript objects. Functions, undefined values, non-finite numbers, dates, custom behavior, cycles, and BigInt have different handling or require an explicit policy. I define a wire schema instead of assuming JSON round-tripping preserves every in-memory value.

After parsing, I still validate the expected application shape and constraints. JSON data is not an authenticated or authorized object merely because parsing succeeded. I test missing fields, explicit null, large numeric identifiers, and version changes so an integration does not silently alter the meaning of customer records.

#### 28. How do ES modules and CommonJS differ?

Tags: #ModuleSystems #CompanyUnverified #AmazonRelevant

ES modules use import/export with module-linking semantics and live bindings, while CommonJS uses its own loading and exports model. Runtime and tooling determine interoperability, file interpretation, and which forms are supported. I inspect package metadata, extensions, and emitted code rather than treating module syntax as cosmetic.

For a Node service, code that resolves in a bundler may still fail when executed directly. I avoid relying on an interop assumption that only works in one development tool. Cycles, asynchronous module evaluation, and default-export behavior need explicit testing when moving between module systems.

#### 29. Why are circular imports and module side effects risky?

Tags: #ModuleInitialization #CompanyUnverified #AmazonRelevant

A cycle can expose partially initialized exports or create evaluation-order dependencies, with behavior varying across module systems. Import-time side effects such as opening connections or reading mutable configuration can make the problem harder to diagnose and test. I keep initialization deliberate and responsibilities separated.

I can extract a shared contract or move orchestration to an entry point when a cycle reflects tangled ownership. A type-only dependency may avoid a runtime edge when correctly emitted, but assertions do not solve a real initialization cycle. I verify the built application because a development runner can conceal differences in loading behavior.

#### 30. What are dynamic import and tree shaking useful for?

Tags: #CodeLoading #CompanyUnverified #AmazonRelevant

Dynamic import loads a module through a promise-based interface and can support conditional or deferred loading. Tree shaking is a tooling optimization that can remove unused code when module structure and side-effect information permit it. Neither guarantees that an application downloads only what a user needs.

I inspect the production bundle and loading path, including failures and cache behavior. Deferring a required interaction can move latency to the moment a user clicks, so I measure the whole experience. I also avoid declaring a package side-effect-free if import-time behavior is necessary for correctness.

### Promises, scheduling, and cancellation (31–40)

#### 31. How do the call stack, tasks, and microtasks interact?

Tags: #EventLoop #CompanyUnverified #AmazonRelevant

Ordinary synchronous execution runs until it returns control or reaches an appropriate suspension point. Promise reactions use the microtask mechanism, and hosts schedule other work through their task or event-loop mechanisms. Browsers and Node provide different host behavior around the language execution model.

I trace the current stack and queued callbacks separately before predicting output. A long chain of microtasks can postpone other work; using a promise does not automatically give the browser a rendering opportunity. See [MDN's execution-model reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model) for agents, jobs, and host responsibilities rather than treating every environment as one identical queue.

#### 32. What are the states and settlement behavior of a promise?

Tags: #Promises #CompanyUnverified #AmazonRelevant

A promise can be pending, fulfilled, or rejected, with fulfillment or rejection establishing its eventual settled outcome. Resolving a promise can adopt another promise or thenable's eventual state, so resolution is not always immediate fulfillment. Handlers run through asynchronous reaction scheduling rather than as direct continuation of registration.

I distinguish synchronous executor behavior from later handlers. Throwing inside an ordinary promise handler rejects the promise returned by that chain. Returning a value or another promise controls the chain's next result, so forgetting a return can break sequencing and error propagation even when every individual function appears correct.

#### 33. What does async/await change about control flow?

Tags: #AsyncAwait #CompanyUnverified #AmazonRelevant

An async function returns a promise. Await suspends that function's continuation until the awaited value is handled through promise semantics; it does not pause the entire runtime or offload synchronous computation. Errors from awaited failures can be handled with an appropriately placed try/catch.

I use sequential awaits for dependent work and explicitly start independent operations together when concurrency is desired. I avoid making the control flow look synchronous while leaving critical work unawaited. A catch surrounding a detached promise does not necessarily observe its later rejection, and a returned promise defines part of the caller's completion contract.

#### 34. How do Promise.all, allSettled, race, and any differ?

Tags: #PromiseCombinators #CompanyUnverified #AmazonRelevant

`all` fulfills with all results in input order or rejects when an input rejection determines its outcome. `allSettled` reports each outcome. `race` follows the first settlement, while `any` follows the first fulfillment and rejects if no input fulfills. Empty-input behavior differs and is worth checking against the chosen contract.

These combinators do not automatically cancel other operations or limit work already started. A first rejection can leave other side effects running. I choose the semantics based on whether partial results are useful, and I pair them with explicit cancellation, quotas, or a worker pool where the workflow requires it.

#### 35. Why do async array callbacks often produce unexpected behavior?

Tags: #AsyncIteration #CompanyUnverified #AmazonRelevant

Most ordinary array methods do not await their callbacks. Async map produces promises; async filter tests promise objects rather than awaited booleans, and async forEach does not supply a combined completion promise. I choose an explicit sequential loop or a concurrency strategy that matches dependencies and limits.

For a small independent set, mapping to promises and awaiting an appropriate combinator can be reasonable. For a large customer dataset, that can start too much work at once. I also define whether one record's failure should stop the operation or become an inspected per-record result.

#### 36. How do you design a concurrency limit?

Tags: #ConcurrencyLimits #CompanyUnverified #AmazonRelevant

I distinguish active operations, queued input, open connections, and retained output. A fixed worker count can claim input incrementally instead of creating one pending task per item. A separate rate limit may still be needed because bounded simultaneous work does not guarantee a requests-per-second quota.

I define what happens on failure and cancellation before writing the pool. If failure stops the operation, already-running writes may still complete. For large streams, I also bound producer buffers and handle results incrementally. A function that retains every output is not constant-memory simply because it uses only a few workers.

#### 37. How do AbortController and AbortSignal support cancellation?

Tags: #Cancellation #CompanyUnverified #AmazonRelevant

An AbortController can signal cancellation to operations that support its AbortSignal. The receiving API defines how and when it reacts. I propagate a suitable signal through the workflow, clean up listeners, and keep cancellation separate from ordinary validation or dependency failure where callers need that distinction.

Aborting a fetch or stopping a wait does not prove the server never acted. I reconcile uncertain mutations or use an idempotent contract. A CPU loop also will not become interruptible merely because a signal exists; code must reach an appropriate check or execute in a mechanism with a deliberate termination policy.

#### 38. Why is Promise.race not a complete timeout implementation?

Tags: #Timeouts #CompanyUnverified #AmazonRelevant

Racing an operation against a rejecting timer can limit how long the caller waits, but does not automatically stop the original work. The timer needs cleanup, and the underlying operation needs supported cancellation if stopping it is required. I also handle the possibility of completion or failure after the caller has timed out.

For side-effecting remote calls, timeout means uncertain outcome unless the protocol says otherwise. I distinguish per-attempt limits from the total workflow deadline, especially with retries. A timeout helper should state which guarantee it actually provides rather than imply that all resources and external effects vanish at the deadline.

#### 39. How do you handle retries without duplicating side effects?

Tags: #RetrySafety #CompanyUnverified #AmazonRelevant

I classify errors, retry suitable transient failures with bounded attempts and delay, and respect the overall deadline and provider quota. I add jitter where synchronized retries could amplify load. Invalid input and denied access usually need correction rather than repeated requests.

For a write, I use an agreed idempotency key or reconcile through a stable operation identifier. A local promise rejection does not establish that the remote action failed before taking effect. I document the final outcome and uncertainty clearly, and avoid a generic retry wrapper that repeats every operation for every thrown value.

#### 40. How do you prevent stale responses from replacing current UI state?

Tags: #ResponseRaces #CompanyUnverified #AmazonRelevant

I associate each request with the inputs or identity that made it relevant and update the interface only if it still matches the current operation. Supported cancellation reduces wasted work but does not replace the relevance check. Loading and error updates need the same protection as successful data.

For autocomplete, a slow response to an older query must not overwrite a newer one. I also define cache keys using user and tenant context where appropriate. An implementation that guards success but lets an old finally block clear the latest loading indicator still has a race in its state model.

### Browser and Node.js runtime behavior (41–50)

#### 41. How do browser JavaScript and Node.js differ?

Tags: #RuntimeEnvironments #CompanyUnverified #AmazonRelevant

They share the language but expose different host capabilities, loading rules, and operational constraints. Browsers provide document and user-interaction APIs under origin-based policies. Node provides server-oriented facilities such as filesystem and process access, with its own event-loop and module behavior.

I separate portable logic from environment adapters and avoid assuming a global API exists everywhere. Server-side rendering can import a module before any browser document exists. A shared package should also keep server credentials and privileged dependencies out of browser output; language compatibility does not establish a safe execution boundary.

#### 42. How do timers, setImmediate, and process.nextTick differ in Node?

Tags: #NodeScheduling #CompanyUnverified #AmazonRelevant

Timers run when their delay and event-loop conditions make them eligible. `setImmediate` participates in Node's check-phase behavior, while `process.nextTick` uses a separate next-tick mechanism. Promise microtasks also participate in scheduling. Relative order can depend on whether code runs in a callback, at top level, or in a particular module context.

I avoid claiming a universal ordering from a tiny example in one environment. Recursively scheduling high-priority work can starve I/O. I name the runtime version and context and verify the relevant behavior in [Node's event-loop guide](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) before using ordering as an application requirement.

#### 43. Is JavaScript single-threaded, and how do workers fit?

Tags: #Workers #CompanyUnverified #AmazonRelevant

Within an ordinary JavaScript agent, execution is sequential, but the host can perform other work and support additional agents or workers. Browser workers and Node worker threads can execute suitable code separately, usually communicating through messages or deliberately shared memory. Asynchronous I/O is not the same as parallel JavaScript computation.

I use workers when CPU-heavy work would otherwise block important interactions or requests and include startup, transfer, and synchronization costs. A worker does not automatically share every object with its creator. Terminating it also needs an external-effect and cleanup policy if its work can affect customer systems.

#### 44. What is backpressure in a stream?

Tags: #Streams #CompanyUnverified #AmazonRelevant

Backpressure lets downstream capacity constrain production so buffers do not grow without limit. I use the stream API's intended mechanisms to pause, await, or drain and propagate errors and cancellation through the pipeline. Streaming without respecting capacity can still exhaust memory.

For a file export, I consider database fetch buffers, transformation buffers, and slow clients together. Once response bytes have been sent, a later processing failure may not be representable as a normal JSON error. I define partial-output and retry semantics rather than assuming streaming only changes memory use and leaves the API contract untouched.

#### 45. What is event delegation, and how should listeners be cleaned up?

Tags: #DOMEvents #CompanyUnverified #AmazonRelevant

Event delegation attaches a handler at an appropriate ancestor and identifies relevant events from descendants, often reducing per-element setup. I consider propagation phase, target matching, dynamic content, and boundaries such as shadow DOM. Not every event behaves identically, so the technique needs the actual event contract.

I preserve the listener reference and relevant registration settings for removal or use an appropriate supported lifecycle mechanism. I do not confuse stopping propagation with cancelling the default action. I also preserve keyboard-accessible semantics instead of adding click handlers to generic elements and assuming delegation makes them usable controls.

#### 46. Why can fetch fulfill even when an HTTP request failed?

Tags: #FetchSemantics #CompanyUnverified #AmazonRelevant

Fetch distinguishes transport-level failure from receiving an HTTP response. A response with a failure status can still fulfill the promise, so the caller needs to inspect status or the appropriate success indicator. Body parsing and application-schema validation are additional steps that can fail separately.

I avoid parsing a JSON body when the contract legitimately returns no body, and I preserve safe diagnostic context. Cancellation and credentials need explicit handling too. See [MDN's Fetch guide](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) for the response and rejection semantics instead of treating catch as the handler for every non-success status.

#### 47. How does CORS differ from authentication and CSRF protection?

Tags: #BrowserSecurity #CompanyUnverified #AmazonRelevant

CORS governs whether browser script may access particular cross-origin responses under server-provided policy. Authentication identifies a caller, and authorization decides what that caller may do. CSRF concerns unwanted requests using automatically attached credentials, so unreadable responses alone do not prevent every unwanted action.

I configure allowed origins, methods, headers, and credential behavior according to the application and enforce server-side access and CSRF protections where appropriate. A command-line request working while a browser call fails may reveal a CORS issue, not proof that the browser should disable its protections or that the API is otherwise secure.

#### 48. How do memory retention and cleanup problems arise?

Tags: #MemoryLifetime #CompanyUnverified #AmazonRelevant

Reachable objects remain available even when the application no longer intends to use them. Listeners, timers, closures, pending tasks, module-level maps, and caches can retain large graphs. I reproduce sustained workload and inspect allocation and retention rather than labeling every temporary memory spike a leak.

I define cleanup and capacity bounds at the ownership boundary. Weak references are not a substitute for reliably closing a resource because collection timing is not deterministic. In a long-running Node service, a map keyed by every request can exhaust memory even though garbage collection itself is functioning correctly.

#### 49. What do Unicode code points and grapheme clusters change about string handling?

Tags: #Unicode #CompanyUnverified #AmazonRelevant

JavaScript string indexing exposes UTF-16 code units, while some iteration mechanisms work with code points. A user-perceived character can contain multiple code points, so neither naive indexing nor spreading a string universally provides character-level behavior for display editing or reversal.

I define whether the task concerns protocol bytes, identifiers, code points, or grapheme clusters and choose appropriate normalization and segmentation where supported. I test representative languages and emoji. Treating a one-line reverse as correct for every human-readable name can damage customer text even though it works on simple ASCII examples.

#### 50. How do you choose resource and lifecycle boundaries in a Node service?

Tags: #NodeServiceLifecycle #CompanyUnverified #AmazonRelevant

I decide which clients or pools are shared, which state belongs to a request, and who closes resources. I cap concurrency and connection use and define startup validation, readiness, and graceful shutdown. Module-global state needs explicit ownership rather than accidental sharing across tenants.

During shutdown, I stop accepting new work and drain or safely abandon in-flight operations within a bounded deadline. Abrupt termination remains possible, so durable jobs and external effects need recovery semantics. A service that starts successfully but cannot release connections or reconcile interrupted work is not operationally complete.

### TypeScript fundamentals and narrowing (51–60)

#### 51. What does TypeScript erase, and what remains at runtime?

Tags: #TypeErasure #CompanyUnverified #AmazonRelevant

Interfaces, type aliases, annotations, and many type-only constructs have no direct runtime representation. JavaScript values and behavior remain, and certain TypeScript syntax can require emitted runtime code or transformation depending on configuration. I distinguish a type-level declaration from a real constructor or object.

For example, an interface cannot be used as a runtime validator merely by naming it after a parsed response. Direct execution with a type-stripping runtime also has syntax restrictions and does not imply full compiler support. I verify the actual pipeline instead of assuming “TypeScript runs” means every feature was checked and transformed.

#### 52. What are any, unknown, and never used for?

Tags: #SpecialTypes #CompanyUnverified #AmazonRelevant

`any` is an escape hatch that permits unchecked operations and can spread weak checking into derived values. `unknown` accepts unvalidated values while requiring evidence before type-specific use. `never` describes a type with no possible values and is useful for impossible cases or exhaustive handling.

I prefer unknown at external boundaries and narrow through actual validation rather than an unsupported assertion. An always-throwing function can return never, while a normal function that returns no useful value often uses void. These distinctions describe static contracts and do not automatically sanitize data or enforce authorization.

#### 53. How do interfaces and type aliases differ?

Tags: #TypesAndInterfaces #CompanyUnverified #AmazonRelevant

Both can describe object and callable shapes. Type aliases can also express unions, primitives, tuples, and other type expressions. Interfaces support declaration merging and explicit extension patterns. I choose based on the intended extensibility and the shape being represented rather than an absolute rule that only one belongs in application code.

For example, a result union fits an alias, while an intentionally augmentable public contract may benefit from an interface. Neither establishes runtime identity or validation. See [TypeScript's everyday-types handbook](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) for these distinctions and the consequences of structural checking.

#### 54. How do unions and intersections differ?

Tags: #TypeComposition #CompanyUnverified #AmazonRelevant

A union describes a value belonging to at least one alternative, so operations must be valid for the remaining possibilities after narrowing. An intersection combines requirements that a value must satisfy together. It is not necessarily a safe object merge, and conflicting property requirements can create unusable types.

I model alternatives explicitly instead of combining optional fields that permit invalid combinations. For example, a successful response requires data while a failed response requires an error. An intersection should express a meaningful combined contract, not suppress a conflict between incompatible models that needs to be resolved in the design.

#### 55. What is structural typing, and what are its limitations?

Tags: #StructuralTyping #CompanyUnverified #AmazonRelevant

Compatibility generally depends on the required shape rather than only a type's declared name. Two independently named types can be compatible if their members satisfy the rules. Classes with private or protected members and certain other constructs introduce important additional constraints.

Structural compatibility does not mean values share domain meaning. A user identifier and an order identifier may both be strings yet should not be mixed. I can introduce distinct wrappers or branding where useful, while recognizing that static separation still needs validated construction and cannot prevent malicious runtime input by itself.

#### 56. How does control-flow narrowing work?

Tags: #Narrowing #CompanyUnverified #AmazonRelevant

TypeScript tracks evidence from checks and control flow to refine the possible types of a value. Useful mechanisms include typeof, equality, property checks, instanceof in the right environment, and discriminants. I ensure the runtime check actually proves the capability the following code relies on.

For example, typeof reports object for null, so a non-null object check needs more than one condition. Truthiness can incorrectly discard a valid empty string or zero. See the [narrowing handbook](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) for supported analysis and examples; a type predicate's declaration alone does not make its implementation correct.

#### 57. Why are discriminated unions useful for application state?

Tags: #DiscriminatedUnions #CompanyUnverified #AmazonRelevant

A shared literal field identifies each variant, allowing its associated data to be required only where meaningful. I can represent loading, success, and failure without permitting every combination of unrelated optional fields. Narrowing on the discriminant provides a clear handling path.

I choose states that match the real workflow, including refreshing existing data when needed. Exhaustive handling can expose missed variants during development, but runtime input still requires validation. I also avoid representing security authority purely as a client-side status; the server needs its own trusted checks regardless of how precise the frontend state type appears.

#### 58. How do optional properties differ from properties containing undefined?

Tags: #OptionalProperties #CompanyUnverified #AmazonRelevant

An optional property may be absent, while a required property whose type includes undefined must still be present in the relevant static shape. Exact assignment rules depend on compiler options, particularly exactOptionalPropertyTypes. Reading either can still require handling undefined.

This distinction matters for partial updates, serialization, and own-property checks. I define whether omission means no change and explicit null means clear, instead of relying on optional syntax to supply an API policy. I test the runtime parser too, because TypeScript's assignment rules do not enforce what an external caller actually sends.

#### 59. What do readonly and ReadonlyArray guarantee?

Tags: #ReadonlyTypes #CompanyUnverified #AmazonRelevant

They restrict writes through the checked reference according to the type contract. They do not necessarily freeze the underlying object, eliminate mutable aliases, or recursively protect every nested value. A readonly view can still observe changes made through another permitted mutable reference.

I use readonly parameters to communicate that a function should not mutate caller-owned collections. If runtime immutability or deep isolation matters, I need an appropriate data model and enforcement strategy. I also distinguish a copying method from a type annotation; marking an argument readonly does not create a defensive copy for free.

#### 60. How do assertions and non-null assertions differ from validation?

Tags: #TypeAssertions #CompanyUnverified #AmazonRelevant

An assertion tells the checker to treat a value under a particular assumption; it does not transform or verify the value. A non-null assertion removes nullish possibilities from the static view without proving they are absent at runtime. They can be justified at controlled boundaries but should not replace evidence.

For example, casting parsed JSON to a user model allows code to compile even if the payload lacks the identifier. I validate first and narrow to a trusted representation. Repeated assertions often indicate that an interface, lifecycle, or library contract needs clarification rather than additional suppression.

### Generics and type transformations (61–70)

#### 61. What problem do generics solve in TypeScript?

Tags: #Generics #Goodlord #CandidateReportedAdapted

**Attribution:** Adapted from the TypeScript-generics topic in a [Goodlord Frontend Engineer candidate report][goodlord-report]. The examples and design guidance are original additions.

Generics preserve relationships between types while allowing one implementation to serve several compatible inputs. A type parameter can connect an input element to a returned element without discarding information through any. Inside the implementation, I can use only capabilities supported by the parameter's declared constraints.

For example, a generic first-element helper should acknowledge an empty collection with an undefined result or require a nonempty input contract. Adding a type parameter that relates nothing may only increase complexity. See [TypeScript's generics handbook](https://www.typescriptlang.org/docs/handbook/2/generics.html) for inference, constraints, and generic interfaces.

#### 62. How do generic constraints and keyof work together?

Tags: #GenericConstraints #CompanyUnverified #AmazonRelevant

A constraint limits admissible type arguments to the capabilities a function needs. `keyof T` describes the known key types of T, which can relate a selected property to the containing object. An indexed-access result such as `T[K]` can preserve the selected property's value type.

I still distinguish a statically permitted key from an untrusted runtime string. A generic property accessor cannot validate an arbitrary API payload simply because its caller supplied a type argument. I keep constraints minimal and avoid asserting that a newly constructed object is every possible subtype of the constraint.

#### 63. When do you use overloads instead of a union parameter?

Tags: #FunctionOverloads #CompanyUnverified #AmazonRelevant

A union parameter is often clearest when the implementation accepts alternatives and the return contract is straightforward. Overloads can describe distinct input/output relationships that callers need to preserve. The implementation signature must support the overloads, but is not simply another public callable overload.

I avoid many overloads when a generic relationship or a discriminated input expresses the behavior more clearly. I also test calls with union-valued variables, which may not match separate overloads as expected. Static overloads do not create multiple runtime implementations or validate which input actually arrived from outside the checked program.

#### 64. How do mapped types reduce duplication?

Tags: #MappedTypes #CompanyUnverified #AmazonRelevant

Mapped types transform a set of keys into a related object type, optionally changing modifiers or remapping names. They can keep configuration or handler contracts aligned with a source model instead of manually repeating every field. I prefer transformations whose resulting errors remain understandable to maintainers.

These are compile-time operations, not loops that build runtime objects. A mapped type describing handlers does not create the handler functions. I keep runtime construction and validation explicit and verify that optionality or readonly changes fit the domain. See the [mapped-types handbook](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html) for modifiers and key remapping.

#### 65. What are conditional types and infer useful for?

Tags: #ConditionalTypes #CompanyUnverified #AmazonRelevant

Conditional types choose a type result based on assignability, and infer can capture part of a matching type structure. They help derive types such as element or return types without duplicating information. Certain conditional forms distribute over unions, which can be useful or surprising depending on the intent.

I use named intermediate types and examples to keep transformations reviewable. A deeply recursive conditional type can increase compiler work and produce difficult diagnostics. I prefer a direct contract when clever extraction hides the domain meaning. See the [conditional-types handbook](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html) for distribution and inference behavior.

#### 66. What do Partial, Pick, Omit, and Record actually change?

Tags: #UtilityTypes #CompanyUnverified #AmazonRelevant

They derive static shapes: Partial makes properties optional, Pick selects keys, Omit excludes keys, and Record describes a key-to-value mapping. These operations do not remove runtime fields, validate incoming data, or establish that a mapping has every expected entry at execution time.

For example, typing a response as Omit of a secret field does not strip that field from the object sent to the browser. I explicitly construct or serialize permitted fields. Partial also may admit updates the business rules disallow. See [TypeScript's utility-type reference](https://www.typescriptlang.org/docs/handbook/utility-types.html) before treating a convenience type as an access-control mechanism.

#### 67. How do as const and satisfies differ?

Tags: #LiteralInference #CompanyUnverified #AmazonRelevant

An as-const assertion preserves literal information and readonly aspects of the asserted literal expression. Satisfies checks compatibility with a target type without simply replacing the expression's resulting type with that target annotation. Contextual typing and the expression itself still influence inference.

I use them when configuration needs both compatibility checking and useful specific information. Neither performs runtime validation or freezes an object graph. A broad cast can hide errors that satisfies would expose. See the [TypeScript 4.9 release notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html) for the motivation and behavior of satisfies.

#### 68. How can branding prevent accidental identifier mix-ups?

Tags: #DomainTypes #CompanyUnverified #AmazonRelevant

A brand can distinguish otherwise structurally similar values, such as user IDs and order IDs, through an additional type-level marker. I centralize construction after validation so ordinary application code cannot accidentally interchange them. A wrapper object can be another option when runtime distinction is useful.

Branding does not authenticate an identifier or make a forged runtime string impossible. An unchecked assertion can bypass the static protection, so I keep trusted construction narrow. I use branding where confusion is a meaningful risk rather than adding a separate opaque type for every incidental value without a clear benefit.

#### 69. How do tuples and variadic tuple types improve function contracts?

Tags: #Tuples #CompanyUnverified #AmazonRelevant

Tuples describe element positions and their types more precisely than an array of a union. Variadic tuple types can preserve argument-list relationships in suitable wrappers and composition helpers. Optional or rest elements still need a contract that reflects possible lengths.

I avoid claiming that a tuple annotation changes JavaScript's runtime array behavior. External arrays must be checked for length and contents before becoming trusted tuples. For a business record, named properties may be clearer than many positions. I choose positional modeling when the order itself is part of the API, not merely to minimize syntax.

#### 70. What is variance, and why does it matter for callbacks and collections?

Tags: #TypeCompatibility #CompanyUnverified #AmazonRelevant

Variance concerns how assignability between related types carries through a generic or function type. A function accepting a broader input can often serve a narrower-input use, while reversing that relationship can be unsafe. Mutable structures and TypeScript's compatibility rules have pragmatic exceptions that need care.

I reason from what operations a consumer can perform rather than memorizing only terminology. Readonly views can make some relationships safer by removing write capabilities, but aliases still matter at runtime. I verify behavior with the actual strict settings and distinguish method-related exceptions from a general guarantee that every callback assignment is sound.

### Contracts, compiler settings, and tooling (71–80)

#### 71. Which compiler checks would you enable for a new application?

Tags: #StrictChecking #CompanyUnverified #AmazonRelevant

I start with strict checking and deliberately evaluate additional options such as noUncheckedIndexedAccess and exactOptionalPropertyTypes. They expose assumptions about indexed reads and missing properties that may otherwise remain implicit. I align settings with the team's supported compiler version and keep exceptions localized and explained.

Strict does not mean every available protective option is enabled, nor does it prove complete soundness. Existing code may need a staged migration rather than blanket suppression. See the [TSConfig reference](https://www.typescriptlang.org/tsconfig/) for option boundaries and interactions instead of assuming a copied configuration fits every runtime and project.

#### 72. How do target and lib differ, and do they supply polyfills?

Tags: #CompilationTargets #CompanyUnverified #AmazonRelevant

Target influences emitted JavaScript syntax, while lib controls which ambient library declarations the checker assumes are available. Declaring that an API exists does not install it in the browser or Node runtime. A transformation also cannot automatically provide every missing platform feature.

I test the oldest supported environment and select polyfills or alternate implementations deliberately. For example, code can type-check against a recent API and still fail on a customer's older browser. I keep syntax support, built-in API availability, and external dependency compatibility as separate checks rather than treating compilation success as proof of deployability.

#### 73. How do module, moduleResolution, and path aliases affect deployment?

Tags: #ModuleConfiguration #CompanyUnverified #AmazonRelevant

Module settings describe how code is interpreted or emitted, while moduleResolution models how imports are located for checking. The chosen configuration should match the actual runtime or bundler, package metadata, and file extensions. Paths aliases can help the checker locate modules but do not automatically rewrite runtime imports.

I verify the installed or built artifact in its intended execution mode, not only editor resolution. A Node-style project and a bundled browser application can require different choices. See [TypeScript's module reference](https://www.typescriptlang.org/docs/handbook/modules/reference.html) for resolution behavior and the relationship between types and runtime paths.

#### 74. What are declaration files, and how can incorrect declarations mislead you?

Tags: #DeclarationFiles #CompanyUnverified #AmazonRelevant

Declaration files describe the types of runtime values or modules without supplying their implementation. They support library consumers and untyped dependencies, but their accuracy depends on alignment with the actual package version and behavior. The checker trusts many claims that a declaration makes.

If a client method is declared to return a user but actually returns a wrapper object, application code can type-check and still fail. I validate important boundaries and keep declarations versioned with the implementation. Writing a broad any-filled declaration to silence imports should be an explicit temporary compromise, not mistaken for a verified integration contract.

#### 75. Can Node execute TypeScript without a separate build?

Tags: #TypeScriptExecution #CompanyUnverified #AmazonRelevant

Some Node versions support direct execution of supported TypeScript syntax through type stripping. This is not the same as running the TypeScript checker or applying every transformation a compiler or framework might need. Supported syntax, import behavior, and configuration handling depend on the runtime version and execution mode.

I keep type checking as an explicit validation step and test any direct-execution workflow on the deployed runtime. A successful local run does not establish strict type correctness. See [Node's TypeScript documentation](https://nodejs.org/api/typescript.html) for restrictions, including features that need transformation and differences from a complete TypeScript toolchain.

#### 76. How should you share types between frontend and backend?

Tags: #SharedContracts #CompanyUnverified #AmazonRelevant

I share intentional transport contracts or generate clients from an agreed schema rather than exporting internal database models directly. I separate server-only dependencies and fields from browser-safe code. Both sides still validate untrusted input and response boundaries according to their responsibilities.

I also plan for old browser tabs and independently deployed services, which can outlive the latest shared package. Types compiled together do not prove every deployed participant uses the same version. Compatible changes, contract checks, and a deprecation plan remain necessary even when the repository gives excellent static feedback.

#### 77. How do runtime schemas complement static types?

Tags: #RuntimeValidation #CompanyUnverified #AmazonRelevant

A runtime schema or explicit parser checks actual values and can produce a trusted internal representation. Static types describe what code expects after that boundary. I define required fields, bounds, allowed values, unknown-field policy, and domain checks rather than limiting validation to a superficial object test.

For example, a string identifier may still be empty or belong to another tenant. Parsing shape does not establish authorization. If types are derived from a schema, I still test refinements, transformations, and serialized output because a shared source of definitions does not guarantee the chosen rules express the customer's real requirements.

#### 78. How would you migrate a JavaScript project to TypeScript?

Tags: #TypeScriptMigration #CompanyUnverified #AmazonRelevant

I establish a working build and behavior baseline, choose a compatible module and runtime configuration, and migrate meaningful boundaries incrementally. I can use supported JavaScript checking or mixed-source options during the transition. I prioritize public interfaces, data models, and high-risk integration code.

I track unsafe escape hatches and reduce them rather than celebrating a rename from js to ts. Existing tests protect runtime behavior while the type model improves. I avoid combining the migration with unrelated framework or architecture changes unless necessary, because isolating causes makes compatibility failures easier to diagnose and review.

#### 79. How should decorator behavior be explained in a TypeScript interview?

Tags: #Decorators #CompanyUnverified #AmazonRelevant

I first identify whether the project uses legacy experimental decorators or the newer standard-aligned decorator model supported by its compiler and framework. Their signatures, capabilities, and metadata assumptions differ. Syntax familiarity is insufficient if a library expects a particular transformation and runtime support.

I describe the actual use case, such as registration or wrapping, and examine side effects and initialization order. Decorators do not automatically create runtime validation from erased interfaces. I verify framework and compiler documentation for the deployed version rather than promising that a decorator implementation can be moved unchanged between incompatible configurations.

#### 80. How do you design a maintainable typed library API?

Tags: #LibraryDesign #CompanyUnverified #AmazonRelevant

I expose a small coherent contract with useful inference, clear runtime behavior, and understandable error messages. I avoid leaking internal types or requiring consumers to know complex implementation machinery. Generic parameters should express real relationships, and exported declarations should match the distributed JavaScript.

I test representative consumer calls, incorrect uses, and the packaged artifact in supported module environments. A library can pass its own source checks while shipping broken declarations or entry points. I also consider version compatibility and documentation so another engineer can use the API safely without reconstructing its internal design.

### Testing, security, performance, and delivery (81–90)

#### 81. How do you test runtime behavior and type behavior separately?

Tags: #TestingStrategy #CompanyUnverified #AmazonRelevant

Runtime tests verify actual outputs, mutations, exceptions, timing policy, and integration behavior. Compiler checks or type-focused tests verify that intended calls are accepted and invalid calls are rejected. One cannot replace the other: a correct signature can hide a wrong implementation, and a passing runtime example can leave unsafe call sites unchecked.

I test important boundaries and invariants rather than mirroring every implementation line. For a generic queue, I check FIFO behavior and empty-state semantics at runtime, then prove that the checker rejects a value of the wrong element type. I include the configured strict options in that verification.

#### 82. How do you test debounce, throttle, and other timer-dependent code reliably?

Tags: #TimerTesting #CompanyUnverified #AmazonRelevant

I use a controlled clock or timer harness to advance time deterministically and assert behavior at explicit boundaries. I define leading versus trailing behavior, cancellation, argument selection, and receiver handling before writing the tests. Real elapsed-time sleeps can be noisy on busy machines and conceal boundary errors.

I also include a small integration check where host behavior matters, rather than assuming a fake clock represents every event-loop detail. Timer completion does not itself prove a UI update was rendered. Each test should target the advertised contract, such as one trailing invocation with the most recent arguments, rather than a private variable.

#### 83. How do you test promise rejection, cancellation, and races?

Tags: #AsyncTesting #CompanyUnverified #AmazonRelevant

I await the operation under test and control when dependencies fulfill or reject through explicit deferred responses or events. I assert the relevant state before and after each transition and ensure no detached work leaks into later tests. Cancellation tests include cleanup and propagation, not only a changed status label.

For stale-result handling, I complete a newer request before an older one and verify that the old outcome cannot overwrite current data or loading state. I avoid relying on arbitrary sleep duration to create a race. I also test that rejection remains observable instead of silently becoming an empty successful result.

#### 84. How do you debug a problem that appears only after compilation or bundling?

Tags: #BuildDebugging #CompanyUnverified #AmazonRelevant

I reproduce using the actual production artifact and inspect module resolution, environment substitution, minification, code splitting, and runtime support. Source maps can connect observed failures to source when distributed and protected appropriately. I compare the build configuration with the development runner instead of assuming identical execution.

For example, a path alias may work in the editor but remain unresolved in emitted Node code. A dependency can also rely on a global that exists only in one environment. I fix the pipeline or contract and verify the artifact again, rather than suppressing a checker error that was only an early symptom.

#### 85. How do you keep untrusted data out of executable code paths?

Tags: #InjectionPrevention #CompanyUnverified #AmazonRelevant

I avoid evaluating customer strings as code and use structured APIs for parsing, queries, and process invocation. In the browser, I render untrusted text through safe mechanisms and sanitize approved rich HTML with a suitable maintained approach. On the server, I constrain operations and validate inputs at trusted boundaries.

TypeScript types are not sanitizers. A value typed as string can still contain an unsafe URL, query fragment, or HTML payload. I use context-appropriate defenses and server authorization, and I do not treat escaping for one context as sufficient for all others or as proof that the caller is permitted to perform the action.

#### 86. How do you avoid prototype-related bugs with external object keys?

Tags: #PrototypeSafety #CompanyUnverified #AmazonRelevant

I distinguish structured application records from arbitrary key-value dictionaries and use Map, an appropriate no-prototype object, or explicit allowlisting as the contract requires. I inspect own properties rather than trusting inherited values. Deep merge utilities need special scrutiny when keys come from untrusted input.

Blocking one suspicious string is not a complete general defense across all merge paths and libraries. I avoid merging raw input into privileged configuration or object prototypes and validate allowed fields before constructing a trusted model. Tests should include unexpected keys and nested structures, not just ordinary record names.

#### 87. How do you protect secrets in shared JavaScript and TypeScript projects?

Tags: #SecretBoundaries #CompanyUnverified #AmazonRelevant

I keep privileged credentials and server-only dependencies outside browser-delivered code. Build-time environment substitution does not make a value secret once it is embedded in a bundle. I use approved server-side secret handling and narrowly scoped capabilities when a client legitimately needs direct service access.

I check logs, error messages, source maps, and serialized state as well as source files. A shared type package should not import a server module merely to obtain a type if that introduces an unintended runtime edge. Type-only imports can help express intent, but I verify the emitted artifact and framework boundaries too.

#### 88. How do you optimize performance without premature cleverness?

Tags: #PerformanceEngineering #CompanyUnverified #AmazonRelevant

I define the slow user task and measure browser work, request volume, network time, API processing, and dependency costs. I inspect algorithmic growth and unnecessary repeated work before rewriting syntax. A small allocation optimization rarely helps when most time comes from serial network calls or an unbounded result set.

I validate changes under representative input, devices, and failure conditions while checking correctness and memory. Memoization needs a key, capacity, freshness, and ownership policy; it is not a free improvement. I also account for startup, warm-up, and cached state so benchmarks describe the experience the customer actually has.

#### 89. How do you keep a package reproducible and compatible?

Tags: #DependencyDelivery #CompanyUnverified #AmazonRelevant

I record supported runtime and package-manager assumptions, use the project's approved dependency-resolution workflow, and validate a clean install and production build. I inspect the installed artifact and important direct and transitive dependencies. A lock file helps reproducibility but does not make every native binary or operating-system dependency portable.

I test the intended module entry points, declarations, and minimum environment. The same source can behave differently under a bundler and direct Node execution. Upgrades need proportionate validation of contracts and critical workflows rather than an assumption that a successful dependency installation proves runtime compatibility.

#### 90. What should production-ready JavaScript or TypeScript include beyond a working demo?

Tags: #ProductionReadiness #CompanyUnverified #AmazonRelevant

I include appropriate validation, access control, failure handling, resource limits, configuration, observability, and recovery behavior. I ensure the artifact works in the target environment and that deployment changes are compatible across clients and services. The scope of validation should match the consequence of failure.

I also document operational ownership and known limitations and verify the customer can complete the intended workflow. Type coverage and a polished interface are useful but insufficient. An application that cannot recover an interrupted job or explain a failed integration is not ready merely because it passes a happy-path demonstration.

### Practical coding and FDE scenarios (91–100)

The examples below are independent implementations with deliberately bounded contracts, not complete production libraries. Run TypeScript examples through a checker configured for the intended runtime before execution. Timer examples need timer-capable hosts, and the throttle's default clock requires `performance.now` or an injected equivalent.

#### 91. Implement a trailing-edge debounce function with cancellation.

Tags: #DebounceExercise #Alteryx #CandidateReportedAdapted

**Attribution:** Adapted from the debounce exercise in the [Alteryx Software Engineering Manager candidate report][alteryx-report]. Trailing-only behavior and cancellation are explicit choices added here, not attributed requirements.

Each call replaces the pending invocation, and the eventual call uses the latest arguments and receiver. Cancellation clears pending work. The returned wrapper does not provide the eventual callback result as a promise, and callback failures occur in the scheduled context. I state those semantics before writing the implementation.

I test repeated calls, receiver preservation, cancellation, and a zero delay using a controlled timer harness. A zero delay still schedules later work rather than executing synchronously. Debouncing search requests reduces starts but does not prevent an already-running older response from updating current state; request relevance needs separate protection.

```javascript
function debounce(fn, delay) {
  if (!Number.isFinite(delay) || delay < 0) {
    throw new RangeError("delay must be finite and nonnegative");
  }
  let timer;
  function debounced(...args) {
    const receiver = this;
    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = undefined;
      fn.apply(receiver, args);
    }, delay);
  }
  debounced.cancel = () => {
    clearTimeout(timer);
    timer = undefined;
  };
  return debounced;
}
```

#### 92. Implement a leading-only throttle and explain how it differs from debounce.

Tags: #ThrottleExercise #AntGroup #CandidateReportedAdapted

**Attribution:** Adapted from the throttle/debounce comparison and implementation exercise in the [Ant Group Front End Engineer candidate report][ant-report]. This example selects leading-only behavior and uses milliseconds; the paired debounce implementation is in question 91.

A leading-only throttle runs immediately when its interval permits and discards suppressed calls without a trailing invocation. Debounce instead waits for a quiet period under the previous question's contract. I use an injectable monotonic clock so interval boundaries can be tested without real delays.

I define whether attempts or successful completion establish the next interval; this implementation counts the permitted invocation even if the callback throws. It limits starts, not simultaneous long-running operations or shared server traffic. I test the exact boundary, argument and receiver handling, and the absence of a trailing call. The clock contract must remain monotonic.

```javascript
function throttle(fn, interval, now = () => performance.now()) {
  if (!Number.isFinite(interval) || interval <= 0) {
    throw new RangeError("interval must be finite and positive");
  }
  let last = -Infinity;
  return function (...args) {
    const current = now();
    if (current - last >= interval) {
      last = current;
      return fn.apply(this, args);
    }
    return undefined;
  };
}
```

#### 93. Return the most frequent value in an array with a clear tie policy.

Tags: #FrequencyExercise #Genpact #CandidateReportedAdapted

**Attribution:** Adapted from the repeated-element coding prompt in the [Genpact Angular Developer candidate report][genpact-report]. The empty-input and tie policies below are added contracts.

I count occurrences with a Map, then traverse distinct keys in insertion order to select the first-occurring value among tied final counts. I return undefined for empty input. The two passes avoid accidentally choosing the value that first reached a temporary maximum rather than the specified final tie winner.

The approach uses space proportional to distinct values and commonly linear time under ordinary map-performance assumptions. Map equality applies, so object values are grouped by identity, not matching fields. I test empty input, ties, NaN, and the reported numeric-style example. If undefined can be a real element and callers must distinguish emptiness, I would return an explicit tagged result.

```javascript
function mostFrequent(values) {
  const counts = new Map();
  for (const value of values) {
    counts.set(value, (counts.get(value) ?? 0) + 1);
  }
  let best;
  let bestCount = 0;
  for (const [value, count] of counts) {
    if (count > bestCount) {
      best = value;
      bestCount = count;
    }
  }
  return best;
}
```

#### 94. Implement a generic stack and queue in TypeScript.

Tags: #GenericCollectionsExercise #Ayvo #CandidateReportedAdapted

**Attribution:** Adapted from the generic stack/queue exercise attributed to an [Ayvo Fullstack Engineer candidate report][ayvo-report]. Storage and compaction choices are original implementation details.

The stack uses last-in-first-out behavior, while the queue uses first-in-first-out behavior with a head index. I clear consumed slots so dequeued objects are not retained until compaction. Periodic compaction avoids unbounded prefix growth without shifting the entire array on every dequeue.

Empty removal returns undefined, which is ambiguous if undefined is an allowed element; callers can inspect size or choose a tagged result contract. Stack operations and queue operations have ordinary amortized constant-time behavior under the array assumptions. I test ordering, empty states, compaction, and type rejection of incorrect elements. Generics do not validate values arriving from unchecked runtime callers.

```typescript
class Stack<T> {
  private items: T[] = [];

  get size(): number { return this.items.length; }
  push(value: T): void { this.items.push(value); }
  pop(): T | undefined { return this.items.pop(); }
}

class Queue<T> {
  private items: Array<T | undefined> = [];
  private head = 0;

  get size(): number { return this.items.length - this.head; }
  enqueue(value: T): void { this.items.push(value); }

  dequeue(): T | undefined {
    if (this.size === 0) return undefined;
    const value = this.items[this.head];
    this.items[this.head] = undefined;
    this.head += 1;
    if (this.head >= 1024 && this.head * 2 >= this.items.length) {
      this.items = this.items.slice(this.head);
      this.head = 0;
    }
    return value;
  }
}
```

#### 95. Parse an unknown API value into a trusted user representation.

Tags: #ParsingExercise #CompanyUnverified #AmazonRelevant

I accept unknown, verify the required shape and field rules, then construct an allowlisted output object. This example requires a nonempty string identifier and boolean active field. It does not treat an assertion as validation or forward unrelated fields merely because they were present on input.

I test null, arrays without the required shape, missing fields, incorrect types, and extra properties. The contract here accepts accessible properties; a stricter boundary could require own properties or plain JSON records. Shape validation still does not prove the identity is authorized, belongs to the current tenant, or refers to an existing user. Those checks require trusted application context.

```typescript
type ApiUser = { id: string; active: boolean };

function parseUser(value: unknown): ApiUser {
  if (typeof value !== "object" || value === null) {
    throw new TypeError("expected a user object");
  }
  if (!("id" in value) || typeof value.id !== "string" || value.id.length === 0) {
    throw new TypeError("expected a nonempty user identifier");
  }
  if (!("active" in value) || typeof value.active !== "boolean") {
    throw new TypeError("expected a boolean active field");
  }
  return { id: value.id, active: value.active };
}
```

#### 96. Implement an async pool with a maximum active worker count.

Tags: #ConcurrencyExercise #CompanyUnverified #AmazonRelevant

I share an iterator between a fixed number of workers in one ordinary event-loop context. Each worker claims the next item before awaiting its operation. Results are stored by input index. The first observed failure stops further claims, and the pool waits for already-running operations before rejecting with that failure.

This limits tasks and active operations but retains O(n) input/output state because the contract accepts an array and returns all results. It does not implement cancellation, per-second quotas, or transactional rollback of completed effects. I test order preservation, empty input, invalid limits, bounded activity, rejection with any thrown value, and settlement of in-flight work before return.

```typescript
async function mapLimit<T, R>(
  items: readonly T[],
  limit: number,
  operation: (item: T, index: number) => Promise<R>,
): Promise<R[]> {
  if (!Number.isInteger(limit) || limit <= 0) {
    throw new RangeError("limit must be a positive integer");
  }
  const iterator = items.entries();
  const results: R[] = [];
  let failed = false;
  let failure: unknown;

  async function worker(): Promise<void> {
    while (!failed) {
      const next = iterator.next();
      if (next.done) return;
      const [index, item] = next.value;
      try {
        results[index] = await operation(item, index);
      } catch (error) {
        if (!failed) {
          failed = true;
          failure = error;
        }
      }
    }
  }

  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, worker));
  if (failed) throw failure;
  return results;
}
```

#### 97. Implement a typed grouping helper without stringifying keys.

Tags: #GroupingExercise #CompanyUnverified #AmazonRelevant

I preserve the key function's output type in a Map and append each item to its group. This avoids implicit string conversion and retains insertion order under Map semantics. Object keys still use identity, so callers needing business equality should return a stable identifier rather than construct a fresh object for each record.

The implementation materializes all groups and is therefore not bounded-memory for an unbounded stream. I test empty input, repeated keys, object identity, and original-record preservation. A runtime key function can still throw, and external data needs validation before grouping. Generics relate the types but do not provide either domain validation or duplicate-record policy.

```typescript
function groupBy<T, K>(items: Iterable<T>, keyOf: (item: T) => K): Map<K, T[]> {
  const groups = new Map<K, T[]>();
  for (const item of items) {
    const key = keyOf(item);
    const group = groups.get(key);
    if (group) group.push(item);
    else groups.set(key, [item]);
  }
  return groups;
}
```

#### 98. Implement exhaustive handling for a job result union.

Tags: #ExhaustivenessExercise #CompanyUnverified #AmazonRelevant

I define variants with a literal state and require the appropriate data in each one. An assertNever helper makes a missing checked variant visible when the default branch receives something other than never. It also fails explicitly if invalid unchecked data reaches the branch at runtime.

I test every current variant, then add a temporary variant during type verification to confirm the compiler exposes the unhandled case. Runtime input must still be parsed before relying on this union. I do not use an assertion to force the default argument to never because that would hide the exact regression the helper is intended to detect.

```typescript
type JobResult =
  | { state: "pending" }
  | { state: "success"; count: number }
  | { state: "failure"; message: string };

function assertNever(value: never): never {
  throw new Error("unexpected job state");
}

function describeJob(result: JobResult): string {
  switch (result.state) {
    case "pending": return "Waiting";
    case "success": return `Processed ${result.count}`;
    case "failure": return result.message;
    default: return assertNever(result);
  }
}
```

#### 99. Design a typed client for a customer API that sometimes times out.

Tags: #APIClientScenario #CompanyUnverified #AmazonRelevant

I define the transport contract and parse unknown responses into validated domain data. I configure appropriate deadlines, pool limits, credentials, and safe diagnostics, then classify failures into actionable categories. The caller should distinguish invalid input, denied access, a transient dependency issue, and an uncertain write outcome.

Retries use bounded attempts and an overall budget, with idempotency or reconciliation for side effects. The types describe these outcomes but do not create the guarantees by themselves. I test malformed payloads, failures after remote success, quota responses, cancellation, and old contract versions. Target-environment connectivity is validated early rather than inferred from a developer-machine request.

#### 100. How would you deliver a JavaScript or TypeScript customer pilot in one week?

Tags: #FDEPilot #CompanyUnverified #AmazonRelevant

I agree on one useful workflow, representative users, acceptance criteria, and the decision the pilot must support. I validate identity, data access, and target-environment constraints immediately, then build a thin path across interface, API, and persistence. I keep assumptions and mocked dependencies explicit rather than treating them as integration evidence.

I reserve time for user feedback, meaningful failure handling, the production build, deployment, and a basic operational handoff. Static checks and tests protect important boundaries, while measured task success establishes pilot value. I state remaining production gaps and their owners so a successful demonstration does not silently become an unsupported long-term customer system.

## Practice and review checklist

Practice ten questions at a time. Explain behavior before predicting output, name the runtime for scheduling questions, and justify type assumptions with evidence. For experience-based follow-ups, use real examples and distinguish your own work from the team's.

Before handing over a solution, check:

1. Are missing values, mutation, identity, and output semantics explicit?
2. Does runtime parsing support the static types being claimed?
3. Are concurrency, queues, connections, and retained output bounded where required?
4. Can an older response, duplicate request, timeout, or restart produce an incorrect effect?
5. Are permissions and sensitive operations enforced at a trusted boundary?
6. Does the actual build run under the supported module system and environment?
7. Do both runtime and type-level checks catch meaningful regressions?
8. Are diagnostics, deployment, recovery, and support ownership sufficient for the customer?

Continue with [full-stack engineering](../04-full-stack-engineering/README.md), [React frontend](../07-react-frontend/README.md), [backend APIs](../08-backend-apis/README.md), [system design](../03-system-design/README.md), and [customer deployment](../17-customer-deployment/README.md).

[genpact-report]: https://www.glassdoor.co.in/Interview/The-technical-interview-includes-questions-as-1-Lifecycle-of-angular-2-Directives-and-it-s-types-3-Building-block-of-a-QTN_8006907.htm
[goodlord-report]: https://www.glassdoor.co.uk/Interview/Explain-TypeScript-generics-and-regular-react-questions-QTN_7985237.htm
[alteryx-report]: https://www.glassdoor.com/Interview/I-chose-javascript-as-my-delevlopment-language-and-they-asked-me-to-create-debounce-based-function-I-created-one-using-set-QTN_8373900.htm
[ant-report]: https://www.glassdoor.com/Interview/Coding-Question-2-I-had-to-explain-the-difference-between-throttle-and-debounce-and-implement-both-from-scratch-The-thro-QTN_8283149.htm
[ayvo-report]: https://www.glassdoor.com/Interview/One-of-the-key-questions-was-about-implementing-stack-and-queue-data-structures-using-TypeScript-generic-classes-QTN_8273950.htm
