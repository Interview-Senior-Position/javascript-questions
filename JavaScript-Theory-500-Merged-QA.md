# JavaScript Theory 500 - Merged Q&A

[Index](./00-INDEX.md)

This file merges all 500 questions and answers in one place.
Each item has:
- **Q:** Interview question
- **Answer:** concise interview-ready answer with why it matters

---

## A) Core Language (1-70)

### 1) What makes JavaScript multi-paradigm?
- **Answer:** JS supports procedural, OOP, and functional styles. Why it matters: helps avoid real bugs and improves code quality.

### 2) Why is JS called prototype-based?
- **Answer:** Inheritance is via prototype linkage between objects. Why it matters: helps avoid real bugs and improves code quality.

### 3) How is dynamic typing both strength and weakness?
- **Answer:** Flexible modeling is easy; runtime type bugs are easier too. Why it matters: helps avoid real bugs and improves code quality.

### 4) What is coercion and when is it dangerous?
- **Answer:** Automatic type conversion by operators/runtime. Why it matters: helps avoid real bugs and improves code quality.

### 5) Why prefer strict equality in interviews?
- **Answer:** `===` avoids surprising coercion behavior. Why it matters: helps avoid real bugs and improves code quality.

```js
console.log(5 === "5"); // false
console.log(5 == "5");  // true
```

### 6) What is temporal dead zone conceptually?
- **Answer:** TDZ is the pre-init region for `let`/`const`. Why it matters: helps avoid real bugs and improves code quality.

### 7) Why does `typeof null` return `"object"`?
- **Answer:** Historical language bug preserved for compatibility. Why it matters: helps avoid real bugs and improves code quality.

### 8) What is value vs reference identity?
- **Answer:** Value equality checks content; reference checks same object identity. Why it matters: helps avoid real bugs and improves code quality.

### 9) Why are primitives immutable?
- **Answer:** Primitive operations return new values, not in-place mutation. Why it matters: helps avoid real bugs and improves code quality.

### 10) What does boxing/unboxing mean in JS?
- **Answer:** Primitive wrappers temporarily expose object-like methods. Why it matters: helps avoid real bugs and improves code quality.

### 11) What is the role of wrappers like `Number`, `String`?
- **Answer:** They provide methods/properties for primitive values. Why it matters: helps avoid real bugs and improves code quality.

### 12) What is `NaN` semantic meaning?
- **Answer:** It denotes invalid numeric result. Why it matters: helps avoid real bugs and improves code quality.

### 13) Why is `NaN !== NaN`?
- **Answer:** `NaN` is unequal to every value, including itself. Why it matters: helps avoid real bugs and improves code quality.

### 14) What is the difference between `isNaN` and `Number.isNaN`?
- **Answer:** `isNaN` coerces; `Number.isNaN` is strict. Why it matters: helps avoid real bugs and improves code quality.

### 15) What is `Object.is` and why use it?
- **Answer:** It uses same-value semantics (`NaN` equal, `+0/-0` distinct). Why it matters: helps avoid real bugs and improves code quality.

### 16) What is signed zero (`+0`, `-0`)?
- **Answer:** Positive and negative zero are distinct IEEE values. Why it matters: helps avoid real bugs and improves code quality.

```js
console.log(Object.is(+0, -0)); // false
console.log(+0 === -0); // true
```

### 17) Why can floating point math be imprecise?
- **Answer:** Binary floating format cannot exactly represent many decimals. Why it matters: helps avoid real bugs and improves code quality.

### 18) What is IEEE-754 in one line?
- **Answer:** Standard binary floating-point representation format. Why it matters: helps avoid real bugs and improves code quality.

### 19) What is bigint and when to use it?
- **Answer:** Use bigint for integers beyond safe-number range. Why it matters: helps avoid real bugs and improves code quality.

### 20) Why avoid mixing bigint and number directly?
- **Answer:** They are different numeric domains and not auto-mixed. Why it matters: helps avoid real bugs and improves code quality.

### 21) What are symbols best suited for?
- **Answer:** Unique, collision-resistant property keys and metadata. Why it matters: helps avoid real bugs and improves code quality.

### 22) What is the global object in browser vs Node?
- **Answer:** Browser: `window`; Node: `globalThis`/`global`. Why it matters: helps avoid real bugs and improves code quality.

### 23) What is global scope leakage?
- **Answer:** Accidental globals create hidden coupling and conflicts. Why it matters: helps avoid real bugs and improves code quality.

### 24) Why is `"use strict"` still relevant?
- **Answer:** It catches silent errors and disallows risky patterns. Why it matters: helps avoid real bugs and improves code quality.

### 25) What is lexical grammar in JS parsing?
- **Answer:** Rules defining valid tokens and source structure. Why it matters: helps avoid real bugs and improves code quality.

### 26) What are reserved words and contextual keywords?
- **Answer:** Reserved words cannot be identifiers in specific contexts. Why it matters: helps avoid real bugs and improves code quality.

### 27) What is automatic semicolon insertion risk?
- **Answer:** ASI can insert semicolons in unintended places. Why it matters: helps avoid real bugs and improves code quality.

### 28) Why can newline placement change meaning?
- **Answer:** Some tokens are line-terminator sensitive. Why it matters: helps avoid real bugs and improves code quality.

### 29) What is expression vs statement?
- **Answer:** Expression produces value; statement performs action. Why it matters: helps avoid real bugs and improves code quality.

### 30) What is short-circuit evaluation?
- **Answer:** Logical operators stop when result is already determined. Why it matters: helps avoid real bugs and improves code quality.

### 31) What is nullish coalescing motivation?
- **Answer:** To default only on `null`/`undefined`. Why it matters: helps avoid real bugs and improves code quality.

### 32) Why `||` is not always replacement for `??`?
- **Answer:** `||` also treats `0`, `""`, `false` as missing. Why it matters: helps avoid real bugs and improves code quality.

### 33) What is optional chaining behavior on nullish paths?
- **Answer:** It short-circuits and returns `undefined` on nullish receiver. Why it matters: helps avoid real bugs and improves code quality.

### 34) Why can destructuring throw at runtime?
- **Answer:** Destructuring nullish values throws TypeError. Why it matters: helps avoid real bugs and improves code quality.

### 35) What is default parameter evaluation timing?
- **Answer:** Defaults evaluate at call time, left-to-right. Why it matters: helps avoid real bugs and improves code quality.

### 36) How does rest parameter differ from `arguments`?
- **Answer:** Rest is real array; `arguments` is array-like object. Why it matters: helps avoid real bugs and improves code quality.

### 37) Why is `arguments` array-like not array?
- **Answer:** It lacks full array prototype methods. Why it matters: helps avoid real bugs and improves code quality.

### 38) What is spread shallow-copy behavior?
- **Answer:** It copies top level only, nested refs remain shared. Why it matters: helps avoid real bugs and improves code quality.

### 39) What is trailing comma practical value?
- **Answer:** Cleaner diffs and easier reordering of items. Why it matters: helps avoid real bugs and improves code quality.

### 40) What are template literal tagged functions?
- **Answer:** Tags transform template parts before final string creation. Why it matters: helps avoid real bugs and improves code quality.

### 41) What is truthy/falsy interview expectation?
- **Answer:** Know the falsy set and coercion implications. Why it matters: helps avoid real bugs and improves code quality.

### 42) Why empty array is truthy?
- **Answer:** Arrays are objects, and all objects are truthy. Why it matters: helps avoid real bugs and improves code quality.

```js
if ([]) console.log("Array is truthy");
```

### 43) Why empty object is truthy?
- **Answer:** Objects are truthy regardless of emptiness. Why it matters: helps avoid real bugs and improves code quality.

### 44) What is object literal shorthand?
- **Answer:** `{x}` equals `{x: x}` shorthand. Why it matters: helps avoid real bugs and improves code quality.

### 45) What is computed property name?
- **Answer:** Dynamic key expressions in object literals. Why it matters: helps avoid real bugs and improves code quality.

### 46) What is property key coercion rule?
- **Answer:** Non-symbol keys are coerced to strings. Why it matters: helps avoid real bugs and improves code quality.

### 47) What is enumeration order in objects?
- **Answer:** Integer-like keys first, then insertion-ordered strings, then symbols. Why it matters: helps avoid real bugs and improves code quality.

### 48) What does `delete` actually do?
- **Answer:** Removes object property (if configurable). Why it matters: helps avoid real bugs and improves code quality.

### 49) Why deleting array index is usually bad?
- **Answer:** It creates holes and keeps array length semantics awkward. Why it matters: helps avoid real bugs and improves code quality.

### 50) Difference between sparse and dense arrays?
- **Answer:** Sparse arrays have missing indices (holes). Why it matters: helps avoid real bugs and improves code quality.

### 51) What is holey array performance impact?
- **Answer:** Holey arrays often deoptimize array operations. Why it matters: helps avoid real bugs and improves code quality.

### 52) What is iterable protocol concept?
- **Answer:** Interface for values that can be looped (`Symbol.iterator`). Why it matters: helps avoid real bugs and improves code quality.

### 53) What is iterator protocol concept?
- **Answer:** `next()` returns `{ value, done }`. Why it matters: helps avoid real bugs and improves code quality.

### 54) How does `for...of` differ from `for...in`?
- **Answer:** `for...of` iterates values; `for...in` iterates keys. Why it matters: helps avoid real bugs and improves code quality.

```js
for (const v of [10, 20]) console.log(v);
const obj = {a: 1};
for (const k in obj) console.log(k);
```

### 55) Why avoid `for...in` on arrays?
- **Answer:** It iterates enumerable keys, including inherited ones. Why it matters: helps avoid real bugs and improves code quality.

### 56) What is `in` operator checking?
- **Answer:** Property existence in object/prototype chain. Why it matters: helps avoid real bugs and improves code quality.

### 57) What is `instanceof` checking?
- **Answer:** Whether prototype chain includes constructor prototype. Why it matters: helps avoid real bugs and improves code quality.

### 58) Why can `instanceof` fail across realms?
- **Answer:** Different globals mean different constructor identities. Why it matters: helps avoid real bugs and improves code quality.

