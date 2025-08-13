# Syntax and Features

## Basic Types in TS

What is a Type?
- Type = Easy way to refer to the different properties + functions that a value has

What does value mean?
- A value is anything we can assign to variables. E.g. Strings, numbers, boolean, null, undefined, objects, functions, classes, arrays, etc.

### Primitive Types

| Type        | Example 1       | Example 2             | Example 3                |
|-------------|-----------------|-----------------------|--------------------------|
| `string`    | `"hello"`       | `'world'`             | `` `template literal` `` |
| `number`    | `42`            | `3.14`                | `-7`                     |
| `boolean`   | `true`          | `false`               |                          |
| `null`      | `null`          |                       |                          |
| `undefined` | `undefined`     |                       |                          |
| `bigint`    | `900719925n`    | `1234567890123456789n`|                          |
| `symbol`    | `Symbol()`      | `Symbol('id')`        |                          |
| `never`     | `function(): never { throw new Error() }` |                          |                          |
| `void`      | `function(): void {}` |                |                          |

### Object Types

| Type        | Example 1          | Example 2           | Example 3                |
|-------------|--------------------|---------------------|--------------------------|
| `array`     | `[1, 2, 3]`        | `['a', 'b', 'c']`   |                          |
| `object`    | `{ key: 'val'}`    | `{ a: 1, b: 2 }`    |                          |
| `tuple`     | `[1, 'a']`         | `[true, 42]`        |                          |
| `any`       | `42`               | `'anything'`        | `true`                   |
| `unknown`   | `42`               | `'unknown value'`   |                          |

Why care about types?
- Types are used by the Typescript Compiler to analyze our code for errors
- Types allow other engineers to understand what values are flowing around our codebase

Where do we use types?

- Everywhere!

## Type Annotations

Type annotations is code we add to tell Typescript what type of value a variable will refer to.

The `: number` is the type annotation for apples -
- `const apples: number = 5;` - valid TS
- `const apples: number = true;` - TS error

Works the same for updating variables too -

``` typescript
let apples: number = 5;

apples = 10; // valid TS
apples = 'blah'; // TS error
```

More type annotation examples showing `: type` = `value / object instance` -

``` typescript
// Variables
let apples: number = 5;
let speed: string = 'fast';
let hasName: boolean = true;

let nothingMuch: null = null;
let nothing: undefined = undefined;

// built in objects
let now: Date = new Date();

// Array
let colors: string[] = ['red','green', 'blue'];
let myNumbers: number[] = [1,2,3];
let truths: boolean = [true, true, false];

// Classes (note, classes are capitol, lower case is an instance of object)
class Car {}
let car: Car = new Car();

// Object literal (note, semicolon is only used for separating prop name and type combo)
let point: {x: number; y: number} = {
  x: 10,
  y: 20
};

// Function: Part 1 - variable of function annotation -
// variable annotation is the `: (i: number) => void` part that is a description of the variable
// everything to right of `=` is the function implementation
const logNumber: (i: number) => void = (i: number) => {
  console.log(i);
};

// Function: Part 2 - function annotation -
// Always add annotations for arguments (e.g. a and b)!
// Optionally add type for output, only using type inference when needed

const add = (a: number, b: number): number => {
  return a + b;
}

const subtract = (a: number, b: number) => {
  a - b; // missing the return keyword will not give an error when output type is inferred
}

// Example using a named function:
function divide(a: number, b: number): number {
  return a / b;
}

// Example using an anonymous function:
const multiply = function(a: number, b: number): number {
  return a * b;
}

// Void - when a function that does not return anything
const logger = (message: string): void => {
  console.log(message);
}

// Never (rare case) - function does not ever reach end of function and exit function early w/o returning a value
const throwError = (message: string): never => {
  throw new Error(message);
}

// Alternative to never example above
// Is to have logic wrapping short circuit logic
const throwError = (message: string): void => {
  if (!message) {
    throw new Error(message);
  }
}


```

## Type Inference

Type inference is when Typescript tries to figure out what type of value a variable refers to.

If declaration and initialization are on the same line, Typescript will figure out the type of for us, the developer.

Example:
```typescript
// "variable declaration" = "variable initialization" are on same line - type inference works
 const color = 'red';

// When "variable declaration" and "variable initialization" are not on same line, 
// then type inference does not work
let apples;
apples = 5;
```

## Annotations vs Inference

When to use Type annotations -
1. When we declare a variable on one line then initialize it later
1. When we want a variable to have a type that can't be inferred
1. When a function returns the 'any' type and we need to clarify the value

When to use Type inference - 
- Always!

Why? Typescript guesses the type through inference and we (developers) only need to tell Typescript the type when it is needed.

When to use Type annotations examples -

**1) When we declare it on one line and initialize it on another -**

```typescript
let words = ['red', 'green', 'blue'];

// AVOID:
let foundWord;

// PREFER:
let foundWord: boolean;
or initialized with default value
let foundWord = false;

for (let i = 0; i < words.length; i+++) {
  if (words[i] === 'green') {
    foundWord = true;
  }
}
```

**2) Function that returns the 'any' type and we need to clarify the value -**

```typescript
const json = '{"x": 10, "y": 20}';

// AVOID:
const coordinates = JSON.parse(json);
console.log(coordinates); // returns any type

// PREFER:
const coordinates: { x: number; y: number } = JSON.parse(json);
console.log(coordinates); // Will have compile errors for any type referenced not 'x' or 'y' numbers.
```

**3) When we want a variable to have a type that can't be inferred -**

```typescript
let numbers = [-10, -1, 12];
// Use the pipe | symbol to express a single variable with different types:
let numberAboveZero: boolean | number = false;

for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] > 0) {
    numbersAboveZero = numbers[i];
}

NOTE: Above is not a great example, but is an example.
```

## Type definition files

...

## Arrays in TS

..

## Modules systems

..

## Classes + Refresher in OOP

..

# Design Patterns

...

---

SOURCE: Udemy course: [Typescript: The Complete Developers Guide](https://www.udemy.com/course/typescript-the-complete-developers-guide)

