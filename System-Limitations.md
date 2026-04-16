# System Limitations

## Overview

This project is an academic demonstration of relational database concepts — not a production-ready application. The design decisions made throughout the project prioritize **clarity, correctness, and instructional value** over scalability, compliance, and enterprise-grade security.

Documenting limitations is not a weakness. In professional database engineering, knowing where a simplified model ends and where a production system begins is a critical skill. This page is transparent about what this system does and does not cover.

---

## Database Design Limitations

### 1. No CASCADE Rules on Foreign Keys

The foreign key constraints in the schema do not specify `ON DELETE` or `ON UPDATE` behavior:

```sql
-- Current: no cascade behavior specified
FOREIGN KEY (user_id) REFERENCES users(user_id)
```

**Impact:** If you try to delete a user who has rows in `user_roles` or `messages`, MariaDB will reject the deletion with a foreign key constraint error. The data cannot be cleaned up with a simple `DELETE FROM users`. You would need to manually delete the child rows first.

**What a production system would add:**

```sql
-- Option A: delete child rows automatically when parent is deleted
FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE

-- Option B: set FK to NULL when parent is deleted (for nullable FKs)
FOREIGN KEY (replied_by) REFERENCES users(user_id) ON DELETE SET NULL
```

---

### 2. No CHECK Constraints on Column Values

The schema does not validate that column values are sensible — only that they are present and the right type.

```sql
-- Current: accepts any TINYINT value, including invalid ones
is_active TINYINT DEFAULT 1

-- Improved: restricts to only 0 or 1
is_active TINYINT DEFAULT 1 CHECK (is_active IN (0, 1))
```

**Impact:** Nothing at the database level prevents `is_active = 5` or a `sent_at` timestamp in the past. Data integrity for value ranges is left entirely to the application layer.

---

### 3. No Secondary Indexes

The schema creates indexes only for primary key columns. No secondary indexes are defined on frequently-queried foreign key or filter columns.

**Columns that would benefit from indexes in a larger dataset:**

| Table | Column | Why It Would Be Queried |
|-------|--------|------------------------|
| `users` | `username` | Login query searches by username every time |
| `users` | `email` | Password reset searches by email |
| `messages` | `target_role` | Inbox query filters by target_role |
| `messages` | `sender_id` | Viewer inbox filters by sender_id |
| `user_roles` | `user_id` | Role lookup on every login |

**Impact:** At the current data scale (tens of users), full table scans are instant. At thousands of users, unindexed queries would become noticeably slow.

---

### 4. No Audit Trail

None of the tables record a history of changes. There is no way to answer questions like:
- When was this user's role last changed?
- Who changed it?
- What was the previous role?
- Has this user ever been deactivated and reactivated?

**What production systems use:**
A separate `audit_log` table with columns like `action_type`, `performed_by`, `target_table`, `old_value`, `new_value`, and `performed_at`. Every `INSERT`, `UPDATE`, and `DELETE` on sensitive tables would write a row to the audit log via database triggers.

---

### 5. No Database Triggers or Stored Procedures

The project uses raw SQL queries only. No triggers, stored procedures, views, or functions have been defined in the database.

**What triggers could add:**

```sql
-- Example: automatically log role changes
CREATE TRIGGER after_role_change
AFTER UPDATE ON user_roles
FOR EACH ROW
INSERT INTO audit_log (action, user_id, old_role, new_role, changed_at)
VALUES ('ROLE_CHANGE', NEW.user_id, OLD.role_id, NEW.role_id, NOW());
```

**Impact:** Business logic that should live in the database currently lives in JavaScript code instead. If the backend code is bypassed or replaced, those rules would not apply.

---

## Authentication and Session Limitations

### No Server-Side Session Management

After login, the user's information (including their role and permissions) is stored in **browser localStorage**:

```javascript
// What the frontend does after login
localStorage.setItem("user", JSON.stringify(userData));
```

**The problem with this approach:**

1. The server has no record of who is currently logged in
2. A technically savvy user could edit their localStorage entry and change their role name to "SuperAdmin"
3. There is no way for the server to invalidate a session (e.g., if an admin resets a user's role, the user's current session still reflects the old role until they log out and back in)

**What production systems use:**
Server-side sessions (stored in a database or Redis) or signed JWT tokens where the payload cannot be modified without breaking the signature. The server validates the token on every request.

### No Token-Based Authentication on API Routes

The backend routes (`/users`, `/changerole`, `/inbox`, etc.) do not verify who is calling them. Any request to `GET /users` will return the full user list — there is no check that the caller is actually an Admin or SuperAdmin.