### 59) What is "realm" in JS?
- **Answer:** Separate global execution environment (window/iframe/vm). Why it matters: helps avoid real bugs and improves code quality.

### 60) What is same-value-zero equality?
- **Answer:** Equality mode where `NaN` equals `NaN`, zeros treated equal. Why it matters: helps avoid real bugs and improves code quality.

### 61) Why does `Set` use same-value-zero?
- **Answer:** Better membership semantics for numeric edge cases. Why it matters: helps avoid real bugs and improves code quality.

### 62) What is `void` operator use case?
- **Answer:** Force expression to evaluate to `undefined`. Why it matters: helps avoid real bugs and improves code quality.

### 63) What is comma operator and why uncommon?
- **Answer:** Evaluates multiple expressions; returns last value. Why it matters: helps avoid real bugs and improves code quality.

### 64) What is labeled statement in JS?
- **Answer:** Rare control-flow label for nested loop breaks/continues. Why it matters: helps avoid real bugs and improves code quality.

### 65) What is dead code elimination dependency?
- **Answer:** Static analyzable code and no unknown side effects. Why it matters: helps avoid real bugs and improves code quality.

### 66) What is constant folding?
- **Answer:** Compiler precomputes constant expressions. Why it matters: helps avoid real bugs and improves code quality.

### 67) What makes code JIT-friendly in general?
- **Answer:** Stable shapes/types and predictable code paths help. Why it matters: helps avoid real bugs and improves code quality.

### 68) What patterns deoptimize engine optimizations?
- **Answer:** Hidden class churn, polymorphism, dynamic deletes, `eval`. Why it matters: helps avoid real bugs and improves code quality.

### 69) Why mutation-heavy code can hurt predictability?
- **Answer:** Harder optimization and more side-effect bugs. Why it matters: helps avoid real bugs and improves code quality.

### 70) What is defensive programming in JS?
- **Answer:** Validate assumptions and handle edge/failure paths explicitly. Why it matters: helps avoid real bugs and improves code quality.

## B) Scope, Closures, and `this` (71-130)

### 71) What is lexical environment record?
- **Answer:** Internal structure storing bindings for a scope. Why it matters: helps avoid real bugs and improves code quality.

### 72) How do nested scopes resolve identifiers?
- **Answer:** Engine walks current then outer lexical scopes. Why it matters: helps avoid real bugs and improves code quality.

### 73) What is shadowing and when harmful?
- **Answer:** Inner variable hides outer variable; can confuse intent. Why it matters: helps avoid real bugs and improves code quality.

### 74) What is closure memory retention?
- **Answer:** Closed-over variables stay alive while referenced. Why it matters: helps avoid real bugs and improves code quality.

### 75) How do closures cause leaks unintentionally?
- **Answer:** Retained closures can keep large objects reachable. Why it matters: helps avoid real bugs and improves code quality.

### 76) Why closures are central to module pattern?
- **Answer:** They encapsulate private state without exposing internals. Why it matters: helps avoid real bugs and improves code quality.

### 77) What is function declaration instantiation?
- **Answer:** Hoisting pass creates bindings before execution phase. Why it matters: helps avoid real bugs and improves code quality.

### 78) Why function declarations hoist differently than `let`?
- **Answer:** Function declarations initialize early; `let` stays in TDZ. Why it matters: helps avoid real bugs and improves code quality.

### 79) What is block-level function semantics?
- **Answer:** Engine behavior varies by strict/sloppy mode and block. Why it matters: helps avoid real bugs and improves code quality.

### 80) How does `this` resolve in non-strict default call?
- **Answer:** In sloppy mode, default `this` becomes global object. Why it matters: helps avoid real bugs and improves code quality.

```js
function f() { return this; }
console.log(f()); // global in non-strict mode
```

### 81) How does strict mode change default `this`?
- **Answer:** In strict mode, default `this` is `undefined`. Why it matters: helps avoid real bugs and improves code quality.

### 82) What is implicit binding rule?
- **Answer:** Method call sets `this` to receiver object. Why it matters: helps avoid real bugs and improves code quality.

### 83) What is explicit binding precedence?
- **Answer:** Explicit `call/apply/bind` beats implicit binding. Why it matters: helps avoid real bugs and improves code quality.

### 84) What is hard binding?
- **Answer:** Permanently binding `this` via wrapper (`bind`). Why it matters: helps avoid real bugs and improves code quality.

### 85) How does `new` binding override others?
- **Answer:** Constructor invocation with `new` takes precedence. Why it matters: helps avoid real bugs and improves code quality.

### 86) Why arrow functions ignore `call/apply/bind` for `this`?
- **Answer:** Arrow `this` is lexical and cannot be rebound. Why it matters: helps avoid real bugs and improves code quality.

```js
const obj = {x: 1, f: () => this.x};
console.log(obj.f()); // not obj.x
```

### 87) When should arrow functions be avoided?
- **Answer:** Avoid for object methods needing dynamic `this`. Why it matters: helps avoid real bugs and improves code quality.

### 88) Why method extraction often breaks `this`?
- **Answer:** Detached method loses receiver context. Why it matters: helps avoid real bugs and improves code quality.

### 89) What is `super` resolution basis?
- **Answer:** `super` resolves via method’s home object prototype. Why it matters: helps avoid real bugs and improves code quality.

### 90) What is `new.target`?
- **Answer:** Meta-property indicating constructor invocation target. Why it matters: helps avoid real bugs and improves code quality.

### 91) What is function `name` property relevance?
- **Answer:** Useful for stack traces and diagnostics. Why it matters: helps avoid real bugs and improves code quality.

### 92) What is function `length` property?
- **Answer:** Number of declared positional parameters. Why it matters: helps avoid real bugs and improves code quality.

### 93) What is self-invoking function historical use?
- **Answer:** Historically used to create private scope immediately. Why it matters: helps avoid real bugs and improves code quality.

### 94) Why IIFE less needed with modules?
- **Answer:** Modules already provide file-level private scope. Why it matters: helps avoid real bugs and improves code quality.

### 95) What is recursion base case importance?
- **Answer:** Stops recursion and prevents infinite calls. Why it matters: helps avoid real bugs and improves code quality.

```js
function countdown(n){
  if (n === 0) return;
  countdown(n - 1);
}
```

### 96) What is tail call optimization status in JS?
- **Answer:** Proper TCO is not broadly available in engines. Why it matters: helps avoid real bugs and improves code quality.

### 97) What is call stack size risk in recursion?
- **Answer:** Deep recursion can overflow call stack. Why it matters: helps avoid real bugs and improves code quality.

### 98) Why iterative solutions may be safer?
- **Answer:** Iteration avoids stack-growth limits. Why it matters: helps avoid real bugs and improves code quality.

### 99) What is currying conceptual benefit?
- **Answer:** Reuse and specialization through pre-filled arguments. Why it matters: helps avoid real bugs and improves code quality.

### 100) What is partial application difference from currying?
- **Answer:** Partial fixes some args; currying transforms arity to unary chain. Why it matters: helps avoid real bugs and improves code quality.

### 101) What is point-free style trade-off?
- **Answer:** Can be elegant but less readable for teams. Why it matters: helps avoid real bugs and improves code quality.

### 102) What are higher-order functions?
- **Answer:** Functions taking/returning functions. Why it matters: helps avoid real bugs and improves code quality.

### 103) What is callback inversion of control risk?
- **Answer:** Caller loses control over execution timing/errors. Why it matters: helps avoid real bugs and improves code quality.

### 104) What is callback hell root issue?
- **Answer:** Nested callbacks hurt flow and error handling. Why it matters: helps avoid real bugs and improves code quality.

### 105) Why named functions help debugging?
- **Answer:** Better stack traces and self-documenting intent. Why it matters: helps avoid real bugs and improves code quality.

### 106) What is closure over loop variable pitfall?
- **Answer:** Async loop closures captured shared `var` binding. Why it matters: helps avoid real bugs and improves code quality.

### 107) Why `let` fixed classic loop closure bug?
- **Answer:** `let` creates per-iteration binding. Why it matters: helps avoid real bugs and improves code quality.

### 108) What is memoized closure?
- **Answer:** Closure storing cache by input. Why it matters: helps avoid real bugs and improves code quality.

### 109) What is one-shot function (`once`) utility?
- **Answer:** Ensures function executes once. Why it matters: helps avoid real bugs and improves code quality.

### 110) What is lazy evaluation via closures?
- **Answer:** Defer expensive computation until needed. Why it matters: helps avoid real bugs and improves code quality.

### 111) What is encapsulation through closure vs class?
- **Answer:** Closures hide via scope; classes hide via fields/modifiers. Why it matters: helps avoid real bugs and improves code quality.

### 112) What is lexical `arguments` in arrows?
- **Answer:** Arrow functions have no own `arguments`. Why it matters: helps avoid real bugs and improves code quality.

### 113) What is default parameter scope nuance?
- **Answer:** Default initializers have their own parameter scope rules. Why it matters: helps avoid real bugs and improves code quality.

### 114) Why avoid mutating function parameters?
- **Answer:** Side effects and aliasing reduce predictability. Why it matters: helps avoid real bugs and improves code quality.

### 115) What is purity in function design?
- **Answer:** Easier testing, caching, and reasoning. Why it matters: helps avoid real bugs and improves code quality.

### 116) What is referential transparency in interviews?
- **Answer:** Replace expression with value safely. Why it matters: helps avoid real bugs and improves code quality.

### 117) What is function composition?
- **Answer:** Combining functions where output feeds next input. Why it matters: helps avoid real bugs and improves code quality.

### 118) What is pipeline style?
- **Answer:** Readable left-to-right function chaining style. Why it matters: helps avoid real bugs and improves code quality.

### 119) What is trampolining concept?
- **Answer:** Convert recursion to iterative thunk execution. Why it matters: helps avoid real bugs and improves code quality.

### 120) Why are side-effect boundaries useful?
- **Answer:** Keep effects near app edges for testability. Why it matters: helps avoid real bugs and improves code quality.

