# 🚀 Full Stack Application (Dockerized)

## 1. Overview

This project is a full-stack web application built using the **MERN stack (MongoDB, Express.js, React, Node.js)**.
It provides a scalable architecture for managing application data with a RESTful API and a modern React frontend.

The entire application is fully containerized using Docker, allowing it to run with a single command without any manual setup.

### Tech Stack

* **Frontend:** React (Vite), Nginx (for serving production build)
* **Backend:** Node.js, Express.js
* **Database:** MongoDB
* **Containerization:** Docker, Docker Compose

---

## 2. Architecture Decisions

### 🔹 Why this structure?

The project is split into:

* `frontend/` → React application
* `backend/` → Express API
* `docker-compose.yml` → Orchestrates all services

This separation ensures:

* Better scalability
* Independent development and deployment
* Clear separation of concerns

---

### 🔹 Docker-based architecture

Docker Compose is used to run:

* MongoDB container
* Backend API container
* Frontend container (served via Nginx)

All services communicate via Docker’s internal network.

---

### 🔹 Tradeoffs

* Used **MongoDB instead of PostgreSQL** to align with MERN stack
* No ORM abstraction layer (kept Mongoose simple)
* Minimal production optimizations (focused on clarity over complexity)

---

### 🔹 What was intentionally left out

* Advanced caching (Redis)
* Background jobs / queues
* CI/CD pipelines
* Authentication providers (Google, OAuth, etc.)

These were excluded to keep the implementation focused and easy to review.

---

## 3. Running Locally

### Prerequisites

* Docker installed
* Node.js installed

---

### Steps to run the application

```bash
git clone https://github.com/mouryasuraj/taskflow-suraj-mourya.git
cd taskflow-suraj-mourya

# Copy environment variables
cp .env.example .env

# Run the application
docker compose up --build
```

---

### 🌐 Access the app

* Frontend → http://localhost:3000
* Backend → http://localhost:5000

---

## 4. Running Migrations

This project does not require manual migrations.

MongoDB collections are created automatically when the application runs.

---

## 5. Test Credentials

For security reasons, a pre-configured database is not included.

Please follow the steps below to test the application:

Connect your own MongoDB instance by updating the MONGODB_URI in the .env file.
Start the application using Docker.
Register a new user using the UI.

Example test credentials you can use after registration:
```
Email:    test@example.com
Password: password123
```

---

## 6. API Reference

### Base URL

```
http://localhost:5000
```

---

# 📁 Auth APIs

### 🔹 Register

```
POST /auth/register
```

Request:

```json
{
    "email":"test@demo.com",
    "password":"Test@123",
    "name":"Test Example"
}
```

Response:

```json
{
    "message": "User has been registered",
    "status": true,
    "data": {
        "id": "69dd2790b612168b55675636",
        "name": "Test Example",
        "email": "test@demo.com",
        "create_at": "2026-04-13T17:27:44.657Z"
    }
}
```

---

### 🔹 Login

```
POST /auth/login
```

Request:

```json
{
    "email":"test@demo.com",
    "password": "Test@123"
}
```

Response:

```json
{
    "message": "Logged in successfully",
    "status": true,
    "data": {
        "userId": "69dd2790b612168b55675636",
        "email": "test@demo.com",
        "name": "Test Example"
    }
}
```

---

### 🔹 Logout

```
GET /auth/logout
```

Response:

```json
{
    "message": "Logged out successfully",
    "status": true
}
```

---

### 🔹 Verify Token

```
GET /auth/verifytoken
```

Response:

```json
{
    "message": "Token verified successfully",
    "status": true,
    "data": {
        "userId": "69dd2790b612168b55675636",
        "email": "test@demo.com",
        "name": "Test Example"
    }
}
```

---
> All endpoints require authentication via cookies.

---

# 📁 Projects APIs

---

### 🔹 Get All Projects

```
GET /projects?page=1&limit=2
```

Query Params:

```json
{
  "page": "number",
  "limit": "number"
}
```

Response:

```json
{
  "success": true,
  "data": [],
  "message": "Projects fetched successfully"
}
```

---

### 🔹 Get Project by ID

```
GET /projects/:id
```

Path Params:

```json
{
  "id": "project_id"
}
```

Response:

```json
{
  "success": true,
  "data": {},
  "message": "Project fetched successfully"
}
```

---

### 🔹 Get Project Stats

```
GET /projects/:id/stats
```

Path Params:

```json
{
  "id": "project_id"
}
```

Response:

```json
{
  "success": true,
  "data": {},
  "message": "Project stats fetched successfully"
}
```

---

### 🔹 Create Project

```
POST /projects
```

Request Body:

```json
{
  "name": "Dummy",
  "description": "Dummy",
  "owner_id": "69da47345fa71f404d1fb510"
}
```

Response:

```json
{
  "success": true,
  "data": {},
  "message": "Project created successfully"
}
```

---

### 🔹 Update Project

```
PATCH /projects/:id
```

Path Params:

```json
{
  "id": "project_id"
}
```

Request Body:

```json
{
  "name": "Computer Science",
  "description": "This is a computer Science task"
}
```

Response:

```json
{
  "success": true,
  "data": {},
  "message": "Project updated successfully"
}
```

---

### 🔹 Delete Project

```
DELETE /projects/:id
```

Path Params:

```json
{
  "id": "project_id"
}
```

Response:

```json
{
  "success": true,
  "message": "Project deleted successfully"
}
```

---

# 📁 Tasks APIs

---

### 🔹 Create Task

```
POST /projects/:projectId/task
```

Path Params:

```json
{
  "projectId": "project_id"
}
```

Request Body:

```json
{
  "title": "Create login page",
  "description": "Login Page",
  "status": "in_progress",
  "priority": "high",
  "project_id": "69db4558e87a131ebcff07c9",
  "assignee_id": "69d8ce80c90f4e87942b38e5",
  "due_date": "2027-05-25"
}
```

Response:

```json
{
  "success": true,
  "data": {},
  "message": "Task created successfully"
}
```

---

### 🔹 Get Tasks by Project

```
GET /projects/:projectId/tasks?page=1&limit=30
```

Path Params:

```json
{
  "projectId": "project_id"
}
```

Query Params:

```json
{
  "page": "number",
  "limit": "number"
}
```

Response:

```json
{
  "success": true,
  "data": [],
  "message": "Tasks fetched successfully"
}
```

---

### 🔹 Update Task

```
PATCH /projects/task/:taskId
```

Path Params:

```json
{
  "taskId": "task_id"
}
```

Request Body:

```json
{
  "title": "MERA",
  "description": "Login Page with validation",
  "status": "todo",
  "priority": "high",
  "project_id": "69dd2d5633da80393b2ad96f",
  "assignee_id": "69d8ce80c90f4e87942b38e5",
  "due_date": "2024-05-25"
}
```

Response:

```json
{
  "success": true,
  "data": {},
  "message": "Task updated successfully"
}
```

---

### 🔹 Delete Task

```
DELETE /projects/task/:taskId?project_id=project_id
```

Path Params:

```json
{
  "taskId": "task_id"
}
```

Query Params:

```json
{
  "project_id": "project_id"
}
```

Response:

```json
{
  "success": true,
  "message": "Task deleted successfully"
}
```

---

## 7. What I’d Do With More Time

If given more time, I would improve the project in the following ways:

* Add **Redis caching** for performance optimization
* Implement **role-based access control (RBAC)**
* Add **unit and integration tests**
* Set up **CI/CD pipeline (GitHub Actions)**
* Improve **error handling and logging system**
* Add **rate limiting and security hardening**
* Use **Nginx as reverse proxy for backend + frontend under same domain**
* Optimize Docker images further using smaller base layers

---

## ✅ Summary

This project demonstrates:

* Full-stack MERN development
* Docker-based deployment with zero manual setup
* Clean architecture and environment configuration
* Production-ready frontend serving via Nginx

---

### 🐳 Run everything with one command:

```bash
docker compose up --build
```

---
