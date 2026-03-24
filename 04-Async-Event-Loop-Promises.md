# 04 - Async, Event Loop, and Promises

[<- 03](./03-Objects-Prototypes-Classes.md) | [Index](./00-INDEX.md) | [Next -> 05](./05-Arrays-Strings-Algorithms.md)

## 1) What is asynchronous JavaScript?
Code that does not block execution while waiting for tasks like network/timers.

## 2) What is callback hell?
Deeply nested callbacks that reduce readability and maintainability.

## 3) What is a Promise?
Object representing future completion/failure of async task.

```js
const p = new Promise((resolve) => {
  setTimeout(() => resolve("done"), 500);
});
p.then(console.log);
```

## 4) Promise states?
`pending` -> `fulfilled` or `rejected`.

## 5) `.then`, `.catch`, `.finally`?
```js
fetch("/api/data")
  .then((r) => r.json())
  .catch((e) => console.error(e))
  .finally(() => console.log("cleanup"));
```

## 6) What is `async/await`?
Syntax sugar over Promises for cleaner async code.

```js
async function load() {
  try {
    const res = await fetch("/api/data");
    return await res.json();
  } catch (e) {
    console.error(e);
  }
}
```

## 7) How does event loop work?
Call stack executes sync code; async callbacks wait in queues; event loop moves ready tasks to stack.

## 8) Microtask vs macrotask?
- Microtask: Promise callbacks, `queueMicrotask`.
- Macrotask: `setTimeout`, `setInterval`, I/O, UI events.
Microtasks run before next macrotask.

```js
setTimeout(() => console.log("timeout"), 0);
Promise.resolve().then(() => console.log("promise"));
console.log("sync");
// sync, promise, timeout
```

## 9) `Promise.all` vs `Promise.allSettled`?
- `all`: fails fast on first rejection.
- `allSettled`: waits all results.

```js
await Promise.all([p1, p2]);
await Promise.allSettled([p1, p2]);
```

## 10) `Promise.race` vs `Promise.any`?
- `race`: first settled (resolve/reject).
- `any`: first fulfilled (ignores rejects until all fail).

## 11) Error handling in async flows?
Use `try/catch` with `await` or `.catch` with promise chains.

## 12) What is callback queue?
Queue where completed macrotask callbacks wait for stack to be free.

## 13) Why `setTimeout(fn, 0)` is not immediate?
It schedules for next macrotask turn, after current stack and microtasks.

## 14) Parallel vs sequential await?
```js
// sequential
const a = await fetchA();
const b = await fetchB();

// parallel
const [x, y] = await Promise.all([fetchA(), fetchB()]);
```

## 15) Build a simple retry wrapper
```js
async function retry(fn, times = 3) {
  let lastErr;
  for (let i = 0; i < times; i++) {
    try { return await fn(); }
    catch (err) { lastErr = err; }
  }
  throw lastErr;
}
```
