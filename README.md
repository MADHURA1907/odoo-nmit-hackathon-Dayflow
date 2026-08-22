# Dayflow — HR Management System

> A full-stack Human Resource Management System designed to simplify employee management, attendance, leave management, payroll, and administrative operations through a centralized platform.

---

## Overview

**Dayflow** is a full-stack HR Management System that digitizes everyday HR operations through a secure, modular, and database-driven platform.

The system provides separate role-based experiences for:

* **Employees**
* **Administrators / HR**

Employees can manage their attendance, leave requests, payroll information, and personal profile, while administrators can manage employees, monitor attendance, review leave requests, manage payroll, and view audit logs.

The project focuses on **database design, modular architecture, security, dynamic data, validation, responsive UI, scalability, and collaborative GitHub development**.

---

## Features
-Employee: 

* View their dashboard
* Check attendance records
* Manage leave requests
* View payroll information
* Access and manage their profile
* Receive relevant notifications
* Admin / HR

-Administrators can:

* View the admin dashboard
* Manage employee records
* Monitor employee attendance
* Review and manage leave requests
* Manage payroll information
* View system audit logs


# System Architecture

Dayflow follows a three-layer full-stack architecture:

```text
┌──────────────────────────────────────────────┐
│                 FRONTEND                     │
│              React + Vite                    │
│                                              │
│ Dashboard │ Attendance │ Leaves │ Payroll    │
│ Profile   │ Employees  │ Admin   │ Audit     │
└──────────────────────┬───────────────────────┘
                       │
                       │ REST API / HTTP
                       ▼
┌──────────────────────────────────────────────┐
│                  BACKEND                     │
│            Node.js + Express.js              │
│                                              │
│ Routes → Controllers → Services → Middleware │
└──────────────────────┬───────────────────────┘
                       │
                       │ SQL Queries
                       ▼
┌──────────────────────────────────────────────┐
│              LOCAL DATABASE                  │
│                PostgreSQL                    │
│                                              │
│ Users │ Employees │ Attendance │ Leaves      │
│ Payroll │ Audit Logs │ Related Data          │
└──────────────────────────────────────────────┘
```

---

# Technology Stack

## Frontend

| Technology   | Purpose                        |
| ------------ | ------------------------------ |
| React.js     | User interface                 |
| Vite         | Frontend build and development |
| Tailwind CSS | Styling and responsive design  |
| Axios        | API communication              |
| React Router | Client-side navigation         |
| Zustand      | State management               |

## Backend

| Technology | Purpose             |
| ---------- | ------------------- |
| Node.js    | Backend runtime     |
| Express.js | REST API framework  |
| PostgreSQL | Relational database |
| JWT        | Authentication      |
| SQL        | Database operations |

## Development Tools

| Tool    | Purpose            |
| ------- | ------------------ |
| Git     | Version control    |
| GitHub  | Team collaboration |
| VS Code | Development        |

---

# Database Design & Setup

## Primary Database

Dayflow uses a **local PostgreSQL database** for persistent application data.

The project intentionally avoids hosted database platforms and keeps the database under the development environment's control.

### Database Requirements

* PostgreSQL
* Local PostgreSQL server
* Database migration/schema
* Environment-based database configuration

### Database Connection

Database credentials are stored using environment variables.

Example:

```env
PORT=5000
DATABASE_URL=postgresql://postgres:<password>@localhost:5432/dayflow
JWT_SECRET=<your-long-random-secret>
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

> **Important:** Never commit `.env` files or database credentials to GitHub.

---

# Database Structure

The system uses a relational database to maintain data consistency and relationships between HR entities.

The major data areas include:

```text
Users
 │
 ├── Employee Information
 │
 ├── Attendance Records
 │
 ├── Leave Requests
 │
 ├── Payroll Information
 │
 └── Audit Logs
```

# Authentication & Authorization

Dayflow uses **JSON Web Tokens (JWT)** for authentication.

### Authentication Flow

```text
User
  ↓
Login
  ↓
Credential Validation
  ↓
JWT Generation
  ↓
Token Stored by Client
  ↓
Authenticated API Request
  ↓
Role Verification
  ↓
Authorized Resource
```

## Role-Based Access Control

### Employee

Employees can access:

* Dashboard
* Attendance
* Leave requests
* Payroll information
* Personal profile
* Notifications

### Admin / HR

Administrators can access:

* Admin Dashboard
* Employee management
* Attendance monitoring
* Leave management
* Payroll management
* Audit logs

Role-based authorization ensures that sensitive HR operations are available only to authorized users.

---

# Third-Party Services

The project intentionally minimizes third-party services.

The application does **not rely on**:

* Firebase
* Supabase
* MongoDB Atlas
* Hosted database platforms

The primary application database is a **local PostgreSQL database**.

External APIs are also kept to a minimum so that the application remains easier to control, debug, maintain, and deploy.

---
Run the project's migration/schema scripts from the backend migration directory.

Verify that PostgreSQL is running before starting the backend.

---

##  Backend Setup

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
PORT=5000
DATABASE_URL=postgresql://postgres:<password>@localhost:5432/dayflow
JWT_SECRET=<your-long-random-secret>
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

Start the backend:

```bash
npm run dev
```

Backend:

```text
http://localhost:5000
```

---

## 4. Frontend Setup

Open a new terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

# Application Flow

```text
                         LOGIN
                           │
                 Authentication
                           │
              ┌────────────┴────────────┐
              │                         │
           EMPLOYEE                  ADMIN / HR
              │                         │
              ▼                         ▼
        Employee Dashboard        Admin Dashboard
              │                         │
      ┌───────┼────────┐        ┌───────┼──────────┐
      │       │        │        │       │          │
 Attendance  Leaves  Payroll  Employees Leaves   Payroll
      │       │        │        │       │          │
      └───────┴────────┘        └───────┴──────────┘
              │                         │
              └────────────┬────────────┘
                           ▼
                    PostgreSQL
                           │
                           ▼
                     Audit Logs
```
# Conclusion

**Dayflow** demonstrates the development of a complete full-stack HR Management System using a structured and modular architecture.
to provide a centralized platform for:

* Employee management
* Attendance
* Leave management
* Payroll
* Authentication
* Authorization
* Audit logging
* Input validation
* Dynamic data
* Responsive UI

The system is designed to be **secure, maintainable, scalable, user-friendly, and easy to extend**.

---

## Team

**Dayflow — HR Management System**

**Team Size:** 3 Members

Developed collaboratively using **Git, GitHub, React, Node.js, Express.js, and PostgreSQL**.

---

> **Dayflow — Simplifying Everyday HR Management.**
