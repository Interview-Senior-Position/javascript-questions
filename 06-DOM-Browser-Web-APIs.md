# 06 - DOM, Browser, and Web APIs

[<- 05](./05-Arrays-Strings-Algorithms.md) | [Index](./00-INDEX.md) | [Next -> 07](./07-ES6-Modules-Tooling.md)

## 1) What is DOM?
A tree representation of HTML document that JS can read/modify.

## 2) Select elements in DOM
```js
const byId = document.getElementById("app");
const allItems = document.querySelectorAll(".item");
```

## 3) Difference between `innerHTML`, `innerText`, `textContent`?
- `innerHTML`: includes HTML markup.
- `innerText`: visible text only.
- `textContent`: all text content.

## 4) Event bubbling and capturing?
- Capturing: top -> target
- Bubbling: target -> top (default)

```js
parent.addEventListener("click", () => console.log("parent"));
child.addEventListener("click", (e) => {
  e.stopPropagation();
  console.log("child");
});
```

## 5) Event delegation?
Attach one listener to parent, handle child events using `event.target`.

```js
list.addEventListener("click", (e) => {
  if (e.target.matches("li")) console.log(e.target.textContent);
});
```

## 6) LocalStorage vs SessionStorage vs Cookies?
- LocalStorage: persistent.
- SessionStorage: until tab closes.
- Cookies: small data sent with requests.

## 7) What is CORS?
Browser security policy controlling cross-origin requests.

## 8) What is same-origin policy?
Only same protocol+domain+port can access sensitive resources by default.

## 9) Fetch API basics
```js
async function getUsers() {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");
  if (!res.ok) throw new Error("Failed request");
  return res.json();
}
```

## 10) Abort fetch request
```js
const controller = new AbortController();
setTimeout(() => controller.abort(), 2000);
fetch("/api", { signal: controller.signal }).catch(console.error);
```

## 11) What is `debounce` for input search?
Prevent too many API calls while user types.

## 12) Difference between `DOMContentLoaded` and `load`?
- `DOMContentLoaded`: HTML parsed.
- `load`: page + all assets loaded.

## 13) Repaint vs reflow?
- Reflow: layout calculation (expensive).
- Repaint: visual redraw.

## 14) Prevent default browser behavior
```js
form.addEventListener("submit", (e) => {
  e.preventDefault();
  console.log("Custom submit flow");
});
```

## 15) Simple custom event
```js
const event = new CustomEvent("user:login", { detail: { id: 1 } });
window.dispatchEvent(event);
window.addEventListener("user:login", (e) => console.log(e.detail));
```
