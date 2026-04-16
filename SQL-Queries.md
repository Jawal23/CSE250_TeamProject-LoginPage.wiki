# SQL Queries Deep Dive

## Overview

This page walks through the most important and interesting SQL queries in the system — focusing on why each query is structured the way it is, and what DBMS concepts it demonstrates. All queries run through the `mysql2` driver as **parameterized queries**, where `?` placeholders are replaced with actual values at execution time (this prevents SQL injection).

---

## Query 1 — The Login Role + Permissions Chain

This is the most complex SQL operation in the entire system. After a successful bcrypt password check, the `/login` route runs **two sequential JOIN queries** to determine what the user can do.

### Step A: Fetch the User's Role

```sql
SELECT roles.role_id, roles.role_name
FROM user_roles
JOIN roles ON user_roles.role_id = roles.role_id
WHERE user_roles.user_id = ?
```

**What this does:**
- Starts from `user_roles` — the table that links a user to their role
- JOINs the `roles` table to get the human-readable role name
- Filters to the specific logged-in user using their `user_id`

**Tables involved:** `user_roles`, `roles`
**Join type:** INNER JOIN (only users with an assigned role are returned)
**Parameters:** `[user.user_id]`

### Step B: Fetch All Permissions for That Role

```sql
SELECT permissions.permission_name
FROM role_permissions
JOIN permissions ON role_permissions.permission_id = permissions.permission_id
WHERE role_permissions.role_id = ?
```

**What this does:**
- Starts from `role_permissions` — the table that links roles to permissions
- JOINs the `permissions` table to get each permission's name string
- Filters to only the permissions belonging to the user's specific role

**Tables involved:** `role_permissions`, `permissions`
**Join type:** INNER JOIN
**Parameters:** `[roleId]`

### Why Two Separate Queries Instead of One Big JOIN?

It would be possible to write this as a single 4-table JOIN across `user_roles`, `roles`, `role_permissions`, and `permissions`. However, two simpler queries are used because:

1. Each query is independently readable and debuggable
2. The role information (role name, role ID) is needed before the permissions lookup — keeping them sequential makes the logic explicit
3. For the small data sizes in this system, two indexed queries are equally fast as one complex JOIN

### What the Frontend Gets

After both queries complete, the server sends back a JSON object like:

```json
{
  "role": "Admin",
  "permissions": ["view_dashboard", "view_users", "edit_users", "view_reports"]
}
```

The frontend stores this in `localStorage` and uses it to show/hide dashboard sections. For example:
```javascript
if (permissions.includes("edit_roles")) {
    // Show the "Change User Role" panel
}
```

---

## Query 2 — The Users List with LEFT JOIN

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

**What this does:**
Joins three tables (`users`, `user_roles`, `roles`) to produce a combined list where each row shows a user's profile information AND their role name — all from a single query.

**Why LEFT JOIN instead of INNER JOIN?**

With a regular `INNER JOIN`, any user who somehow has no entry in `user_roles` would be silently excluded from the result. `LEFT JOIN` ensures that ALL users appear in the output — if a user has no role, `roles.role_name` would be `NULL`, which the dashboard can handle gracefully.

**The chain:**
```
users  ──(user_id)──→  user_roles  ──(role_id)──→  roles
```

**Sample result:**

| user_id | actual_name | username | email | role_name |
|---------|-------------|----------|-------|-----------|
| 8 | Kamya Shah | kamya_s | kamya@au.edu | Viewer |
| 5 | Jawal Agrawal | jawal_a | jawal@au.edu | Admin |
| 1 | Yug Bangoriya | yug_b | yug@au.edu | SuperAdmin |

---

## Query 3 — Role-Based Stats with GROUP BY

```sql
SELECT roles.role_name, COUNT(user_roles.user_id) AS count
FROM roles
LEFT JOIN user_roles ON roles.role_id = user_roles.role_id
GROUP BY roles.role_name
```

**What this does:**
Counts how many users have been assigned each role.

**Key concepts demonstrated:**

- **`LEFT JOIN`:** Ensures that even a role with 0 users (e.g., if no SuperAdmin exists yet) still appears in the result with a count of 0 — rather than disappearing from the output
- **`COUNT(user_roles.user_id)`:** Counts only non-NULL values of `user_id`. For a role with no users, the LEFT JOIN produces a NULL in the `user_roles.user_id` column, so the COUNT correctly returns 0
- **`GROUP BY roles.role_name`:** Collapses the multiple rows per role (one per user) into one summary row per role

**Why not `COUNT(*)`?**

