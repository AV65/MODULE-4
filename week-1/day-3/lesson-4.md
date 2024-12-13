# Lesson 4 - Using Axios with React for HTTP Requests 🌐

## Learning Objectives

- Understand how to use Axios in a React application for making HTTP requests.
- Learn to handle data fetching with Axios in functional React components using the `useEffect` and `useState` hooks.
- Discover best practices for managing loading states and error handling with Axios.
- Explore how to send data to APIs and work with **POST**, **PUT**, and **DELETE** requests in React using Axios.
- Understand how to set up an Axios instance with base URLs and headers to simplify request management in React apps.

---

### Introduction to Axios in React

In React applications, Axios is widely used for making HTTP requests to APIs, enabling dynamic data fetching and submission. With its promise-based syntax, Axios integrates smoothly with React's lifecycle and state management, providing a reliable way to handle async operations like loading and error handling.

---

### 1. Installing and Setting Up Axios in React

To use Axios in a React project, install it via npm:

```bash
npm install axios
```

Import Axios in the component where you’ll use it:

```javascript
import axios from 'axios';
```

---

### 2. Fetching Data with Axios and `useEffect`

To fetch data when a component mounts, use `axios.get` within the `useEffect` hook, along with `useState` to manage data, loading, and error states.

#### Example: Basic Data Fetch

```javascript
import React, { useEffect, useState } from 'react';
import axios from 'axios';

function DataFetchingComponent() {
  const [data, setData] = useState([]); // State to store data from the API
  const [loading, setLoading] = useState(true); // State to indicate loading status
  const [error, setError] = useState(null); // State to store any error that occurs

  useEffect(() => {
    axios.get('https://api.example.com/data') // Make a GET request to the API
      .then(response => {
        setData(response.data); // Store the data from the API response in `data`
        setLoading(false); // Set loading to false after data is fetched
      })
      .catch(err => {
        setError(err.message); // Store error message if request fails
        setLoading(false); // Set loading to false if there’s an error
      });
  }, []); // Empty dependency array to ensure it only runs once on component mount

  if (loading) return <p>Loading...</p>; // Display loading message while data is loading
  if (error) return <p>Error: {error}</p>; // Display error message if there's an error

  return (
    <div>
      <h2>Data List</h2>
      <ul>
        {data.map(item => <li key={item.id}>{item.name}</li>)} {/* Display each data item */}
      </ul>
    </div>
  );
}

export default DataFetchingComponent;
```

**Line-by-Line Explanation:**

1. **`import React, { useEffect, useState } from 'react';`**: Imports React and hooks for state management and side effects.
2. **`import axios from 'axios';`**: Imports Axios for making HTTP requests.
3. **`const [data, setData] = useState([]);`**: Initializes `data` state to hold API data as an array.
4. **`const [loading, setLoading] = useState(true);`**: Initializes `loading` state to `true` to indicate data is being loaded.
5. **`const [error, setError] = useState(null);`**: Initializes `error` state to `null` to hold error messages if any occur.
6. **`useEffect(() => {...}, []);`**: `useEffect` runs the data-fetching logic once when the component mounts.
7. **`axios.get('https://api.example.com/data')`**: Sends a GET request to the specified API endpoint.
8. **`.then(response => {...})`**: Runs if the request is successful, receiving the data in `response`.
9. **`setData(response.data);`**: Updates the `data` state with the fetched data.
10. **`setLoading(false);`**: Sets `loading` to `false`, signaling the data has loaded.
11. **`.catch(err => {...})`**: Runs if the request fails, receiving error details in `err`.
12. **`setError(err.message);`**: Sets `error` state to the error message.
13. **`setLoading(false);`**: Ensures `loading` is set to `false` even when there’s an error.
14. **`if (loading) return <p>Loading...</p>;`**: Displays “Loading…” while data is loading.
15. **`if (error) return <p>Error: {error}</p>;`**: Displays error message if an error occurs.
16. **`data.map(item => <li key={item.id}>{item.name}</li>)`**: Maps over `data`, displaying each item in a list.

---

### 3. Handling POST Requests in React

To send data to an API, use `axios.post`, often used in forms for submitting user input.

#### Example: Submitting Form Data

```javascript
import React, { useState } from 'react';
import axios from 'axios';

function FormSubmissionComponent() {
  const [username, setUsername] = useState(''); // State for form input
  const [responseMessage, setResponseMessage] = useState(''); // State for storing response

  const handleSubmit = (e) => {
    e.preventDefault(); // Prevents form from reloading the page
    axios.post('https://api.example.com/users', { username }) // POST request to API
      .then(response => setResponseMessage(`User created: ${response.data.username}`))
      .catch(error => setResponseMessage(`Error: ${error.message}`));
  };

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <input
          type="text"
          value={username}
          onChange={(e) => setUsername(e.target.value)} // Updates state with input
          placeholder="Username"
        />
        <button type="submit">Submit</button>
      </form>
      <p>{responseMessage}</p>
    </div>
  );
}

export default FormSubmissionComponent;
```

