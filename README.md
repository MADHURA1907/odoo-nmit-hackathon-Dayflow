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

## Objectives

The main objectives of Dayflow are:

* Centralize HR operations into a single platform.
* Maintain employee information using a structured relational database.
* Provide secure role-based access.
* Allow employees to manage and view their HR information.
* Allow HR/Admin users to manage organizational HR operations.
* Use dynamic database-driven data instead of static information.
* Validate user inputs and provide meaningful error messages.
* Minimize unnecessary third-party services and dependencies.
* Provide a clean, responsive, and intuitive user interface.
* Follow a modular architecture that is easy to maintain and scale.

---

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

### Architecture Principles

The application follows:

* Separation of concerns
* Modular development
* Reusable components
* RESTful API communication
* Database-driven operations
* Role-based authorization
* Centralized validation
* Environment-based configuration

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
| Postman | API testing        |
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

### Database Design Principles

* Primary keys for unique identification
* Foreign keys for entity relationships
* Relational data organization
* Appropriate constraints
* Consistent data types
* Database-level integrity
* Parameterized queries
* Migration-based schema initialization

The database is designed to minimize unnecessary duplication and maintain clear relationships between business entities.

---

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

# Input Validation

Input validation is implemented to prevent invalid information from entering the application.

For example, if a user enters an incorrect email:

```text
abc
```

the application should display:

```text
Invalid email address
```

instead of accepting the invalid value.

### Validation Areas

Validation is applied to relevant:

* Email fields
* Required fields
* Password fields
* Employee information
* Leave requests
* Payroll inputs
* API request payloads

Validation is performed on the frontend for immediate user feedback and on the backend as an additional security layer.

---

# Dynamic Data

Dayflow is a **database-driven application**.

The frontend does not depend on hard-coded HR records.

Dynamic data includes:

* Employee records
* Attendance records
* Leave requests
* Payroll information
* Dashboard information
* Audit logs
* User-specific information

The general flow is:

```text
Frontend
   ↓
REST API
   ↓
Backend
   ↓
PostgreSQL
   ↓
Database Result
   ↓
Backend Response
   ↓
Frontend UI
```

This allows information to change dynamically without modifying the frontend source code.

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

# Dependency Management

The project follows a minimal-dependency approach.

Dependencies are used only where they provide meaningful functionality.

Examples include:

* React — frontend framework
* Express — backend framework
* Axios — API communication
* PostgreSQL driver — database connectivity
* JWT — authentication
* Zustand — state management
* React Router — navigation

Avoiding unnecessary dependencies helps improve:

* Maintainability
* Security
* Performance
* Debugging
* Scalability

---

# Frontend Design

The frontend focuses on a **clean, interactive, responsive, and intuitive user experience**.

### Design Principles

#### Clean UI

Information is organized into clearly defined sections and dashboards.

#### Responsive UI

The interface is designed to adapt to different screen sizes.

#### Interactive Components

The application uses:

* Forms
* Buttons
* Tables
* Filters
* Modals
* Dashboard cards
* Notifications
* Navigation components
* Dynamic states

#### Intuitive Navigation

The application organizes features according to user roles.

### Employee Navigation

```text
Employee
│
├── Dashboard
├── Attendance
├── Leaves
├── Payroll
└── Profile
```

### Admin / HR Navigation

```text
Admin / HR
│
├── Dashboard
├── Employees
├── Attendance Monitor
├── Leave Management
├── Payroll Manager
└── Audit Logs
```

This structure allows users to reach important functionality with minimal navigation.

---

# Modular Architecture

The project is organized into independent modules.

```text
Dayflow/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── store/
│   │   └── ...
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── services/
│   │   └── ...
│   │
│   ├── migrations/
│   └── package.json
│
└── README.md
```

### Benefits

Modular architecture provides:

* Easier debugging
* Better maintainability
* Reusable code
* Reduced duplication
* Easier team collaboration
* Independent feature development
* Better scalability

---

# Coding Pattern

The backend follows a layered structure:

```text
Route
  ↓
Middleware
  ↓
Controller
  ↓
Service / Business Logic
  ↓
Database
```

### Routes

Define API endpoints and connect requests to appropriate controllers.

### Middleware

Handles cross-cutting functionality such as:

* Authentication
* Authorization
* Request processing
* Error handling

### Controllers

Process HTTP requests and responses.

### Services

Contain business and application logic.

### Database Layer

Handles interaction with PostgreSQL.

This approach keeps HTTP handling, business logic, and database operations separated.

---

# API Architecture

Dayflow uses REST-style APIs.

Common operations include:

```text
GET       Retrieve data
POST      Create data
PUT       Update data
DELETE    Delete data
```

Example:

```text
Frontend
   │
   │ GET /api/attendance
   ▼
API Route
   │
   ▼
Controller
   │
   ▼
Service
   │
   ▼
PostgreSQL
   │
   ▼
JSON Response
   │
   ▼
Frontend
```

This separation allows the frontend and backend to evolve independently.

---

# Performance & Scalability

The project architecture is designed with future scalability in mind.

Performance considerations include:

* Efficient API communication
* Database-driven data retrieval
* Modular frontend components
* Avoidance of unnecessary dependencies
* Separation of frontend and backend responsibilities
* Reusable business logic
* Structured database operations

Future scalability improvements can include:

* Pagination for large datasets
* Database indexing optimization
* Query optimization
* Caching
* Background jobs
* Containerization
* CI/CD integration

---

# Security

Security is particularly important for an HR management system because it handles employee and payroll information.

Dayflow incorporates:

### JWT Authentication

Authenticated resources are protected using JSON Web Tokens.