`COUNT(*)` counts all rows including those with NULL values. `COUNT(user_roles.user_id)` only counts rows where the user_id is not NULL. Using the specific column is the correct, precise approach here.

**Sample result:**

| role_name | count |
|-----------|-------|
| Admin | 3 |
| SuperAdmin | 1 |
| Viewer | 11 |

---

## Query 4 — SuperAdmin INSERT with SELECT Subquery

```sql
INSERT INTO role_permissions (role_id, permission_id)
SELECT 1, permission_id FROM permissions;
```

This is one of the most elegant queries in the project. It uses an **INSERT ... SELECT** pattern to assign all permissions to SuperAdmin (role_id = 1) in a single statement — no matter how many permissions exist.

**How it works:**
- `SELECT 1, permission_id FROM permissions` produces a row for every permission, with `1` hardcoded as the role_id
- `INSERT INTO role_permissions` takes all those rows and inserts them in one operation

**Result:** If there are 7 permissions, this inserts 7 rows. If a new permission is later added, this query would need to be re-run for SuperAdmin. For the current 7-permission system, it covers everything.

**Contrast with the Admin assignment** (manual `VALUES`):
```sql
INSERT INTO role_permissions (role_id, permission_id) VALUES
    (2, 1),  -- Admin gets view_dashboard
    (2, 2),  -- Admin gets view_users
    (2, 3),  -- Admin gets edit_users
    (2, 4);  -- Admin gets view_reports
```

Admin's permissions are listed explicitly because Admin should NOT get all permissions — only specific ones. The SELECT subquery approach would give Admin everything, which is wrong.

---

## Query 5 — Parameterized Password Queries

### Registration

```sql
INSERT INTO users (actual_name, username, password_hash, email, is_active)
VALUES (?, ?, ?, ?, 1)
```

Called with: `[actual_name, username, hashedPassword, email]`

### Password Reset

```sql
UPDATE users SET password_hash = ? WHERE username = ? OR email = ?
```

Called with: `[newHashedPassword, identifier, identifier]`

**Why is `identifier` passed twice?**

The `WHERE username = ? OR email = ?` clause uses two separate `?` placeholders, so the same value must appear twice in the parameters array. This lets the user find their account by either their username or their email — whichever they remember.

**Why parameterized queries matter:**

Without parameterized queries, a malicious user could type something like:
```
username: admin' OR '1'='1
```
...and potentially log in to any account. With `?` placeholders, the `mysql2` driver handles escaping automatically — the input is always treated as a value, never as SQL code.

---

## Query 6 — Inbox Query with Role Switching

The `/inbox` route dynamically selects one of three different queries based on the user's role:

```sql
-- VIEWER: see only own sent messages
SELECT messages.*, users.actual_name AS sender_name
FROM messages
JOIN users ON messages.sender_id = users.user_id
WHERE messages.sender_id = ?
ORDER BY messages.sent_at DESC

-- ADMIN: see messages directed to "Admin"
SELECT messages.*, users.actual_name AS sender_name
FROM messages
JOIN users ON messages.sender_id = users.user_id
WHERE messages.target_role = 'Admin'
ORDER BY messages.sent_at DESC

-- SUPERADMIN: see all messages
SELECT messages.*, users.actual_name AS sender_name
FROM messages
JOIN users ON messages.sender_id = users.user_id
ORDER BY messages.sent_at DESC
```

**Key DBMS concept:** All three queries JOIN `messages` with `users` using `messages.sender_id = users.user_id`. This is necessary because `messages` only stores the numeric `sender_id` — the readable `actual_name` comes from the `users` table via the JOIN.

**`messages.*`** selects all columns from messages (including `reply`, `is_read`, `subject`, etc.), while **`users.actual_name AS sender_name`** adds the sender's name with a readable alias.

---

## Query Summary

| Query | Type | Tables | Key Concept |
|-------|------|--------|-------------|
| Login — Fetch Role | INNER JOIN | `user_roles`, `roles` | Follow FK to get role name |
| Login — Fetch Permissions | INNER JOIN | `role_permissions`, `permissions` | Follow FK to get permission names |
| Users List | Double LEFT JOIN | `users`, `user_roles`, `roles` | 3-table join, LEFT to include all users |
| Stats — Role Counts | LEFT JOIN + GROUP BY + COUNT | `roles`, `user_roles` | Aggregate with correct NULL handling |
| Seed — SuperAdmin | INSERT ... SELECT | `permissions`, `role_permissions` | Batch insert from subquery |
| Password Reset | UPDATE with OR condition | `users` | Match by username OR email |
| Inbox | Conditional SELECT + JOIN | `messages`, `users` | Role-driven query selection |

---

*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
