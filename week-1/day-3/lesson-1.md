# Lesson 1 - Navigating Your React App with React Router 🧭

## Learning Objectives

- Understand the purpose and importance of routing in single-page applications (SPA).
- Learn how to set up and use React Router v6 for navigation.
- Create different routes and navigate between them.
- Use dynamic route parameters and query strings in routing.
- Understand nested routing in React Router v6.

---

### Introduction to React Router v6

In Single Page Applications (SPA), navigation between different parts of the application is handled on the client side. React Router is a library that enables navigation within a React app without reloading the page. It allows us to create dynamic, URL-based navigation for various views and components.

React Router v6 is the latest major version, offering a simpler API and better performance compared to previous versions.

---

### Setting Up React Router

Before we start using React Router in a project, we need to install it. Use the following command to add React Router to your project:

```bash
npm install react-router-dom
```

Once installed, import the necessary components into your React app.

---

### Basic Routing

To set up basic routing, we need to wrap our application in a `BrowserRouter` component and define different routes using the `Routes` and `Route` components.

#### Example:

```jsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';

function Home() {
  return <h1>Welcome to the Home Page</h1>;
}

function About() {
  return <h1>About Us</h1>;
}

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </Router>
  );
}

export default App;
```

---

### Code Explanation:

1. **`BrowserRouter`**: Wraps the entire application and enables client-side routing. It ensures that all route changes are handled without reloading the page.
2. **`Routes` and `Route`**: The `Routes` component contains all the `Route` definitions. Each `Route` has a `path` that matches the URL and an `element` prop specifying which component to render.
   - `path="/"` loads the `Home` component.
   - `path="/about"` loads the `About` component.

---

### Linking Between Pages

To navigate between pages, React Router provides the `Link` component. It works like an anchor (`<a>`) tag, but instead of refreshing the page, it performs client-side routing.

#### Example:

```jsx
import { Link } from 'react-router-dom';

function Navbar() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
    </nav>
  );
}

export default Navbar;
```

In this example, clicking the links will navigate between the "Home" and "About" pages without reloading the page.

---

### Dynamic Routes

React Router v6 supports dynamic routes with URL parameters. This is useful for pages where the content depends on the URL (e.g., user profiles, product pages).

#### Example:

```jsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, useParams } from 'react-router-dom';

function UserProfile() {
  const { userId } = useParams(); // Access the dynamic parameter

  return <h1>User Profile for ID: {userId}</h1>;
}

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/user/:userId" element={<UserProfile />} />
      </Routes>
    </Router>
  );
}

export default App;
```

---

### Code Explanation:

1. **`:userId`**: This defines a dynamic segment of the URL. Any value in place of `:userId` will be captured.
2. **`useParams()`**: A hook that gives access to the dynamic parameters in the URL.

For example, navigating to `/user/123` will display "User Profile for ID: 123".

---

### Nested Routes

React Router v6 introduces a cleaner way to handle nested routes. Nested routes allow us to build layouts that persist across pages while only changing certain parts of the screen.

#### Example:

```jsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Outlet } from 'react-router-dom';

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Outlet /> {/* Renders the child route's component */}
    </div>
  );
}

function DashboardHome() {
  return <h2>Dashboard Home</h2>;
}

function DashboardSettings() {
  return <h2>Dashboard Settings</h2>;
}

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />}>
          <Route path="home" element={<DashboardHome />} />
          <Route path="settings" element={<DashboardSettings />} />
        </Route>
      </Routes>
    </Router>
  );
}

export default App;
```

---

### Code Explanation:

1. **`Outlet`**: The `Outlet` component is used in the parent route (`Dashboard`) to indicate where the child route components will be rendered.
2. **Nested Routes**: The `Dashboard` component serves as a parent route, while `DashboardHome` and `DashboardSettings` are its child routes.
   - Visiting `/dashboard/home` will display the `DashboardHome` component inside the `Dashboard` layout.
   - Visiting `/dashboard/settings` will show `DashboardSettings` in the same layout.

---

### Redirects and `Navigate`

If you need to programmatically redirect users, React Router v6 provides the `Navigate` component.

#### Example:

```jsx
import { Navigate } from 'react-router-dom';

function ProtectedRoute({ isAuthenticated }) {
  return isAuthenticated ? <h1>Welcome to the Protected Page</h1> : <Navigate to="/" />;
}
```

In this example, if the user is not authenticated (`isAuthenticated` is `false`), they will be redirected to the home page.

---

### Conclusion

In this lesson, we covered the basics of React Router v6, including:

1. **Setting up routing** with `BrowserRouter`, `Routes`, and `Route`.
2. **Linking between pages** using the `Link` component.
3. **Dynamic routes** and accessing URL parameters with `useParams()`.
4. **Nested routes** for creating layouts with child routes.
5. **Programmatic navigation** using `Navigate`.

---

### Summary

- React Router v6 simplifies routing in React apps with its intuitive API.
- You can define routes with different paths and load corresponding components dynamically.
- Use `Link` for navigation and `Navigate` for programmatic redirection.
- Dynamic routes and nested routes allow for more complex navigation scenarios.

---

### Video Tutorials 📹

- [React Router v6 Tutorial Playlist](https://www.youtube.com/playlist?list=PL8p2I9GklV46L0l9WB6wBYV87j8AcraJX)

---

## Practice and experiment with different routing techniques to enhance your React app's user experience! Happy coding!!! 👩‍💻👨‍💻