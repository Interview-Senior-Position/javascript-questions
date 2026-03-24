# 05 - Arrays, Strings, and Algorithms (Interview Style)

[<- 04](./04-Async-Event-Loop-Promises.md) | [Index](./00-INDEX.md) | [Next -> 06](./06-DOM-Browser-Web-APIs.md)

## 1) `map` vs `forEach`?
- `map` returns new array.
- `forEach` returns `undefined`.

```js
const nums = [1, 2, 3];
const doubled = nums.map((n) => n * 2);
```

## 2) `filter` and `reduce` use cases?
```js
const even = nums.filter((n) => n % 2 === 0);
const sum = nums.reduce((acc, n) => acc + n, 0);
```

## 3) Remove duplicates from array
```js
const unique = (arr) => [...new Set(arr)];
```

## 4) Flatten nested array
```js
const arr = [1, [2, [3]]];
console.log(arr.flat(Infinity));
```

## 5) Reverse string
```js
const reverse = (s) => s.split("").reverse().join("");
```

## 6) Check palindrome
```js
const isPalindrome = (s) => {
  const clean = s.toLowerCase().replace(/[^a-z0-9]/g, "");
  return clean === [...clean].reverse().join("");
};
```

## 7) Count character frequency
```js
function freq(str) {
  return [...str].reduce((m, ch) => {
    m[ch] = (m[ch] || 0) + 1;
    return m;
  }, {});
}
```

## 8) Find max in array
```js
const max = (arr) => Math.max(...arr);
```

## 9) Two-sum problem
```js
function twoSum(nums, target) {
  const map = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (map.has(need)) return [map.get(need), i];
    map.set(nums[i], i);
  }
  return [];
}
```

## 10) Merge two sorted arrays
```js
function mergeSorted(a, b) {
  let i = 0, j = 0, out = [];
  while (i < a.length && j < b.length) {
    out.push(a[i] <= b[j] ? a[i++] : b[j++]);
  }
  return out.concat(a.slice(i), b.slice(j));
}
```

## 11) Big-O basics in JS interviews
- `O(1)`: object lookup, push/pop (average)
- `O(n)`: linear scan
- `O(log n)`: binary search
- `O(n log n)`: efficient sorts
- `O(n^2)`: nested loops

## 12) Binary search
```js
function binarySearch(arr, target) {
  let l = 0, r = arr.length - 1;
  while (l <= r) {
    const m = Math.floor((l + r) / 2);
    if (arr[m] === target) return m;
    if (arr[m] < target) l = m + 1;
    else r = m - 1;
  }
  return -1;
}
```

## 13) Anagram check
```js
const normalize = (s) => s.toLowerCase().split("").sort().join("");
const isAnagram = (a, b) => normalize(a) === normalize(b);
```

## 14) Rotate array by k
```js
function rotate(arr, k) {
  k %= arr.length;
  return arr.slice(-k).concat(arr.slice(0, -k));
}
```

## 15) Deep clone object
```js
const clone = (obj) => structuredClone(obj);
```
