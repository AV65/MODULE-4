# Lesson 6 - Using `require` and `module.exports` in Node.js

## Learning Objectives

- Understand the purpose of the `require` function in Node.js.
- Learn how to use `module.exports` to export code for reuse.
- Explore examples of using `module.exports` with simple, clear examples.
- Build confidence in applying these concepts to real-world applications.

---

## Introduction to `require` and `module.exports`

In Node.js, **`require`** is used to bring code from another file or module into your current file. This helps keep your code organized by splitting it into smaller, manageable pieces.

**`module.exports`** lets you share your code with other files. It’s like saying, "Here’s the code I want to make available for others to use."

---

## Step-by-Step Example with Explanations

### 1. Exporting and Importing a Single Function

#### Step 1: Create a `greet.js` file  
This file will have a simple function to say hello.

```javascript
// greet.js
function sayHello(name) {
  console.log(`Hello, ${name}!`);
}

// Make this function available for other files
module.exports = sayHello;
```

**Explanation:**

- `function sayHello(name)`: A function that takes a `name` and prints a greeting.
- `module.exports = sayHello`: This tells Node.js to make the `sayHello` function available for other files to use.

---

#### Step 2: Use the `greet.js` function in another file  

Create another file, `app.js`, and use the `sayHello` function.

```javascript
// app.js
const sayHello = require('./greet'); // Import the function from greet.js

sayHello('Alice'); // Call the function with a name
```

**Explanation:**

- `const sayHello = require('./greet');`: This brings the `sayHello` function from `greet.js` into the current file.
- `sayHello('Alice');`: Calls the imported function and prints "Hello, Alice!".

---

### 2. Exporting and Importing Multiple Functions

Let’s create a file that contains multiple operations, like adding and subtracting numbers.

#### Step 1: Create a `math.js` file  

```javascript
// math.js
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

// Export both functions
module.exports = { add, subtract };
```

**Explanation:**

- `function add(a, b)` and `function subtract(a, b)`: Two simple functions to add or subtract numbers.
- `module.exports = { add, subtract };`: This exports both functions in an object so they can be used elsewhere.

---

#### Step 2: Use the `math.js` functions in another file  

```javascript
// app.js
const math = require('./math'); // Import the functions from math.js

console.log(math.add(2, 3)); // Prints: 5
console.log(math.subtract(5, 3)); // Prints: 2
```

**Explanation:**

- `const math = require('./math');`: Imports the `add` and `subtract` functions as an object.
- `math.add(2, 3)` and `math.subtract(5, 3)`: Calls the imported functions.

---

## Why Use `require` and `module.exports`?

1. **Keep Code Organized**: Split your code into smaller files, each focusing on a specific task.
2. **Reusable Code**: Write a function once and use it in multiple places.
3. **Team Collaboration**: Makes it easier for teams to work on different parts of a project.

---

### Summary  

- **`require`**: Used to import modules or files into your code.
- **`module.exports`**: Used to export code for reuse in other files.
- Breaking code into smaller files improves organization and makes it easier to manage.

---

### Video Tutorial 📹  

Watch this tutorial to learn more:  
- [Node.js Modules and Require()](https://www.youtube.com/watch?v=xHLd36QoS4k&list=PL4cUxeGkcC9gcy9lrvMJ75z9maRw4byYp&index=6)  

---  

## Practice exporting and importing modules to build well-structured applications! 🚀