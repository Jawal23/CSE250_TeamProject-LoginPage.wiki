# API & Backend Routes

## Overview

`Server.js` is the Node.js backend that connects the HTML frontend to the MariaDB database. It uses the **Express** framework to define 12 HTTP routes each route corresponds to one action the system can perform. When the frontend needs something (register a user, check a login, send a message), it makes an HTTP request to one of these routes, and the route runs the appropriate SQL against MariaDB.

**Key dependencies in `package.json`:**

| Package | Version | Purpose |
|---------|---------|---------|
| `express` | ^5.2.1 | HTTP server framework handles routing and JSON parsing |
| `mysql2` | ^3.19.0 | MariaDB driver sends SQL queries and receives results |
| `bcrypt` | ^6.0.0 | Password hashing library secures stored passwords |

**Server starts on:**
```
http://localhost:3000
```

---

## Database Connection

```javascript
const db = mysql.createConnection({
    host:     process.env.DB_HOST     || "localhost",
    user:     process.env.DB_USER     || "root",
    password: process.env.DB_PASSWORD || "cse250",
    database: process.env.DB_NAME     || "admin_login_system",
    port:     process.env.DB_PORT     || 3306,
});
```

The connection uses **environment variables with fallback defaults**. This means the project works out of the box with the default settings, but the credentials can be overridden without changing the code which is a security and portability best practice.

**bcrypt salt rounds:**
```javascript
const SALT_ROUNDS = 10;
```
Salt rounds control how computationally expensive the hashing process is. 10 is the industry standard which is secure enough for a local project but not slow enough to impact user experience.

---

## Route Reference

### Route 1 - `POST /register`

**Purpose:** Creates a new user account with a hashed password and auto-assigns the Viewer role.

**SQL Operations:**

```sql
-- Step 1: Check if username is already taken
SELECT * FROM users WHERE username = ?

-- Step 2: Insert the new user with hashed password
INSERT INTO users (actual_name, username, password_hash, email, is_active)
VALUES (?, ?, ?, ?, 1)

-- Step 3: Auto-assign Viewer role (role_id = 3)
INSERT INTO user_roles (user_id, role_id) VALUES (?, 3)
```

**Password Flow:**
1. Plain-text password arrives from the form
2. `bcrypt.hash(password, 10)` scrambles it into a 60-character hash
3. Only the hash is saved and the plain-text password is discarded immediately

**Response on success:**
```json
{ "success": true, "message": "Account created successfully! You can now login." }
```

---

### Route 2 - `POST /login`

**Purpose:** Verifies credentials, loads role and permissions, and returns the full user object to the frontend.

This route is the most complex in the system as it runs 3 sequential database queries.

**SQL Operations:**

```sql
-- Step 1: Find user by username (NOT by password)
SELECT * FROM users WHERE username = ? AND is_active = 1

-- Step 2: Fetch the user's role after bcrypt confirms password
SELECT roles.role_id, roles.role_name
FROM user_roles
JOIN roles ON user_roles.role_id = roles.role_id
WHERE user_roles.user_id = ?

-- Step 3: Fetch permissions for that role
SELECT permissions.permission_name
FROM role_permissions
JOIN permissions ON role_permissions.permission_id = permissions.permission_id
WHERE role_permissions.role_id = ?
```

**Password Check (between Step 1 and Step 2):**
```javascript
bcrypt.compare(typedPassword, user.password_hash, function(err, isMatch) { ... })
```
`bcrypt.compare()` does NOT decrypt the stored hash. It re-hashes the typed password using the same salt embedded in the stored hash and checks if the outputs match. This is the cryptographically correct way to verify a bcrypt-hashed password.

**Response on success:**
```json
{
  "success": true,
  "user": {
    "user_id": 4,
    "actual_name": "Yug Bangoriya",
    "username": "yug_b",
    "email": "yug@example.com",
    "role": "Admin",
    "permissions": ["view_dashboard", "view_users", "edit_users", "view_reports"]
  }
}
```

