# 09 - JavaScript Theory Complete (Interview Q&A)

[<- 08](./08-System-Design-Patterns-Real-World.md) | [Index](./00-INDEX.md) | [Next -> Merged Q&A](./JavaScript-Theory-500-Merged-QA.md)

## Note
No code here by design. This file is theory-first for interview revision.

## Language Fundamentals

### 1) Is JavaScript interpreted or compiled?
Modern engines do both. JS is parsed and JIT-compiled at runtime for performance.

### 2) What does "dynamic typing" mean?
Variable types are checked at runtime, and a variable can hold values of different types over time.

### 3) What is weak typing in JS?
JS allows implicit type conversion (coercion), which can be useful but also error-prone.

### 4) What is immutability?
A value cannot be changed after creation. Primitives are immutable; objects are mutable unless controlled.

### 5) What are side effects?
Any operation that changes state outside function scope (I/O, mutating globals, DOM writes, network calls).

### 6) What is pure function?
Given same input, always same output, with no side effects.

### 7) What is idempotency?
Running same operation multiple times has same effect as running once (important in APIs and retries).

### 8) What is referential transparency?
Expression can be replaced with its value without changing program behavior.

## Execution Model

### 9) What is execution context?
Internal environment created when code runs, containing scope, variables, and `this`.

### 10) What is call stack?
LIFO structure tracking function calls. Stack overflow happens with too-deep recursion.

### 11) What is memory heap?
Region where reference data (objects/functions) is allocated dynamically.

### 12) What is event loop?
Mechanism that coordinates call stack, task queues, and host APIs to schedule async callbacks.

### 13) What are microtasks?
High-priority async tasks (`Promise` callbacks, mutation observer) processed before next macrotask.

### 14) What are macrotasks?
Tasks like timers, UI events, I/O callbacks, and message events.

### 15) Why can async code still block UI?
If callback itself does heavy synchronous work, it blocks main thread despite async scheduling.

## Scope, Closures, and `this`

### 16) What is lexical scope?
Scope determined by where code is written, not where function is called.

### 17) What is closure used for in practice?
Data privacy, memoization, currying, event handlers, and factory functions.

### 18) What is scope chain?
Lookup path from current scope to parent scopes until global scope.

### 19) What is global scope pollution?
Too many globals causing collisions and hard-to-debug coupling.

### 20) What controls `this` value?
Call-site rules: default, implicit object call, explicit (`call/apply/bind`), constructor call.

### 21) Why is arrow `this` special?
Arrow functions capture lexical `this` from enclosing scope and do not rebind.

## Objects and Prototypes

### 22) What is prototype chain?
Inheritance lookup chain where engine searches properties/methods up linked prototypes.

### 23) Why is JS inheritance prototype-based?
Objects inherit directly from objects rather than class-only inheritance model.

### 24) Are classes in JS real classes?
They are syntactic sugar over prototype behavior with cleaner syntax.

### 25) Difference between composition and inheritance?
Composition combines small units ("has-a"), inheritance extends base type ("is-a").
In JS architecture, composition is often preferred for flexibility.

### 26) What is property descriptor?
Metadata controlling property behavior (`writable`, `enumerable`, `configurable`, getter/setter).

### 27) What is object identity vs equality?
Objects are equal by reference identity, not structural value by default.

## Async, Promises, and Concurrency

### 28) Why were promises introduced?
To avoid callback pyramid issues and standardize async error propagation.

### 29) What is promise chaining?
Sequential async steps where each `.then` returns value/promise for next step.

### 30) How do errors propagate in promise chains?
Thrown errors or rejected promises skip to nearest rejection handler.

### 31) Is `async/await` faster than promises?
Not inherently; it improves readability. Runtime performance depends on workload.

### 32) What is concurrency vs parallelism in JS context?
Concurrency: managing multiple in-flight operations.
Parallelism: truly simultaneous execution (workers, multi-core, external systems).

### 33) What is cancellation challenge in promises?
Promises are not cancelable by default; you need external cancellation mechanisms.

## Browser and Web Platform

### 34) What is same-origin policy?
Security boundary limiting cross-origin access by default.

### 35) What is CORS preflight?
Browser sends OPTIONS request to ask server if actual cross-origin request is allowed.

