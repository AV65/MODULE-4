# Lesson 1 - Auth Login with Passport.js (OPTIONAL LESSON)

## Learning Objectives

- Understand what Passport.js is and its role in authentication.
- Learn how to set up Passport.js for login authentication in an Express application.
- Understand how to handle user sessions using Passport.js.

---

## What is Passport.js?

Passport.js is an **authentication middleware** for Node.js. It is extremely flexible and can be used to authenticate users using a wide range of strategies, such as username and password, Facebook, Google, and more. Passport.js is designed to be simple and unobtrusive, making it easy to integrate into any Express application.

---

## Key Features of Passport.js

- **Modular Authentication**: Passport.js supports a variety of authentication strategies like local username and password, OAuth, and others.
- **Session Handling**: Passport.js helps manage user sessions, maintaining login states across multiple requests.
- **Middleware Integration**: It integrates seamlessly with Express.js, making it easy to add authentication to your application.

---

## Setting Up Passport.js for User Authentication

### Step 1: Install Dependencies

In your project directory, run the following command to install the necessary modules:

```bash
npm install passport passport-local express-session bcryptjs
```

- **passport**: Core Passport.js authentication library.
- **passport-local**: Local strategy for authenticating with a username and password.
- **express-session**: Middleware to handle sessions.
- **bcryptjs**: A library to hash passwords for secure storage.

---

### Step 2: Configure Passport.js

1. **Setup Passport Strategy**

First, create a file to define the Passport Local strategy. For this example, we’ll authenticate users with a username and password.

#### Code Example: `passportConfig.js`

```javascript
const passport = require('passport');
const LocalStrategy = require('passport-local').Strategy;
const bcrypt = require('bcryptjs');
const User = require('./models/User');  // Assuming you have a User model

passport.use(new LocalStrategy(
  { usernameField: 'email' }, // Specify custom field for username (default is 'username')
  async (email, password, done) => {
    try {
      const user = await User.findOne({ email });

      if (!user) {
        return done(null, false, { message: 'Incorrect email.' });
      }

      const isMatch = await bcrypt.compare(password, user.password);
      if (!isMatch) {
        return done(null, false, { message: 'Incorrect password.' });
      }

      return done(null, user);
    } catch (err) {
      return done(err);
    }
  }
));

// Serialize user to store in session
passport.serializeUser((user, done) => {
  done(null, user.id);
});

// Deserialize user from session
passport.deserializeUser(async (id, done) => {
  try {
    const user = await User.findById(id);
    done(null, user);
  } catch (err) {
    done(err);
  }
});
```

#### Explanation:

1. **`passport.use(new LocalStrategy(...))`**  
   - Defines the local authentication strategy.
   - `email` and `password` are passed as arguments and checked against the database.
   
2. **`bcrypt.compare()`**  
   - Compares the entered password with the hashed password stored in the database.

3. **`passport.serializeUser()` and `passport.deserializeUser()`**  
   - These functions handle session management by serializing the user into the session on successful login and deserializing it on each subsequent request.

---

### Step 3: Configure Express and Passport Middleware

Now, set up your Express application to use Passport.js for authentication.

#### Code Example: `server.js`

```javascript
const express = require('express');
const passport = require('passport');
const session = require('express-session');
const User = require('./models/User');  // Assuming a User model exists
require('./passportConfig');  // Import the Passport configuration

const app = express();

// Middleware to parse JSON
app.use(express.json());

// Set up session middleware
app.use(session({
  secret: 'secret',  // Replace with a stronger secret
  resave: false,
  saveUninitialized: false
}));

// Initialize Passport and session management
app.use(passport.initialize());
app.use(passport.session());

// POST route to authenticate user
app.post('/login', passport.authenticate('local', {
  successRedirect: '/dashboard',
  failureRedirect: '/login',
  failureFlash: true
}));

// A protected route that requires authentication
app.get('/dashboard', (req, res) => {
  if (!req.isAuthenticated()) {
    return res.redirect('/login');
  }
  res.send('Welcome to the Dashboard!');
});

// Login page route
app.get('/login', (req, res) => {
  res.send('<form method="POST" action="/login"><input name="email" /><input name="password" type="password" /><button type="submit">Login</button></form>');
});

// Start the server
app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

#### Explanation:

1. **`express-session()`**  
   - Handles session management, storing session data such as the logged-in user's ID.
   
2. **`passport.initialize()` and `passport.session()`**  
   - Initializes Passport.js and sets up session management for authentication.

3. **`passport.authenticate('local', {...})`**  
   - Authenticates the user using the `local` strategy (email and password).
   - If successful, redirects the user to the `/dashboard` route; otherwise, redirects to `/login`.

4. **`req.isAuthenticated()`**  
   - Checks if the user is authenticated. If not, redirects to the login page.

---

## Running the Application

1. Set up the `User` model and implement user registration with hashed passwords (using `bcryptjs`).
2. Start the server:
   ```bash
   node server.js
   ```
3. Visit `http://localhost:3000/login` and attempt to log in using a registered user.

---

## Summary

- **Passport.js** provides an easy way to implement authentication in Node.js applications.
- Using the **Local Strategy**, we authenticate users with their email and password, storing the session to maintain the logged-in state.
- **Session Management** with Passport ensures users remain logged in across multiple requests.

---

### Video Tutorial 📹

Watch this playlist to learn more:

- [OAuth Login (Passport.js) Tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9jdm7QX143aMLAqyM-jTZ2x)