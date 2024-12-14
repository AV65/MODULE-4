# Lesson 2 - Models and Schemas in Mongoose

---

## Learning Objectives

- Understand the purpose of Mongoose schemas and models.
- Learn how to define a schema and create a model.
- Understand each line of code and its role in building a Node.js application.
- Learn why schemas and models are important in organizing and interacting with data in MongoDB.

---

## What are Models and Schemas in Mongoose?

In Mongoose, **schemas** and **models** are essential concepts that help define the structure and behavior of your data in MongoDB.

- **Schema**: A schema is like a blueprint for the structure of your data. It defines the fields, types of data, default values, and validation rules for documents in a MongoDB collection. A schema helps ensure that data is stored in a consistent way.
  
- **Model**: A model is a compiled version of the schema. Once a schema is defined, you can create a model from it. The model is used to interact with the MongoDB collection that corresponds to the schema. It provides methods to perform CRUD operations like creating, reading, updating, and deleting documents.

---

## Code Example

Here’s the code to define a schema and create a model for a `User` collection in MongoDB.

---

### Step 1: Defining a Schema

Create a new file called `user.js` in the `models` directory:

```javascript
const mongoose = require('mongoose');

// Define the User schema
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
    unique: true,
  },
  age: {
    type: Number,
    min: 18,
  },
  createdAt: {
    type: Date,
    default: Date.now,
  },
});
```

---

### Line-by-Line Explanation

#### 1. **`const mongoose = require('mongoose');`**

- **Purpose**: Imports the Mongoose library into your file.
- **Why**: Mongoose is a library that helps you interact with MongoDB by providing an abstraction layer that includes schemas, models, and validation.

#### 2. **`const userSchema = new mongoose.Schema({...})`**

- **Purpose**: Defines the structure (schema) of a MongoDB document in the `User` collection.
- **What it does**:  
  - `mongoose.Schema` is a constructor function for creating a schema object.  
  - You pass an object to define the fields in the document.

#### 3. **`name: { type: String, required: true }`**

- **Purpose**: Adds a `name` field to the schema.
- **Explanation**:
  - `type: String`: Specifies the data type for the field.
  - `required: true`: Makes the field mandatory when creating a document.

#### 4. **`email: { type: String, required: true, unique: true }`**

- **Purpose**: Adds an `email` field with additional constraints.
- **Explanation**:
  - `type: String`: Sets the data type as a string.
  - `required: true`: Ensures that this field must be provided.
  - `unique: true`: Ensures that no two documents in the collection can have the same email.

#### 5. **`age: { type: Number, min: 18 }`**

- **Purpose**: Adds an `age` field with validation.
- **Explanation**:
  - `type: Number`: Specifies the data type as a number.
  - `min: 18`: Validates that the value must be at least 18.

#### 6. **`createdAt: { type: Date, default: Date.now }`**

- **Purpose**: Adds a `createdAt` field with a default value.
- **Explanation**:
  - `type: Date`: Sets the data type as a date.
  - `default: Date.now`: Automatically sets the field to the current date and time when a document is created.

---

### Step 2: Creating a Model

After defining the schema, create a model using it:

```javascript
// Create the User model
const User = mongoose.model('User', userSchema);

module.exports = User;
```

---

### Line-by-Line Explanation

#### 7. **`const User = mongoose.model('User', userSchema);`**

- **Purpose**: Creates a Mongoose model based on the schema.
- **Explanation**:
  - `mongoose.model('User', userSchema)`:
    - The first argument (`'User'`) is the name of the model.
    - Mongoose automatically maps this to a MongoDB collection named `users` (pluralized form).
    - The second argument (`userSchema`) links the schema to the model.

#### 8. **`module.exports = User;`**

- **Purpose**: Exports the `User` model so it can be used in other parts of the application.
- **Why**: This allows other files to import and use the `User` model for database operations.

---

### Step 3: Using the Model in an Application

You can now use the `User` model in your application code:

