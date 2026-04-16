# System Overview

## Project Purpose

The Admin Login System with RBAC is an academic project developed as part of **CSE250 - Database Management Systems**. Its primary goal is to design and implement a real, working system where **the database is not just a storage layer** but the active backbone of an access control mechanism.

The system demonstrates how a relational database can be used to answer a critical real-world question: *"Should this user be allowed to do this?"* and answer it correctly, every time, based on data stored in normalized tables.

This is not a static HTML page that displays pre-written data. It is a full request-response application where:

- The **frontend** captures user input (login credentials, registration data, messages)
- The **backend server** receives those requests and runs SQL queries against MariaDB
- The **database** returns results that determine what the user sees next

---

## What the System Does

### For Any User (Role: Viewer)
- Register a new account (auto-assigned Viewer role on registration)
- Log in securely (password checked via bcrypt, never compared as plain text)
- View a dashboard showing only what a Viewer is permitted to see
- Send messages to Admin or SuperAdmin
- View replies to their own messages
- Reset their password via the Forgot Password page

### For Admins (Role: Admin)
- Everything a Viewer can do, plus:
- View the full list of registered users and their roles
- View system reports
- Read and reply to messages sent by Viewers

### For SuperAdmins (Role: SuperAdmin)
- Everything an Admin can do, plus:
- Change any user's role (promote or demote)
- View system version information (Node.js and MariaDB versions)
- Read all messages in the system regardless of sender or target
- Has all 7 permissions automatically without any restrictions

---

## System Architecture

The application follows a three-tier architecture:

```
┌─────────────────────────────────────────┐
│             FRONTEND (Tier 1)           │
│  login.html · register.html             │
│  dashboard.html · forgot-password.html  │
│  Pure HTML + CSS — runs in the browser  │
└────────────────┬────────────────────────┘
                 │  HTTP Requests (fetch API)
                 ▼
┌─────────────────────────────────────────┐
│         BACKEND SERVER (Tier 2)         │
│  Server.js — Node.js + Express          │
│  Handles 12 API routes                  │
│  Runs bcrypt for password logic         │
│  Sends parameterized SQL to MariaDB     │
└────────────────┬────────────────────────┘
                 │  mysql2 driver connection
                 ▼
┌─────────────────────────────────────────┐
│           DATABASE (Tier 3)             │
│  MariaDB — admin_login_system           │
│  6 tables: users, roles, permissions,   │
│  role_permissions, user_roles, messages │
└─────────────────────────────────────────┘
```

### How a Login Request Flows Through the System

Here is a step-by-step trace of what happens when a user clicks "Log In":

| Step | Layer | What Happens |
|------|-------|--------------|
| 1 | Frontend | User types username + password, clicks Login. `fetch('/login', ...)` sends JSON to the server. |
| 2 | Backend | `POST /login` route receives the request. Validates that both fields are present. |
| 3 | Backend → DB | Runs `SELECT * FROM users WHERE username = ? AND is_active = 1`. Gets the user record. |
| 4 | Backend | Calls `bcrypt.compare(typedPassword, storedHash)`. Checks if the password matches without ever decrypting it. |
| 5 | Backend → DB | If password is correct, runs a JOIN query on `user_roles` and `roles` to get the user's role. |
| 6 | Backend → DB | Runs another JOIN on `role_permissions` and `permissions` to get the list of permissions for that role. |
| 7 | Backend → Frontend | Returns a JSON response with `user_id`, `username`, `role`, and the full `permissions` array. |
| 8 | Frontend | Stores the user object in `localStorage`. Redirects to `dashboard.html`. |
| 9 | Frontend | Dashboard reads the permissions array and shows/hides sections based on what the user is allowed to see. |

---

## Key Design Decisions Explained

### Why Node.js Instead of Java?

The project originally planned to use Java with JDBC. During development, the team switched to Node.js + Express because:

- It has a simpler setup for local development that does not require compilation step
- The `mysql2` npm package is lightweight and directly supports parameterized queries
- Express routes map cleanly to REST API endpoints
- The `bcrypt` npm package provides well-tested, standard password hashing

### Why MariaDB?

MariaDB is a fully open-source database that is 100% compatible with MySQL SQL syntax. It runs locally without requiring a cloud account, which is important for a project that runs entirely on the team's machines.

### Why 6 Tables Instead of Fewer?

A simpler approach would be to store a user's role directly in the `users` table as a column (e.g., `role VARCHAR(20)`). We deliberately did NOT do this for a DBMS course because:

1. It would violate normalization as the role and its permissions would have no structured relationship
2. It would make changing permissions for a role require updating every user record
3. It would not demonstrate the core DBMS concept of junction tables and relational mapping

The 5-table RBAC design (`users`, `roles`, `permissions`, `role_permissions`, `user_roles`) is the standard way RBAC is implemented in production systems. The 6th table (`messages`) was added in a later phase.

---

## Pages in the Frontend

| Page | File | Purpose |
|------|------|---------|
| Login | `login.html` | Username + password form. On success, redirects to dashboard. |
| Register | `register.html` | New account form. Calls `/register`. Auto-assigns Viewer role. |
| Dashboard | `dashboard.html` | Role-aware interface. Reads permissions from localStorage and renders appropriate sections. |
| Forgot Password | `forgot-password.html` | Two-step flow: verify account exists → set new password. |

---


*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
