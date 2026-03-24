# 02 - Functions, Scope, and Closures

[<- 01](./01-JS-Basics.md) | [Index](./00-INDEX.md) | [Next -> 03](./03-Objects-Prototypes-Classes.md)

## 1) What is function scope?
Variables declared with `var` are visible inside the function they are declared in.

```js
function test() {
  var x = 1;
  console.log(x);
}
```

## 2) What is block scope?
`let` and `const` are visible only inside `{}` block.

```js
if (true) {
  let x = 10;
}
// console.log(x); // ReferenceError
```

## 3) What is lexical scope?
A function can access variables from its parent scope where it was defined.

```js
const outer = () => {
  const a = 5;
  return () => console.log(a);
};
outer()(); // 5
```

## 4) What is closure?
A closure is a function + its preserved lexical environment.

```js
function counter() {
  let count = 0;
  return function () {
    count++;
    return count;
  };
}
const inc = counter();
console.log(inc(), inc()); // 1 2
```

## 5) Real-world use of closures?
Data privacy and factory functions.

```js
function createBankAccount() {
  let balance = 0;
  return {
    deposit(amount) { balance += amount; },
    getBalance() { return balance; }
  };
}
```

## 6) Function declaration vs expression?
- Declaration is hoisted fully.
- Expression is not callable before assignment.

```js
sayHi(); // works
function sayHi() {}

// sayBye(); // TypeError/ReferenceError
const sayBye = function () {};
```

## 7) Arrow function vs regular function?
- Arrow has no own `this`, `arguments`.
- Regular function has dynamic `this`.

```js
const obj = {
  id: 1,
  regular() { return this.id; },
  arrow: () => this.id
};
```

## 8) What is `this` keyword?
`this` depends on how function is called.

```js
const user = {
  name: "Ana",
  getName() { return this.name; }
};
console.log(user.getName()); // Ana
```

## 9) `call`, `apply`, `bind`?
- `call`: invoke with context + args list.
- `apply`: invoke with context + args array.
- `bind`: returns new function with fixed context.

```js
function greet(city) {
  return `${this.name} from ${city}`;
}
const p = { name: "Sam" };
console.log(greet.call(p, "Pune"));
console.log(greet.apply(p, ["Delhi"]));
const g = greet.bind(p);
console.log(g("Mumbai"));
```

## 10) What is currying?
Transform function with many args into chain of single-arg functions.

```js
const add = (a) => (b) => a + b;
console.log(add(2)(3)); // 5
```

## 11) What are higher-order functions?
Functions that take/return another function.

```js
const nums = [1, 2, 3];
const doubled = nums.map((n) => n * 2);
```

## 12) What is recursion?
Function calling itself until base case.

```js
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}
```

## 13) Debounce vs throttle?
- Debounce: run after user stops triggering.
- Throttle: run at fixed interval.

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

## 14) Default parameters?
```js
function greet(name = "Guest") {
  return `Hello ${name}`;
}
```

## 15) Rest and spread operators?
- Rest `...args`: gather.
- Spread `...arr`: expand.

```js
function sum(...nums) {
  return nums.reduce((a, b) => a + b, 0);
}
const arr = [1, 2, 3];
console.log(sum(...arr));
```
