# Lesson 3 - Understanding Controllers in Express.js

---

## **Learning Objectives**

By the end of this lesson, you will:
- Understand what controllers are and why they are used.
- Learn how to create and use controllers in an Express.js application.
- Explore the concept of separating concerns in application development.
- Write a complete controller for managing user-related operations, explaining each line of code.

---

## **What are Controllers?**

In Express.js, **controllers** are functions or modules that contain the logic for handling specific HTTP requests and responses. They serve as a bridge between the routes and the database or business logic of the application. 

**Why use controllers?**
- **Separation of concerns**: Keeps route definitions and logic separate for better organization.
- **Reusability**: Allows the same controller to be used across multiple routes.
- **Maintainability**: Makes the application easier to read, test, and maintain.

---

### **Step-by-Step Example**

We’ll create a controller to handle operations for a `User` model.

---

#### **1. Folder Structure**
Ensure your project is organized as follows:

```
project-folder/
│
├── controllers/
│   └── userController.js
├── models/
│   └── user.js
├── routes/
│   └── userRoutes.js
├── server.js
```

---

#### **2. Define the Controller**

Create a file called `userController.js` in the `controllers/` folder.

```javascript
// Import the User model
const User = require('../models/user');

// Controller to create a new user
const createUser = async (req, res) => {
  try {
    const newUser = new User(req.body); // Creates a new user from the request body
    const savedUser = await newUser.save(); // Saves the user to the database
    res.status(201).json(savedUser); // Sends the saved user as a response
  } catch (error) {
    res.status(400).json({ error: error.message }); // Sends an error response if something goes wrong
  }
};

// Controller to fetch all users
const getAllUsers = async (req, res) => {
  try {
    const users = await User.find(); // Retrieves all users from the database
    res.status(200).json(users); // Sends the list of users as a response
  } catch (error) {
    res.status(500).json({ error: error.message }); // Sends an error response if something goes wrong
  }
};

// Export the controllers
module.exports = {
  createUser,
  getAllUsers,
};
```

**Line-by-Line Explanation**:

1. **`const User = require('../models/user');`**  
   - Imports the `User` model, which defines the structure and methods for interacting with the `users` collection in MongoDB.

2. **`const createUser = async (req, res) => { ... }`**  
   - Defines the `createUser` controller function.
   - It is asynchronous because it interacts with the database, which is an I/O operation.

3. **`const newUser = new User(req.body);`**  
   - Creates a new instance of the `User` model with data from the request body (`req.body`).

4. **`const savedUser = await newUser.save();`**  
   - Saves the newly created user to the database and waits for the operation to complete.

5. **`res.status(201).json(savedUser);`**  
   - Sends the newly saved user back to the client with a `201 Created` HTTP status code.

6. **`res.status(400).json({ error: error.message });`**  
   - Catches errors (e.g., validation errors) and sends them to the client with a `400 Bad Request` status code.

7. **`const getAllUsers = async (req, res) => { ... }`**  
   - Defines the `getAllUsers` controller function, which retrieves all users from the database.

8. **`const users = await User.find();`**  
   - Queries the database for all documents in the `users` collection.

9. **`res.status(200).json(users);`**  
   - Sends the list of users to the client with a `200 OK` HTTP status code.

10. **`res.status(500).json({ error: error.message });`**  
    - Handles server errors and sends a `500 Internal Server Error` status code to the client.

11. **`module.exports = { createUser, getAllUsers };`**  
    - Exports the `createUser` and `getAllUsers` functions so they can be used in other parts of the application.

---

#### **3. Define Routes**

Create a file called `userRoutes.js` in the `routes/` folder.

```javascript
const express = require('express');
const { createUser, getAllUsers } = require('../controllers/userController');

const router = express.Router();

// Route to create a new user
router.post('/users', createUser);

// Route to fetch all users
router.get('/users', getAllUsers);

module.exports = router;
```

**Line-by-Line Explanation**:

1. **`const express = require('express');`**  
   - Imports the Express library.

2. **`const { createUser, getAllUsers } = require('../controllers/userController');`**  
   - Imports the `createUser` and `getAllUsers` controller functions.

3. **`const router = express.Router();`**  
   - Creates a new router instance to handle routes related to users.

4. **`router.post('/users', createUser);`**  
   - Defines a POST route to `/users` and associates it with the `createUser` controller.

5. **`router.get('/users', getAllUsers);`**  
   - Defines a GET route to `/users` and associates it with the `getAllUsers` controller.

6. **`module.exports = router;`**  
   - Exports the router so it can be used in the main application.

---

#### **4. Use the Routes in the Application**

Modify `server.js` to use the routes:

```javascript
const express = require('express');
const mongoose = require('mongoose');
const userRoutes = require('./routes/userRoutes');

const app = express();
app.use(express.json());

// MongoDB connection
mongoose
  .connect('mongodb+srv://<username>:<password>@cluster0.mongodb.net/myDatabase', {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  })
  .then(() => console.log('Connected to MongoDB Atlas'))
  .catch((err) => console.error('Connection error:', err));

// Use the user routes
app.use('/api', userRoutes);

app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

**Line-by-Line Explanation**:

1. **`const userRoutes = require('./routes/userRoutes');`**  
   - Imports the user-related routes.

2. **`app.use('/api', userRoutes);`**  
   - Tells the application to use the `userRoutes` for any path starting with `/api`.

---

## Video Tutorial 📹

Learn more about `Controller Functions` with these videos:

- [Controllers PART 1](https://www.youtube.com/watch?v=oEHHjs1UVXQ&list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE&index=6)
- [Controllers PART 2](https://www.youtube.com/watch?v=oEHHjs1UVXQ&list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE&index=7)

---

## **Summary**

- **Controllers**: Encapsulate logic for handling requests and responses.
- **Routes**: Define endpoints and associate them with specific controllers.
- **Separation of concerns**: Improves code organization and maintainability.

This lesson demonstrated how to use controllers to cleanly separate your application’s logic. Controllers interact with models and handle the core operations, making your routes concise and your application more maintainable.