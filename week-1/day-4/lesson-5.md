# **Lesson 5 - Implementing Authentication in a MERN Stack Application**

---

## **Learning Objectives**

By the end of this lesson, you will:
1. Understand how to implement authentication in a MERN stack application.
2. Learn how to use **JWT** (JSON Web Token) for user authentication and session management.
3. Use **Bcrypt** to securely hash passwords.
4. Validate user inputs using the **Validator** library.
5. Configure **CORS** (Cross-Origin Resource Sharing) for secure communication between the frontend and backend.

---

## **What is Authentication in Web Applications?**

Authentication is the process of verifying the identity of a user before allowing access to specific resources. In modern web applications, this typically involves a **login** mechanism, where users provide credentials (such as a username and password), and a token (JWT) is returned to maintain the user's session.

---

## **JWT Overview**

**JWT** is a compact and self-contained way to securely transmit information between parties as a JSON object. It is commonly used for:
- User authentication.
- Information exchange between the frontend and backend.

A JWT consists of three parts:
1. **Header**: Contains metadata (typically the type of token and the algorithm used).
2. **Payload**: Contains the claims (data), such as user information or other data you want to share.
3. **Signature**: Ensures the token has not been tampered with.

---

## **Setting Up Authentication in the MERN Stack**

We'll build an authentication system using JWT, Bcrypt, and Validator, integrated into our MERN stack application. We’ll also configure CORS to ensure secure API communication.

---

## **1. Folder Structure Update**

We will expand our previous folder structure to include new files for authentication:

```
mern-auth/
│
├── backend/
│   ├── controllers/
│   │   ├── authController.js
│   ├── models/
│   │   ├── user.js
│   ├── routes/
│   │   ├── authRoutes.js
│   ├── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│       ├── components/
│       │   ├── Login.js
│       │   ├── Register.js
│       ├── App.js
│       ├── index.js
│
└── README.md
```

---

## **2. Backend Setup**

### **Step 1: Install Dependencies**

In the `backend` directory, we need to install additional dependencies for authentication:

```bash
npm install bcryptjs jsonwebtoken validator cors
```

- **bcryptjs**: A library for hashing passwords.
- **jsonwebtoken (JWT)**: Used to create and verify tokens.
- **validator**: A library for validating user input (e.g., email and password).
- **cors**: Enables cross-origin resource sharing to allow communication between the frontend and backend.

---

### **Step 2: Create the User Model**

We'll define the **User** model to store user credentials (email and hashed password).

**`models/user.js`**

```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
});

module.exports = mongoose.model('User', userSchema);
```

---

### **Step 3: Create the Authentication Controller**

We will create a controller to handle user registration and login. In the registration flow, we will hash the password with **bcryptjs** and validate the input using **validator**. Upon successful login, we will generate a JWT.

**`controllers/authController.js`**

```javascript
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const validator = require('validator');
const User = require('../models/user');

// Register a new user
const registerUser = async (req, res) => {
  const { email, password } = req.body;

  // Input validation
  if (!validator.isEmail(email)) {
    return res.status(400).json({ error: 'Invalid email format' });
  }
  if (password.length < 6) {
    return res.status(400).json({ error: 'Password must be at least 6 characters' });
  }

  try {
    // Check if the user already exists
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(400).json({ error: 'User already exists' });
    }

    // Hash the password
    const hashedPassword = await bcrypt.hash(password, 10);

    // Create the new user
    const newUser = new User({ email, password: hashedPassword });
    await newUser.save();

    // Return success response
    res.status(201).json({ message: 'User registered successfully' });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
};

// Login a user
const loginUser = async (req, res) => {
  const { email, password } = req.body;

  try {
    // Find the user by email
    const user = await User.findOne({ email });
    if (!user) {
      return res.status(400).json({ error: 'Invalid credentials' });
    }

    // Compare the entered password with the hashed password
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) {
      return res.status(400).json({ error: 'Invalid credentials' });
    }

    // Create a JWT token
    const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET, { expiresIn: '1h' });

    // Return the token
    res.status(200).json({ token });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
};

module.exports = { registerUser, loginUser };
```

---

### **Step 4: Create Authentication Routes**

We'll set up the routes to handle registration and login requests.

**`routes/authRoutes.js`**

```javascript
const express = require('express');
const { registerUser, loginUser } = require('../controllers/authController');
const router = express.Router();

// Registration and login routes
router.post('/register', registerUser);
router.post('/login', loginUser);

module.exports = router;
```

---

### **Step 5: Configure CORS and JWT Authentication Middleware**

We need to add CORS support and create middleware to verify the JWT token for protected routes.

**`server.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
const dotenv = require('dotenv');
const cors = require('cors');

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
app.use('/api/auth', require('./routes/authRoutes'));

// Start server
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

---

## **3. Frontend Setup**

### **Step 1: Create Login and Register Components**

We’ll create simple login and registration forms to interact with the backend.

**`src/components/Register.js`**

```javascript
import React, { useState } from 'react';
import axios from 'axios';

const Register = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await axios.post('http://localhost:5000/api/auth/register', { email, password });
      alert('Registration successful');
    } catch (err) {
      setError(err.response.data.error);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" required />
      <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} placeholder="Password" required />
      <button type="submit">Register</button>
      {error && <p>{error}</p>}
    </form>
  );
};

export default Register;
```

**`src/components/Login.js`**

```javascript
import React, { useState } from 'react';
import axios from 'axios';

const Login = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      const response = await axios.post('http://localhost:5000/api/auth/login', { email, password });
      localStorage.setItem('token', response.data.token);  // Save token in local storage
      alert('Login successful');
    } catch (err) {
      setError(err.response.data.error);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" required />
      <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} placeholder="Password" required />
      <button type="submit">Login</button>
      {error && <p>{error}</p>}
    </form>
  );
};

export default Login;
```

---

### **Step 2: Update `App.js`**

Ensure the login and register components are included in the main app.

**`src/App.js`**

```javascript
import React from 'react';
import Register from './components/Register';
import Login from './components/Login';

function App() {
  return (
    <div>
      <Register />
      <Login />
    </div>
  );
}

export default App;
```

---

## **Summary**

1. **JWT Authentication**: We used JWT for managing user sessions after login.
2. **Bcrypt**: Passwords were securely hashed using bcryptjs.
3. **Validator**: We validated user inputs such as email and password for security.
4. **CORS**: We configured CORS to allow communication between the frontend and backend.

---

## Video Tutorial 📹

To get detailed explanation and demonstration of how to implement Authentication in a MERN Stack App, watch this playlist on [MERN Auth Tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9g8OhpOZxNdhXggFz2lOuCT)

---
   
## Now you have a complete authentication system integrated into your MERN stack application! 🎉