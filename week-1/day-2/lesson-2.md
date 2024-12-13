# Lesson 1 - Understanding HTTP Methods and API Routes

## Learning Objectives

- Understand the basic HTTP methods used in APIs (GET, POST, PUT, DELETE).
- Learn about API routes and how they define how a client interacts with the server.
- Gain a clear understanding of how HTTP methods are mapped to API routes for performing various operations.
- Explore practical examples of each HTTP method with detailed explanations.

---

## What is an HTTP Method?

HTTP methods define the action that you want to perform on a particular resource (data) in an API. These methods correspond to standard actions that HTTP supports, and they are fundamental to RESTful APIs. The four most common HTTP methods are:

- **GET**: Used to retrieve data.
- **POST**: Used to send new data to the server.
- **PUT**: Used to update existing data.
- **DELETE**: Used to remove data.

---

## What is an API Route?

An **API route** (also called an endpoint) is the URL that defines the path to a specific resource on the server. API routes tell the server which resource to interact with and what action to perform on it, based on the HTTP method used.

For example, the route `/users` might represent a collection of user data. Depending on the HTTP method used, it might allow you to fetch, add, update, or delete users.

---

## Key HTTP Methods and Their Use Cases

1. **GET** - Retrieve Data  
   The `GET` method is used when the client wants to retrieve data from the server. This is the most common operation for fetching information, like viewing a list of items.

   **Example Route**:  
   ```
   GET /users
   ```

   - **Action**: Retrieves a list of all users.
   - **Response**: Returns user data in JSON format.

   **Explanation**:  
   - When a client sends a `GET` request to `/users`, the server looks up the list of users in its database and sends it back in the response.

2. **POST** - Create Data  
   The `POST` method is used when the client wants to create new data on the server, such as submitting a form or adding a new entry to a database.

   **Example Route**:  
   ```
   POST /users
   ```

   - **Action**: Creates a new user.
   - **Request Body**: Contains the data (e.g., name, email) for the new user.
   - **Response**: Returns the newly created user with a unique identifier (ID).

   **Explanation**:  
   - When a client sends a `POST` request to `/users` with data, the server processes that data (e.g., storing it in a database) and responds with the new user's details, including their ID.

3. **PUT** - Update Data  
   The `PUT` method is used to update existing data on the server. This method requires a complete replacement of the resource with the new data.

   **Example Route**:  
   ```
   PUT /users/{id}
   ```

   - **Action**: Updates the details of the user with the specified ID.
   - **Request Body**: Contains the updated data for the user (e.g., name or email).
   - **Response**: Returns the updated user data.

   **Explanation**:  
   - When a client sends a `PUT` request to `/users/2` with updated data, the server updates the user with ID 2 and responds with the new user data.

4. **DELETE** - Remove Data  
   The `DELETE` method is used when the client wants to remove data from the server.

   **Example Route**:  
   ```
   DELETE /users/{id}
   ```

   - **Action**: Deletes the user with the specified ID.
   - **Response**: Returns a confirmation message or status.

   **Explanation**:  
   - When a client sends a `DELETE` request to `/users/1`, the server removes the user with ID 1 from its database and responds with a confirmation.

---

## Step-by-Step Examples with Explanations

### Example 1: GET Request - Retrieve All Users

**Request:**  
The client wants to retrieve all users from the server.

**Example Route:**  
```
GET /users
```

**Response:**  
```json
[
  { "id": 1, "name": "Alice" },
  { "id": 2, "name": "Bob" }
]
```

**Explanation:**  
- The `GET` method is used to request data.
- The `/users` route tells the server to fetch and return the list of users.
- The server responds with the data in JSON format.

---

### Example 2: POST Request - Add a New User

**Request:**  
The client wants to add a new user.

**Example Route:**  
```
POST /users
```

**Request Body:**  
```json
{
  "name": "Charlie"
}
```

**Response:**  
```json
{
  "id": 3,
  "name": "Charlie"
}
```

**Explanation:**  
- The `POST` method is used to create new data.
- The `/users` route indicates that we are adding a new user.
- The client sends data (name) in the request body.
- The server creates the new user, assigns an ID, and returns the created user data.

---

### Example 3: PUT Request - Update an Existing User

**Request:**  
The client wants to update an existing user (with ID 2).

**Example Route:**  
```
PUT /users/2
```

**Request Body:**  
```json
{
  "name": "Robert"
}
```

**Response:**  
```json
{
  "id": 2,
  "name": "Robert"
}
```

**Explanation:**  
- The `PUT` method is used to update data.
- The `/users/2` route specifies the user to update (ID 2).
- The client sends the new name for the user in the request body.
- The server updates the user and returns the updated data.

---

### Example 4: DELETE Request - Remove a User

**Request:**  
The client wants to delete a user (with ID 1).

**Example Route:**  
```
DELETE /users/1
```

**Response:**  
```json
{
  "message": "User with ID 1 has been deleted."
}
```

**Explanation:**  
- The `DELETE` method is used to remove data.
- The `/users/1` route specifies the user to delete (ID 1).
- The server deletes the user and confirms the deletion with a message.

---

## Why Use HTTP Methods and API Routes?

1. **Clear Action Mapping**: HTTP methods clearly define the type of action to be performed on the data, helping developers understand and implement the API logic.
2. **Resource Management**: API routes allow developers to define which resources (like users or products) the client can interact with.
3. **Maintainability**: By using standard HTTP methods and routes, APIs are easier to maintain and understand across different projects and teams.

---

## Summary

- **HTTP Methods**:
  - **GET**: Retrieve data
  - **POST**: Create data
  - **PUT**: Update data
  - **DELETE**: Remove data
- **API Routes**: Specific URLs that represent resources and map to actions (GET, POST, PUT, DELETE).
- API routes and HTTP methods work together to allow the client and server to interact effectively and manage data in RESTful applications.

---

### Video Tutorial 📹

Watch this tutorial to learn more:

- [Understanding HTTP Methods and API Routes](https://www.youtube.com/watch?v=Fizxr21bjWU&list=PL4cUxeGkcC9jBcybHMTIia56aV21o2cZ8&index=3)

---

## Now, start practicing these concepts to build effective APIs! 🚀