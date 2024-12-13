# Lesson 1 - Using Mongoose with MongoDB Atlas

## Learning Objectives

- Understand what Mongoose is and its role in MongoDB applications.
- Learn how to set up a MongoDB database using MongoDB Atlas.
- Understand how to connect to MongoDB Atlas using Mongoose in an Express application.

---

## What is Mongoose?

Mongoose is an **Object Data Modeling (ODM)** library for MongoDB and Node.js. It simplifies interaction with MongoDB by providing a structured approach to managing data. With Mongoose, you can easily connect to MongoDB, enforce data structure, and handle CRUD (Create, Read, Update, Delete) operations.

---

## Key Features of Mongoose

- **Simplified Database Management**: Mongoose bridges the gap between application code and MongoDB, making data operations easier.
- **Connection Handling**: Mongoose manages MongoDB connections efficiently.
- **Middleware Support**: Perform actions during various stages of database operations.

---

## Setting Up MongoDB Atlas

### Step 1: Create a MongoDB Atlas Account

1. Visit [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Sign up for a free account and log in.

### Step 2: Create a Cluster

1. Click **Create a Cluster** in the Atlas dashboard.
2. Choose the free tier cluster.
3. Select a cloud provider and region.
4. Name your cluster (default: Cluster0) and click **Create**.

### Step 3: Create a Database User

1. Navigate to **Database Access** in the Atlas dashboard.
2. Click **Add New Database User**.
3. Set a username and password (save these credentials for later).
4. Assign "Read and Write" privileges to the user.

### Step 4: Whitelist Your IP Address

1. Go to **Network Access** and click **Add IP Address**.
2. Enter `0.0.0.0/0` to allow access from all IPs (for development purposes only).

### Step 5: Get the Connection String

1. In the Atlas dashboard, click **Connect** on your cluster.
2. Select **Connect your application**.
3. Copy the provided connection string, which looks like this:
   ```
   mongodb+srv://<username>:<password>@cluster0.mongodb.net/myFirstDatabase?retryWrites=true&w=majority
   ```

---

## Setting Up Mongoose

### Step 1: Install Mongoose

Run the following command in your project directory to install Mongoose:

```bash
npm install mongoose
```

---

## Connecting to MongoDB Atlas with Mongoose

### Code Example: `server.js`

```javascript
// Import required modules
const express = require('express');
const mongoose = require('mongoose');

// Initialize the Express app
const app = express();

// Middleware to parse JSON
app.use(express.json());

// MongoDB connection string
const mongoURI = 'mongodb+srv://<username>:<password>@cluster0.mongodb.net/myDatabase?retryWrites=true&w=majority';

// Connect to MongoDB using Mongoose
mongoose
  .connect(mongoURI, { useNewUrlParser: true, useUnifiedTopology: true })
  .then(() => console.log('Connected to MongoDB Atlas'))
  .catch((err) => console.error('MongoDB connection error:', err));

// Define a test route
app.get('/', (req, res) => {
  res.send('MongoDB Atlas connected with Mongoose!');
});

// Start the server
app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

#### Explanation:

1. **`const mongoose = require('mongoose');`**  
   - Imports Mongoose to enable communication with MongoDB.

2. **`mongoose.connect(mongoURI, {...})`**  
   - Establishes a connection to MongoDB Atlas using the connection string.
   - Options like `useNewUrlParser` and `useUnifiedTopology` ensure compatibility and efficient operation.

3. **`.then()`**  
   - Logs a success message when the connection is established.

4. **`.catch()`**  
   - Catches and logs any errors that occur during the connection process.

5. **`app.get('/')`**  
   - Defines a test route that sends a confirmation message when accessed.

6. **`app.listen(3000)`**  
   - Starts the Express server on port 3000.

---

## Running the Application

1. Replace `<username>` and `<password>` in the connection string with your MongoDB Atlas credentials.
2. Start the server:
   ```bash
   node server.js
   ```
3. Visit `http://localhost:3000` in your browser.  
   You should see the message: *"MongoDB Atlas connected with Mongoose!"*

---

## Summary

- **Mongoose** simplifies working with MongoDB, offering a robust and structured way to manage database operations.
- **MongoDB Atlas** is a cloud-hosted solution for MongoDB that integrates seamlessly with Mongoose.
- Using Mongoose with MongoDB Atlas enables easy database connection and scalable application development.

---

### Video Tutorial 📹

Watch this tutorial to learn more:

- [MongoDB Atlas & Mongoose](https://www.youtube.com/watch?v=s0anSjEeua8&list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE&index=4)

---

