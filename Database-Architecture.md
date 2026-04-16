# Database Architecture

## Database Name: `admin_login_system`

The database was created with:

```sql
CREATE DATABASE admin_login_system;
USE admin_login_system;
```

All 6 tables live inside this database. They are created in a specific order because of foreign key dependencies as the parent tables must exist before child tables that reference them.

**Creation order:**
1. `roles` (no dependencies)
2. `permissions` (no dependencies)
3. `users` (no dependencies)
4. `role_permissions` (depends on `roles` and `permissions`)
5. `user_roles` (depends on `users` and `roles`)
6. `messages` (depends on `users`)

---

## Schema Design Principles

### 1. Normalization - 1NF through BCNF

The schema is designed to meet the requirements of **Boyce-Codd Normal Form (BCNF)**, which is a stricter version of 3NF. Here is how each normal form is satisfied:

#### First Normal Form (1NF)
Every column in every table holds exactly one atomic (single, indivisible) value. There are no arrays, no comma-separated lists, and no repeating groups of columns.

> **Example:** A user's permissions are NOT stored as a comma-separated string like `"view_dashboard,edit_users"` in the `users` table. Instead, each permission is a separate row in `permissions`, and the relationship is captured in the `role_permissions` junction table.

#### Second Normal Form (2NF)
All non-key columns are fully dependent on the entire primary key, not just part of it. This is especially relevant for the junction tables `role_permissions` and `user_roles`.

> **Example:** In `user_roles`, the columns are `(user_id, role_id, assigned_at)`. The `assigned_at` timestamp records when THIS specific user was assigned THIS specific role because it depends on BOTH columns of the composite key, not just one. This satisfies 2NF.

#### Third Normal Form (3NF) and BCNF
There are no transitive dependencies where no column depends on another non-key column.

> **Example:** The `users` table stores `actual_name`, `username`, `email`, etc. None of these columns determine another column in the table. The role name is NOT stored in `users` but it is looked up through `user_roles` → `roles`. This avoids the update anomaly where changing a role's name would require updating every user record.

---

### 2. Separation of Concerns

Each table has one and only one responsibility:

| Table | Represents |
|-------|------------|
| `users` | Person with an account in the system |
| `roles` | A named level of access (SuperAdmin / Admin / Viewer) |
| `permissions` | A single named action that can be allowed or denied |
| `role_permissions` | The mapping between roles and their allowed actions |
| `user_roles` | The assignment of a role to a specific user |
| `messages` | A communication record between two parties |

Keeping these concerns separate means that changing the set of permissions for a role only requires updating `role_permissions` while no other table needs to change.

---

### 3. AUTO_INCREMENT Primary Keys

All standalone tables (`users`, `roles`, `permissions`, `messages`) use `INT PRIMARY KEY AUTO_INCREMENT`. This means:

- The database automatically assigns the next available integer when a new row is inserted
- No two rows in the same table will ever have the same primary key value
- Other tables can safely reference these IDs as foreign keys

---

### 4. Composite Primary Keys for Join Tables

Both `role_permissions` and `user_roles` use **composite primary keys** i.e., a primary key made of two columns together.

```sql
-- role_permissions: the pair (role_id + permission_id) is the primary key
PRIMARY KEY (role_id, permission_id)

-- user_roles: the pair (user_id + role_id) is the primary key
PRIMARY KEY (user_id, role_id)
```

This design enforces a critical business rule at the database level: **the same permission cannot be assigned to the same role twice**, and **the same role cannot be assigned to the same user twice**. If you try to insert a duplicate, MariaDB will reject it with a primary key violation error with no application code needed.

---

### 5. Foreign Key Constraints and Referential Integrity

Referential integrity means the database guarantees that relationships between tables are always valid. If a `user_roles` row says `user_id = 5`, then a user with `user_id = 5` must actually exist in the `users` table. MariaDB enforces this automatically through foreign key constraints.

**All foreign key relationships in the schema:**

| Child Table | Column | → | Parent Table | Column |
|-------------|--------|---|--------------|--------|
| `role_permissions` | `role_id` | → | `roles` | `role_id` |
| `role_permissions` | `permission_id` | → | `permissions` | `permission_id` |
| `user_roles` | `user_id` | → | `users` | `user_id` |
| `user_roles` | `role_id` | → | `roles` | `role_id` |
| `messages` | `sender_id` | → | `users` | `user_id` |
| `messages` | `replied_by` | → | `users` | `user_id` |

What this means in practice:
- You cannot assign a role to a user (`user_roles`) if that user does not exist in `users`
- You cannot assign a permission to a role (`role_permissions`) if that permission does not exist in `permissions`
- You cannot insert a message with a `sender_id` that is not a valid `user_id`

