# 03 - Objects, Prototypes, and Classes

[<- 02](./02-Functions-Scope-Closures.md) | [Index](./00-INDEX.md) | [Next -> 04](./04-Async-Event-Loop-Promises.md)

## 1) How are objects created?
```js
const a = { x: 1 };
const b = new Object({ y: 2 });
const c = Object.create({ z: 3 });
```

## 2) What is prototypal inheritance?
Objects inherit from other objects via prototype chain.

```js
const animal = { eat() { return "eating"; } };
const dog = Object.create(animal);
console.log(dog.eat());
```

## 3) What is `__proto__` vs `prototype`?
- `__proto__`: actual prototype link of object.
- `prototype`: property of constructor function used for instances.

## 4) How does `new` keyword work?
1. Creates empty object.
2. Links prototype.
3. Binds `this`.
4. Returns object.

```js
function User(name) { this.name = name; }
const u = new User("Sam");
```

## 5) Constructor function vs class?
Classes are syntactic sugar over prototype-based constructors.

```js
class Person {
  constructor(name) { this.name = name; }
  greet() { return `Hi ${this.name}`; }
}
```

## 6) Static methods?
Available on class, not instance.

```js
class MathUtil {
  static square(n) { return n * n; }
}
console.log(MathUtil.square(4));
```

## 7) `Object.freeze` vs `Object.seal`?
- `freeze`: no add/remove/update.
- `seal`: no add/remove, update allowed.

## 8) Shallow vs deep copy?
- Shallow: nested refs shared.
- Deep: full independent copy.

```js
const a = { nest: { x: 1 } };
const shallow = { ...a };
const deep = structuredClone(a);
```

## 9) `hasOwnProperty` usage?
Checks own properties only.

```js
const obj = Object.create({ inherited: 1 });
obj.own = 2;
console.log(obj.hasOwnProperty("own")); // true
console.log(obj.hasOwnProperty("inherited")); // false
```

## 10) Difference between `in` and `hasOwnProperty`?
- `in`: includes inherited properties.
- `hasOwnProperty`: only own.

## 11) Enumerating object keys/values/entries
```js
const user = { id: 1, name: "Lee" };
console.log(Object.keys(user));
console.log(Object.values(user));
console.log(Object.entries(user));
```

## 12) What is polymorphism in JS?
Same method name with different implementations through prototypes/classes.

```js
class Animal { speak() { return "sound"; } }
class Dog extends Animal { speak() { return "woof"; } }
```

## 13) Getter and setter?
```js
class Temp {
  constructor(c) { this._c = c; }
  get fahrenheit() { return this._c * 9 / 5 + 32; }
  set celsius(v) { this._c = v; }
}
```

## 14) Private fields in class?
```js
class Counter {
  #value = 0;
  inc() { this.#value++; }
  get value() { return this.#value; }
}
```

## 15) Why prototype methods are memory efficient?
Method shared by all instances, not copied per instance.

```js
function Car(model) { this.model = model; }
Car.prototype.drive = function () { return `${this.model} driving`; };
```