**Security note:** On failure (wrong username OR wrong password), the response always says "Username or Password is incorrect." the same message for both cases. This prevents an attacker from figuring out which field was wrong (a technique called **enumeration prevention**).

---

### Route 3 - `GET /users`

**Purpose:** Returns all users with their assigned role names. Used by Admin and SuperAdmin dashboards.

**SQL Operation:**

```sql
SELECT
    users.user_id,
    users.actual_name,
    users.username,
    users.email,
    roles.role_name
FROM users
LEFT JOIN user_roles ON users.user_id = user_roles.user_id
LEFT JOIN roles      ON user_roles.role_id = roles.role_id
ORDER BY users.created_at DESC
```

**Why LEFT JOIN?**
A regular `INNER JOIN` would exclude any users who have no role assigned. `LEFT JOIN` ensures all users appear in the result, even if their role is somehow missing making the dashboard more robust.

**Result shape:** One row per user, with their role name attached.

---

### Route 4 - `POST /changerole`

**Purpose:** Updates a user's role. Only callable by SuperAdmin (enforced on the frontend).

**SQL Operations:**

```sql
-- Step 1: Check if a role assignment already exists for this user
SELECT * FROM user_roles WHERE user_id = ?

-- If YES → update the existing row
UPDATE user_roles SET role_id = ? WHERE user_id = ?

-- If NO → insert a new row
INSERT INTO user_roles (user_id, role_id) VALUES (?, ?)
```

**Why check before update?**
This is an **upsert pattern** (update or insert). It handles both the normal case (user already has a role then update it) and the edge case (user has no role yet — insert one). This makes the route safe to call in both situations.

---

### Route 5 - `GET /version`

**Purpose:** Fetches the running versions of Node.js and MariaDB and checks if they meet minimum requirements.

**SQL Operation:**
```sql
SELECT VERSION() AS db_version
```

`VERSION()` is a built-in MariaDB function that returns the database version string (e.g., `"10.11.2-MariaDB"`).

The backend also compares the versions against minimums (`Node >= 16.0.0`, `MariaDB >= 10.5.0`) and adds a `hasWarning: true` flag if either is below the minimum. This powers the "Version Check" panel on the SuperAdmin dashboard.

---

### Route 6 - `GET /test`

**Purpose:** Health check confirms the server is running and the database connection is active.

**Response:**
```json
{ "message": "Server is running! MariaDB connection is active." }
```

No database query is made if the server responds at all, the connection that was established at startup is still alive.

---

### Route 7 - `GET /stats`

**Purpose:** Returns aggregate statistics for the SuperAdmin dashboard with total users, total permissions, and a count of how many users have each role.

**SQL Operations (3 parallel queries):**

```sql
-- Total user count
SELECT COUNT(*) AS total FROM users

-- Users per role (with LEFT JOIN so even 0-user roles appear)
SELECT roles.role_name, COUNT(user_roles.user_id) AS count
FROM roles
LEFT JOIN user_roles ON roles.role_id = user_roles.role_id
GROUP BY roles.role_name

-- Total permission count
SELECT COUNT(*) AS total FROM permissions
```

**Why three separate queries instead of one?**
Each query answers a different question about a different table. Combining them into one query would require subqueries or UNION, which would be harder to read. Three simple queries are more maintainable and equally fast at this scale.

**Sample response:**
```json
{
  "success": true,
  "totalUsers": 15,
  "totalPermissions": 7,
  "roleCounts": [
    { "role_name": "SuperAdmin", "count": 1 },
    { "role_name": "Admin", "count": 3 },
    { "role_name": "Viewer", "count": 11 }
  ]
}
```

---

### Route 8 - `POST /sendmessage`

**Purpose:** Allows a Viewer or Admin to send a message to a target role.

**SQL Operation:**
```sql
INSERT INTO messages (sender_id, sender_role, target_role, subject, message_body)
VALUES (?, ?, ?, ?, ?)
```

**Validation enforced in code:**
- Only `sender_role === "Viewer"` or `sender_role === "Admin"` can send messages
- SuperAdmin cannot use this route (they would be messaging "themselves")
- All five fields must be present