---

### 6. The TINYINT Pattern for Boolean Values

MariaDB does not have a native `BOOLEAN` type that shows as "true/false". Instead, the schema uses `TINYINT DEFAULT 1` for boolean-style flags:

- `users.is_active`: `1` = active account, `0` = disabled account
- `messages.is_read`: `0` = unread, `1` = read/replied to

This is a standard MariaDB pattern. The value is stored as a 1-byte integer but functions as a true/false flag.

---

## Schema Diagram

The following Mermaid ER diagram shows all 6 tables, their columns, and their relationships:

```mermaid
erDiagram
    users {
        INT user_id PK
        VARCHAR actual_name
        VARCHAR username
        VARCHAR password_hash
        VARCHAR email
        TINYINT is_active
        TIMESTAMP created_at
    }

    roles {
        INT role_id PK
        VARCHAR role_name
        VARCHAR description
        TIMESTAMP created_at
    }

    permissions {
        INT permission_id PK
        VARCHAR permission_name
        VARCHAR description
    }

    role_permissions {
        INT role_id FK
        INT permission_id FK
    }

    user_roles {
        INT user_id FK
        INT role_id FK
        TIMESTAMP assigned_at
    }

    messages {
        INT message_id PK
        INT sender_id FK
        VARCHAR sender_role
        VARCHAR target_role
        VARCHAR subject
        TEXT message_body
        TEXT reply
        INT replied_by FK
        TINYINT is_read
        TIMESTAMP sent_at
    }

    users ||--o{ user_roles : "is assigned"
    roles ||--o{ user_roles : "is assigned to"
    roles ||--o{ role_permissions : "has"
    permissions ||--o{ role_permissions : "belongs to"
    users ||--o{ messages : "sends"
    users |o--o{ messages : "replies via replied_by"
```

---

## Derived Values Are Computed at Query Time

The schema does not store any computed values as columns. For example, the system does not store a count of how many users have each role. Instead, that value is calculated at query time by the `/stats` route using `COUNT()` and `GROUP BY`:

```sql
SELECT roles.role_name, COUNT(user_roles.user_id) AS count
FROM roles
LEFT JOIN user_roles ON roles.role_id = user_roles.role_id
GROUP BY roles.role_name;
```

This approach keeps the schema lean and avoids data redundancy and the count never needs to be "updated" because it is always freshly calculated from the actual data.

---

## Pre-Loaded Seed Data

When the database is set up, certain data is pre-loaded (seeded) using `INSERT` statements in `configuring database permissions.sql`:

**Roles seeded:**

| role_id | role_name | description |
|---------|-----------|-------------|
| 1 | SuperAdmin | Has all permissions automatically with full system control |
| 2 | Admin | Can manage users and view reports |
| 3 | Viewer | Can only view data, no editing allowed |

**Permissions seeded (7 total):**

| permission_id | permission_name | Description |
|---------------|-----------------|-------------|
| 1 | view_dashboard | Can view the main dashboard |
| 2 | view_users | Can view list of all users |
| 3 | edit_users | Can create/edit/delete users |
| 4 | view_reports | Can view reports |
| 5 | edit_roles | Can assign/change user roles |
| 6 | view_system_info | Can view system version information |
| 7 | full_access | Complete system access that is only for SuperAdmin |

**Permission assignments seeded:**

| Role | Permissions |
|------|------------|
| SuperAdmin (id=1) | All 7 (inserted with a SELECT subquery) |
| Admin (id=2) | 4: view_dashboard, view_users, edit_users, view_reports |
| Viewer (id=3) | 2: view_dashboard, view_users |

The SuperAdmin assignment uses a clever subquery:
```sql
-- Assigns ALL permissions to SuperAdmin in one statement
INSERT INTO role_permissions (role_id, permission_id)
SELECT 1, permission_id FROM permissions;
```

This means that whenever a new permission is added to the `permissions` table, it needs to be manually added to SuperAdmin's `role_permissions` as well — but for the current 7 permissions, the full assignment was done in one sweep.

---

## Summary

The `admin_login_system` database is built on 6 normalized tables connected through well-defined foreign key relationships. The schema meets BCNF, uses composite primary keys on junction tables to prevent duplicates, and relies on MariaDB's referential integrity constraints to keep the data consistent at all times. The role and permission data is pre-seeded, while user data is dynamically created through the registration flow. No computed values are stored but they are always derived at query time.

For detailed column-by-column documentation of each table, see the [Table Documentation](Table-Documentation) page.

---

*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
