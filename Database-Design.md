## Database Design

We have **5 tables** in our database. Here is what each one stores and why it exists.

---

### Table 1: `users`

Stores every registered user.

| Column | Type | Description |
|--------|------|-------------|
| `user_id` | INT, PRIMARY KEY | Unique ID for each user |
| `actual_name` | VARCHAR | User's real name |
| `username` | VARCHAR, UNIQUE | Login username (must be unique) |
| `password_hash` | VARCHAR | Password stored as a hash (SHA-256), never plain text |
| `email` | VARCHAR | User's email address |
| `is_active` | TINYINT (0 or 1) | 1 = active user, 0 = disabled account |
| `created_at` | DATETIME | When the account was created |

---

### Table 2: `roles`

Stores the 3 roles in our system.

| Column | Type | Description |
|--------|------|-------------|
| `role_id` | INT, PRIMARY KEY | Unique ID for each role |
| `role_name` | VARCHAR | Name of the role (SuperAdmin / Admin / Viewer) |
| `description` | VARCHAR | Short description of what this role can do |
| `created_at` | DATETIME | When the role was added |

**Roles we have:**
- **SuperAdmin** — Full access to everything
- **Admin** — Moderate access
- **Viewer** — Read-only access

---

### Table 3: `permissions`

Stores individual actions that can be allowed or blocked.

| Column | Type | Description |
|--------|------|-------------|
| `permission_id` | INT, PRIMARY KEY | Unique ID |
| `permission_name` | VARCHAR | Name of the permission (e.g. `view_users`) |
| `description` | VARCHAR | What this permission allows |

**We have 7 permissions total.**

---

### Table 4: `role_permissions`

This is a **linking table**. It connects roles to their permissions.

| Column | Type | Description |
|--------|------|-------------|
| `role_id` | FOREIGN KEY → roles | Which role |
| `permission_id` | FOREIGN KEY → permissions | Which permission |
| PRIMARY KEY | (role_id, permission_id) | Prevents duplicate links |

**Permission breakdown:**

| Role | Permissions Given |
|------|-------------------|
| SuperAdmin | All 7 (automatically) |
| Admin | 4 |
| Viewer | 2 |

---

### Table 5: `user_roles`

This is another **linking table**. It assigns a role to a user.

| Column | Type | Description |
|--------|------|-------------|
| `user_id` | FOREIGN KEY → users | Which user |
| `role_id` | FOREIGN KEY → roles | Which role they are assigned |
| `assigned_at` | DATETIME | When the role was assigned |
| PRIMARY KEY | (user_id, role_id) | Prevents duplicate assignments |

---

## How RBAC Works in This Project

RBAC stands for **Role-Based Access Control**. The idea is:

1. A **User** is assigned a **Role** (via `user_roles` table)
2. A **Role** has **Permissions** (via `role_permissions` table)
3. After login, the system checks what role the user has → then checks what permissions that role has → then shows/hides parts of the dashboard accordingly

**SuperAdmin special rule:** Instead of manually linking SuperAdmin to all 7 permissions, our Java code will automatically treat SuperAdmin as having ALL permissions, so we don't need to keep updating the `role_permissions` table every time we add a new permission.

---