### 36) What is CSP?
Content Security Policy restricts allowed script/style/resource origins to reduce XSS risk.

### 37) What is event delegation and why useful?
Attach one listener to parent to handle many dynamic children, reducing memory and setup cost.

### 38) What is reflow and why expensive?
Layout recalculation across DOM tree; frequent layout thrashing hurts performance.

### 39) Difference between session and persistent storage?
Session storage is tab-lifetime; local storage persists until cleared.

### 40) Why are cookies sensitive?
Automatically sent with requests, so incorrect flags can expose session risks.

## Modules and Build Concepts

### 41) Why modules matter?
Encapsulation, explicit dependencies, reuse, testability, and maintainable architecture.

### 42) What is tree shaking dependency on?
Static module graph (ESM) and side-effect analysis by bundler.

### 43) Why code splitting helps?
Loads only required chunks, reducing initial bundle size and faster startup.

### 44) What is transpilation trade-off?
Better compatibility but potentially larger output and less native modern syntax.

### 45) What are source maps?
Mappings from transformed/minified code back to original source for debugging.

## Performance Theory

### 46) What is critical rendering path?
Steps browser uses to convert HTML/CSS/JS into pixels on screen.

### 47) Difference between CPU-bound and I/O-bound?
CPU-bound: heavy computation bottleneck.
I/O-bound: waiting on network/disk/external services.

### 48) Why is Big-O not whole story?
Constants, memory locality, input shape, and runtime engine optimizations also matter.

### 49) What is memoization trade-off?
Faster repeat lookups at cost of extra memory and cache invalidation complexity.

### 50) Why avoid unnecessary object churn?
Excess allocations increase GC pressure and can create UI jank.

## Security Theory

### 51) What is XSS?
Attacker injects malicious script into trusted pages.

### 52) What is CSRF?
Attacker tricks user browser into sending authenticated unwanted actions.

### 53) Why not trust client-side validation?
Clients are controllable by attackers; server-side validation is mandatory.

### 54) What is principle of least privilege?
Grant minimum required access to reduce blast radius.

### 55) Why avoid `eval`?
It executes arbitrary code, hurts optimization, and creates major security risks.

## Node.js and Backend Theory

### 56) Is Node.js multi-threaded?
Event loop runs JS on one main thread, with thread pool and system-level concurrency for async tasks.

### 57) What is libuv role?
Provides event loop, async I/O abstraction, and thread pool.

### 58) What is backpressure?
Consumer cannot keep up with producer rate; flow control prevents memory blowups.

### 59) Why streams are useful?
Process data chunk-by-chunk with lower memory usage and better latency.

### 60) What is middleware pattern?
Pipeline of request/response handlers, each able to process and pass control.

## Architecture and Design

### 61) What is coupling and cohesion?
Low coupling and high cohesion usually lead to maintainable systems.

### 62) What is inversion of control?
Framework/container controls flow and injects dependencies.

### 63) What is dependency injection benefit?
Improves testability, modularity, and replaceability.

### 64) What is eventual consistency?
Distributed systems converge over time instead of instant consistency.

### 65) What is CAP theorem (high level)?
In distributed data systems under partition, you trade between consistency and availability.

## Testing and Quality

### 66) Unit test vs integration test?
Unit isolates small behavior; integration validates collaboration between components.

### 67) Why mock selectively?
Too much mocking hides real integration bugs; too little can make tests flaky/slow.

### 68) What is flaky test?
Test that passes/fails inconsistently without code changes.

### 69) Why test pyramid concept?
Many fast unit tests, fewer integration tests, minimal end-to-end tests for balanced confidence.

### 70) What is regression?
Previously working behavior breaks after changes.

## Senior Interview Meta Questions

### 71) How do you debug production issue?
Reproduce, isolate scope, gather logs/metrics/traces, form hypothesis, validate fix, add guardrails.

### 72) How do you prioritize performance work?
Measure baseline, identify bottleneck, optimize highest impact path first, re-measure.

### 73) How do you handle breaking changes in APIs?
Versioning, deprecation window, communication, migration docs, and observability.

### 74) How do you reduce technical debt safely?
Incremental refactor with tests, feature flags, and clear rollback strategy.

### 75) How do you review PRs effectively?
Validate correctness, edge cases, security/perf impact, readability, and long-term maintainability.
