# Task Manager API

A RESTful Task Manager API built using **Node.js** and **Express.js**, with in-memory data storage. This project demonstrates CRUD operations, REST API design, input validation, error handling, and task filtering.

## 1. Project Overview

The Task Manager API allows users to create, retrieve, update, delete, and filter tasks through HTTP endpoints.

The application uses an in-memory JavaScript array to store task information. No external database is required.

### Key Features

- Create new tasks.
- Retrieve all tasks.
- Retrieve a task by its unique ID.
- Update existing tasks.
- Delete tasks.
- Filter tasks based on completion status.
- Validate incoming request data.
- Handle invalid IDs and missing resources.
- Return consistent JSON responses.
- Use appropriate HTTP status codes.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment |
| Express.js | REST API framework |
| JavaScript | Application development |
| In-memory Array | Temporary task storage |
| Postman / cURL | API testing |
| Nodemon | Automatic server restart during development |

## 3. Project Structure

```text
task-manager-api/
│
├── src/
│   ├── app.js
│   ├── server.js
│   │
│   ├── routes/
│   │   └── taskRoutes.js
│   │
│   ├── controllers/
│   │   └── taskController.js
│   │
│   ├── services/
│   │   └── taskService.js
│   │
│   ├── middleware/
│   │   ├── validateTask.js
│   │   └── errorHandler.js
│   │
│   └── data/
│       └── taskStore.js
│
├── package.json
├── package-lock.json
└── README.md
```

### Directory Responsibilities

- **app.js:** Initialises Express, configures middleware, and registers routes.
- **server.js:** Starts the HTTP server.
- **routes:** Defines API endpoints and maps them to controllers.
- **controllers:** Handles HTTP requests and generates responses.
- **services:** Contains task management business logic.
- **middleware:** Implements request validation and error handling.
- **data:** Maintains the in-memory task collection and ID generation.

## 4. Installation and Setup

### Prerequisites

Ensure the following are installed:

- Node.js (LTS version recommended)
- npm (Node Package Manager)
- Postman or cURL
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd task-manager-api
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start the Development Server

```bash
npm run dev
```

Alternatively, start the application using:

```bash
npm start
```

The server will start at:

```text
http://localhost:3000
```

Expected console output:

```text
Task Manager API running on port 3000
```

## 5. API Documentation

**Base URL:**

```text
http://localhost:3000
```

### API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/tasks` | Create a new task |
| GET | `/tasks` | Retrieve all tasks |
| GET | `/tasks/:id` | Retrieve a task by ID |
| PUT | `/tasks/:id` | Update an existing task |
| DELETE | `/tasks/:id` | Delete a task |
| GET | `/tasks?completed=true` | Retrieve completed tasks |
| GET | `/tasks?completed=false` | Retrieve pending tasks |

### 5.1 Create a Task

**Endpoint:** `POST /tasks`

**Request Body:**

```json
{
  "title": "Learn Node.js",
  "description": "Understand Express.js and REST APIs",
  "completed": false
}
```

**Success Response:** `201 Created`

```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "id": 1,
    "title": "Learn Node.js",
    "description": "Understand Express.js and REST APIs",
    "completed": false,
    "createdAt": "2026-12-04T10:00:00.000Z"
  }
}
```

### 5.2 Retrieve All Tasks

**Endpoint:** `GET /tasks`

**Success Response:** `200 OK`

```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "id": 1,
      "title": "Learn Node.js",
      "description": "Understand Express.js",
      "completed": false
    },
    {
      "id": 2,
      "title": "Build REST API",
      "description": "Implement CRUD operations",
      "completed": true
    }
  ]
}
```

### 5.3 Retrieve a Task by ID

**Endpoint:** `GET /tasks/1`

**Success Response:** `200 OK`

Returns the task matching the specified ID.

**Error Response:** `404 Not Found`

```json
{
  "success": false,
  "message": "Task not found"
}
```

### 5.4 Update a Task

**Endpoint:** `PUT /tasks/1`

**Request Body:**

```json
{
  "title": "Learn Advanced Node.js",
  "description": "Understand middleware and routing",
  "completed": true
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "message": "Task updated successfully",
  "data": {
    "id": 1,
    "title": "Learn Advanced Node.js",
    "description": "Understand middleware and routing",
    "completed": true
  }
}
```

### 5.5 Delete a Task

**Endpoint:** `DELETE /tasks/1`

**Success Response:** `200 OK`

```json
{
  "success": true,
  "message": "Task deleted successfully"
}
```

### 5.6 Filter Tasks

The API supports filtering tasks based on their completion status.

**Retrieve completed tasks:**

```http
GET /tasks?completed=true
```

**Retrieve pending tasks:**

```http
GET /tasks?completed=false
```

Invalid filter values return:

```json
{
  "success": false,
  "message": "completed must be true or false"
}
```

## 6. Task Data Structure

Each task follows the following structure:

```json
{
  "id": 1,
  "title": "Learn Express.js",
  "description": "Build a Task Manager API",
  "completed": false,
  "createdAt": "2026-12-04T10:00:00.000Z"
}
```

| Field | Data Type | Description |
|---|---|---|
| id | Number | Unique task identifier |
| title | String | Task title (mandatory) |
| description | String | Task description |
| completed | Boolean | Task completion status |
| createdAt | String | Task creation timestamp |

The application generates unique IDs using an incrementing counter.

## 7. Input Validation

The API validates incoming task data before processing requests.

### Validation Rules

1. Title is mandatory.
2. Title must be a non-empty string.
3. Description must be a string when provided.
4. Completed must be a boolean when provided.
5. Task IDs must be valid positive integers.
6. Clients cannot modify system-managed fields such as ID and creation timestamp.

Invalid input results in an HTTP `400 Bad Request` response.

**Example:**

```json
{
  "success": false,
  "message": "Title is required and must be a non-empty string"
}
```

## 8. Error Handling

The API uses appropriate HTTP status codes.

| Status Code | Description |
|---|---|
| 200 | Request successful |
| 201 | Resource created successfully |
| 400 | Invalid request or validation failure |
| 404 | Requested task or route not found |
| 500 | Internal server error |

Error responses follow a consistent JSON structure.

**Example:**

```json
{
  "success": false,
  "message": "Task not found"
}
```

## 9. Testing

The API can be tested using Postman or cURL.

### Testing Checklist

| Test Scenario | Expected Result |
|---|---|
| Create a valid task | 201 Created |
| Create task without title | 400 Bad Request |
| Create task with invalid completed value | 400 Bad Request |
| Retrieve all tasks | 200 OK |
| Retrieve an existing task | 200 OK |
| Retrieve a non-existing task | 404 Not Found |
| Update an existing task | 200 OK |
| Update a non-existing task | 404 Not Found |
| Delete an existing task | 200 OK |
| Delete a non-existing task | 404 Not Found |
| Retrieve task with invalid ID | 400 Bad Request |
| Filter completed tasks | 200 OK |
| Filter pending tasks | 200 OK |
| Use an invalid filter value | 400 Bad Request |

### Example cURL Commands

**Create a task**

```bash
curl -X POST http://localhost:3000/tasks \
-H "Content-Type: application/json" \
-d '{"title":"Learn Node.js","description":"Study Express","completed":false}'
```

**Get all tasks**

```bash
curl http://localhost:3000/tasks
```

**Get a task by ID**

```bash
curl http://localhost:3000/tasks/1
```

**Update a task**

```bash
curl -X PUT http://localhost:3000/tasks/1 \
-H "Content-Type: application/json" \
-d '{"title":"Advanced Node.js","description":"Study Express middleware","completed":true}'
```

**Delete a task**

```bash
curl -X DELETE http://localhost:3000/tasks/1
```

**Filter completed tasks**

```bash
curl "http://localhost:3000/tasks?completed=true"
```

## 10. Design Decisions

The application follows a layered architecture to maintain separation of concerns.

- **Routes:** Responsible for endpoint definitions.
- **Controllers:** Responsible for request and response handling.
- **Services:** Responsible for business logic.
- **Storage:** Responsible for maintaining task data.
- **Middleware:** Responsible for validation and common request processing.

This approach makes the application easier to understand, maintain, and extend.

### Why In-Memory Storage?

An in-memory JavaScript array is sufficient for this assignment because the objective is to understand REST API implementation without introducing database dependencies.

The storage is temporary. All tasks are lost when the application restarts.

In a production environment, persistent storage such as PostgreSQL or MongoDB would be required.

## 11. Future Enhancements

The application can be extended with:

- Persistent database integration.
- User authentication and authorisation.
- Task ownership and user-specific tasks.
- Pagination and sorting.
- Search by task title.
- Task priority and due dates.
- Automated unit and integration testing.
- API documentation using Swagger/OpenAPI.
- Centralised logging and monitoring.

These enhancements are outside the current assignment scope.

## 12. Learning Outcomes

Through this project, the following concepts are demonstrated:

- Understanding Node.js and Express.js fundamentals.
- Building RESTful APIs.
- Working with HTTP methods and status codes.
- Implementing CRUD operations.
- Managing in-memory application data.
- Understanding Express middleware.
- Implementing request validation.
- Handling application errors.
- Working with URL parameters and query parameters.
- Testing APIs using Postman and cURL.
- Structuring a maintainable Node.js application.

## 13. Conclusion

The Task Manager API demonstrates the fundamentals of backend development using Node.js and Express.js.

It provides a structured implementation of RESTful CRUD operations, input validation, error handling, and filtering, while keeping the implementation simple through in-memory storage.

The project focuses on clean code organisation, separation of responsibilities, and adherence to REST API conventions.

---

**Project:** Task Manager API  
**Technology:** Node.js, Express.js  
**Storage:** In-memory JavaScript Array  
**Purpose:** Airtribe Guided Project Assignment