### 121) What is deterministic function?
- **Answer:** Same input always gives same output. Why it matters: helps avoid real bugs and improves code quality.

### 122) What is non-determinism in JS examples?
- **Answer:** Time, randomness, I/O, global mutable state. Why it matters: helps avoid real bugs and improves code quality.

### 123) What is idempotent function example?
- **Answer:** Calling repeatedly has same final effect. Why it matters: helps avoid real bugs and improves code quality.

### 124) What is command-query separation?
- **Answer:** Queries read; commands mutate. Why it matters: helps avoid real bugs and improves code quality.

### 125) Why avoid hidden dependencies?
- **Answer:** Hidden globals make behavior surprising and brittle. Why it matters: helps avoid real bugs and improves code quality.

### 126) What is temporal coupling?
- **Answer:** Correct order dependency between operations. Why it matters: helps avoid real bugs and improves code quality.

### 127) What is context leakage?
- **Answer:** Data/behavior escapes intended scope boundaries. Why it matters: helps avoid real bugs and improves code quality.

### 128) What is "this" poisoning in callbacks?
- **Answer:** Callback executes with unintended `this`. Why it matters: helps avoid real bugs and improves code quality.

### 129) What is `bind` memory/perf trade-off?
- **Answer:** `bind` allocates wrappers; can add overhead. Why it matters: helps avoid real bugs and improves code quality.

### 130) How to answer `this` in interviews crisply?
- **Answer:** State call-site rule + one clear example. Why it matters: helps avoid real bugs and improves code quality.

## C) Objects, Prototypes, Classes (131-190)

### 131) What is prototype chain lookup algorithm?
- **Answer:** Check own property, then walk prototype chain upward. Why it matters: helps avoid real bugs and improves code quality.

```js
const parent = {a: 1};
const child = Object.create(parent);
console.log(child.a); // from prototype
```

### 132) What is `[[Prototype]]` internal slot?
- **Answer:** Internal pointer to parent prototype object. Why it matters: helps avoid real bugs and improves code quality.

### 133) What is difference between own and inherited properties?
- **Answer:** Own lives on object; inherited lives on prototype. Why it matters: helps avoid real bugs and improves code quality.

### 134) Why `hasOwnProperty` can be unsafe directly?
- **Answer:** It can be shadowed/absent on null-prototype objects. Why it matters: helps avoid real bugs and improves code quality.

### 135) What is safer ownership check approach?
- **Answer:** Use `Object.hasOwn(obj, key)`. Why it matters: helps avoid real bugs and improves code quality.

### 136) What is property descriptor role?
- **Answer:** Defines configurability, writability, enumerability, accessors. Why it matters: helps avoid real bugs and improves code quality.

### 137) Why non-enumerable properties matter?
- **Answer:** Controls iteration, serialization visibility, API surface. Why it matters: helps avoid real bugs and improves code quality.

### 138) What is accessor property?
- **Answer:** Property defined by getter/setter functions. Why it matters: helps avoid real bugs and improves code quality.

### 139) What is data property?
- **Answer:** Property storing concrete value directly. Why it matters: helps avoid real bugs and improves code quality.

### 140) What is object extensibility?
- **Answer:** Whether new properties can be added. Why it matters: helps avoid real bugs and improves code quality.

### 141) Difference: preventExtensions vs seal vs freeze?
- **Answer:** preventExtensions blocks add; seal blocks add/remove; freeze blocks add/remove/write. Why it matters: helps avoid real bugs and improves code quality.

```js
const a = {x:1}; Object.preventExtensions(a);
const b = {x:1}; Object.seal(b);
const c = {x:1}; Object.freeze(c);
```

### 142) Why freeze is shallow?
- **Answer:** Nested objects remain mutable unless recursively frozen. Why it matters: helps avoid real bugs and improves code quality.

### 143) What is deep freeze challenge?
- **Answer:** Cycles and deep graphs make it non-trivial. Why it matters: helps avoid real bugs and improves code quality.

### 144) What is prototype pollution?
- **Answer:** Injecting properties into shared prototypes unexpectedly. Why it matters: helps avoid real bugs and improves code quality.

### 145) How can prototype pollution become security issue?
- **Answer:** Can alter trusted object behavior globally. Why it matters: helps avoid real bugs and improves code quality.

### 146) Why avoid assigning user input to object paths blindly?
- **Answer:** Attackers may write `__proto__`-like keys. Why it matters: helps avoid real bugs and improves code quality.

### 147) What is `Object.create(null)` use?
- **Answer:** Creates truly plain dictionary object. Why it matters: helps avoid real bugs and improves code quality.

### 148) Why dictionary objects may avoid prototype collisions?
- **Answer:** No inherited keys means fewer collisions. Why it matters: helps avoid real bugs and improves code quality.

### 149) What is `Map` vs object for hash maps?
- **Answer:** `Map` supports any key type and predictable iteration. Why it matters: helps avoid real bugs and improves code quality.

### 150) What is hidden class optimization idea?
- **Answer:** Engine’s internal object-shape optimization. Why it matters: helps avoid real bugs and improves code quality.

### 151) Why adding props in different order can hurt perf?
- **Answer:** Shape inconsistency can reduce optimization opportunities. Why it matters: helps avoid real bugs and improves code quality.

### 152) Why deleting props may deopt objects?
- **Answer:** Deletes can move object to slower dictionary mode. Why it matters: helps avoid real bugs and improves code quality.

### 153) What is monomorphic vs polymorphic inline cache?
- **Answer:** Monomorphic is one shape (fast); polymorphic many shapes (slower). Why it matters: helps avoid real bugs and improves code quality.

### 154) What is class field initialization timing?
- **Answer:** Instance fields initialize during construction. Why it matters: helps avoid real bugs and improves code quality.

### 155) What are private fields semantics?
- **Answer:** Truly private slots inaccessible outside class body. Why it matters: helps avoid real bugs and improves code quality.

### 156) Why private fields are not just naming convention?
- **Answer:** They’re enforced by language, not convention. Why it matters: helps avoid real bugs and improves code quality.

### 157) What is static field/method purpose?
- **Answer:** Shared class-level utilities/state. Why it matters: helps avoid real bugs and improves code quality.

### 158) What is class inheritance trade-off?
- **Answer:** Deep hierarchies increase coupling and fragility. Why it matters: helps avoid real bugs and improves code quality.

### 159) Why composition often beats inheritance in JS?
- **Answer:** Composition is easier to evolve/test. Why it matters: helps avoid real bugs and improves code quality.

### 160) What is mixin pattern?
- **Answer:** Reusable behavior objects mixed into types. Why it matters: helps avoid real bugs and improves code quality.

### 161) What is object delegation pattern?
- **Answer:** Object forwards behavior to delegated prototype. Why it matters: helps avoid real bugs and improves code quality.

### 162) What is factory function advantage over class sometimes?
- **Answer:** No `new`, easier closures, flexible composition. Why it matters: helps avoid real bugs and improves code quality.

### 163) What is `new` operator four-step model?
- **Answer:** Create obj, link prototype, bind `this`, return obj. Why it matters: helps avoid real bugs and improves code quality.

### 164) What if constructor explicitly returns object?
- **Answer:** That object replaces implicit instance return. Why it matters: helps avoid real bugs and improves code quality.

### 165) What is `instanceof` with custom prototype changes?
- **Answer:** Behavior changes because prototype chain changed. Why it matters: helps avoid real bugs and improves code quality.

### 166) What is `Symbol.hasInstance`?
- **Answer:** Customizes `instanceof` semantics. Why it matters: helps avoid real bugs and improves code quality.

### 167) What is `toStringTag`?
- **Answer:** Custom tag used by `Object.prototype.toString`. Why it matters: helps avoid real bugs and improves code quality.

### 168) What is `Symbol.iterator` use?
- **Answer:** Makes object iterable in `for...of`. Why it matters: helps avoid real bugs and improves code quality.

### 169) What is `Object.assign` caveat?
- **Answer:** Shallow copy and invokes getters. Why it matters: helps avoid real bugs and improves code quality.

### 170) What is structured clone concept?
- **Answer:** Deep copy algorithm for supported structured data. Why it matters: helps avoid real bugs and improves code quality.

### 171) What data types fail JSON clone approach?
- **Answer:** Functions, symbols, undefined nuances with JSON. Why it matters: helps avoid real bugs and improves code quality.

### 172) What is cyclic reference handling need?
- **Answer:** Deep cloning must track visited references. Why it matters: helps avoid real bugs and improves code quality.

### 173) Why deep copy can be expensive?
- **Answer:** Time/memory cost grows with object graph. Why it matters: helps avoid real bugs and improves code quality.

### 174) What is immutable update pattern?
- **Answer:** Return new objects instead of mutating existing. Why it matters: helps avoid real bugs and improves code quality.

### 175) What is persistent data structure concept?
- **Answer:** Immutable structures sharing unchanged sub-parts. Why it matters: helps avoid real bugs and improves code quality.

### 176) What is defensive copy?
- **Answer:** Copy input to prevent external mutation impact. Why it matters: helps avoid real bugs and improves code quality.

### 177) What is object spread order rule?
- **Answer:** Later spreads overwrite earlier keys. Why it matters: helps avoid real bugs and improves code quality.

### 178) How do getters execute during spread/assign?
- **Answer:** Accessors execute while reading source properties. Why it matters: helps avoid real bugs and improves code quality.

### 179) What is sealing API response object trade-off?
- **Answer:** Safety vs flexibility trade-off. Why it matters: helps avoid real bugs and improves code quality.

### 180) What is class transpilation caveat with Babel historically?
- **Answer:** Semantics/polyfills may differ from native behavior. Why it matters: helps avoid real bugs and improves code quality.

### 181) What is prototype method memory benefit?
- **Answer:** One shared method per prototype, not per instance. Why it matters: helps avoid real bugs and improves code quality.

### 182) What is method borrowing?
- **Answer:** Reusing method with different receiver. Why it matters: helps avoid real bugs and improves code quality.

### 183) What is duck typing?
- **Answer:** Behavior-based compatibility, not declared type. Why it matters: helps avoid real bugs and improves code quality.