```javascript
const express = require('express');
const mongoose = require('mongoose');
const User = require('./models/user');

const app = express();
app.use(express.json());

// Connect to MongoDB
mongoose
  .connect('mongodb+srv://<username>:<password>@cluster0.mongodb.net/myDatabase?retryWrites=true&w=majority', {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  })
  .then(() => console.log('Connected to MongoDB Atlas'))
  .catch((err) => console.error('Connection error:', err));

// Create a new user
app.post('/users', async (req, res) => {
  try {
    const newUser = new User(req.body);
    const savedUser = await newUser.save();
    res.status(201).json(savedUser);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// Fetch all users
app.get('/users', async (req, res) => {
  try {
    const users = await User.find();
    res.status(200).json(users);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Start the server
app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

---

### Line-by-Line Explanation (Key Parts)

#### **1. Import Required Libraries**

```javascript
const express = require('express');
```
- **Purpose**: Imports the Express.js framework, which simplifies building web applications and APIs.
- **What it does**: Makes the `express` module available for creating a web server.

```javascript
const mongoose = require('mongoose');
```
- **Purpose**: Imports the Mongoose library, used for interacting with MongoDB.
- **What it does**: Enables defining schemas and working with MongoDB in an organized way.

```javascript
const User = require('./models/user');
```
- **Purpose**: Imports the `User` model, which defines the structure of the documents in the `users` collection.
- **What it does**: Makes the `User` model available for performing database operations.

---

#### **2. Create an Express Application**

```javascript
const app = express();
```
- **Purpose**: Creates an instance of an Express application.
- **What it does**: Provides methods for routing, middleware, and other web application functionalities.

```javascript
app.use(express.json());
```
- **Purpose**: Adds middleware to the application that parses incoming JSON request bodies.
- **What it does**: Ensures the request body is automatically converted into a JavaScript object.

---

#### **3. Connect to MongoDB**

```javascript
mongoose
  .connect('mongodb+srv://<username>:<password>@cluster0.mongodb.net/myDatabase?retryWrites=true&w=majority', {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  })
```
- **Purpose**: Establishes a connection to a MongoDB database hosted on MongoDB Atlas.
- **What it does**:
  - `mongodb+srv://<username>:<password>@cluster0.mongodb.net/myDatabase?retryWrites=true&w=majority`: The connection string contains:
    - `<username>` and `<password>`: Credentials for the MongoDB database.
    - `cluster0.mongodb.net`: The domain of the database cluster.
    - `myDatabase`: The database name.
    - Additional options (`retryWrites=true`, `w=majority`) configure how data writes are handled.
  - `useNewUrlParser: true`: Ensures the connection string is parsed properly.
  - `useUnifiedTopology: true`: Enables new server discovery and monitoring engine.

```javascript
.then(() => console.log('Connected to MongoDB Atlas'))
```
- **Purpose**: Handles the successful connection to the database.
- **What it does**: Logs a success message to the console.

```javascript
.catch((err) => console.error('Connection error:', err));
```
- **Purpose**: Handles errors during the connection attempt.
- **What it does**: Logs the error message if the connection fails.

---

#### **4. Create a New User**

```javascript
app.post('/users', async (req, res) => {
```
- **Purpose**: Defines a route for creating a new user.
- **What it does**: Listens for HTTP POST requests to `/users`.

```javascript
  try {
    const newUser = new User(req.body);
```
- **Purpose**: Creates

 a new `User` document based on the request body.
- **What it does**: Initializes a new instance of the `User` model with the data received from the client.

```javascript
    const savedUser = await newUser.save();
    res.status(201).json(savedUser);
```
- **Purpose**: Saves the new user document to the database.
- **What it does**: Uses the `.save()` method of the Mongoose model to persist the user in MongoDB.

```javascript
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
```
- **Purpose**: Handles any errors that occur during user creation.
- **What it does**: Sends a response with a 400 status code and the error message if something goes wrong.

---

#### **5. Fetch All Users**

```javascript
app.get('/users', async (req, res) => {
```
- **Purpose**: Defines a route for fetching all users.
- **What it does**: Listens for HTTP GET requests to `/users`.

```javascript
    const users = await User.find();
    res.status(200).json(users);
```
- **Purpose**: Retrieves all documents from the `users` collection.
- **What it does**: Uses the `.find()` method to fetch all users from MongoDB.

```javascript
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
```
- **Purpose**: Handles any errors that occur during fetching users.
- **What it does**: Sends a response with a 500 status code and the error message if something goes wrong.

---

### Conclusion

Schemas and models in Mongoose are essential for organizing and interacting with data in MongoDB. The schema defines the structure and constraints for the data, while the model provides methods for querying and manipulating the data.