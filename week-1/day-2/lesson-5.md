# Lesson 4 - Fetching API Data with `useEffect`, Handling Loading State, and Error Handling ⚛️

## Learning Objectives

- Learn how to fetch data from an API using the `useEffect` hook.
- Understand how to show a **loading** message while data is being fetched.
- Handle errors in data fetching using `if (!response.ok)` and `try/catch` blocks.

---

### Introduction to Fetching Data with `useEffect`

The `useEffect` hook is commonly used to perform **side effects**, including fetching data from external APIs. When we make API requests, it’s important to account for three main states:

1. **Loading**: While the data is being fetched.
2. **Success**: Once the data has been successfully fetched.
3. **Error**: If there is an issue with the request.

In this lesson, we’ll learn how to manage these states in a React component using `useEffect`.

---

### 1. Fetching API Data with `useEffect`

Let’s begin with a basic example of fetching data from an API. We will simulate fetching user data and display it in our component.

#### Code Example:

```jsx
import React, { useState, useEffect } from 'react';

function UserDataComponent() {
  const [userData, setUserData] = useState(null);  // State to hold user data
  const [loading, setLoading] = useState(true);    // State to track loading status
  const [error, setError] = useState(null);        // State to hold error messages

  useEffect(() => {
    // Fetching data using the fetch API
    fetch('https://jsonplaceholder.typicode.com/users/1')
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        return response.json();
      })
      .then(data => {
        setUserData(data);   // Set the fetched data to state
        setLoading(false);   // Set loading to false once data is fetched
      })
      .catch(error => {
        setError(error.message);  // Set error message if fetch fails
        setLoading(false);        // Set loading to false if there's an error
      });
  }, []);  // Empty dependency array ensures this effect runs once when the component mounts

  if (loading) {
    return <p>Loading...</p>;  // Display a loading message while data is being fetched
  }

  if (error) {
    return <p>Error: {error}</p>;  // Display error message if there is an issue
  }

  return (
    <div>
      {userData && (
        <div>
          <h2>User Information:</h2>
          <p>Name: {userData.name}</p>
          <p>Email: {userData.email}</p>
        </div>
      )}
    </div>
  );
}

export default UserDataComponent;
```

---

#### Resulting Output:

- **Loading State**: While the API request is being processed, "Loading..." will be displayed.
- **Success State**: Once the data is successfully fetched, the user’s name and email will be displayed.
- **Error State**: If there is an issue with the API request, an error message will appear.

---

### Code Explanation:

1. **State Management**:
   - **`userData`**: Holds the data returned from the API.
   - **`loading`**: Tracks whether the data is still being fetched.
   - **`error`**: Stores any error messages if the request fails.

2. **`useEffect(() => { ... }, []);`**:
   - The `useEffect` hook is used to fetch data when the component mounts. The empty dependency array `[]` ensures the effect only runs once, when the component is first rendered.

3. **`fetch('https://jsonplaceholder.typicode.com/users/1')`**:
   - We use the `fetch` API to request user data. The API returns user information in JSON format.

4. **Handling API Response**:
   - **`if (!response.ok)`**: This checks if the response status is not in the 200-299 range (i.e., the request failed). If the response is not ok, we throw an error.
   - **`throw new Error('Network response was not ok')`**: If there’s an issue with the API request, this creates an error that we handle in the `.catch()` block.
   
5. **Managing States**:
   - **`setUserData(data)`**: This sets the fetched user data into the `userData` state.
   - **`setLoading(false)`**: Whether the request is successful or fails, we update the `loading` state to `false` so that the "Loading..." message disappears.
   - **`setError(error.message)`**: If an error occurs during the request, we set the error message to `error`.

6. **Conditional Rendering**:
   - If `loading` is `true`, the component renders "Loading...".
   - If `error` contains a message, the component renders the error message.
   - If `userData` exists (i.e., data has been fetched), the component renders the user information.

---

### 2. Displaying a Loading Message using `&&` Operator

In React, you can use the `&&` operator for **conditional rendering**. If the expression before `&&` is `true`, the JSX after `&&` will be rendered.

#### Code Example:

```jsx
function UserDataComponent() {
  const [userData, setUserData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users/1')
      .then(response => {
        if (!response.ok) {
          throw new Error('Failed to fetch user data');
        }
        return response.json();
      })
      .then(data => {
        setUserData(data);
        setLoading(false);
      })
      .catch(error => {
        setError(error.message);
        setLoading(false);
      });
  }, []);

  return (
    <div>
      {loading && <p>Loading...</p>}    {/* Loading message */}
      {error && <p>Error: {error}</p>}   {/* Error message */}
      {userData && (
        <div>
          <h2>User Information:</h2>
          <p>Name: {userData.name}</p>
          <p>Email: {userData.email}</p>
        </div>
      )}
    </div>
  );
}
```

---

#### Code Explanation:

1. **`{loading && <p>Loading...</p>}`**:
   - If `loading` is `true`, the "Loading..." message will be rendered.

2. **`{error && <p>Error: {error}</p>}`**:
   - If `error` contains an error message, it will be rendered.

3. **`{userData && <div> ... </div>}`**:
   - If `userData` exists (i.e., data has been successfully fetched), the user information will be displayed.

---

### 3. Handling Errors with `if (!response.ok)` and `catch`

When making API requests, things can go wrong. We need to handle these situations gracefully. Here’s how we can do it:

#### Error Handling:

- **`if (!response.ok)`**: This checks if the HTTP response status is anything other than "success" (status 200-299). If so, we throw an error.
- **`catch(error => { ... })`**: This block catches any errors thrown during the fetch operation and updates the error state.

#### Example:

```jsx
useEffect(() => {
  fetch('https://jsonplaceholder.typicode.com/users/1')
    .then(response => {
      if (!response.ok) {
        throw new Error('Failed to fetch user data');
      }
      return response.json();
    })
    .then(data => {
      setUserData(data);
      setLoading(false);
    })
    .catch(error => {
      setError(error.message);
      setLoading(false);
    });
}, []);
```

---

### Conclusion

In this lesson, we learned how to fetch data from an API using the `useEffect` hook, display a loading message while the data is being fetched, and handle errors gracefully using `if (!response.ok)` and `catch` blocks.

---

### Summary

- Use `useEffect` to perform side effects like fetching API data.
- Display a **loading** message while data is being fetched.
- Handle errors with `if (!response.ok)` and `try/catch` blocks to provide feedback when something goes wrong.
- Use the `&&` operator for simple conditional rendering based on state.

---

### Video Tutorial 📹

Check out these video tutorials to learn more about fetching data with `useEffect`:

- [Fetching Data with useEffect](https://www.youtube.com/watch?v=qdCHEUaFhBk&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=17)

- [Conditional Loading Message](https://www.youtube.com/watch?v=qdCHEUaFhBk&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=18)

- [Handle Fetch Errors](https://www.youtube.com/watch?v=qdCHEUaFhBk&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=19)

---

## Practice fetching data from your favorite APIs and handle loading and errors efficiently!!