### 184) What is structural vs nominal typing context?
- **Answer:** JS is mostly structural at runtime. Why it matters: helps avoid real bugs and improves code quality.

### 185) How does JS handle method overriding?
- **Answer:** Child property shadows parent method. Why it matters: helps avoid real bugs and improves code quality.

### 186) What is super-call requirement in derived constructor?
- **Answer:** Must call `super()` before using `this`. Why it matters: helps avoid real bugs and improves code quality.

### 187) What is enumerability impact on serialization?
- **Answer:** Non-enumerable fields won’t appear in many loops/serializers. Why it matters: helps avoid real bugs and improves code quality.

### 188) Why can `JSON.stringify` skip fields?
- **Answer:** It omits functions, symbols, undefined in objects. Why it matters: helps avoid real bugs and improves code quality.

### 189) What is replacer/reviver purpose?
- **Answer:** Customize serialization and parse transformation. Why it matters: helps avoid real bugs and improves code quality.

### 190) How to discuss OOP in JS interviews?
- **Answer:** Explain prototypes first, classes as syntax sugar. Why it matters: helps avoid real bugs and improves code quality.

## D) Async, Event Loop, Promises (191-260)

### 191) What is run-to-completion model?
- **Answer:** Current task runs fully before next task starts. Why it matters: helps avoid real bugs and improves code quality.

```js
console.log("A");
setTimeout(() => console.log("C"), 0);
console.log("B"); // A B C
```

### 192) Why no preemption in JS call stack?
- **Answer:** JS execution is cooperative, not preemptively interrupted. Why it matters: helps avoid real bugs and improves code quality.

### 193) What is starvation in microtask-heavy loops?
- **Answer:** Continuous high-priority tasks delaying lower-priority work. Why it matters: helps avoid real bugs and improves code quality.

### 194) Why can unbounded microtasks freeze UI?
- **Answer:** Loop keeps draining microtasks before rendering/macrotasks. Why it matters: helps avoid real bugs and improves code quality.

### 195) What is promise state machine?
- **Answer:** pending -> fulfilled/rejected terminal states. Why it matters: helps avoid real bugs and improves code quality.

### 196) Difference between resolved and fulfilled?
- **Answer:** Resolved can be locked to another promise; fulfilled is successful final state. Why it matters: helps avoid real bugs and improves code quality.

### 197) What is thenable assimilation?
- **Answer:** Promise adopts thenable’s eventual state. Why it matters: helps avoid real bugs and improves code quality.

### 198) Why promise callbacks are always async?
- **Answer:** To ensure consistent ordering semantics. Why it matters: helps avoid real bugs and improves code quality.

```js
Promise.resolve().then(() => console.log("later"));
console.log("now");
```

### 199) What is job queue ordering guarantee?
- **Answer:** Microtasks run FIFO after current stack. Why it matters: helps avoid real bugs and improves code quality.

### 200) What is unhandled rejection risk?
- **Answer:** Silent async failures and unstable process behavior. Why it matters: helps avoid real bugs and improves code quality.

### 201) How do environments treat unhandled rejections differently?
- **Answer:** Browsers log warnings; Node policy depends on version/config. Why it matters: helps avoid real bugs and improves code quality.

### 202) What is async function return type always?
- **Answer:** Always a Promise. Why it matters: helps avoid real bugs and improves code quality.

### 203) Why `await` on non-promise still yields?
- **Answer:** `await` wraps value in resolved promise and yields turn. Why it matters: helps avoid real bugs and improves code quality.

### 204) What is top-level await impact?
- **Answer:** Module execution can pause dependency graph. Why it matters: helps avoid real bugs and improves code quality.

### 205) What is sequential await anti-pattern?
- **Answer:** Serial waits when tasks could run concurrently. Why it matters: helps avoid real bugs and improves code quality.

### 206) What is fan-out/fan-in concurrency pattern?
- **Answer:** Start many tasks, join results later. Why it matters: helps avoid real bugs and improves code quality.

### 207) What is bounded concurrency?
- **Answer:** Limit parallel tasks to safe resource bounds. Why it matters: helps avoid real bugs and improves code quality.

### 208) What is backoff strategy?
- **Answer:** Retry delay increases each attempt. Why it matters: helps avoid real bugs and improves code quality.

### 209) What is jitter and why add it?
- **Answer:** Randomness prevents synchronized retry spikes. Why it matters: helps avoid real bugs and improves code quality.

### 210) What is circuit breaker concept?
- **Answer:** Stops repeated calls to failing dependency. Why it matters: helps avoid real bugs and improves code quality.

### 211) What is timeout wrapper necessity?
- **Answer:** Prevents hanging requests consuming resources. Why it matters: helps avoid real bugs and improves code quality.

### 212) Why cancellation matters in UX?
- **Answer:** Avoid stale work and wasted bandwidth/CPU. Why it matters: helps avoid real bugs and improves code quality.

### 213) What is AbortController role?
- **Answer:** Standard cancellation signal for abortable APIs. Why it matters: helps avoid real bugs and improves code quality.

### 214) What is race condition in async JS?
- **Answer:** Outcome depends on unpredictable completion timing. Why it matters: helps avoid real bugs and improves code quality.

### 215) What is lost update problem?
- **Answer:** Concurrent writes overwrite each other unexpectedly. Why it matters: helps avoid real bugs and improves code quality.

### 216) What is mutex concept in single-threaded async code?
- **Answer:** Serialize critical section across async boundaries. Why it matters: helps avoid real bugs and improves code quality.

### 217) What is queue-based serialization?
- **Answer:** Process operations one-at-a-time via queue. Why it matters: helps avoid real bugs and improves code quality.

### 218) What is promise pooling?
- **Answer:** Reuse fixed workers for many async tasks. Why it matters: helps avoid real bugs and improves code quality.

### 219) Difference: all vs allSettled strategic use?
- **Answer:** `all` fail-fast; `allSettled` collects every outcome. Why it matters: helps avoid real bugs and improves code quality.

### 220) Difference: race vs any strategic use?
- **Answer:** `race` first settle; `any` first success. Why it matters: helps avoid real bugs and improves code quality.

### 221) What is `finally` subtle behavior with returns?
- **Answer:** `finally` runs always; returned rejection/throw overrides prior result. Why it matters: helps avoid real bugs and improves code quality.

### 222) What is promise chaining flattening?
- **Answer:** Returned promises are unwrapped automatically. Why it matters: helps avoid real bugs and improves code quality.

### 223) What is error swallowing anti-pattern?
- **Answer:** Catching without rethrow/handling masks failures. Why it matters: helps avoid real bugs and improves code quality.

### 224) Why `try/catch` scope around await matters?
- **Answer:** Catch only wraps awaited code in its scope. Why it matters: helps avoid real bugs and improves code quality.

### 225) What is callback-to-promise bridging?
- **Answer:** Wrap callback APIs into promises for composability. Why it matters: helps avoid real bugs and improves code quality.

### 226) What is promisify concept?
- **Answer:** Convert Node-style callbacks to Promise APIs. Why it matters: helps avoid real bugs and improves code quality.

### 227) What is event emitter backpressure issue?
- **Answer:** Fast producers can overwhelm listeners without flow control. Why it matters: helps avoid real bugs and improves code quality.

### 228) Why async stack traces can be confusing?
- **Answer:** Async boundaries break linear call history. Why it matters: helps avoid real bugs and improves code quality.

### 229) What are long tasks in browser?
- **Answer:** >50ms main-thread tasks harming responsiveness. Why it matters: helps avoid real bugs and improves code quality.

### 230) What is cooperative yielding?
- **Answer:** Split work and yield to event loop. Why it matters: helps avoid real bugs and improves code quality.

### 231) What is message channel scheduling concept?
- **Answer:** Lightweight task scheduling via channel messages. Why it matters: helps avoid real bugs and improves code quality.

### 232) What is `queueMicrotask` use case?
- **Answer:** Queue microtask without creating a Promise. Why it matters: helps avoid real bugs and improves code quality.

### 233) What is ordering between `setTimeout` and `Promise.then`?
- **Answer:** Promise callback runs before timeout callback. Why it matters: helps avoid real bugs and improves code quality.

```js
setTimeout(() => console.log("timeout"), 0);
Promise.resolve().then(() => console.log("promise"));
```

### 234) Why `setTimeout(...,0)` not immediate?
- **Answer:** It waits for current stack + microtasks. Why it matters: helps avoid real bugs and improves code quality.

### 235) What is minimum timer clamping?
- **Answer:** Browsers enforce minimum delays in some contexts. Why it matters: helps avoid real bugs and improves code quality.

### 236) What is frame budget in 60fps terms?
- **Answer:** ~16.7ms per frame for smooth 60fps. Why it matters: helps avoid real bugs and improves code quality.

### 237) What is requestAnimationFrame purpose?
- **Answer:** Schedule visual updates before next repaint. Why it matters: helps avoid real bugs and improves code quality.

### 238) What is requestIdleCallback trade-off?
- **Answer:** Runs when browser is idle; timing is non-deterministic. Why it matters: helps avoid real bugs and improves code quality.

### 239) What is task chunking?
- **Answer:** Break heavy work into smaller scheduled pieces. Why it matters: helps avoid real bugs and improves code quality.

### 240) What is batching async updates?
- **Answer:** Group updates to reduce churn/re-renders. Why it matters: helps avoid real bugs and improves code quality.

### 241) What is debounce conceptual guarantee?
- **Answer:** Fires after inactivity window. Why it matters: helps avoid real bugs and improves code quality.

### 242) What is throttle conceptual guarantee?
- **Answer:** Fires at most once per interval. Why it matters: helps avoid real bugs and improves code quality.

### 243) What is leading vs trailing edge?
- **Answer:** Leading runs start; trailing runs end. Why it matters: helps avoid real bugs and improves code quality.

### 244) What is cancellation API for debounced call?
- **Answer:** Expose cancel/flush methods for control. Why it matters: helps avoid real bugs and improves code quality.

### 245) What is memory leak with never-cleared timers?
- **Answer:** Orphan timers keep references alive. Why it matters: helps avoid real bugs and improves code quality.