The access control is enforced on the frontend only (the UI does not show the button to call these routes to lower-privileged users). In a production system, every protected route would verify an authentication token before executing.

---

## Password Reset Limitations

The current Forgot Password flow asks the user for their username or email, and if found, immediately allows them to set a new password. **No verification of identity is performed.**

In a real-world system, this would be a security vulnerability:

**Real-world password reset flow:**
1. User enters their email
2. Server generates a time-limited, single-use token (e.g., valid for 15 minutes)
3. Token is stored in the database (e.g., in a `password_reset_tokens` table)
4. Token is emailed to the user's registered email address
5. User clicks the link containing the token
6. Server validates the token (not expired, not already used)
7. Server allows the password update only if the token is valid

Without this step, anyone who knows another user's username or email address could reset that user's password.

---

## Messaging System Limitations

### Role Stored as Text, Not Enforced by Constraint

The `messages` table stores `sender_role` and `target_role` as `VARCHAR(20)`:

```sql
sender_role VARCHAR(20) NOT NULL,
target_role VARCHAR(20) NOT NULL,
```

These are free-text strings — the database does not enforce that they must be "Viewer", "Admin", or "SuperAdmin". The `/sendmessage` route checks the role in JavaScript, but the database itself would accept `target_role = "Hacker"` without complaint.

**A stricter approach** would use an `ENUM` type:

```sql
sender_role ENUM('Viewer', 'Admin', 'SuperAdmin') NOT NULL,
target_role ENUM('Viewer', 'Admin', 'SuperAdmin') NOT NULL,
```

This constrains the value at the database level and makes invalid values impossible.

### No Real-Time Notifications

The messaging system is purely poll-based — the inbox only updates when the page is loaded or refreshed. There is no WebSocket connection or server-sent events mechanism to notify users of new messages in real time.

---

## Scalability Limitations

| Constraint | Current State | Production Requirement |
|------------|---------------|----------------------|
| User records | Small (demo only) | Potentially thousands |
| Messages | Small (demo only) | Potentially millions over time |
| Index coverage | Primary keys only | Secondary indexes on FK and filter columns |
| Concurrent users | Single-user demo | Proper connection pooling (`mysql2` pool) |
| Transaction management | None | `BEGIN / COMMIT / ROLLBACK` for multi-step operations |
| Backup strategy | None | Automated daily backups with tested recovery |

### The Transaction Problem

Several operations in the system involve **multiple SQL statements that must all succeed or all fail together**. For example, registration runs two queries:

1. `INSERT INTO users` — creates the account
2. `INSERT INTO user_roles` — assigns the role

If the second query fails (e.g., database crash, network issue), the user exists without a role — an inconsistent state. In a production system, both queries would be wrapped in a transaction:

```sql
BEGIN;
INSERT INTO users (...) VALUES (...);
INSERT INTO user_roles (user_id, role_id) VALUES (LAST_INSERT_ID(), 3);
COMMIT;
-- If anything fails, ROLLBACK; reverts both inserts
```

---

## What Is NOT Modeled in This System

| Feature | Notes |
|---------|-------|
| Email verification on registration | New accounts are active immediately without confirming the email address |
| Multi-factor authentication (MFA) | Password alone is the only authentication factor |
| Rate limiting | No limit on login attempts — brute force is theoretically possible |
| Data encryption at rest | Passwords are hashed but other sensitive fields (email) are stored in plain text |
| GDPR / data privacy compliance | No data deletion mechanism, no consent tracking, no data export feature |
| Organizational hierarchy | No concept of a manager or department structure beyond the three flat roles |
| User profile editing | Users cannot change their own email or display name after registration |

---

## Comparison to a Production RBAC System

| Feature | This Project | Production System |
|---------|-------------|-------------------|
| Session management | localStorage (client-side) | Server-side sessions or signed JWTs |
| Route authentication | None (trust the frontend) | Token verification on every request |
| Password reset | Username/email only | Email token with expiry |
| Audit logging | None | Immutable change log table |
| Role change effect | Takes effect on next login | Immediate token invalidation |
| Database transactions | None | ACID transactions for multi-step operations |
| Input validation | Application layer only | Application + CHECK constraints + ENUMs |
| Indexes | Primary keys only | Secondary indexes on query-critical columns |
| Backup | None | Automated with point-in-time recovery |
| Scale | Local, single user | Connection pooling, load balancing |

---

## Summary

The `admin_login_system` project successfully demonstrates the core concepts of relational database design — normalization, foreign keys, junction tables, RBAC schema design, and parameterized SQL. The limitations described on this page are deliberate academic simplifications. Understanding where this model ends and where a production-grade system would need to go further is itself one of the learning outcomes of the project.

---

*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