### Role-Based Authorization

Users can access only the functionality permitted for their role.

### Environment Variables

Sensitive information such as:

```text
DATABASE_URL
JWT_SECRET
```

is stored outside the source code.

### Input Validation

Invalid input is rejected before being processed.

### Database Protection

Parameterized database operations are used to reduce SQL injection risks.

### Audit Logs

Important administrative actions can be tracked through audit records.

---

# Debugging & Error Handling

The project follows a structured debugging approach.

```text
Identify Problem
       ↓
Reproduce Error
       ↓
Check Browser / Server Logs
       ↓
Trace API Request
       ↓
Check Backend Logic
       ↓
Check Database Query
       ↓
Fix Root Cause
       ↓
Test Again
```

User-facing errors are presented in understandable language.

For example:

```text
Invalid email address
```

is more useful to the user than exposing a raw backend exception.

---

# Testing & Verification

Major workflows are tested across authentication, employee functionality, administration, validation, and UI.

## Authentication

* Valid login
* Invalid login handling
* Protected routes
* Role-based access

## Employee Features

* Dashboard
* Attendance
* Leave management
* Payroll
* Profile

## Admin / HR Features

* Employee management
* Attendance monitoring
* Leave management
* Payroll management
* Audit logs

## Validation

* Email validation
* Required field validation
* Invalid request handling
* Backend validation

## UI

* Responsive layout
* Navigation
* Interactive components
* Dynamic data rendering

---

# Git & GitHub Collaboration

The project was developed collaboratively using **Git and GitHub**.

All **three team members contributed to the project** through GitHub.

### Development Workflow

```text
Local Development
       ↓
Feature / Working Branch
       ↓
Git Commit
       ↓
GitHub Push
       ↓
Integration / Review
       ↓
Main Branch
```

The final integrated version of the project is maintained on the **`main` branch**.

Git history provides a record of the team's individual contributions.

---

# Team Contribution

The project was developed by a team of **three members**.

All three members contributed to the codebase through GitHub.

Contribution areas include:

* Frontend development
* Backend development
* Database design
* API development
* Authentication
* Authorization
* UI implementation
* Validation
* Testing
* Debugging
* Git/GitHub collaboration
* Final integration

The project also includes a final presentation/demo conducted by all three team members.

---

# Problem-Solving Approach

The project follows a structured problem-solving methodology.

### 1. Requirement Analysis

The primary HR requirements were identified:

* Employee management
* Attendance
* Leave
* Payroll
* Authentication
* Administrative monitoring

### 2. Database Design

The required entities and relationships were identified before implementing application logic.

### 3. Backend Development

REST APIs were developed to provide access to database-driven functionality.

### 4. Authentication & Authorization

JWT authentication and role-based access control were integrated.

### 5. Frontend Development

The application interface was divided into reusable pages and components.

### 6. API Integration

The frontend communicates with the backend using REST APIs.

### 7. Validation

User inputs are validated before being processed.

### 8. Testing & Debugging

Individual modules were tested and integrated progressively.

### 9. Final Integration

The completed application was integrated and maintained on the `main` branch.

---

# Evaluation Criteria

| Evaluation Metric  | Dayflow Approach                                           |
| ------------------ | ---------------------------------------------------------- |
| Coding Standards   | Consistent naming, readable code and modular structure     |
| Logic Modularity   | Separation of routes, controllers, services and components |
| Frontend Design    | Clean, responsive and interactive interface                |
| Performance        | Efficient API and database communication                   |
| Scalability        | Layered architecture and relational database               |
| Security           | JWT, role-based authorization and validation               |
| Usability          | Intuitive navigation and meaningful feedback               |
| Debugging Skills   | Structured error tracing and root-cause debugging          |
| Database Design    | Relational PostgreSQL schema                               |
| Coding Pattern     | Layered backend architecture                               |
| Team Collaboration | Git/GitHub workflow                                        |
| Dynamic Data       | Database-driven API architecture                           |

---

# Installation & Setup

## 1. Clone the Repository

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd Dayflow
```

---

## 2. PostgreSQL Setup

Install PostgreSQL locally.

Create the database:

```sql
CREATE DATABASE dayflow;
```

Run the project's migration/schema scripts from the backend migration directory.

Verify that PostgreSQL is running before starting the backend.

---

## 3. Backend Setup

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

---

# 🔮 Future Scope

The modular architecture allows the system to be extended with:

* Automated payslip generation
* Advanced HR analytics
* Employee performance management
* Attendance reports
* Exportable HR reports
* Advanced role and permission management
* Notification center
* Email notifications
* Payroll automation
* Mobile application
* Advanced dashboard analytics
* Database optimization
* Docker containerization
* CI/CD pipeline

---

# Key Highlights

### Database-Driven

The application is built around a structured relational database rather than static frontend data.

### Local Database

The system uses **local PostgreSQL**, avoiding dependency on Firebase, Supabase, and MongoDB Atlas.

### Modular

Frontend, backend, API routes, business logic, and database operations are organized into logical modules.

### Secure

Authentication, authorization, validation, environment variables, and audit logging are incorporated into the system.

### Dynamic

Application data is retrieved from the backend and PostgreSQL database.

### Responsive

The interface is designed to provide a clean experience across different screen sizes.

### Collaborative

All three team members contributed through GitHub, and the final implementation is maintained on the `main` branch.

---

# Conclusion

**Dayflow** demonstrates the development of a complete full-stack HR Management System using a structured and modular architecture.

The project combines:

```text
React
  +
Node.js
  +
Express.js
  +
PostgreSQL
  +
REST APIs
  +
JWT Authentication
  +
Git/GitHub
```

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