### 246) What is stale closure bug in async callbacks?
- **Answer:** Callback reads outdated captured state. Why it matters: helps avoid real bugs and improves code quality.

### 247) What is "zombie response" problem?
- **Answer:** Older response arrives after newer request. Why it matters: helps avoid real bugs and improves code quality.

### 248) What is in-flight deduplication?
- **Answer:** Reuse one in-flight request per key. Why it matters: helps avoid real bugs and improves code quality.

### 249) What is speculative prefetch risk?
- **Answer:** Wasted bandwidth if prediction wrong. Why it matters: helps avoid real bugs and improves code quality.

### 250) What is eventual ordering bug in networked UIs?
- **Answer:** Responses may arrive out of request order. Why it matters: helps avoid real bugs and improves code quality.

### 251) What is idempotency key role in retries?
- **Answer:** Prevent duplicate effects on retried operations. Why it matters: helps avoid real bugs and improves code quality.

### 252) What is exactly-once myth in distributed calls?
- **Answer:** Networks/distributed systems cannot guarantee it universally. Why it matters: helps avoid real bugs and improves code quality.

### 253) What is at-least-once processing implication?
- **Answer:** May process duplicates; handlers must be idempotent. Why it matters: helps avoid real bugs and improves code quality.

### 254) What is at-most-once implication?
- **Answer:** Might lose operations; no retries. Why it matters: helps avoid real bugs and improves code quality.

### 255) What is retry storm?
- **Answer:** Coordinated retries overload failing service. Why it matters: helps avoid real bugs and improves code quality.

### 256) What is hedged request?
- **Answer:** Send duplicate requests to cut tail latency. Why it matters: helps avoid real bugs and improves code quality.

### 257) What is timeout budget propagation?
- **Answer:** Pass remaining timeout across downstream calls. Why it matters: helps avoid real bugs and improves code quality.

### 258) What is fan-out failure amplification?
- **Answer:** One dependency failure can fail many parallel branches. Why it matters: helps avoid real bugs and improves code quality.

### 259) What is async boundary for observability?
- **Answer:** Add tracing/log context at async transitions. Why it matters: helps avoid real bugs and improves code quality.

### 260) How to explain event loop in 30 seconds?
- **Answer:** Stack runs sync; event loop schedules queued async callbacks. Why it matters: helps avoid real bugs and improves code quality.

## E) DOM, Browser, Networking (261-330)

### 261) What is DOM vs BOM?
- **Answer:** DOM is document tree; BOM is browser-provided APIs around it. Why it matters: helps avoid real bugs and improves code quality.

### 262) What is render tree?
- **Answer:** Structure combining DOM + CSSOM for visual layout. Why it matters: helps avoid real bugs and improves code quality.

### 263) What is layout thrashing?
- **Answer:** Frequent forced layout recalculations from interleaved reads/writes. Why it matters: helps avoid real bugs and improves code quality.

### 264) What triggers reflow?
- **Answer:** Geometry/style changes affecting layout flow. Why it matters: helps avoid real bugs and improves code quality.

### 265) What triggers repaint only?
- **Answer:** Visual-only changes without geometry recalculation. Why it matters: helps avoid real bugs and improves code quality.

### 266) Why batch reads/writes to DOM?
- **Answer:** Minimizes layout invalidations and improves performance. Why it matters: helps avoid real bugs and improves code quality.

### 267) What is virtual DOM concept?
- **Answer:** UI diff abstraction reducing direct expensive DOM operations. Why it matters: helps avoid real bugs and improves code quality.

### 268) What is hydration?
- **Answer:** Attaching client interactivity to server-rendered markup. Why it matters: helps avoid real bugs and improves code quality.

### 269) What is SSR vs CSR high-level difference?
- **Answer:** SSR pre-renders HTML; CSR renders mainly in browser. Why it matters: helps avoid real bugs and improves code quality.

### 270) What is island architecture idea?
- **Answer:** Partial hydration per interactive island/component. Why it matters: helps avoid real bugs and improves code quality.

### 271) What is event propagation path?
- **Answer:** Capturing -> target -> bubbling route. Why it matters: helps avoid real bugs and improves code quality.

```js
parent.addEventListener("click", () => console.log("parent"));
child.addEventListener("click", () => console.log("child"));
```

### 272) What is capturing phase use case?
- **Answer:** Intercept events before they reach target. Why it matters: helps avoid real bugs and improves code quality.

### 273) What is bubbling phase default?
- **Answer:** Events bubble upward unless stopped. Why it matters: helps avoid real bugs and improves code quality.

### 274) What is stopPropagation vs stopImmediatePropagation?
- **Answer:** One stops ancestor propagation; other also stops same-node listeners. Why it matters: helps avoid real bugs and improves code quality.

### 275) What is passive event listener?
- **Answer:** Listener promises not to call `preventDefault`. Why it matters: helps avoid real bugs and improves code quality.

### 276) Why passive improves scroll performance?
- **Answer:** Browser can optimize scrolling without waiting handler. Why it matters: helps avoid real bugs and improves code quality.

### 277) What is event delegation trade-off?
- **Answer:** Fewer listeners, but target matching complexity. Why it matters: helps avoid real bugs and improves code quality.

### 278) What is shadow DOM encapsulation?
- **Answer:** Encapsulated DOM/style boundary for components. Why it matters: helps avoid real bugs and improves code quality.

### 279) What is composed path?
- **Answer:** Actual propagation path including shadow boundaries. Why it matters: helps avoid real bugs and improves code quality.

### 280) What is custom element lifecycle?
- **Answer:** Hook points for attach/update/detach custom elements. Why it matters: helps avoid real bugs and improves code quality.

### 281) What is mutation observer purpose?
- **Answer:** Observe DOM mutations asynchronously. Why it matters: helps avoid real bugs and improves code quality.

### 282) What is intersection observer purpose?
- **Answer:** Observe element visibility relative to viewport/root. Why it matters: helps avoid real bugs and improves code quality.

### 283) What is resize observer purpose?
- **Answer:** Observe element size changes. Why it matters: helps avoid real bugs and improves code quality.

### 284) What is same-origin policy scope?
- **Answer:** Controls cross-origin script/resource access restrictions. Why it matters: helps avoid real bugs and improves code quality.

### 285) What is CORS simple request?
- **Answer:** Cross-origin request without preflight under specific constraints. Why it matters: helps avoid real bugs and improves code quality.

### 286) What is preflight request?
- **Answer:** OPTIONS permission check before non-simple request. Why it matters: helps avoid real bugs and improves code quality.

### 287) What is credentialed request CORS caveat?
- **Answer:** Wildcard origin cannot be used with credentials. Why it matters: helps avoid real bugs and improves code quality.

### 288) What is CSRF token role?
- **Answer:** Server-validated anti-forgery token prevents forged actions. Why it matters: helps avoid real bugs and improves code quality.

### 289) What is XSS sink?
- **Answer:** Dangerous API where injected content executes code. Why it matters: helps avoid real bugs and improves code quality.

### 290) What is DOM clobbering?
- **Answer:** Malicious element IDs/names overriding expected globals. Why it matters: helps avoid real bugs and improves code quality.

### 291) What is clickjacking?
- **Answer:** UI redress attack via hidden iframes. Why it matters: helps avoid real bugs and improves code quality.

### 292) What is frame busting modern approach?
- **Answer:** Use CSP `frame-ancestors`/X-Frame-Options. Why it matters: helps avoid real bugs and improves code quality.

### 293) What is CSP nonce vs hash?
- **Answer:** Nonce is random per response; hash matches exact inline script. Why it matters: helps avoid real bugs and improves code quality.

### 294) What is SRI (subresource integrity)?
- **Answer:** Verify fetched resource integrity via cryptographic hash. Why it matters: helps avoid real bugs and improves code quality.

### 295) What is cache-control max-age?
- **Answer:** Cache response for specified freshness lifetime. Why it matters: helps avoid real bugs and improves code quality.

### 296) What is ETag validation?
- **Answer:** Conditional requests using entity version identifiers. Why it matters: helps avoid real bugs and improves code quality.

### 297) What is stale-while-revalidate?
- **Answer:** Serve stale cached content while refreshing in background. Why it matters: helps avoid real bugs and improves code quality.

### 298) What is service worker role?
- **Answer:** Proxy layer enabling offline/cache/network interception. Why it matters: helps avoid real bugs and improves code quality.

### 299) What is offline-first strategy?
- **Answer:** Prioritize cached/local behavior, sync when online. Why it matters: helps avoid real bugs and improves code quality.

### 300) What is cache API difference from HTTP cache?
- **Answer:** Cache API is script-controlled; HTTP cache is browser-managed. Why it matters: helps avoid real bugs and improves code quality.

### 301) What is IndexedDB use case?
- **Answer:** Large structured client-side storage. Why it matters: helps avoid real bugs and improves code quality.

### 302) What is localStorage limitation?
- **Answer:** String-only, synchronous, small quota, no expiry. Why it matters: helps avoid real bugs and improves code quality.

### 303) Why localStorage can block main thread?
- **Answer:** Synchronous API blocks main thread during operations. Why it matters: helps avoid real bugs and improves code quality.

### 304) What is cookie SameSite setting?
- **Answer:** Cookie cross-site sending policy. Why it matters: helps avoid real bugs and improves code quality.

### 305) What is secure cookie flag?
- **Answer:** Cookie sent only over HTTPS. Why it matters: helps avoid real bugs and improves code quality.

### 306) What is HttpOnly cookie benefit?
- **Answer:** JavaScript cannot read cookie value. Why it matters: helps avoid real bugs and improves code quality.

### 307) What is web socket conceptual model?
- **Answer:** Full-duplex persistent connection. Why it matters: helps avoid real bugs and improves code quality.

### 308) What is SSE conceptual model?
- **Answer:** One-way server-to-client event stream over HTTP. Why it matters: helps avoid real bugs and improves code quality.

### 309) WebSocket vs SSE trade-off?
- **Answer:** WebSocket bidirectional; SSE simpler one-way stream. Why it matters: helps avoid real bugs and improves code quality.

