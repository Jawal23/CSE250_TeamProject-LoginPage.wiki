# Entity Relationships

## Introduction

A **relationship** in a relational database describes how two tables are logically connected through shared key values. Every relationship is implemented using a **primary key** in the parent table and a **foreign key** in the child table that points back to that parent.

Getting relationships right is one of the most important parts of database design because:

- It prevents storing the same data in two places (no redundancy)
- It ensures data cannot become inconsistent (referential integrity)
- It makes JOIN queries possible which is how useful information is assembled across tables

The `admin_login_system` database has **6 active relationships** across its 6 tables, using two distinct relationship types.

---

## Relationship Types

### One-to-Many

A **one-to-many** relationship means one record in Table A can be linked to many records in Table B, but each record in Table B links back to only one record in Table A.

The foreign key always goes on the **"many" side** - the table that can have multiple records for the same parent.

```
Parent Table (one)  ←————→  Child Table (many)
   primary key                  foreign key
```

### Many-to-Many

A **many-to-many** relationship means multiple records in Table A can be linked to multiple records in Table B, and vice versa.

Relational databases **cannot directly represent this** between two tables. Instead, a **join table** (also called a bridge table) is introduced. It has two foreign key columns - one pointing to each parent and its primary key is the combination of both.

```
Table A (many)  ←→  Join Table  ←→  Table B (many)
                      FK_A   FK_B
```

---

## Relationships in admin_login_system

### Relationship 1 - users → user_roles (One-to-Many)

| Property | Value |
|----------|-------|
| **Type** | One-to-Many |
| **Parent Table** | `users` |
| **Child Table** | `user_roles` |
| **Foreign Key** | `user_roles.user_id` |
| **References** | `users.user_id` |
| **Cardinality** | One user → potentially many role assignments |

**Description:**
Each row in `user_roles` belongs to exactly one user. The current system assigns one role per user, but the schema supports multiple roles per user — which is why `user_roles` is a separate join table rather than just a column in `users`.

**Business Rule:**
> "A user must have a valid account before they can be assigned any role."

---

### Relationship 2 - roles → user_roles (One-to-Many)

| Property | Value |
|----------|-------|
| **Type** | One-to-Many |
| **Parent Table** | `roles` |
| **Child Table** | `user_roles` |
| **Foreign Key** | `user_roles.role_id` |
| **References** | `roles.role_id` |
| **Cardinality** | One role → many user assignments |

**Description:**
Many users can share the same role. When SuperAdmin changes a user's role (via `/changerole`), it updates the `role_id` in the `user_roles` row — it does not touch the `roles` table itself.

**Business Rule:**
> "You can only assign a role that already exists in the system."

---

### Relationship 3 - roles ↔ permissions (Many-to-Many via role_permissions)

| Property | Value |
|----------|-------|
| **Type** | Many-to-Many |
| **Table A** | `roles` |
| **Table B** | `permissions` |
| **Join Table** | `role_permissions` |
| **FK (A side)** | `role_permissions.role_id → roles.role_id` |
| **FK (B side)** | `role_permissions.permission_id → permissions.permission_id` |
| **Composite PK** | `(role_id, permission_id)` |

**Description:**
This is the heart of the RBAC system. A single role (like Admin) can have multiple permissions. A single permission (like `view_users`) can be shared by multiple roles (both Admin and SuperAdmin have it). The `role_permissions` table stores every valid role-to-permission mapping.

**Business Rule:**
> "A permission can only be added to a role that exists, and only if that permission is already defined in the permissions table. The same permission cannot be assigned to the same role twice."

---

### Relationship 4 - users → messages (One-to-Many, as sender)

| Property | Value |
|----------|-------|
| **Type** | One-to-Many |
| **Parent Table** | `users` |
| **Child Table** | `messages` |
| **Foreign Key** | `messages.sender_id` |
| **References** | `users.user_id` |
| **Cardinality** | One user → many sent messages |

**Description:**
Each message has exactly one sender. A user can send many messages over time. The `sender_id` column stores who sent the message.

---

### Relationship 5 - users → messages (One-to-Many, as replier)

| Property | Value |
|----------|-------|
| **Type** | One-to-Many |
| **Parent Table** | `users` |
| **Child Table** | `messages` |
| **Foreign Key** | `messages.replied_by` |
| **References** | `users.user_id` |
| **Cardinality** | One user → many message replies |

**Description:**
When an Admin or SuperAdmin replies to a message, their `user_id` is stored in the `replied_by` column of that message. This column is `NULL` until a reply is written. This is a **nullable foreign key** which is a valid design when the relationship is optional (not every message has a reply yet).


---

## Why Two Foreign Keys in `messages`?

The `messages` table has two separate references to the `users` table:

1. `sender_id` - who wrote the message
2. `replied_by` - who replied to it (can be a different user)

This is called a **self-referencing pattern via the same parent table**. Both columns point to `users.user_id` but represent different roles in the same event. This is standard database design when multiple roles in a single event each reference the same entity type.

`replied_by` is allowed to be `NULL` because not every message will have a reply at the time of creation. It gets filled in when the `/reply` route is called.

---

## Cardinality Summary

| Relationship | Type | Cardinality |
|--------------|------|-------------|
| `users` → `user_roles` | One-to-Many | One user, zero or more role assignments |
| `roles` → `user_roles` | One-to-Many | One role, zero or more user assignments |
| `roles` ↔ `permissions` via `role_permissions` | Many-to-Many | One role has many permissions; one permission belongs to many roles |
| `users` → `messages` (as sender) | One-to-Many | One user, zero or more sent messages |
| `users` → `messages` (as replier) | One-to-Many (nullable) | One user, zero or more replies given |

---

## Summary

The `admin_login_system` database uses two relationship types: one-to-many and many-to-many across 5 foreign key constraints. The many-to-many relationship between `roles` and `permissions` is the most important: it is what makes the RBAC system flexible and scalable. The `messages` table introduces a more complex pattern where two different foreign keys both point to the same parent table (`users`), representing two different roles in the same communication event.

For the SQL that actually queries across these relationships at runtime, see the [API & Backend Routes](API-and-Backend) page.

---

*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
