# 08 - System Design, Patterns, and Real-World JavaScript Interview Q&A

[<- 07](./07-ES6-Modules-Tooling.md) | [Index](./00-INDEX.md) | [Next -> 09](./09-JavaScript-Theory-Complete.md)

## 1) How to structure large JS apps?
Use modular architecture: feature-based folders, shared utilities, clear boundaries, and dependency direction.

## 2) What is the Module pattern?
Encapsulates private state and exposes public API.

```js
const Counter = (() => {
  let count = 0;
  return {
    inc() { count++; },
    value() { return count; }
  };
})();
```

## 3) What is Singleton pattern?
Ensures one shared instance.

```js
class Logger {
  static instance;
  static getInstance() {
    if (!Logger.instance) Logger.instance = new Logger();
    return Logger.instance;
  }
}
```

## 4) Observer pattern example
```js
class Emitter {
  constructor() { this.events = {}; }
  on(name, fn) { (this.events[name] ||= []).push(fn); }
  emit(name, data) { (this.events[name] || []).forEach((fn) => fn(data)); }
}
```

## 5) Factory pattern
```js
function createUser(role) {
  if (role === "admin") return { canDelete: true };
  return { canDelete: false };
}
```

## 6) Memoization
Cache expensive function results by input.

```js
function memoize(fn) {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}
```

## 7) Implement `once` utility
```js
function once(fn) {
  let called = false;
  let result;
  return (...args) => {
    if (!called) {
      called = true;
      result = fn(...args);
    }
    return result;
  };
}
```

## 8) Implement custom `Array.prototype.myMap`
```js
Array.prototype.myMap = function (cb) {
  const out = [];
  for (let i = 0; i < this.length; i++) out.push(cb(this[i], i, this));
  return out;
};
```

## 9) Implement custom `Promise.all`
```js
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let done = 0;
    if (promises.length === 0) resolve([]);
    promises.forEach((p, i) => {
      Promise.resolve(p)
        .then((v) => {
          results[i] = v;
          done++;
          if (done === promises.length) resolve(results);
        })
        .catch(reject);
    });
  });
}
```

## 10) Rate limiting API calls
Use queue + concurrency limit to avoid server overload/rate-limit errors.

## 11) How to avoid memory leaks?
- Remove event listeners.
- Clear intervals/timeouts.
- Avoid accidental globals.
- Release large references when not needed.

## 12) How to optimize frontend performance?
- Code splitting.
- Lazy loading.
- Minimize re-renders.
- Cache API responses.
- Compress assets.

## 13) Security basics for JS interviews
- Sanitize user input.
- Avoid `eval`.
- Prevent XSS/CSRF.
- Use HTTP-only secure cookies.
- Follow CSP.

## 14) Explain event-driven architecture in JS
Components communicate via emitted events instead of tight direct coupling.

## 15) Common senior-level interview question:
**Q:** "Design a search suggestion box."
**A (logic):**
1. Capture input events.
2. Debounce by 250-300ms.
3. Cancel old requests using `AbortController`.
4. Cache results by query string.
5. Render suggestions and keyboard navigation.

```js
const cache = new Map();
let controller;

async function fetchSuggestions(query) {
  if (cache.has(query)) return cache.get(query);
  if (controller) controller.abort();
  controller = new AbortController();

  const res = await fetch(`/search?q=${encodeURIComponent(query)}`, {
    signal: controller.signal
  });
  const data = await res.json();
  cache.set(query, data);
  return data;
}
```
