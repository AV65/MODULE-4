# Lesson 3 - Introduction to Express.js and Setting It Up

## Learning Objectives

- Understand what Express.js is and its role in building web applications.
- Learn how to set up an Express.js project.
- Understand the key features and advantages of using Express.js.
- Explore how to write a basic Express.js application step-by-step, explaining each line of code.

---

## What is Express.js?

**Express.js** is a minimal and flexible web application framework for Node.js. It simplifies the process of building and managing web servers and APIs by providing a set of robust tools and middleware. Express.js helps you create routes, handle HTTP requests, and interact with databases easily.

Think of Express.js as the "server side" framework that allows you to handle HTTP requests and responses, much like how a kitchen in a restaurant handles food orders and serves dishes.

---

## Key Features of Express.js

- **Routing:** Express makes it easy to define routes that handle different types of HTTP requests (GET, POST, PUT, DELETE).
- **Middleware Support:** Middleware functions allow you to modify the request or response objects, perform actions (like logging), and handle errors.
- **Template Engines:** You can use template engines to render HTML dynamically.
- **Simplifies Server Setup:** Express streamlines the process of creating and managing servers, making it quicker to build applications.

---

## How to Install Express.js

To use Express.js, you need to install Node.js and npm (Node Package Manager) first. If you haven’t installed them, download and install them from [Node.js website](https://nodejs.org/).

Once Node.js and npm are installed, follow these steps to install Express.js:

1. **Create a new directory for your project** (Optional but recommended):
   ```bash
   mkdir my-express-app
   cd my-express-app
   ```

2. **Initialize a new Node.js project**:
   Run the following command in your terminal. This will create a `package.json` file for your project.
   ```bash
   npm init -y
   ```

3. **Install Express.js**:
   Run the following command to install Express.js:
   ```bash
   npm install express
   ```

   This will add Express.js to the `node_modules` folder and update your `package.json` file with Express as a dependency.

---

## Step-by-Step Guide to Set Up an Express.js App

Let’s now walk through the process of creating a simple Express.js server. We will explain each line of code to ensure you understand how it works.

1. **Create a New File (`server.js`)**:  
   Create a new file called `server.js` in your project directory. This will contain all the code for your server.

2. **Import Express**:  
   The first step is to import the Express module using `require`.
   ```javascript
   const express = require('express');
   ```
   - `require('express')` imports the Express library into your file. This gives you access to all the functions and features provided by Express.

3. **Create an Express App**:  
   Next, we create an instance of an Express application.
   ```javascript
   const app = express();
   ```
   - `express()` is a function that initializes an Express application. The `app` object will be used to define routes and handle HTTP requests.

4. **Define a Route**:  
   Let's define a route to handle HTTP GET requests. When a client accesses the root URL (`/`), the server will respond with a "Hello, World!" message.
   ```javascript
   app.get('/', (req, res) => {
     res.send('Hello, World!');
   });
   ```
   - `app.get('/')` defines a route for GET requests to the root URL (`/`). The callback function `(req, res)` takes two arguments:
     - `req` (request): This object contains details about the incoming request (e.g., query parameters, headers).
     - `res` (response): This object is used to send a response back to the client.
   - `res.send('Hello, World!')`: This sends a "Hello, World!" message to the client in the HTTP response.

5. **Start the Server**:  
   Finally, we need to tell our Express app to listen for incoming requests on a specific port.
   ```javascript
   app.listen(3000, () => {
     console.log('Server is running on port 3000');
   });
   ```
   - `app.listen(3000)` tells the app to start listening on port `3000` for incoming requests.
   - The callback function `() => { console.log('Server is running on port 3000'); }` logs a message to the console indicating that the server has started successfully.

---

## Full Example of the Express.js Server Code

```javascript
// Step 1: Import Express module
const express = require('express');

// Step 2: Create an Express application
const app = express();

// Step 3: Define a route for the root URL ('/')
app.get('/', (req, res) => {
  res.send('Hello, World!');
});

// Step 4: Start the server and listen on port 3000
app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

---

## Running the Express.js App

To run the app:

1. In your terminal, navigate to the directory containing the `server.js` file.
2. Run the following command:
   ```bash
   node server.js
   ```
   - This will start the server.
3. Open your browser and go to `http://localhost:3000`.
4. You should see "Hello, World!" displayed in your browser.

---

## Why Use Express.js?

1. **Fast Development**: Express provides a straightforward way to set up routing, handle HTTP requests, and manage middleware, speeding up development.
2. **Scalability**: Express is lightweight and can easily scale to handle large applications and complex use cases.
3. **Flexibility**: You can use Express for both simple websites and complex APIs.

---

## Summary

- **Express.js** is a minimal and flexible web framework for building web applications and APIs.
- To install Express, first install Node.js, create a project directory, and run `npm install express`.
- In the `server.js` file, you define routes using methods like `app.get()`, `app.post()`, etc., to handle HTTP requests.
- Express simplifies building web servers by providing an easy-to-use framework with a wide range of features.

---

### Video Tutorial 📹

Watch this tutorial to learn more about Express.js:

- [Creating an Express App](https://www.youtube.com/watch?v=7uXKyRFTlWA&list=PL4cUxeGkcC9jBcybHMTIia56aV21o2cZ8&index=4)

For real-world applications, you will be creating an Express app as part of a Full-Stack application. Our curriculum is centered around the MERN (MongoDB, Express, React, Node) stack for Full-Stack development. To support your learning, two video tutorials are provided below, which will guide you through the MERN stack and demonstrate how to use environment variables when creating an Express app.

- [What is the MERN Stack?](https://www.youtube.com/watch?v=98BzS5Oz5E4&list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE&index=1)
- [Express App Setup](https://www.youtube.com/watch?v=8DploTqLstE&list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE&index=2)

---

## Now, start building your first Express.js server and explore the framework further! 🚀