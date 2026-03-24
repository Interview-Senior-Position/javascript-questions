# 07 - ES6+, Modules, and Tooling

[<- 06](./06-DOM-Browser-Web-APIs.md) | [Index](./00-INDEX.md) | [Next -> 08](./08-System-Design-Patterns-Real-World.md)

## 1) What are template literals?
```js
const name = "Sam";
console.log(`Hello, ${name}`);
```

## 2) Destructuring examples
```js
const user = { id: 1, profile: { city: "Delhi" } };
const { id, profile: { city } } = user;
const [a, b] = [10, 20];
```

## 3) Optional chaining and nullish coalescing
```js
const city = user?.profile?.city ?? "Unknown";
```

## 4) What are modules?
Reusable files with `export` and `import`.

```js
// math.js
export const add = (a, b) => a + b;

// app.js
import { add } from "./math.js";
```

## 5) Named export vs default export?
- Named: multiple exports by name.
- Default: one primary export per module.

## 6) What is tree shaking?
Bundlers remove unused exports from final bundle.

## 7) What is transpilation?
Converting modern JS into older JS (e.g., Babel) for compatibility.

## 8) What is polyfill?
Code that adds missing features in old environments.

## 9) `Set` and `Map` usage
```js
const set = new Set([1, 1, 2]);
const map = new Map([["a", 1]]);
```

## 10) Symbol in JS?
Unique primitive often used as non-colliding object keys.

```js
const key = Symbol("secret");
const obj = { [key]: 123 };
```

## 11) Generator function
```js
function* idGen() {
  let id = 1;
  while (true) yield id++;
}
```

## 12) Iterator protocol
Object with `next()` returning `{ value, done }`.

## 13) Dynamic import
```js
const module = await import("./utils.js");
module.run();
```

## 14) What is strict mode in modules?
ES modules are strict mode by default.

## 15) CommonJS vs ES Modules
- CommonJS: `require`, `module.exports` (Node legacy).
- ESM: `import`, `export` (standard JS module system).
