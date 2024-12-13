# Lesson 3 - Passing Data and Functions with Props in React 📦

## Learning Objectives

- Understand what **props** are in React and why they are important.
- Learn how to pass data from one component to another using props.
- Explore how to pass functions as props to handle events in child components.
- Understand how to access props inside a component.

---

### Introduction to Props in React

**Props** (short for "properties") are a way to pass data from one component to another in React. Props allow parent components to share information with child components, making components reusable and dynamic. Think of props as the way to give "input" to components.

In this lesson, we will explore how to use props to pass data and functions between components.

---

### 1. Passing Data with Props

Props allow us to pass data from a **parent** component to a **child** component. The parent component sends data to the child, and the child can use this data in its rendering.

#### Example:

```jsx
import React from 'react';

// Child Component
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// Parent Component
function App() {
  return (
    <div>
      <Greeting name="John" /> {/* Passing 'John' as a prop */}
    </div>
  );
}

export default App;
```

---

**Resulting Output:** The child component will display "Hello, John!" in an `h1` element.

---

### Code Explanation:

1. **Child Component (`Greeting`)**:
   - **`function Greeting(props)`**: The child component `Greeting` receives an argument called `props`. This contains the data passed from the parent component.
   - **`{props.name}`**: We access the `name` prop using `props.name`. In this case, it outputs the value passed from the parent, which is "John".

2. **Parent Component (`App`)**:
   - **`<Greeting name="John" />`**: Here, we are passing a prop named `name` with the value `"John"` to the `Greeting` component.

---

### 2. Passing Multiple Props

You can pass multiple props to a child component by simply adding more attributes.

#### Example:

```jsx
import React from 'react';

// Child Component
function Greeting(props) {
  return (
    <h1>
      Hello, {props.name}! You are {props.age} years old.
    </h1>
  );
}

// Parent Component
function App() {
  return (
    <div>
      <Greeting name="John" age={25} /> {/* Passing name and age as props */}
    </div>
  );
}

export default App;
```

---

**Resulting Output:** The child component will display "Hello, John! You are 25 years old."

---

### Code Explanation:

1. **`<Greeting name="John" age={25} />`**:
   - We pass two props: `name` with the value `"John"` and `age` with the value `25`. 
   - In the child component, we access `props.name` and `props.age` to display the message.

---

### 3. Passing Functions as Props

Props can also be used to pass **functions** from the parent component to the child component. This allows the child component to trigger actions defined in the parent component.

#### Example:

```jsx
import React from 'react';

// Child Component
function ButtonComponent(props) {
  return <button onClick={props.handleClick}>Click Me</button>;
}

// Parent Component
function App() {
  const handleClick = () => {
    alert('Button clicked!');
  };

  return (
    <div>
      <ButtonComponent handleClick={handleClick} /> {/* Passing function as a prop */}
    </div>
  );
}

export default App;
```

---

**Resulting Output:** When you click the button, an alert will pop up with the message "Button clicked!"

---

### Code Explanation:

1. **Child Component (`ButtonComponent`)**:
   - **`onClick={props.handleClick}`**: We attach the `handleClick` function (passed via props) to the button's `onClick` event. When the button is clicked, the function is executed.

2. **Parent Component (`App`)**:
   - **`const handleClick = () => { ... }`**: This is the function we want to execute when the button is clicked. It displays an alert.
   - **`<ButtonComponent handleClick={handleClick} />`**: We pass the `handleClick` function as a prop to the `ButtonComponent`.

---

### 4. Accessing Props with Destructuring

Instead of using `props.name`, you can use **destructuring** to simplify the way you access props.

#### Example:

```jsx
import React from 'react';

// Child Component with destructuring
function Greeting({ name, age }) {
  return (
    <h1>
      Hello, {name}! You are {age} years old.
    </h1>
  );
}

// Parent Component
function App() {
  return (
    <div>
      <Greeting name="John" age={25} /> {/* Passing props */}
    </div>
  );
}

export default App;
```

---

### Code Explanation:

1. **`function Greeting({ name, age })`**:
   - Here, instead of using `props.name` and `props.age`, we use **destructuring** to directly extract the `name` and `age` props, making the code shorter and cleaner.

---

### Conclusion

In this lesson, we learned how to use **props** to pass data and functions between components in React. Props allow parent components to send data and trigger functions in child components, making our components more reusable and dynamic.

---

### Summary:

- **Props** are used to pass data and functions from parent to child components.
- Props make components reusable by allowing us to customize them with different data.
- You can pass **multiple props** by simply adding more attributes.
- **Functions** can also be passed as props to allow child components to trigger actions in the parent.
- You can use **destructuring** to simplify how you access props inside components.

---

### Video Tutorial 📹

Check out these video tutorials to learn more about props in React:

- [Props](https://www.youtube.com/watch?v=PHaECbrKgs0&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=11)

- [Reusing Components with Props](https://www.youtube.com/watch?v=PHaECbrKgs0&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=12)

- [Functions as Props](https://www.youtube.com/watch?v=PHaECbrKgs0&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=13)

--- 

## Experiment with props to make your components more dynamic! Happy coding! 👩‍💻👨‍💻