
# JavaScript Array Methods

This directory contains hands-on practice with JavaScript array methods.

## 1. map()

### Definition

`map()` is a built-in JavaScript array method that transforms every element of an array and returns a new array containing the transformed values.

### Syntax

```js
array.map((element, index, array) => {
  return transformedValue;
});
```

### Parameters

| Parameter | Description |
|---|---|
| element | Current element |
| index | Current element's index |
| array | Original array |

### Example

```js
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(num => num * 2);

console.log(doubled);
// [2, 4, 6, 8, 10]
```

### Important Characteristics

- Returns a new array.
- Does not modify the original array by itself.
- Processes every element.
- Result array has the same length as the original.
- Callback return values become the new array elements.

### Explicit vs Implicit Return

```js
// Explicit return
numbers.map(num => {
  return num * 2;
});

// Implicit return
numbers.map(num => num * 2);
```

### Real-world Applications

- Extracting names from user objects.
- Transforming API responses.
- Calculating discounted prices.
- Preparing data for React rendering.

### map() vs forEach()

| map() | forEach() |
|---|---|
| Returns a new array | Returns undefined |
| Used for transformation | Used for iteration and side effects |
| Collects callback results | Does not collect callback results |

### Practice Exercises

1. Multiply each number by 3.
2. Convert names to uppercase.
3. Calculate discounted product prices.
4. Add pass/fail status to student objects.

### Knowledge Check

1. What does map() return?
2. Does map() modify the original array?
3. What happens if the callback has no return statement?
4. When should map() be preferred over forEach()?

---

## Learning Progress

- [x] map() concept introduction
- [ ] map() exercises
- [ ] Code review
- [ ] filter()
- [ ] reduce()
