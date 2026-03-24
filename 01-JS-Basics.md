# 01 - JavaScript Basics Interview Q&A

[Index](./00-INDEX.md) | [Next -> 02](./02-Functions-Scope-Closures.md)

## 1) What is JavaScript?
**Answer:** JavaScript is a high-level, prototype-based, dynamically typed language used for web, server, and tooling.

**Logic:** It can manipulate UI, handle async operations, and run in browsers + Node.js.

```js
console.log("Runs in browser and Node.js");
```

## 2) Difference between `var`, `let`, and `const`?
**Answer:**
- `var`: function-scoped, hoisted, can be redeclared.
- `let`: block-scoped, hoisted but temporal dead zone.
- `const`: block-scoped, cannot be reassigned.

```js
var a = 1;
let b = 2;
const c = 3;
// c = 4; // Error
```

## 3) What is hoisting?
**Answer:** Declarations move to top of scope during compilation, not assignments.

```js
console.log(x); // undefined
var x = 10;
```

## 4) What is the Temporal Dead Zone (TDZ)?
**Answer:** Region where `let`/`const` exist but cannot be accessed before declaration.

```js
// console.log(a); // ReferenceError
let a = 5;
```

## 5) Primitive vs Reference types?
**Answer:**
- Primitive: string, number, boolean, null, undefined, symbol, bigint.
- Reference: object, array, function.

```js
let x = 10;
let y = x;
y = 20; // x unchanged

let obj1 = { v: 1 };
let obj2 = obj1;
obj2.v = 2; // obj1.v also changes
```

## 6) `==` vs `===`?
**Answer:**
- `==` does type coercion.
- `===` checks type + value.

```js
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```

## 7) Truthy and Falsy values?
**Falsy:** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

```js
if ("hello") console.log("truthy");
if (0) console.log("won't run");
```

## 8) What is type coercion?
**Answer:** Automatic conversion of values to another type by operators/functions.

```js
console.log("5" + 1); // "51"
console.log("5" - 1); // 4
```

## 9) `null` vs `undefined`?
**Answer:**
- `undefined`: value not assigned.
- `null`: intentionally empty value.

```js
let a;
let b = null;
console.log(a, b);
```

## 10) What is `NaN`?
**Answer:** "Not a Number", result of invalid numeric operations.

```js
console.log(Number("abc")); // NaN
console.log(Number.isNaN(NaN)); // true
```

## 11) What is `typeof`?
**Answer:** Returns the type string of operand.

```js
console.log(typeof 42); // "number"
console.log(typeof null); // "object" (historical bug)
```

## 12) What is strict mode?
**Answer:** Safer mode that catches silent errors and disallows certain bad patterns.

```js
"use strict";
// x = 10; // ReferenceError in strict mode
```

## 13) Pass by value or reference in JS?
**Answer:** JS is pass-by-value. For objects, the value passed is the reference.

```js
function update(user) {
  user.name = "Sam";
}
const u = { name: "Alex" };
update(u);
console.log(u.name); // Sam
```

## 14) Is JavaScript single-threaded?
**Answer:** Main JS execution is single-threaded, but host APIs allow concurrency.

```js
console.log("JS call stack is single-threaded");
```

## 15) What is an IIFE?
**Answer:** Function that runs immediately after definition.

```js
(function () {
  console.log("IIFE executed");
})();
```