### 310) What is long polling?
- **Answer:** Repeated request cycle to emulate push. Why it matters: helps avoid real bugs and improves code quality.

### 311) What is fetch streaming response?
- **Answer:** Consume response body incrementally. Why it matters: helps avoid real bugs and improves code quality.

### 312) What is ReadableStream backpressure?
- **Answer:** Producer adapts pace to consumer demand. Why it matters: helps avoid real bugs and improves code quality.

### 313) What is upload progress challenge with fetch?
- **Answer:** Fetch lacks direct upload progress events in many cases. Why it matters: helps avoid real bugs and improves code quality.

### 314) What is navigation timing API?
- **Answer:** Measure and analyze page load timing metrics. Why it matters: helps avoid real bugs and improves code quality.

### 315) What are core web vitals high-level?
- **Answer:** User-centric loading, interactivity, and visual stability metrics. Why it matters: helps avoid real bugs and improves code quality.

### 316) What is LCP?
- **Answer:** Largest visible content render timing. Why it matters: helps avoid real bugs and improves code quality.

### 317) What is CLS?
- **Answer:** Layout shift stability metric. Why it matters: helps avoid real bugs and improves code quality.

### 318) What is INP?
- **Answer:** Interaction responsiveness latency metric. Why it matters: helps avoid real bugs and improves code quality.

### 319) What is TTFB?
- **Answer:** Time until first byte arrives from server. Why it matters: helps avoid real bugs and improves code quality.

### 320) What is preconnect and dns-prefetch?
- **Answer:** Hints to establish network connections earlier. Why it matters: helps avoid real bugs and improves code quality.

### 321) What is preload vs prefetch?
- **Answer:** Preload current-navigation critical; prefetch future-navigation likely. Why it matters: helps avoid real bugs and improves code quality.

### 322) What is lazy loading images trade-off?
- **Answer:** Saves bandwidth initially but may delay below-fold visuals later. Why it matters: helps avoid real bugs and improves code quality.

### 323) What is HTTP/2 multiplexing impact?
- **Answer:** Multiplex many streams on one connection. Why it matters: helps avoid real bugs and improves code quality.

### 324) What is HTTP/3 high-level benefit?
- **Answer:** Lower latency and better loss recovery (QUIC). Why it matters: helps avoid real bugs and improves code quality.

### 325) What is priority hints purpose?
- **Answer:** Hint browser about resource importance. Why it matters: helps avoid real bugs and improves code quality.

### 326) What is script `defer` behavior?
- **Answer:** Executes after parse, before DOMContentLoaded, ordered. Why it matters: helps avoid real bugs and improves code quality.

```html
<script defer src="app.js"></script>
```

### 327) What is script `async` behavior?
- **Answer:** Executes as soon as downloaded, unordered. Why it matters: helps avoid real bugs and improves code quality.

### 328) Why module scripts defer by default?
- **Answer:** Module scripts are deferred by default. Why it matters: helps avoid real bugs and improves code quality.

### 329) What is crossorigin attribute relevance?
- **Answer:** Controls CORS mode for fetched subresources. Why it matters: helps avoid real bugs and improves code quality.

### 330) How to explain browser pipeline succinctly?
- **Answer:** Parse -> style/layout -> paint/composite + event loop updates. Why it matters: helps avoid real bugs and improves code quality.

## F) ES6+, Modules, Tooling (331-390)

### 331) Why ESM preferred over CommonJS in frontend?
- **Answer:** Standardized syntax, static analysis, and tree-shaking support. Why it matters: helps avoid real bugs and improves code quality.

### 332) What is live binding in ESM exports?
- **Answer:** Imports reflect live exported binding updates. Why it matters: helps avoid real bugs and improves code quality.

```js
export let count = 0;
export function inc(){ count++; }
```

### 333) What is cyclic dependency behavior in ESM?
- **Answer:** Works with temporal ordering constraints; can expose uninitialized bindings. Why it matters: helps avoid real bugs and improves code quality.

### 334) What is side-effect module?
- **Answer:** Module that executes global work on import. Why it matters: helps avoid real bugs and improves code quality.

### 335) What is tree-shaking limitation with side effects?
- **Answer:** Bundler cannot safely drop uncertain side-effect modules. Why it matters: helps avoid real bugs and improves code quality.

### 336) What is dynamic import use case?
- **Answer:** Load heavy/optional code on demand. Why it matters: helps avoid real bugs and improves code quality.

```js
const mod = await import("./heavy.js");
```

### 337) What is code-splitting chunk boundary?
- **Answer:** Logical split point where bundle is separated. Why it matters: helps avoid real bugs and improves code quality.

### 338) What is bundler role?
- **Answer:** Resolves deps and emits optimized deployable assets. Why it matters: helps avoid real bugs and improves code quality.

### 339) What is transpiler role?
- **Answer:** Converts syntax/features to compatible targets. Why it matters: helps avoid real bugs and improves code quality.

### 340) What is minifier role?
- **Answer:** Reduces code size via compression/transforms. Why it matters: helps avoid real bugs and improves code quality.

### 341) What is dead code elimination precondition?
- **Answer:** Must prove code path is unreachable and side-effect free. Why it matters: helps avoid real bugs and improves code quality.

### 342) What is source map security concern?
- **Answer:** Can expose original source in production if mishandled. Why it matters: helps avoid real bugs and improves code quality.

### 343) What is env var injection at build time?
- **Answer:** Replacing env references during build output creation. Why it matters: helps avoid real bugs and improves code quality.

### 344) What is runtime config vs build config?
- **Answer:** Build-time fixed constants vs runtime-provided values. Why it matters: helps avoid real bugs and improves code quality.

### 345) Why lockfiles matter?
- **Answer:** Reproducible installs across machines/CI. Why it matters: helps avoid real bugs and improves code quality.

### 346) What is semver compatibility expectation?
- **Answer:** Versioning contract for compatibility expectations. Why it matters: helps avoid real bugs and improves code quality.

### 347) What is peer dependency meaning?
- **Answer:** Dependency expected from consuming project. Why it matters: helps avoid real bugs and improves code quality.

### 348) What is dependency hoisting?
- **Answer:** Package manager deduplicates dependencies upward. Why it matters: helps avoid real bugs and improves code quality.

### 349) What is supply-chain attack risk in npm?
- **Answer:** Malicious package compromise risk. Why it matters: helps avoid real bugs and improves code quality.

### 350) What is typosquatting package risk?
- **Answer:** Attackers publish similarly named fake packages. Why it matters: helps avoid real bugs and improves code quality.

### 351) What is package provenance/signing?
- **Answer:** Verifying package origin/integrity metadata. Why it matters: helps avoid real bugs and improves code quality.

### 352) Why pinning versions can improve safety?
- **Answer:** Prevents unexpected breakage from new upstream releases. Why it matters: helps avoid real bugs and improves code quality.

### 353) What is transitive dependency?
- **Answer:** Dependency of your dependency. Why it matters: helps avoid real bugs and improves code quality.

### 354) What is monorepo high-level benefit?
- **Answer:** Shared tooling, consistent deps, easier refactors. Why it matters: helps avoid real bugs and improves code quality.

### 355) What is workspace protocol concept?
- **Answer:** Internal package linking within workspace. Why it matters: helps avoid real bugs and improves code quality.

### 356) What is module resolution algorithm idea?
- **Answer:** Rules for locating files from import specifier. Why it matters: helps avoid real bugs and improves code quality.

### 357) What is path alias trade-off?
- **Answer:** Cleaner imports but potential tooling/runtime mismatch. Why it matters: helps avoid real bugs and improves code quality.

### 358) What is dual package hazard (CJS+ESM)?
- **Answer:** CJS/ESM dual builds can resolve inconsistently. Why it matters: helps avoid real bugs and improves code quality.

### 359) What is top-level await bundling caveat?
- **Answer:** Async module init may complicate startup/chunk loading. Why it matters: helps avoid real bugs and improves code quality.

### 360) What is Babel preset environment concept?
- **Answer:** Chooses transforms/polyfills based on target environments. Why it matters: helps avoid real bugs and improves code quality.

### 361) What is polyfill strategy modern best practice?
- **Answer:** Polyfill only features actually needed by targets. Why it matters: helps avoid real bugs and improves code quality.

### 362) What is regenerator/runtime overhead concept?
- **Answer:** Async generator/transpile helpers can increase bundle size. Why it matters: helps avoid real bugs and improves code quality.

### 363) What is differential serving?
- **Answer:** Serve modern vs legacy bundles by capability. Why it matters: helps avoid real bugs and improves code quality.

### 364) What is legacy bundle cost?
- **Answer:** Extra payload and parse/exec cost for old browsers. Why it matters: helps avoid real bugs and improves code quality.

### 365) What is linting purpose beyond style?
- **Answer:** Enforces correctness patterns and catches bug-prone code. Why it matters: helps avoid real bugs and improves code quality.

### 366) What is type checking value even in JS project?
- **Answer:** Detects interface mistakes earlier than runtime. Why it matters: helps avoid real bugs and improves code quality.

### 367) What is JSDoc typing approach?
- **Answer:** Gradual typing hints via comments + tooling. Why it matters: helps avoid real bugs and improves code quality.

### 368) What is formatting as automation benefit?
- **Answer:** Removes style bikeshedding and improves consistency. Why it matters: helps avoid real bugs and improves code quality.

### 369) What is pre-commit hook value?
- **Answer:** Prevent bad commits before reaching CI. Why it matters: helps avoid real bugs and improves code quality.

### 370) What is CI gate value?
- **Answer:** Blocks merges unless quality checks pass. Why it matters: helps avoid real bugs and improves code quality.

### 371) What is snapshot testing criticism?
- **Answer:** Brittle when snapshots become large and unreviewed. Why it matters: helps avoid real bugs and improves code quality.

### 372) What is flaky e2e mitigation?
- **Answer:** Retries, isolation, stable data, deterministic waits. Why it matters: helps avoid real bugs and improves code quality.

### 373) What is test isolation principle?
- **Answer:** Tests should not depend on execution order/shared state. Why it matters: helps avoid real bugs and improves code quality.