**Line-by-Line Explanation:**

1. **`const [username, setUsername] = useState('');`**: Initializes `username` state to hold the form input.
2. **`const [responseMessage, setResponseMessage] = useState('');`**: Initializes `responseMessage` to display feedback after submission.
3. **`handleSubmit = (e) => {...};`**: Function to handle form submission, with `e.preventDefault()` preventing page reload.
4. **`axios.post('https://api.example.com/users', { username })`**: Sends POST request, passing `username` in the request body.
5. **`.then(response => {...})`**: Runs on success, updating `responseMessage` with confirmation.
6. **`.catch(error => {...})`**: Runs on error, updating `responseMessage` with error details.
7. **`onChange={(e) => setUsername(e.target.value)}`**: Updates `username` with input as the user types.

---

### 4. Updating Data with PUT Requests

Use `axios.put` to update existing data by sending a new version of an item to the API.

#### Example: Updating User Data

```javascript
import React, { useState } from 'react';
import axios from 'axios';

function UpdateUserComponent() {
  const [userId, setUserId] = useState(''); // State for the user ID
  const [username, setUsername] = useState(''); // State for updated username
  const [responseMessage, setResponseMessage] = useState(''); // State for response message

  const handleUpdate = () => {
    axios.put(`https://api.example.com/users/${userId}`, { username }) // PUT request to update user
      .then(response => setResponseMessage(`User updated: ${response.data.username}`))
      .catch(error => setResponseMessage(`Error: ${error.message}`));
  };

  return (
    <div>
      <input
        type="text"
        value={userId}
        onChange={(e) => setUserId(e.target.value)} // Updates userId with input
        placeholder="User ID"
      />
      <input
        type="text"
        value={username}
        onChange={(e) => setUsername(e.target.value)} // Updates username with input
        placeholder="New Username"
      />
      <button onClick={handleUpdate}>Update User</button>
      <p>{responseMessage}</p>
    </div>
  );
}

export default UpdateUserComponent;
```

**Line-by-Line Explanation:**

1. **`const [userId, setUserId] = useState('');`**: Holds the user ID for updating.
2. **`const [username, setUsername] = useState('');`**: Holds the new username.
3. **`const [responseMessage, setResponseMessage] = useState('');`**: Stores the response after update.
4. **`axios.put(`https://api.example.com/users/${userId}`, { username })`**: Sends PUT request with user ID and new username.
5. **`.then(response => {...})`**: Updates `responseMessage` on success

.
6. **`.catch(error => {...})`**: Updates `responseMessage` with error details on failure.

---

### 5. Deleting Data with DELETE Requests

Use `axios.delete` to remove data from the server based on a specified ID.

#### Example: Deleting a User

```javascript
import React, { useState } from 'react';
import axios from 'axios';

function DeleteUserComponent() {
  const [userId, setUserId] = useState(''); // State for user ID to delete
  const [responseMessage, setResponseMessage] = useState(''); // State for response message

  const handleDelete = () => {
    axios.delete(`https://api.example.com/users/${userId}`) // DELETE request to remove user
      .then(() => setResponseMessage('User deleted'))
      .catch(error => setResponseMessage(`Error: ${error.message}`));
  };

  return (
    <div>
      <input
        type="text"
        value={userId}
        onChange={(e) => setUserId(e.target.value)} // Updates userId with input
        placeholder="User ID"
      />
      <button onClick={handleDelete}>Delete User</button>
      <p>{responseMessage}</p>
    </div>
  );
}

export default DeleteUserComponent;
```

**Line-by-Line Explanation:**

1. **`const [userId, setUserId] = useState('');`**: Holds the ID of the user to delete.
2. **`const [responseMessage, setResponseMessage] = useState('');`**: Stores response after deletion.
3. **`axios.delete(`https://api.example.com/users/${userId}`)`**: Sends DELETE request for user with specified ID.
4. **`.then(() => {...})`**: Updates `responseMessage` to confirm deletion.
5. **`.catch(error => {...})`**: Updates `responseMessage` with error details if deletion fails.

---

### Summary

- **Data Fetching**: Use `axios.get` and `useEffect` to load data on component mount.
- **Data Submission**: Use `axios.post` to submit form data.
- **Data Updating**: Use `axios.put` to update data based on an ID.
- **Data Deletion**: Use `axios.delete` to remove data based on an ID.
- **State and Loading**: Manage data, loading, and error states to control component rendering.

This step-by-step breakdown aims to enhance understanding of how each part interacts with Axios and React, making it easier to integrate these concepts into your projects. Happy coding! 👩‍💻👨‍💻