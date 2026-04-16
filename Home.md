# CSE250 — Admin Login System with RBAC · Project Wiki

> **Course:** CSE250 Database Management Systems | **Semester:** Winter 2026
> **University:** Ahmedabad University (SEAS) | **Faculty:** Susanta Tewari
> **Team:** Yug Bangoriya (AU2420014) · Jawal Agrawal (AU2420150) · Kamya Shah (AU2400014)

---

## Quick Navigation

| Section | Description |
|---------|-------------|
| [System Overview](System-Overview) | Introduces the project's purpose, goals, and technology stack. Explains what the system does, who uses it, and how the different parts fit together. |
| [Database Architecture](Database-Architecture) | Covers the full schema design — how the 6 tables were designed, why they are structured the way they are, and what DBMS principles (normalization, constraints) were applied. |
| [Entity Relationships](Entity-Relationships) | Explains how the 6 tables relate to each other using one-to-many and many-to-many relationships. Includes a Mermaid ER diagram and a flowchart showing the data dependency chain. |
| [Table Documentation](Table-Documentation) | Detailed column-by-column reference for every table, including data types, constraints, and the actual `CREATE TABLE` SQL used. |
| [API & Backend Routes](API-and-Backend) | Documents all 12 server routes that connect the frontend to the database — what each route does, what SQL it runs, and how the data flows. |
| [SQL Queries Deep Dive](SQL-Queries) | A focused walkthrough of the most important and complex SQL queries in the system: multi-table JOINs, aggregations, and parameterized updates. |
| [Security & RBAC Design](Security-and-RBAC) | Explains how Role-Based Access Control works end-to-end, how passwords are secured with bcrypt, and how the permission system is implemented. |
| [Project Phases](Project-Phases) | A phase-by-phase record of what was planned and what was built, from the initial database design to the final messaging and password reset features. |
| [System Limitations](System-Limitations) | Transparent documentation of the simplifications made for this academic project and what a full production system would include instead. |

---

## What This Project Is

We built an **Admin Login System with Role-Based Access Control (RBAC)** — a system where:

1. Any person can **register** an account on the Register page
2. They **log in** with a username and a securely hashed password
3. Based on their **assigned role** (SuperAdmin, Admin, or Viewer), they see a different dashboard with different capabilities

The database is the heart of the system. Every decision about what a user can or cannot see is stored in, and enforced by, the database through a structured role-and-permission design.

---

## Tech Stack at a Glance

| Layer | Technology | Why We Chose It |
|-------|------------|-----------------|
| **Database** | MariaDB | Open-source, MySQL-compatible, runs locally without a cloud account |
| **Backend** | Node.js (Express) | Lightweight HTTP server; connects JavaScript frontend logic to the MariaDB database |
| **DB Driver** | `mysql2` npm package | Connects Node.js to MariaDB, supports parameterized queries to prevent SQL injection |
| **Password Security** | `bcrypt` npm package | Industry-standard one-way hashing; passwords are never stored in plain text |
| **Frontend** | HTML + CSS | Simple, clean pages for Login, Register, Dashboard, and Forgot Password |
| **IDE** | IntelliJ IDEA | Full-featured IDE with built-in database tools for MariaDB |
| **Version Control** | Git + GitHub | Source code and wiki hosted together |

---

## Database at a Glance — 6 Tables

| Table | What It Stores | Role in the System |
|-------|----------------|--------------------|
| `users` | Every registered user's account info | Core identity table |
| `roles` | The 3 roles: SuperAdmin, Admin, Viewer | Defines what levels of access exist |
| `permissions` | Individual actions (e.g., `edit_users`) | Defines what granular actions are possible |
| `role_permissions` | Which permissions belong to which role | The mapping that makes RBAC work |
| `user_roles` | Which role is assigned to which user | Links a person to their access level |
| `messages` | Messages sent between users across roles | Internal communication layer |

---

## How to Run the Project Locally

```bash
# 1. Install dependencies
npm install

# 2. Set up MariaDB
#    Run Database/creating_tables.sql in your MariaDB client
#    Run Database/configuring database permissions.sql

# 3. Start the server
npm start

# 4. Open in browser
# http://localhost:3000/login.html
```

---

*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
