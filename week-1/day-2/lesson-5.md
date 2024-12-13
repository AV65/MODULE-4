# Lesson 5 - Using `express.Router()` in Express.js

## Learning Objectives

- Understand the purpose and advantages of using `express.Router()` in Express.js.
- Learn how to create and use `express.Router()` for modularizing routes.
- Explore step-by-step examples with explanations of all code used.

---

## What is `express.Router()`?

`express.Router()` is a feature in Express.js that helps organize your application’s routes into modular, manageable, and reusable components. It allows you to define route handlers in separate files or sections and combine them in the main application. This approach is especially useful in large-scale applications.

Think of `express.Router()` as a mini version of an Express app that you can use to group related routes and middleware together.

---

## Why Use `express.Router()`?

- **Code Organization**: Helps separate routes into multiple files, keeping the codebase clean and modular.
- **Reusability**: Makes it easier to reuse route logic across different parts of an application.
- **Middleware Management**: Middleware specific to a group of routes can be applied directly to the `Router` object.

---

## Step-by-Step Guide to Using `express.Router()`

Let’s walk through creating and using `express.Router()` to handle user-related routes.

### **Directory Structure**

Here’s a sample structure for an Express application:

```
my-express-app/
│
├── routes/
│   └── userRoutes.js
├── server.js
└── package.json
```

### **1. Main File (server.js)**

This is the entry point for the application. It sets up the server and integrates the `userRoutes`.

#### Code:

```javascript
// Import required modules
const express = require('express');
const userRoutes = require('./routes/userRoutes'); // Import the user routes

// Initialize the app
const app = express();

// Middleware to parse JSON
app.use(express.json());

// Use the userRoutes for routes starting with '/users'
app.use('/users', userRoutes);

// Start the server
app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

#### Explanation:

1. **`const express = require('express');`**  
   - Imports the Express library to set up the application.

2. **`const userRoutes = require('./routes/userRoutes');`**  
   - Imports the routes defined in `userRoutes.js`.

3. **`app.use(express.json());`**  
   - Adds middleware to parse incoming JSON requests.

4. **`app.use('/users', userRoutes);`**  
   - Mounts the `userRoutes` router under the `/users` path. All routes in `userRoutes` will now be prefixed with `/users`.

5. **`app.listen(3000, ...);`**  
   - Starts the server and listens for incoming requests on port 3000.

---

### **2. Router File (routes/userRoutes.js)**

This file contains all user-related routes.

#### Code:

```javascript
// Import required modules
const express = require('express');

// Create a Router object
const router = express.Router();

// Define a route for getting all users
router.get('/', (req, res) => {
  res.send('List of users');
});

// Define a route for creating a user
router.post('/', (req, res) => {
  const newUser = req.body; // Access the request body
  res.send(`User ${newUser.name} created successfully`);
});

// Define a route for getting a specific user by ID
router.get('/:id', (req, res) => {
  const userId = req.params.id; // Access the dynamic route parameter
  res.send(`Details of user with ID: ${userId}`);
});

// Export the router
module.exports = router;
```

#### Explanation:

1. **`const express = require('express');`**  
   - Imports the Express library to use its routing capabilities.

2. **`const router = express.Router();`**  
   - Creates a new instance of a Router object.

3. **`router.get('/', (req, res) => {...});`**  
   - Defines a GET route at `/` (relative to `/users`). When accessed, it sends back a list of users.

4. **`router.post('/', (req, res) => {...});`**  
   - Defines a POST route at `/` (relative to `/users`). It reads data from the request body (`req.body`) and sends a success message.

5. **`router.get('/:id', (req, res) => {...});`**  
   - Defines a GET route with a dynamic parameter (`:id`). When accessed, it sends back the details of the user with the specified ID. 
   - **`req.params.id`** retrieves the value of the `id` parameter in the route.

6. **`module.exports = router;`**  
   - Exports the router object so it can be used in `server.js`.

---

## Running the Application

1. **Start the Server**:  
   Run the following command in your terminal:
   ```bash
   node server.js
   ```

2. **Access the Routes**:  
   - **GET `/users`**: Returns "List of users".
   - **POST `/users`**: Sends data in JSON format:
     ```json
     {
       "name": "John Doe"
     }
     ```
     Returns: `User John Doe created successfully`.
   - **GET `/users/:id`**: Example: `/users/123`. Returns: `Details of user with ID: 123`.

---

## Summary

- `express.Router()` is used to modularize and manage routes in Express applications.
- It allows you to group related routes and apply middleware to specific route groups.
- The `Router` object is exported and integrated into the main app using `app.use()`.

---

### Video Tutorial 📹

Learn more about `express.Router()` with this detailed video:

- [Express Router & API Routes](https://www.youtube.com/watch?v=Ll6knx7sFis&list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE&index=4)

---

## Now, start experimenting Express Router in your projects to see how it can simplify your workflows! 🚀