### 374) What is deterministic build?
- **Answer:** Same input/toolchain yields same output. Why it matters: helps avoid real bugs and improves code quality.

### 375) What is hermetic build?
- **Answer:** Build independent from host environment quirks. Why it matters: helps avoid real bugs and improves code quality.

### 376) What is artifact caching?
- **Answer:** Reuse prior build outputs to speed builds. Why it matters: helps avoid real bugs and improves code quality.

### 377) What is incremental compilation?
- **Answer:** Recompile only changed dependency graph portions. Why it matters: helps avoid real bugs and improves code quality.

### 378) What is hot module replacement concept?
- **Answer:** Swap module code without full page reload. Why it matters: helps avoid real bugs and improves code quality.

### 379) What is fast refresh?
- **Answer:** Preserve component state while applying code changes. Why it matters: helps avoid real bugs and improves code quality.

### 380) What is bundle analyzer used for?
- **Answer:** Visualize bundle size composition and hotspots. Why it matters: helps avoid real bugs and improves code quality.

### 381) What is chunk splitting strategy trade-off?
- **Answer:** Balance caching, duplication, and request overhead. Why it matters: helps avoid real bugs and improves code quality.

### 382) What is vendor chunk pitfall?
- **Answer:** Large vendor chunk can invalidate cache too often. Why it matters: helps avoid real bugs and improves code quality.

### 383) What is route-level code splitting?
- **Answer:** Split by navigation routes for faster initial load. Why it matters: helps avoid real bugs and improves code quality.

### 384) What is shared chunk duplication risk?
- **Answer:** Same dependency repeated across chunks wastes bytes. Why it matters: helps avoid real bugs and improves code quality.

### 385) What is runtime chunk?
- **Answer:** Small bootstrapping code managing chunk loading. Why it matters: helps avoid real bugs and improves code quality.

### 386) What is tree-shaking false positive/negative?
- **Answer:** Static analysis may miss/remove code incorrectly. Why it matters: helps avoid real bugs and improves code quality.

### 387) What is sideEffects flag in package.json?
- **Answer:** Declares modules safe for pruning when unused. Why it matters: helps avoid real bugs and improves code quality.

### 388) What is ESM in Node caveat?
- **Answer:** File extensions/package type/resolution rules can differ. Why it matters: helps avoid real bugs and improves code quality.

### 389) What is import maps concept?
- **Answer:** Browser-level import path mapping configuration. Why it matters: helps avoid real bugs and improves code quality.

### 390) How to explain bundling pipeline in interview?
- **Answer:** Source -> transform -> bundle -> optimize -> ship. Why it matters: helps avoid real bugs and improves code quality.

## G) Performance, Security, Reliability (391-450)

### 391) What is performance budget?
- **Answer:** Agreed upper limits for key performance metrics. Why it matters: helps avoid real bugs and improves code quality.

### 392) What is p95 vs average latency?
- **Answer:** p95 shows tail behavior; average can hide slow users. Why it matters: helps avoid real bugs and improves code quality.

### 393) What is tail latency and why important?
- **Answer:** Slowest-percentile latency often drives user pain. Why it matters: helps avoid real bugs and improves code quality.

### 394) What is cold start?
- **Answer:** First-run initialization overhead before warm state. Why it matters: helps avoid real bugs and improves code quality.

### 395) What is warm cache effect?
- **Answer:** Cached data lowers latency/resource use. Why it matters: helps avoid real bugs and improves code quality.

### 396) What is memory leak symptom profile?
- **Answer:** Growing memory, GC churn, eventual crashes/slowness. Why it matters: helps avoid real bugs and improves code quality.

### 397) What is GC pause and user impact?
- **Answer:** Garbage collection pause causing frame drops/latency. Why it matters: helps avoid real bugs and improves code quality.

### 398) What is object pooling trade-off?
- **Answer:** Reuse objects to reduce allocs, at complexity cost. Why it matters: helps avoid real bugs and improves code quality.

### 399) What is premature optimization?
- **Answer:** Optimizing before measurement wastes effort. Why it matters: helps avoid real bugs and improves code quality.

### 400) What is profiling-first approach?
- **Answer:** Measure, identify bottleneck, optimize, re-measure. Why it matters: helps avoid real bugs and improves code quality.

### 401) What is synthetic vs real user monitoring?
- **Answer:** Synthetic lab tests vs real-user production telemetry. Why it matters: helps avoid real bugs and improves code quality.

### 402) What is observability triad?
- **Answer:** Logs, metrics, traces together for understanding systems. Why it matters: helps avoid real bugs and improves code quality.

### 403) What is trace span?
- **Answer:** Timed unit of work in distributed trace. Why it matters: helps avoid real bugs and improves code quality.

### 404) What is correlation ID?
- **Answer:** ID linking related work across services/logs. Why it matters: helps avoid real bugs and improves code quality.

### 405) What is error budget?
- **Answer:** Allowed unreliability aligned to user expectations. Why it matters: helps avoid real bugs and improves code quality.

### 406) What is SLO vs SLA?
- **Answer:** SLO target objective; SLA contractual obligation. Why it matters: helps avoid real bugs and improves code quality.

### 407) What is graceful degradation?
- **Answer:** Reduced functionality instead of full failure. Why it matters: helps avoid real bugs and improves code quality.

### 408) What is progressive enhancement?
- **Answer:** Baseline functionality for all, enhancements where supported. Why it matters: helps avoid real bugs and improves code quality.

### 409) What is feature flag risk?
- **Answer:** Flag sprawl and inconsistent behavior complexity. Why it matters: helps avoid real bugs and improves code quality.

### 410) What is dark launch?
- **Answer:** Release hidden feature to production before exposure. Why it matters: helps avoid real bugs and improves code quality.

### 411) What is canary release?
- **Answer:** Gradually roll out to small cohorts first. Why it matters: helps avoid real bugs and improves code quality.

### 412) What is rollback strategy?
- **Answer:** Fast path to stable previous version. Why it matters: helps avoid real bugs and improves code quality.

### 413) What is blast radius?
- **Answer:** Scope of users/systems affected by failure. Why it matters: helps avoid real bugs and improves code quality.

### 414) What is kill switch?
- **Answer:** Emergency mechanism to disable risky functionality. Why it matters: helps avoid real bugs and improves code quality.

### 415) What is defense in depth?
- **Answer:** Multiple layered protections against failure/attack. Why it matters: helps avoid real bugs and improves code quality.

### 416) What is threat modeling?
- **Answer:** Systematically identify threats and mitigations. Why it matters: helps avoid real bugs and improves code quality.

### 417) What is secret management principle?
- **Answer:** Never hardcode secrets; use secure secret stores. Why it matters: helps avoid real bugs and improves code quality.

### 418) What is least privilege in tokens?
- **Answer:** Tokens should grant minimal required permissions. Why it matters: helps avoid real bugs and improves code quality.

### 419) What is token expiry rotation?
- **Answer:** Rotate credentials and keep short-lived tokens. Why it matters: helps avoid real bugs and improves code quality.

### 420) What is replay attack?
- **Answer:** Reusing captured valid request/token maliciously. Why it matters: helps avoid real bugs and improves code quality.

### 421) What is rate limiting algorithm options?
- **Answer:** Token bucket, leaky bucket, fixed/sliding window. Why it matters: helps avoid real bugs and improves code quality.

### 422) What is token bucket concept?
- **Answer:** Tokens refill over time, consume per request. Why it matters: helps avoid real bugs and improves code quality.

### 423) What is leaky bucket concept?
- **Answer:** Constant outflow queue smoothing bursts. Why it matters: helps avoid real bugs and improves code quality.

### 424) What is circuit breaker open/half-open state?
- **Answer:** Open blocks calls; half-open probes recovery. Why it matters: helps avoid real bugs and improves code quality.

### 425) What is bulkhead isolation?
- **Answer:** Isolate resources so one failure doesn't cascade. Why it matters: helps avoid real bugs and improves code quality.

### 426) What is timeout everywhere principle?
- **Answer:** Bound waiting on every remote operation. Why it matters: helps avoid real bugs and improves code quality.

### 427) What is retry with exponential backoff?
- **Answer:** Retry with increasing delays to reduce contention. Why it matters: helps avoid real bugs and improves code quality.

```js
// retry delays: 100ms, 200ms, 400ms...
```

### 428) What is retryable vs non-retryable error?
- **Answer:** Retry transient failures, not permanent/business errors. Why it matters: helps avoid real bugs and improves code quality.

### 429) What is idempotent write requirement?
- **Answer:** Required so retries don’t duplicate side effects. Why it matters: helps avoid real bugs and improves code quality.

### 430) What is deduplication key?
- **Answer:** Unique key to collapse duplicate operations. Why it matters: helps avoid real bugs and improves code quality.

### 431) What is eventual consistency UX challenge?
- **Answer:** Temporary stale/conflicting views in distributed state. Why it matters: helps avoid real bugs and improves code quality.

### 432) What is conflict resolution strategy?
- **Answer:** Last-write-wins, version vectors, merge rules, etc. Why it matters: helps avoid real bugs and improves code quality.

### 433) What is optimistic concurrency control?
- **Answer:** Update succeeds only if version still matches. Why it matters: helps avoid real bugs and improves code quality.

### 434) What is pessimistic locking trade-off?
- **Answer:** Locks prevent conflicts but reduce concurrency. Why it matters: helps avoid real bugs and improves code quality.

### 435) What is cache stampede?
- **Answer:** Many clients rebuilding expired cache simultaneously. Why it matters: helps avoid real bugs and improves code quality.

### 436) What is cache invalidation challenge?
- **Answer:** Knowing when stale data should be replaced. Why it matters: helps avoid real bugs and improves code quality.

### 437) What is write-through vs write-behind cache?
- **Answer:** Write-through syncs cache immediately; write-behind delays. Why it matters: helps avoid real bugs and improves code quality.

### 438) What is stale cache serving trade-off?
- **Answer:** Fast responses with possible temporary stale data. Why it matters: helps avoid real bugs and improves code quality.

