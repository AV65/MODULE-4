# **Lesson 4 - Building a Full-Stack MERN Application**

---

## **Learning Objectives**

By the end of this lesson, you will:
1. Understand the MERN stack architecture.
2. Learn how to create a simple full-stack MERN application.
3. Set up a MongoDB database, an Express backend, and a React frontend.
4. Use controllers to structure the backend and make the routes cleaner and more maintainable.
5. Connect the frontend with the backend.

---

## **What is the MERN Stack?**

The **MERN** stack is a combination of technologies used to build full-stack web applications:

- **M**ongoDB: A NoSQL database for storing data.
- **E**xpress.js: A backend web application framework for building RESTful APIs.
- **R**eact.js: A frontend library for building user interfaces.
- **N**ode.js: A runtime environment for executing JavaScript on the server.

---

## **Building a Simple MERN App**

We’ll create a **To-Do List App** that allows users to:
- Add tasks.
- View tasks.
- Delete tasks.

We will organize the routes using controllers for cleaner and more maintainable code.

---

## **1. Folder Structure**

Organize your project like this:

```
mern-todo/
│
├── backend/
│   ├── controllers/
│   │   ├── todoController.js
│   ├── models/
│   │   ├── todo.js
│   ├── routes/
│   │   ├── todoRoutes.js
│   ├── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│       ├── components/
│       │   ├── TodoApp.js
│       ├── App.js
│       ├── index.js
│
└── README.md
```

---

## **2. Backend Setup**

### **Step 1: Initialize the Project**

1. Create a `backend` folder:
   ```bash
   mkdir backend && cd backend
   npm init -y
   ```

2. Install dependencies:
   ```bash
   npm install express mongoose dotenv cors
   ```

### **Step 2: Set Up MongoDB**

- Create a free MongoDB Atlas account at [mongodb.com](https://www.mongodb.com/) and set up a cluster.
- Get the connection string and store it in a `.env` file as `MONGO_URI`.

### **Step 3: Create the Server**

**`server.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const dotenv = require('dotenv');

dotenv.config();
const app = express();

// Middleware
app.use(express.json());
app.use(cors());

// MongoDB connection
mongoose
  .connect(process.env.MONGO_URI, { useNewUrlParser: true, useUnifiedTopology: true })
  .then(() => console.log('Connected to MongoDB'))
  .catch((error) => console.error('Error connecting to MongoDB:', error));

// Routes
app.use('/api/todos', require('./routes/todoRoutes'));

// Start server
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

---

### **Step 4: Create a Mongoose Model**

**`models/todo.js`**

```javascript
const mongoose = require('mongoose');

const todoSchema = new mongoose.Schema({
  task: { type: String, required: true },
  completed: { type: Boolean, default: false },
});

module.exports = mongoose.model('Todo', todoSchema);
```

---

### **Step 5: Create Controllers for Routes**

Now, we will add controllers to handle the logic for the routes.

#### **Controller for To-Do Routes**

**`controllers/todoController.js`**

```javascript
const Todo = require('../models/todo');

// Get all todos
const getAllTodos = async (req, res) => {
  try {
    const todos = await Todo.find();
    res.status(200).json(todos);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
};

// Add a new todo
const addTodo = async (req, res) => {
  try {
    const newTodo = new Todo({
      task: req.body.task,
      completed: req.body.completed || false,
    });
    const savedTodo = await newTodo.save();
    res.status(201).json(savedTodo);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
};

// Delete a todo
const deleteTodo = async (req, res) => {
  try {
    const deletedTodo = await Todo.findByIdAndDelete(req.params.id);
    res.status(200).json(deletedTodo);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
};

module.exports = { getAllTodos, addTodo, deleteTodo };
```

---

### **Step 6: Create Routes**

Now, update the `routes` to use the controller functions.

#### **To-Do Routes**

**`routes/todoRoutes.js`**

```javascript
const express = require('express');
const { getAllTodos, addTodo, deleteTodo } = require('../controllers/todoController');
const router = express.Router();

// Routes
router.get('/', getAllTodos);  // Fetch all todos
router.post('/', addTodo);     // Add a new todo
router.delete('/:id', deleteTodo); // Delete a todo by ID

module.exports = router;
```

---

## **3. Frontend Setup**

### **Step 1: Initialize React**

1. Create a `frontend` folder:
   ```bash
   npx create-react-app frontend
   cd frontend
   ```

2. Install Axios:
   ```bash
   npm install axios
   ```

### **Step 2: Create Components**

**`src/components/TodoApp.js`**

```javascript
import React, { useState, useEffect } from 'react';
import axios from 'axios';

const TodoApp = () => {
  const [todos, setTodos] = useState([]);
  const [task, setTask] = useState('');

  // Fetch todos
  useEffect(() => {
    axios.get('http://localhost:5000/api/todos')
      .then((response) => setTodos(response.data))
      .catch((error) => console.error(error));
  }, []);

  // Add a new todo
  const addTodo = () => {
    axios.post('http://localhost:5000/api/todos', { task })
      .then((response) => setTodos([...todos, response.data]))
      .catch((error) => console.error(error));
    setTask('');
  };

  // Delete a todo
  const deleteTodo = (id) => {
    axios.delete(`http://localhost:5000/api/todos/${id}`)
      .then(() => setTodos(todos.filter((todo) => todo._id !== id)))
      .catch((error) => console.error(error));
  };

  return (
    <div>
      <h1>To-Do List</h1>
      <input
        type="text"
        value={task}
        onChange={(e) => setTask(e.target.value)}
        placeholder="Enter a task"
      />
      <button onClick={addTodo}>Add</button>
      <ul>
        {todos.map((todo) => (
          <li key={todo._id}>
            {todo.task}
            <button onClick={() => deleteTodo(todo._id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
};

export default TodoApp;
```

### **Step 3: Update `App.js`**

**`src/App.js`**

```javascript
import React from 'react';
import TodoApp from './components/TodoApp';

function App() {
  return (
    <div>
      <TodoApp />
    </div>
  );
}

export default App;
```

---

## **4. Connect Backend and Frontend**

- Add the backend URL to the frontend (`http://localhost:5000/api/todos`).
- Run the backend and frontend concurrently:
  - Start the backend:
    ```bash
    cd backend
    node server.js
    ```
  - Start the frontend:
    ```bash
    cd frontend
    npm start
    ```

---

## **Summary**

1. **Backend**: Created with Express and MongoDB to handle API routes using controllers for separation of concerns.
2. **Frontend**: Built with React to interact with the API and display data.
3. **Connection**: Used Axios to connect the frontend with the backend.

---

## Video Tutorial 📹

By this point, you should have completed the backend portion of the MERN Stack tutorial. Now, it's time to continue watching the remaining videos in the playlist to learn how to integrate the backend built with Node, Express, and MongoDB with the frontend developed using React.

The link to the playlist is provided below. Watch videos **#8 (Making a React App) to #14 (Finishing Touches)**

[MERN Stack Crash Course Tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE)

---

## You now have a fully functional MERN app using controllers for cleaner and more modular code! 🎉