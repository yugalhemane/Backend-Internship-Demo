## Backend Developer Internship Assignment

Scalable REST API with Authentication & Role-Based Access

## 📌 Overview

This project is a full-stack demo application built as part of a Backend Developer (Intern) assignment.
The primary focus is on designing a secure, scalable backend with JWT authentication and role-based access control, supported by a minimal frontend UI for API interaction.

## 🚀 Tech Stack
Backend

Node.js

Express.js

MongoDB (Mongoose)

JWT for authentication

bcryptjs for password hashing

Zod for request validation

Swagger for API documentation

Frontend (Supportive)

React.js

Axios

Tailwind CSS

## 🔐 Core Features
Authentication

User registration with password hashing

User login with JWT token generation

JWT-protected routes

Token expiration handling

Role-Based Access Control (RBAC)

Two roles: user and admin

Role embedded inside JWT payload

Backend-enforced authorization middleware

Action	User	Admin
Register / Login	✅	✅
Create Task	✅	✅
View Tasks	✅	✅
Delete Task	❌	✅

Role-based access is enforced strictly on the backend, not via frontend trust.

Task Management (CRUD)

Create tasks (authenticated users)

Fetch tasks belonging to the logged-in user

Update tasks

Delete tasks (admin only)

## 🧱 Project Structure
backend/
│
├── src/
│   ├── app.js
│   ├── server.js
│   ├── config/
│   │   └── db.js
│   ├── middleware/
│   │   ├── auth.middleware.js
│   │   └── role.middleware.js
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.controller.js
│   │   │   ├── auth.routes.js
│   │   │   └── auth.validation.js
│   │   └── tasks/
│   │       ├── task.controller.js
│   │       ├── task.routes.js
│   │       └── task.model.js
│
frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── api.js
│   │   └── index.css

## 🛡️ Security Practices

Password hashing using bcrypt

JWT token expiration

Middleware-based route protection

Role-based authorization

Input validation with Zod

No sensitive data exposed to frontend

## 📖 API Documentation

Swagger documentation is available once the backend is running.

http://localhost:5000/api-docs


Includes:

Authentication endpoints

Task CRUD endpoints

JWT bearer authorization

## 🖥️ Frontend Demo

The frontend provides:

User registration & login

JWT-protected dashboard

Task creation & listing

Admin-only delete action visibility

API error/success feedback

The frontend is intentionally minimal and exists only to demonstrate backend functionality.

## ⚙️ Environment Variables

Create a .env file inside backend/:

PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/taskapp
JWT_SECRET=supersecretkey
JWT_EXPIRES_IN=1h

## ▶️ Running the Project
Backend
cd backend
npm install
npm run dev


Expected output:

Server running on port 5000
MongoDB Connected

Frontend
cd frontend
npm install
npm run dev

## 🧪 Testing Role-Based Access

Register a user (default role: user)

Update the user role in MongoDB to admin

Login again

Admin can delete tasks, normal users cannot

## 📈 Scalability Notes

Modular architecture supports easy feature expansion

Middleware-based security scales across routes

JWT enables stateless authentication

Can be extended with:

Redis caching

Microservices architecture

Docker & container orchestration

Refresh token mechanism

## ✅ Assignment Coverage Checklist

 Secure authentication (JWT + hashing)

 Role-based access control

 CRUD APIs

 API versioning

 Validation & error handling

 Swagger documentation

 Frontend integration

 Scalable architecture

## 👤 Author

Yugal Hemane
Backend Developer Intern Candidate

## 📝 Notes for Reviewers

This project emphasizes backend correctness, security, and structure over UI complexity.
All access control decisions are enforced at the API level to ensure proper security boundaries.