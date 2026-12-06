# 🚀 Day 7 — API Explorer

A beginner-friendly project exploring REST APIs, HTTP methods, JSON, status codes, and client-server communication using **Hoppscotch** and **JSONPlaceholder**.

## 📌 Project Overview

An API (Application Programming Interface) allows different software applications to communicate with each other.

The goal of this project is to understand how APIs work and gain hands-on experience sending HTTP requests, analyzing responses, and handling errors.

## 🎯 Objectives

- Understand the API request-response cycle.
- Learn the four core components of an HTTP request.
- Explore GET, POST, PUT, PATCH, and DELETE methods.
- Read and write JSON objects and arrays.
- Recognize common HTTP status codes.
- Perform practical API testing.
- Understand frontend, backend, and database communication.
- Learn basic API security practices.

## 🛠️ Tools & Technologies

- **API Testing:** Hoppscotch / Postman
- **Testing API:** JSONPlaceholder
- **Editor:** Visual Studio Code
- **Version Control:** Git
- **Repository Hosting:** GitHub

## 🌐 API Used

**Base URL:** https://jsonplaceholder.typicode.com

JSONPlaceholder is a free fake REST API designed for testing and learning without requiring a real backend.

## 📚 Concepts Covered

### 1. HTTP Request Components

An HTTP request has four core components:

- **Method:** Specifies the intended operation.
- **URL:** Identifies the resource or endpoint.
- **Headers:** Provide metadata about the request.
- **Body:** Contains optional data sent to the server.

### 2. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Submit data, commonly to create a resource |
| PUT | Replace a resource representation |
| PATCH | Partially update a resource |
| DELETE | Request deletion of a resource |

### 3. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

### 4. JSON

JSON (JavaScript Object Notation) is a lightweight format for exchanging structured data between applications.

Example:

```json
{
  "title": "Learning APIs",
  "body": "My Day 7 API Explorer project",
  "userId": 1
}
```

## 🧪 Practical API Tests

The following requests are part of the project.

| No. | Method | Endpoint | Expected Result |
|---|---|---|---|
| 1 | GET | `/posts/1` | 200 OK |
| 2 | GET | `/posts` | 200 OK |
| 3 | POST | `/posts` | 201 Created |
| 4 | PUT | `/posts/1` | 200 OK |
| 5 | PATCH | `/posts/1` | 200 OK |
| 6 | DELETE | `/posts/1` | Usually 200 OK |
| 7 | GET | `/posts/999999` | 404 Not Found |

*These are expected results. Actual results should be verified in the API testing tool.*



## 🔄 API Request-Response Cycle

1. The frontend sends an HTTP request.
2. The backend receives and processes the request.
3. The backend interacts with a database when necessary.
4. The backend returns an HTTP response, often containing JSON.
5. The frontend processes the response and displays the result.

## 🔐 Security Best Practices

- Never publish API keys, passwords, or access tokens in public repositories.
- Do not expose private credentials in screenshots.
- Store backend secrets in environment variables or a secure secret manager.
- Remember that frontend environment variables can be visible in browser-delivered code.

## ⚠️ Important Note

JSONPlaceholder simulates write operations. POST, PUT, PATCH, and DELETE requests return example responses but do not permanently modify the underlying dataset.

## 📂 Project Structure

```text
day7-api-explorer/
├── README.md
└── screenshots/
    ├── 01-get-post.png
    ├── 02-get-posts.png
    ├── 03-post-create.png
    ├── 04-put-update.png
    ├── 05-patch-update.png
    ├── 06-delete-post.png
    └── 07-error-handling.png
```

## 🎓 Learning Outcomes

By completing this project, I aim to develop a practical understanding of REST APIs, HTTP methods, JSON, status codes, error handling, and API testing workflows.

## 👨‍💻 Author

**Jeevan S**

Computer Science and Engineering — Data Science

BMS College of Engineering

---

⭐ This project is part of my continuous learning journey in software development and backend technologies.