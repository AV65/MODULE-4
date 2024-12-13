# Lesson 2 - Controlled Inputs and Form Submission in React 📝

## Learning Objectives

- Understand what controlled inputs are in React.
- Learn how to handle form inputs by using the `value` and `onChange` attributes.
- Explore how to use `onSubmit` to handle form submission.
- Understand how to manage input state in functional components using React's `useState` hook.
- Learn about the benefits of controlled components in managing user input.

---

### Introduction to Controlled Inputs

In React, **controlled inputs** are inputs where React manages the data that’s displayed. Rather than relying on the DOM to handle the data within the input field, we use the **component's state** to store input values. By linking input values directly to the component's state, React provides a reliable, single source of truth for managing form data.

When working with forms, it’s also common to capture the data from all fields upon submission, which we handle with the **`onSubmit`** event.

---

### 1. Controlled Components with `useState`

In controlled components, the input's `value` is set by React state, and any user modification is handled by an `onChange` event handler that updates this state.

#### Example:

```jsx
import React, { useState } from 'react';

function ControlledInputForm() {
  const [inputValue, setInputValue] = useState("");

  const handleChange = (e) => {
    setInputValue(e.target.value);
  };

  return (
    <div>
      <input type="text" value={inputValue} onChange={handleChange} placeholder="Type here..." />
      <p>Current input: {inputValue}</p>
    </div>
  );
}

export default ControlledInputForm;
```

**Resulting Output:** When typing in the input field, the displayed paragraph updates in real-time with the current input value.

---

### Code Explanation:

1. **`useState("")`**:
   - We initialize state with an empty string. `inputValue` stores the value of the input, and `setInputValue` allows updating it.

2. **`<input value={inputValue} onChange={handleChange} />`**:
   - The `value` attribute links the input field to `inputValue`, making it a controlled component. Changes trigger `handleChange`, updating `inputValue`.

3. **`handleChange` function**:
   - The `handleChange` function captures the user’s input by accessing `e.target.value` and updates `inputValue`.

---

### 2. Handling Multiple Input Fields

In forms with multiple fields, we can control each input by managing multiple state variables or using a single state object to store values for each field.

#### Example:

```jsx
import React, { useState } from 'react';

function MultiInputForm() {
  const [formValues, setFormValues] = useState({
    username: "",
    email: ""
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormValues((prevValues) => ({
      ...prevValues,
      [name]: value
    }));
  };

  return (
    <div>
      <input 
        type="text" 
        name="username" 
        value={formValues.username} 
        onChange={handleChange} 
        placeholder="Username"
      />
      <input 
        type="email" 
        name="email" 
        value={formValues.email} 
        onChange={handleChange} 
        placeholder="Email"
      />
      <p>Username: {formValues.username}</p>
      <p>Email: {formValues.email}</p>
    </div>
  );
}

export default MultiInputForm;
```

**Resulting Output:** As you type, both `username` and `email` values update in real-time in the displayed paragraphs.

---

### Code Explanation:

1. **`useState({...})` with an object**:
   - Instead of multiple state variables, we store `username` and `email` in one state object, `formValues`.

2. **`handleChange` function**:
   - Destructures `name` and `value` from `e.target`, allowing us to update specific properties within `formValues`.

---

### 3. Handling Form Submission with `onSubmit`

The `onSubmit` event is ideal for handling form submissions, letting you process all field data at once. To prevent a form's default behavior (like reloading the page), we use `e.preventDefault()`.

#### Example:

```jsx
import React, { useState } from 'react';

function FormSubmitExample() {
  const [formData, setFormData] = useState({
    username: "",
    password: ""
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prevData) => ({
      ...prevData,
      [name]: value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(`Username: ${formData.username}, Password: ${formData.password}`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input 
        type="text" 
        name="username" 
        value={formData.username} 
        onChange={handleChange} 
        placeholder="Username"
      />
      <input 
        type="password" 
        name="password" 
        value={formData.password} 
        onChange={handleChange} 
        placeholder="Password"
      />
      <button type="submit">Submit</button>
    </form>
  );
}

export default FormSubmitExample;
```

**Resulting Output:** When the form is submitted, an alert shows the `username` and `password` values entered.

---

### Code Explanation:

1. **`handleSubmit = (e) => { e.preventDefault(); ... }`**:
   - Prevents the page reload on form submission, letting us handle the data with custom logic.

2. **Displaying the data**:
   - We use an alert to display the collected data from `username` and `password` inputs. This approach can be customized to send data to an API or further process it.

---

### Video Tutorials 📹

To learn more about tracking input fields and the onSubmit Handler, watch the following videos:

- [Controlled Inputs (forms)](https://www.youtube.com/watch?v=IkMND33x0qQ&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=27)
- [Submit Events](https://www.youtube.com/watch?v=IkMND33x0qQ&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=28)

---

### 4. Summary

- **Controlled Inputs**:
  - Controlled components ensure input values are managed in the component's state, making the component the single source of truth.
  
- **Multiple Inputs with a Single State Object**:
  - Using a single state object for multiple inputs streamlines form handling.

- **Form Submission with `onSubmit`**:
  - The `onSubmit` event is ideal for handling complete form submissions, where `e.preventDefault()` prevents page reload.

---

Experiment with controlled inputs and onSubmit handling in React to create responsive, user-friendly forms! Happy coding! 👩‍💻👨‍💻