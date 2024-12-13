# Lesson 4 - Components in React 🧩

## Learning Objectives

- Understand the concept of components in React.
- Learn how to create functional components.
- Learn how to use and combine multiple components in a React application.

---

### Introduction to Components

In React, **components** are the building blocks of the user interface. A component is a reusable, self-contained piece of code that represents a part of the UI. Components can be as simple as a button or as complex as an entire webpage.

Components allow you to split the UI into independent, reusable parts, making it easier to manage and maintain the code. React components can be written in two ways:

1. **Functional Components** (most commonly used today)
2. **Class Components** (less common but still used in some older React codebases)

---

### 1. Functional Components

Functional components are JavaScript functions that return JSX (HTML-like code) to render UI elements.

Let’s create a simple functional component:

```jsx
import React from 'react';

function Welcome() {
  return (
    <div>
      <h1>Hello, Welcome to React!</h1>
      <p>This is a functional component.</p>
    </div>
  );
}

export default Welcome;
```

---

### Code Explanation:

1. **`import React from 'react';`**:
   - This imports the **React** library, which is required to create React components and work with JSX.

2. **`function Welcome() { ... }`**:
   - This is a **functional component**. In React, components can be created using JavaScript functions.
   - The function name `Welcome` is the name of our component. Component names in React must always start with an uppercase letter.

3. **`return ( ... )`**:
   - This function returns JSX, which is HTML-like syntax. The returned JSX represents the UI that will be rendered by this component. In this case, it returns a `div` containing a `h1` heading and a `p` paragraph.

4. **`export default Welcome;`**:
   - This line exports the `Welcome` component so it can be used in other parts of the application.

---

### 2. Using Components in a React App

Now that we have created the `Welcome` component, let's use it inside the main `App` component.

```jsx
import React from 'react';
import Welcome from './Welcome';

function App() {
  return (
    <div className="App">
      <Welcome />
    </div>
  );
}

export default App;
```

---

### Code Explanation:

1. **`import Welcome from './Welcome';`**:
   - This line imports the `Welcome` component that we created earlier. We can now use this component in our `App` component.

2. **`<Welcome />`**:
   - This is how we use or **render** the `Welcome` component inside the `App` component. In React, you can use components like HTML elements (self-closing tags if they don’t have children).

3. **`function App() { ... }`**:
   - The `App` component is the main component in the React application. It renders the `Welcome` component inside a `div` with the class `App`.

---

### 3. Passing Dynamic Values in Templates

In React, you can pass dynamic values directly into the JSX templates using curly braces `{}`. This is useful when you want to insert variables, JavaScript expressions, or results from functions into the rendered UI.

Let’s modify the `Welcome` component to dynamically display the current time:

```jsx
import React from 'react';

function Welcome() {
  const currentTime = new Date().toLocaleTimeString(); // Get current time

  return (
    <div>
      <h1>Hello, Welcome to React!</h1>
      <p>The current time is: {currentTime}</p> // Insert dynamic time
    </div>
  );
}

export default Welcome;
```

---

### Code Explanation:

1. **`const currentTime = new Date().toLocaleTimeString();`**:
   - This creates a variable `currentTime` and assigns it the current time using JavaScript's `Date` object and `toLocaleTimeString()` method. This method formats the time according to the user's local time settings.

2. **`<p>The current time is: {currentTime}</p>`**:
   - Inside the JSX, you can insert the dynamic `currentTime` value using curly braces `{}`. React will automatically update the UI with the value of this variable when the component renders.

---

### 4. Using Dynamic Values in the Parent Component

Now, let’s see how we can use dynamic values in the `App` component as well:

```jsx
import React from 'react';
import Welcome from './Welcome';

function App() {
  const userName = "John Doe"; // Dynamic value

  return (
    <div className="App">
      <h1>Welcome, {userName}!</h1> // Insert dynamic userName
      <Welcome />
    </div>
  );
}

export default App;
```

---

### Code Explanation:

1. **`const userName = "John Doe";`**:
   - In the `App` component, we define a `userName` variable that holds a string value. This value can later be inserted dynamically into the JSX template.

2. **`<h1>Welcome, {userName}!</h1>`**:
   - We insert the dynamic value of `userName` into the `h1` element using curly braces `{}`. This allows the text to change based on the `userName` variable.

---

### 5. Component Reusability

The beauty of components in React is that they are reusable. You can use the same component multiple times, and it will dynamically update based on the values provided inside the component.

For example, we can reuse the `Welcome` component to display different messages or dynamic values in different places across the app.

---

### 6. Multiple Components Example

Let’s create another component called `Footer` and use it in our `App`:

```jsx
import React from 'react';

function Footer() {
  const currentYear = new Date().getFullYear(); // Get current year

  return (
    <footer>
      <p>&copy; {currentYear} My React App</p>  // Insert dynamic year
    </footer>
  );
}

export default Footer;
```

Now, we’ll use both the `Welcome` and `Footer` components in the `App` component:

```jsx
import React from 'react';
import Welcome from './Welcome';
import Footer from './Footer';

function App() {
  return (
    <div className="App">
      <Welcome />
      <Footer />
    </div>
  );
}

export default App;
```

---

### Code Explanation:

1. **`const currentYear = new Date().getFullYear();`**:
   - In the `Footer` component, we use JavaScript to get the current year dynamically. This ensures that the copyright information stays up to date.

2. **`<p>&copy; {currentYear} My React App</p>`**:
   - We insert the dynamic year into the JSX using curly braces `{}`, making the year value in the footer dynamic.

3. **`<Footer />`**:
   - We use the `Footer` component at the bottom of the `App` component, which will display a dynamic footer.

---

### Conclusion

In this lesson, we learned about components in React, how to create functional components, and how to pass dynamic values in templates to make them dynamic. We also explored how to use multiple components in a React application, showcasing the power of React's component-based architecture.

---

### Summary:

- **Components** are reusable pieces of UI in React.
- You can create components using JavaScript functions (functional components).
- React allows you to pass **dynamic values** into templates using curly braces `{}`.
- Components can be combined to build complex UIs efficiently.

---

### Video Tutorial 📹

Watch these tutorials on React Components, dynamic templates and using Multiple Components:

- [React Components and Templates Video Tutorial](https://www.youtube.com/watch?v=9D1x7-2FmTA&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=3)

- [Dynamic Values in Templates Video Tutorial](https://www.youtube.com/watch?v=pnhO8UaCgxg&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=4)

- [Using Multiple Components Video Tutorial](https://www.youtube.com/watch?v=0sSYmRImgRY&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=5)

---

## Keep experimenting with dynamic values and components to gain mastery! Happy coding! 👩‍💻👨‍💻