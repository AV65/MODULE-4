# Lesson 1 - Introduction to REST APIs and HTTP Methods

## Learning Objectives

- Understand what an API is and its purpose.
- Learn what a REST API is and why it is widely used.
- Understand the basic concepts of HTTP methods (GET, POST, PUT, DELETE).
- Explore examples of how REST APIs work with simple, clear explanations.

---

## What is an API?

API stands for **Application Programming Interface**. It is a way for two applications to communicate with each other. Think of an API as a menu in a restaurant:

- The menu lists the dishes (services) the kitchen (server) can provide.
- You order a dish (make a request), and the kitchen prepares it (processes the request).
- The waiter brings the dish to your table (provides a response).

Similarly, an API allows you to request data or services from another system, and it provides a response.

---

## What is a REST API?

A **REST API** (Representational State Transfer API) is a set of rules that allows different systems to communicate using HTTP. It’s commonly used in web applications.

REST APIs use **endpoints** (URLs) and **HTTP methods** to perform specific actions, like getting or updating data.

---

## Key Concepts of REST APIs

1. **Endpoint**  
   An endpoint is a specific URL that represents a resource (e.g., `/users` for user data).  

   Example:  
   ```
   https://example.com/api/users
   ```

2. **HTTP Methods**  
   REST APIs use HTTP methods to indicate what action to perform:

   - **GET**: Retrieve data.  
   - **POST**: Create new data.  
   - **PUT**: Update existing data.  
   - **DELETE**: Remove data.

3. **Request**  
   A request is sent by the client (e.g., a browser or application) to the server. It includes:
   - The HTTP method.
   - The endpoint URL.
   - (Optional) Data for POST/PUT methods.

4. **Response**  
   The server sends back a response, which includes:
   - A status code (e.g., 200 for success, 404 for not found).
   - Data, if applicable (e.g., user details).

---

## Step-by-Step Example with Explanations

### Example: Simple REST API for Managing Users

Let’s imagine we are building a system to manage a list of users.  

---

### 1. GET Request - Retrieve All Users

**Request:**  
The client wants to see all users.

**Example Endpoint:**  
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
- **HTTP Method (GET):** The `GET` method is used to **retrieve** data from the server. In this case, the data we want is a list of users.
- **Endpoint (`/users`):** The URL specifies that we want data related to users. The server knows that when it receives this request, it should return a list of all users.
- **Response:** The server returns the requested data, which in this case is a list of users in JSON format. JSON is commonly used because it is easy to read and process by both humans and machines.

---

### 2. POST Request - Add a New User

**Request:**  
The client wants to add a new user.

**Example Endpoint:**  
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
- **HTTP Method (POST):** The `POST` method is used to **create** new data on the server. In this case, we are creating a new user.
- **Endpoint (`/users`):** The URL specifies that we are adding a new user to the system. 
- **Request Body:** This is the data that the client is sending to the server to create the new user. We are sending the `name` of the user, and the server will generate an `id` for this new user.
- **Response:** The server responds with the newly created user data, including the automatically assigned `id`.

---

### 3. PUT Request - Update a User

**Request:**  
The client wants to update an existing user.

**Example Endpoint:**  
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
- **HTTP Method (PUT):** The `PUT` method is used to **update** existing data. We want to update the user with ID 2.
- **Endpoint (`/users/2`):** This endpoint specifies the user to update by their `id`. We are telling the server, "Update the user whose ID is 2."
- **Request Body:** This is the new data we want to set for the user. In this case, we are updating the user's `name` to "Robert."
- **Response:** The server confirms the update and returns the updated user data.

---

### 4. DELETE Request - Remove a User

**Request:**  
The client wants to delete a user.

**Example Endpoint:**  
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
- **HTTP Method (DELETE):** The `DELETE` method is used to **remove** data from the server. In this case, we are deleting the user with ID 1.
- **Endpoint (`/users/1`):** This endpoint specifies the user to delete by their `id`. We are telling the server, "Delete the user whose ID is 1."
- **Response:** The server confirms that the user has been deleted, typically with a message or a status.

---

## Why Use REST APIs?

1. **Platform Independence:** REST APIs can be used by any system, regardless of programming language.  
2. **Scalability:** REST APIs can handle many clients at once.  
3. **Simplicity:** REST APIs use HTTP, which is easy to understand and widely supported.

---

### Summary  

- **API:** A way for applications to communicate.
- **REST API:** A type of API that uses HTTP methods and endpoints.
- **Key HTTP Methods:** 
  - **GET**: Retrieve data
  - **POST**: Create data
  - **PUT**: Update data
  - **DELETE**: Remove data
- REST APIs are essential for building modern web applications.

---

### Video Tutorial 📹  

Watch this tutorial to learn more:  

- [ What is a REST API?](https://www.youtube.com/watch?v=BRdcRFvuqsE&list=PL4cUxeGkcC9jBcybHMTIia56aV21o2cZ8)  

---

## REST APIs make it easier to build applications that share and manage data. Start practicing to master these concepts! 🚀