### 439) What is single point of failure?
- **Answer:** Single component failure takes whole system down. Why it matters: helps avoid real bugs and improves code quality.

### 440) What is horizontal scaling?
- **Answer:** Add more nodes/instances to scale out. Why it matters: helps avoid real bugs and improves code quality.

### 441) What is vertical scaling?
- **Answer:** Increase resources of a single machine. Why it matters: helps avoid real bugs and improves code quality.

### 442) What is autoscaling signal?
- **Answer:** CPU, latency, queue depth, custom demand metrics. Why it matters: helps avoid real bugs and improves code quality.

### 443) What is queue as shock absorber?
- **Answer:** Buffers burst traffic and decouples producer/consumer rates. Why it matters: helps avoid real bugs and improves code quality.

### 444) What is dead-letter queue?
- **Answer:** Queue for repeatedly failing unprocessable messages. Why it matters: helps avoid real bugs and improves code quality.

### 445) What is poison message?
- **Answer:** Message that always fails processing logic. Why it matters: helps avoid real bugs and improves code quality.

### 446) What is exactly-once delivery myth?
- **Answer:** Distributed semantics make strict exactly-once impractical. Why it matters: helps avoid real bugs and improves code quality.

### 447) What is at-least-once handler design?
- **Answer:** Must tolerate duplicates safely. Why it matters: helps avoid real bugs and improves code quality.

### 448) What is eventual retry exhaustion handling?
- **Answer:** Escalate, dead-letter, or compensate after max retries. Why it matters: helps avoid real bugs and improves code quality.

### 449) What is disaster recovery RPO/RTO?
- **Answer:** RPO is data-loss window; RTO is recovery time. Why it matters: helps avoid real bugs and improves code quality.

### 450) How to discuss reliability in JS system interview?
- **Answer:** Start from SLOs, then resilience patterns and observability. Why it matters: helps avoid real bugs and improves code quality.

## H) Node.js, Architecture, Leadership (451-500)

### 451) What is Node.js event loop phases high-level?
- **Answer:** Timers, pending callbacks, poll, check, close (simplified). Why it matters: helps avoid real bugs and improves code quality.

### 452) What is `process.nextTick` queue caveat?
- **Answer:** Overuse can starve I/O and event loop phases. Why it matters: helps avoid real bugs and improves code quality.

### 453) What is difference between nextTick and microtask queue?
- **Answer:** `nextTick` runs before other microtasks in Node ordering nuances. Why it matters: helps avoid real bugs and improves code quality.

### 454) What is worker thread use case?
- **Answer:** CPU-bound work offloaded from main thread. Why it matters: helps avoid real bugs and improves code quality.

### 455) What is cluster module use case?
- **Answer:** Run multiple Node processes to use multi-core. Why it matters: helps avoid real bugs and improves code quality.

### 456) What is child process use case?
- **Answer:** Execute external commands or separate processes. Why it matters: helps avoid real bugs and improves code quality.

### 457) What is stream backpressure in Node?
- **Answer:** Stream pacing prevents memory blowups. Why it matters: helps avoid real bugs and improves code quality.

### 458) What is `pipeline` utility purpose?
- **Answer:** Safely connect streams with proper error/cleanup handling. Why it matters: helps avoid real bugs and improves code quality.

### 459) What is memory limit consideration in Node process?
- **Answer:** V8 heap limits require memory-aware design. Why it matters: helps avoid real bugs and improves code quality.

### 460) What is event emitter leak warning meaning?
- **Answer:** Too many listeners may indicate potential leak. Why it matters: helps avoid real bugs and improves code quality.

### 461) What is unhandled promise rejection policy in Node?
- **Answer:** Should be handled explicitly to avoid process instability. Why it matters: helps avoid real bugs and improves code quality.

### 462) What is synchronous fs call risk in servers?
- **Answer:** Blocks event loop and reduces server throughput. Why it matters: helps avoid real bugs and improves code quality.

### 463) What is graceful shutdown checklist?
- **Answer:** Stop intake, finish in-flight work, close resources cleanly. Why it matters: helps avoid real bugs and improves code quality.

```js
process.on("SIGTERM", async () => {
  // stop new requests, finish work, close DB
});
```

### 464) What is health check endpoint purpose?
- **Answer:** Signal process/service health to orchestrators. Why it matters: helps avoid real bugs and improves code quality.

### 465) What is readiness vs liveness probe?
- **Answer:** Liveness says alive; readiness says can accept traffic. Why it matters: helps avoid real bugs and improves code quality.

### 466) What is connection pooling importance?
- **Answer:** Reusing connections reduces handshake latency and load. Why it matters: helps avoid real bugs and improves code quality.

### 467) What is N+1 request/query problem?
- **Answer:** Excess per-item queries/requests hurt performance. Why it matters: helps avoid real bugs and improves code quality.

### 468) What is API pagination strategy?
- **Answer:** Return large collections in bounded slices. Why it matters: helps avoid real bugs and improves code quality.

### 469) What is cursor vs offset pagination?
- **Answer:** Cursor is stable/efficient; offset simpler but expensive at scale. Why it matters: helps avoid real bugs and improves code quality.

### 470) What is API versioning approach?
- **Answer:** URI/header versioning with migration strategy. Why it matters: helps avoid real bugs and improves code quality.

### 471) What is backward compatibility principle?
- **Answer:** New changes should not break existing clients. Why it matters: helps avoid real bugs and improves code quality.

### 472) What is deprecation policy?
- **Answer:** Communicate sunset timelines and migration path. Why it matters: helps avoid real bugs and improves code quality.

### 473) What is contract testing?
- **Answer:** Verify service/provider contracts stay compatible. Why it matters: helps avoid real bugs and improves code quality.

### 474) What is schema evolution strategy?
- **Answer:** Introduce schema changes backward/forward safely. Why it matters: helps avoid real bugs and improves code quality.

### 475) What is openapi value in teams?
- **Answer:** Shared API contract documentation and tooling. Why it matters: helps avoid real bugs and improves code quality.

### 476) What is idempotency key in POST?
- **Answer:** Prevent duplicate creation on retries. Why it matters: helps avoid real bugs and improves code quality.

### 477) What is distributed lock use case?
- **Answer:** Coordinate exclusive access across distributed nodes. Why it matters: helps avoid real bugs and improves code quality.

### 478) What is saga pattern high-level?
- **Answer:** Distributed transaction via compensating actions. Why it matters: helps avoid real bugs and improves code quality.

### 479) What is outbox pattern high-level?
- **Answer:** Reliable event publication from DB writes. Why it matters: helps avoid real bugs and improves code quality.

### 480) What is CQRS high-level?
- **Answer:** Separate write and read models. Why it matters: helps avoid real bugs and improves code quality.

### 481) What is event sourcing high-level?
- **Answer:** Persist state as append-only events. Why it matters: helps avoid real bugs and improves code quality.

### 482) What is bounded context?
- **Answer:** Domain boundary with own language/model. Why it matters: helps avoid real bugs and improves code quality.

### 483) What is anti-corruption layer?
- **Answer:** Translation layer between differing domain models. Why it matters: helps avoid real bugs and improves code quality.

### 484) What is domain event?
- **Answer:** Business-significant event emitted from domain action. Why it matters: helps avoid real bugs and improves code quality.

### 485) What is technical debt interest rate concept?
- **Answer:** Debt compounds future delivery cost. Why it matters: helps avoid real bugs and improves code quality.

### 486) What is architecture decision record (ADR)?
- **Answer:** Lightweight record of architecture decisions and rationale. Why it matters: helps avoid real bugs and improves code quality.

### 487) What is RFC process in engineering teams?
- **Answer:** Proposal/review process for significant changes. Why it matters: helps avoid real bugs and improves code quality.

### 488) What is blameless postmortem?
- **Answer:** Focus on learning/system fixes, not blame. Why it matters: helps avoid real bugs and improves code quality.

### 489) What is root cause vs contributing factors?
- **Answer:** Root cause is primary trigger; contributors worsened impact. Why it matters: helps avoid real bugs and improves code quality.

### 490) What is action item quality in incidents?
- **Answer:** Specific, owned, measurable follow-ups prevent repeats. Why it matters: helps avoid real bugs and improves code quality.

### 491) What is mentoring signal in interviews?
- **Answer:** Growing others and multiplying team capability. Why it matters: helps avoid real bugs and improves code quality.

### 492) What is ownership signal in interviews?
- **Answer:** Proactive responsibility for outcomes end-to-end. Why it matters: helps avoid real bugs and improves code quality.

### 493) What is trade-off communication skill?
- **Answer:** Explain alternatives and why chosen one wins. Why it matters: helps avoid real bugs and improves code quality.

### 494) What is how-to-say "I don't know" effectively?
- **Answer:** Admit gap, reason transparently, propose validation plan. Why it matters: helps avoid real bugs and improves code quality.

### 495) What is framework-agnostic thinking?
- **Answer:** Focus on principles over framework specifics. Why it matters: helps avoid real bugs and improves code quality.

### 496) What is API-first design?
- **Answer:** Define contract before implementation details. Why it matters: helps avoid real bugs and improves code quality.

### 497) What is reliability-first design?
- **Answer:** Prioritize fault tolerance and graceful failure. Why it matters: helps avoid real bugs and improves code quality.

### 498) What is security-by-default design?
- **Answer:** Secure defaults requiring explicit opt-out. Why it matters: helps avoid real bugs and improves code quality.

### 499) What is maintainability-by-default design?
- **Answer:** Favor clarity, testability, and low operational burden. Why it matters: helps avoid real bugs and improves code quality.

### 500) How to close a senior JS interview answer strongly?
- **Answer:** Summarize decision, trade-off, and measurable impact clearly. Why it matters: helps avoid real bugs and improves code quality.


## Rapid Answer Framework
1. Define in one sentence.
2. Explain why it matters.
3. Mention one practical example.
4. Mention one trade-off or pitfall.

## Self-Evaluation Checklist
- Can I explain without code?
- Can I explain trade-offs, not only definitions?
- Can I compare two related concepts quickly?
- Can I mention one real production impact?