---

### Route 9 - `GET /inbox`

**Purpose:** Fetches messages for a user's inbox. What gets returned depends on the user's role.

**SQL Operations (one of three, chosen by role):**

```sql
-- Viewer: sees only their OWN sent messages (and any replies)
SELECT messages.*, users.actual_name AS sender_name
FROM messages
JOIN users ON messages.sender_id = users.user_id
WHERE messages.sender_id = ?
ORDER BY messages.sent_at DESC

-- Admin: sees all messages directed to "Admin"
SELECT messages.*, users.actual_name AS sender_name
FROM messages
JOIN users ON messages.sender_id = users.user_id
WHERE messages.target_role = 'Admin'
ORDER BY messages.sent_at DESC

-- SuperAdmin: sees ALL messages in the system
SELECT messages.*, users.actual_name AS sender_name
FROM messages
JOIN users ON messages.sender_id = users.user_id
ORDER BY messages.sent_at DESC
```

This route demonstrates **dynamic query selection** the same endpoint runs different SQL depending on who is calling it. This is a direct, practical application of RBAC: what data you can retrieve is controlled by your role.

---

### Route 10 - `POST /reply`

**Purpose:** Saves a reply to a message. Updates the `reply`, `replied_by`, and `is_read` fields in a single `UPDATE`.

**SQL Operation:**
```sql
UPDATE messages
SET reply      = ?,
    replied_by = ?,
    is_read    = 1
WHERE message_id = ?
```

Setting `is_read = 1` at the same time as saving the reply is efficient and one query handles both the reply storage and the status flag update.

If `affectedRows === 0` (no row was updated), the route returns an error this handles the edge case where the `message_id` did not exist.

---

### Route 11 - `POST /forgotpassword`

**Purpose:** Step 1 of the password reset flow checks if an account exists with the given username or email.

**SQL Operation:**
```sql
SELECT user_id FROM users WHERE username = ? OR email = ?
```

**Important:** This route does NOT modify any data. It only checks whether an account exists. If yes, the frontend shows the "set new password" form. If no, an error is shown.

This two-step design prevents unauthorized password resets and the user must prove they know the username or email before being allowed to set a new password.

---

### Route 12 - `POST /resetpassword`

**Purpose:** Step 2 of the password reset flow — hashes the new password and updates the database.

**SQL Operation:**
```sql
UPDATE users SET password_hash = ? WHERE username = ? OR email = ?
```

The new password goes through `bcrypt.hash()` with `SALT_ROUNDS = 10` before being saved exactly at the same process as registration. This ensures that the reset password is stored with the same level of security as any other password in the system.

---

## Route Summary Table

| # | Method | Route | Phase | Key SQL Operation |
|---|--------|-------|-------|-------------------|
| 1 | POST | `/register` | 2 | `INSERT INTO users`, `INSERT INTO user_roles` |
| 2 | POST | `/login` | 2/7 | 3-step: `SELECT users`, role JOIN, permissions JOIN |
| 3 | GET | `/users` | 3 | `LEFT JOIN users + user_roles + roles` |
| 4 | POST | `/changerole` | 3 | `UPDATE` or `INSERT INTO user_roles` |
| 5 | GET | `/version` | 5 | `SELECT VERSION()` |
| 6 | GET | `/test` | 1 | No SQL — server health check |
| 7 | GET | `/stats` | 8 | `COUNT(*)`, `GROUP BY`, 3 queries |
| 8 | POST | `/sendmessage` | 8 | `INSERT INTO messages` |
| 9 | GET | `/inbox` | 8 | Role-based `SELECT` from messages with JOIN |
| 10 | POST | `/reply` | 8 | `UPDATE messages SET reply, replied_by, is_read` |
| 11 | POST | `/forgotpassword` | 7 | `SELECT user_id FROM users WHERE username OR email` |
| 12 | POST | `/resetpassword` | 7 | `UPDATE users SET password_hash` |

---

*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
