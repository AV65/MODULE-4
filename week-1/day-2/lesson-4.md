# Lesson 5 - Introduction to Middleware in Express.js

## Learning Objectives

- Understand what middleware is in Express.js and its role in web applications.
- Learn the different types of middleware: built-in, third-party, and custom.
- Understand the order of execution for middleware functions.
- Practice writing and using middleware in an Express.js application.

---

## What is Middleware?

**Middleware** in Express.js refers to functions that have access to the request (`req`), response (`res`), and the next middleware in the application’s request-response cycle. These functions can perform various tasks, such as modifying the request or response objects, executing code, or ending the request-response cycle.

### Key Features of Middleware:
- Middleware functions execute in the order they are defined.
- Middleware can:
  - Process requests.
  - Add information to the request or response objects.
  - Terminate the request-response cycle.
  - Call the next middleware or route handler in the stack.

---

## Types of Middleware

1. **Built-in Middleware**: Provided by Express.js for common tasks like serving static files or parsing JSON data.
2. **Third-party Middleware**: Installed via npm for additional functionality, such as logging, authentication, or security.
3. **Custom Middleware**: Functions you write yourself to handle application-specific tasks.

---

## Using Middleware in Express.js

### 1. Built-in Middleware

Express provides some middleware out of the box. For example:

#### Parsing JSON
```javascript
const express = require('express');
const app = express();

app.use(express.json()); // Built-in middleware to parse JSON requests

app.post('/data', (req, res) => {
  res.send(`Received data: ${JSON.stringify(req.body)}`);
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

**Explanation**:
- `app.use(express.json())`: Middleware to parse JSON data in the request body.

---

### 2. Third-party Middleware

To use third-party middleware, install it via npm. For example, **morgan** is a popular logging middleware.

#### Logging with Morgan
```javascript
const express = require('express');
const morgan = require('morgan');
const app = express();

app.use(morgan('dev')); // Third-party middleware for logging

app.get('/', (req, res) => {
  res.send('Hello, World!');
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

**Explanation**:
- `morgan('dev')`: Logs HTTP requests in a concise format.

---

### 3. Custom Middleware

You can create your own middleware to handle specific tasks.

#### Example: Custom Logger Middleware
```javascript
const express = require('express');
const app = express();

// Custom middleware
const logger = (req, res, next) => {
  console.log(`Request Method: ${req.method}, Request URL: ${req.url}`);
  next(); // Pass control to the next middleware or route handler
};

app.use(logger); // Apply the middleware

app.get('/', (req, res) => {
  res.send('Welcome to the homepage!');
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

**Explanation**:
- **`logger`**: Logs the HTTP method and URL of incoming requests.
- **`next()`**: Ensures the request proceeds to the next middleware or route.

---

## Middleware Execution Flow

### Order Matters
Middleware functions execute in the order they are defined. For example:

```javascript
const express = require('express');
const app = express();

app.use((req, res, next) => {
  console.log('Middleware 1');
  next();
});

app.use((req, res, next) => {
  console.log('Middleware 2');
  next();
});

app.get('/', (req, res) => {
  res.send('Hello, World!');
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

**Output**:
1. "Middleware 1"
2. "Middleware 2"
3. Response: "Hello, World!"

---

### Handling Errors in Middleware

If an error occurs in middleware, pass it to the next middleware or error handler using `next(err)`.

#### Example: Error Handling Middleware
```javascript
const express = require('express');
const app = express();

// Middleware to simulate an error
app.use((req, res, next) => {
  const error = new Error('Something went wrong!');
  next(error); // Pass the error to the error-handling middleware
});

// Error-handling middleware
app.use((err, req, res, next) => {
  console.error(err.message);
  res.status(500).send('Internal Server Error');
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

**Explanation**:
- Error-handling middleware has four arguments: `(err, req, res, next)`.
- Use it to catch and respond to errors.

---

## Full Example with Multiple Middleware

```javascript
const express = require('express');
const morgan = require('morgan');
const app = express();

// Middleware to log requests
app.use(morgan('tiny'));

// Middleware to parse JSON
app.use(express.json());

// Custom middleware to add a timestamp
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();
  next();
});

// Route handler
app.get('/', (req, res) => {
  res.send(`Hello! Request received at: ${req.requestTime}`);
});

// Error-handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

---

## Summary

- Middleware is a function that processes requests and responses in the Express.js lifecycle.
- Types of middleware:
  1. **Built-in**: Provided by Express (e.g., `express.json()`).
  2. **Third-party**: Installed via npm (e.g., `morgan` for logging).
  3. **Custom**: Defined by developers for application-specific tasks.
- Middleware functions execute in the order they are defined and can modify the request/response or pass control to the next middleware.
- Error-handling middleware is used to catch and respond to errors.

---

### Video Tutorial 📹

A middleware function is demonstrated in the [Express App Setup](https://www.youtube.com/watch?v=8DploTqLstE&list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE&index=2) video in the previous lesson. For a deeper understanding of middleware, you can watch this [Middleware](https://www.youtube.com/watch?v=_GJKAs7A0_4&list=PL4cUxeGkcC9jsz4LDYc6kv3ymONOKxwBU&index=8) video up to **2 minutes and 24 seconds**.

---

## Now, start experimenting with middleware in your projects to see how it can simplify your workflows! 🚀