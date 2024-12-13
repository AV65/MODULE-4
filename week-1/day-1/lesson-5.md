# Lesson 5 - Styling a React App 🎨

## Learning Objectives

- Understand different ways to add styles to a React application.
- Learn how to use inline styles in React.
- Learn how to use CSS classes and external stylesheets in a React application.
- Understand CSS Modules and how they provide scoped styling in React.

---

### Introduction to Styling in React

In React, you can style components in several ways to create visually appealing user interfaces. Since React allows us to break the UI into reusable components, styling these components consistently is crucial for building polished and professional applications.

React offers different options for styling:

1. **Inline Styles** – Defining styles directly within the component.
2. **CSS Classes (Prefered)** – Using external stylesheets and class names for styling.
3. **CSS Modules** – Scoped CSS for avoiding conflicts in large applications.
4. **Styled Components** – A third-party library that combines styling and JavaScript logic.

---

### 1. Inline Styles

Inline styles in React are defined using an object, where the properties are written in camelCase instead of hyphenated CSS syntax.

#### Example:

```jsx
import React from 'react';

function InlineStyledComponent() {
  const containerStyle = {
    padding: '20px',
    backgroundColor: 'lightblue',
    textAlign: 'center',
  };

  const textStyle = {
    color: 'white',
    fontSize: '24px',
    fontWeight: 'bold',
  };

  return (
    <div style={containerStyle}>
      <p style={textStyle}>This is an inline styled component!</p>
    </div>
  );
}

export default InlineStyledComponent;
```

---

### Code Explanation:

1. **`const containerStyle = { ... };`**:
   - We define the styles for the container as a JavaScript object, using camelCase for CSS properties like `backgroundColor` and `textAlign`.

2. **`<div style={containerStyle}>`**:
   - The `style` attribute is used directly on the element, and we pass the `containerStyle` object.

3. **`<p style={textStyle}>`**:
   - Similarly, we style the text by passing another style object, `textStyle`.

---

### 2. CSS Classes (Prefered)

A more common way to style React applications is by using external stylesheets and CSS class names. This allows for better separation of concerns and keeps the styles more maintainable.

#### Example:

**App.css** (External CSS file)

```css
.container {
  padding: 20px;
  background-color: lightcoral;
  text-align: center;
}

.text {
  color: white;
  font-size: 24px;
  font-weight: bold;
}
```

**App.js** (React Component)

```jsx
import React from 'react';
import './App.css'; // Importing external CSS

function CSSStyledComponent() {
  return (
    <div className="container">
      <p className="text">This is a CSS class styled component!</p>
    </div>
  );
}

export default CSSStyledComponent;
```

---

### Code Explanation:

1. **`import './App.css';`**:
   - We import the external CSS file into the React component so that we can apply the styles defined in the file.

2. **`<div className="container">`**:
   - In React, we use `className` (instead of `class` in HTML) to apply CSS classes to elements.

3. **`<p className="text">`**:
   - The `text` class is applied to style the paragraph element.

---

### 3. CSS Modules

CSS Modules allow for scoped styling by ensuring that class names are locally scoped to the component. This prevents styling conflicts in large applications.

#### Example:

**App.module.css** (CSS Module)

```css
.container {
  padding: 20px;
  background-color: lightgreen;
  text-align: center;
}

.text {
  color: black;
  font-size: 24px;
  font-weight: bold;
}
```

**App.js** (React Component using CSS Modules)

```jsx
import React from 'react';
import styles from './App.module.css'; // Importing CSS Module

function CSSModuleComponent() {
  return (
    <div className={styles.container}>
      <p className={styles.text}>This is a CSS Module styled component!</p>
    </div>
  );
}

export default CSSModuleComponent;
```

---

### Code Explanation:

1. **`import styles from './App.module.css';`**:
   - We import the styles from the CSS module file as an object (`styles`), which contains the locally scoped class names.

2. **`<div className={styles.container}>`**:
   - We access the scoped class names from the `styles` object and apply them to the elements.

3. **CSS Modules** automatically generate unique class names, ensuring no name clashes between different components.

---

### 4. Styled Components

Styled Components is a popular library that allows you to define component-level styles in your JavaScript files, using tagged template literals. This combines the styling and logic within the component and avoids the need for separate CSS files.

#### Example:

```jsx
import React from 'react';
import styled from 'styled-components'; // Importing the styled-components library

const Container = styled.div`
  padding: 20px;
  background-color: lightsalmon;
  text-align: center;
`;

const Text = styled.p`
  color: white;
  font-size: 24px;
  font-weight: bold;
`;

function StyledComponent() {
  return (
    <Container>
      <Text>This is a styled component!</Text>
    </Container>
  );
}

export default StyledComponent;
```

---

### Code Explanation:

1. **`import styled from 'styled-components';`**:
   - We import the `styled-components` library, which allows us to create styled components using JavaScript.

2. **`const Container = styled.div`**:
   - We define a `Container` styled component by calling `styled.div` and passing a template literal with the styles.

3. **`<Container>`**:
   - The `Container` styled component behaves just like a regular React component but comes with built-in styles.

4. **`<Text>`**:
   - Similarly, we create a `Text` styled component for the paragraph.

---

### Conclusion

In this lesson, we explored four different ways to add styles to a React application:

1. **Inline Styles** – Styling directly inside the component using a style object.
2. **CSS Classes** – Using external stylesheets and applying class names to elements.
3. **CSS Modules** – Scoped styling using CSS modules to prevent name conflicts.
4. **Styled Components** – A third-party library that combines styling with component logic.

---

### Summary:

- Inline styles are useful for small components but are not recommended for large-scale applications.
- CSS classes and external stylesheets are widely used and help maintain a clean separation of concerns.
- CSS Modules are great for large projects where you want to avoid global class name conflicts.
- Styled Components provide a modern and flexible way to style React components while keeping styles scoped and modular.

---

### Video Tutorial 📹

Watch this tutorials to learn more about styling in React:

- [Adding Styles in React](https://www.youtube.com/watch?v=NbTrGcz4DW8&list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d&index=6)

---

## Keep practicing and experimenting with different styling techniques to find what works best for your React projects! Happy coding! 👩‍💻👨‍💻