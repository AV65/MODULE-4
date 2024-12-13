# Lesson 4 - Understanding the `useEffect` Hook in React ⚛️

## Learning Objectives

- Understand what the `useEffect` hook is in React.
- Learn how to use `useEffect` for side effects like data fetching or DOM updates.
- Understand the use of the **dependency array** to control when `useEffect` runs.
- Learn how to clean up effects to avoid memory leaks.

---

### What is a Hook in React?

In React, **Hooks** are special functions that let you use React features (like state and lifecycle methods) inside functional components. They allow us to add interactivity and side effects to our components without using class components.

One of the most important hooks is `useEffect`, which helps us perform **side effects** such as:

- Fetching data from an API
- Directly interacting with the DOM (e.g., adding event listeners)
- Performing network requests
- Updating the document title

---

### Introduction to `useEffect`

The `useEffect` hook allows you to run side effects in your components after rendering. By default, it runs after every render, but you can control when it runs by using the **dependency array**.

Here’s a simple structure of `useEffect`:

```jsx
useEffect(() => {
  // Code to run (side effect)
}, [dependencies]);
```

- The first argument is a function where you write the side effect.
- The second argument is an optional **dependency array** that tells React when to re-run the effect. If it’s empty, the effect will run only once after the component is first rendered.

---

### Example 1: Changing the Document Title

Let’s start with a basic example. We’ll use `useEffect` to change the document title based on a piece of state.

#### Code Example:

```jsx
import React, { useState, useEffect } from 'react';

function TitleUpdater() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    // This effect updates the document title
    document.title = `You clicked ${count} times`;
  }, [count]); // Dependency array with 'count'

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>Click Me!</button>
    </div>
  );
}

export default TitleUpdater;
```

#### Resulting Output:

When you click the button, the count increases, and the document title is updated to reflect the number of clicks (e.g., "You clicked 3 times").

---

### Code Explanation:

1. **`const [count, setCount] = useState(0);`**:
   - We create a piece of state called `count` with an initial value of `0`. The `setCount` function updates the value of `count`.

2. **`useEffect(() => { ... }, [count]);`**:
   - This is the `useEffect` hook. The function inside runs after every render.
   - **`document.title = ...`** changes the title of the browser tab based on the current `count` value.
   - The **dependency array** `[count]` ensures that this effect only runs when `count` changes, not on every render.

3. **`<button onClick={() => setCount(count + 1)}>Click Me!</button>`**:
   - When the button is clicked, `setCount` is called, increasing the value of `count` by 1.

---

### Example 2: Fetching Data from an API

In this example, we’ll use `useEffect` to fetch data from an API. We will simulate fetching user data when the component first loads.

#### Code Example:

```jsx
import React, { useState, useEffect } from 'react';

function FetchDataComponent() {
  const [userData, setUserData] = useState(null);

  useEffect(() => {
    // Simulate data fetching
    fetch('https://jsonplaceholder.typicode.com/users/1')
      .then(response => response.json())
      .then(data => setUserData(data)); // Update state with fetched data
  }, []); // Empty dependency array, runs only once when component mounts

  return (
    <div>
      {userData ? (
        <div>
          <h2>User Info:</h2>
          <p>Name: {userData.name}</p>
          <p>Email: {userData.email}</p>
        </div>
      ) : (
        <p>Loading...</p>
      )}
    </div>
  );
}

export default FetchDataComponent;
```

#### Resulting Output:

When the component loads, it fetches user data from the API and displays the user’s name and email. If the data hasn't arrived yet, it shows "Loading...".

---

### Code Explanation:

1. **`const [userData, setUserData] = useState(null);`**:
   - We initialize a piece of state `userData` to store the fetched user data. It starts as `null` because we haven’t fetched anything yet.

2. **`useEffect(() => { ... }, []);`**:
   - The `useEffect` hook fetches data from an API when the component is mounted. The **empty dependency array** `[]` ensures the effect runs only once after the initial render.
   - Inside the effect, we use the `fetch` function to get user data from a public API. Once the data is fetched, we update the `userData` state with the result.

3. **Conditional Rendering**:
   - If `userData` exists (i.e., the data has been fetched), we display the user's name and email.
   - If `userData` is still `null`, we show a loading message.

---

### Example 3: Cleaning Up Effects

Sometimes, your effects might add event listeners or create timers that need to be cleaned up when the component is no longer in use. You can return a **cleanup function** from `useEffect` to remove these listeners or timers.

#### Code Example:

```jsx
import React, { useState, useEffect } from 'react';

function TimerComponent() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    // Start a timer
    const intervalId = setInterval(() => {
      setSeconds(prevSeconds => prevSeconds + 1);
    }, 1000); // Increase seconds every second

    // Cleanup: Clear the timer when the component unmounts
    return () => clearInterval(intervalId);
  }, []); // Empty dependency array: runs once on mount

  return (
    <div>
      <p>Time elapsed: {seconds} seconds</p>
    </div>
  );
}

export default TimerComponent;
```

#### Resulting Output:

The component shows a timer that increments every second. When the component is unmounted, the timer is cleared to avoid memory leaks.

---

### Code Explanation:

1. **`useEffect(() => { ... return () => clearInterval(intervalId); }, []);`**:
   - We start a timer using `setInterval`, which updates the `seconds` state every second.
   - The cleanup function `clearInterval(intervalId)` stops the timer when the component is unmounted, preventing memory leaks.
   - The **empty dependency array** ensures the effect runs only once when the component is first rendered.

2. **`setSeconds(prevSeconds => prevSeconds + 1)`**:
   - The state update function increments `seconds` by 1 every second.

---

### The Dependency Array

The **dependency array** in `useEffect` is crucial for controlling when your effect runs. Here’s how it works:

- **`[]` (Empty array)**: The effect runs **once**, after the initial render (component mount).
- **No array**: The effect runs **after every render**, which can lead to performance issues.
- **`[value1, value2, ...]`**: The effect runs **only when the values inside the array change**.

#### Example: Running an Effect Only When State Changes

```jsx
useEffect(() => {
  console.log('Count changed!');
}, [count]);
```

In this example, the effect runs only when the `count` value changes.

---

### Conclusion

In this lesson, we explored the `useEffect` hook in React and learned how to:

1. Perform side effects like updating the document title and fetching data from an API.
2. Control when effects run using the dependency array.
3. Clean up effects to prevent memory leaks, such as clearing timers.

---

### Summary

- **`useEffect`** allows you to run side effects in functional components, like fetching data or interacting with the DOM.
- The **dependency array** helps control when the effect runs: only once, after every render, or only when specific values change.
- Cleaning up effects with a return function ensures that timers and event listeners are properly removed.

---

### Video Tutorial 📹

Check out these video tutorials to learn more about the `useEffect` Hook:

- [useEffect Hook](https://www.youtube.com/watch?v=gv9ugDJ1ynU&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=14)

- [useEffect Dependency Array](https://www.youtube.com/watch?v=jQc_bTFZ5_I&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=15)

For a more detailed explanation about how useEffect works, watch this [VIDEO](https://www.youtube.com/watch?v=-4XpG5_Lj_o)

---

## Experiment with `useEffect` and see how it helps you manage side effects efficiently!