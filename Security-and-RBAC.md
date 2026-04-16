# Security & RBAC Design

## What Is Role-Based Access Control (RBAC)?

**Role-Based Access Control** is a security design pattern where what a user is allowed to do is determined by their *role*, not by their individual identity. Instead of deciding "Yug can edit users and Kamya cannot," the system decides "Admins can edit users" and then assigns roles to users. Changing what Admins can do affects all Admins at once — no per-user changes needed.

The RBAC model has three core entities:
- **Users** — the people using the system
- **Roles** — named groups of access level (SuperAdmin, Admin, Viewer)
- **Permissions** — specific actions that can be granted or denied

And two mapping relationships:
- Users are assigned Roles (via `user_roles`)
- Roles are granted Permissions (via `role_permissions`)

When you want to know "can this user do this action?", the database answers the question through the chain: **User → Role → Permissions**.

---

## How RBAC Is Implemented End-to-End

### Step 1 — Registration: User Gets a Default Role

When a new user registers via `POST /register`, the backend immediately inserts a row into `user_roles` with `role_id = 3` (Viewer):

```javascript
// After inserting the user:
const roleQuery = "INSERT INTO user_roles (user_id, role_id) VALUES (?, 3)";
db.query(roleQuery, [newUserId], ...);
```

Every user starts as a Viewer — the least privileged role. Only SuperAdmin can elevate a user to Admin or promote themselves.

---

### Step 2 — Login: Role and Permissions Are Fetched

At login, the system runs two JOIN queries to build the user's **permission profile**:

```
users table
    └─ user_roles (JOIN on user_id)
         └─ roles (JOIN on role_id)
              └─ role_permissions (JOIN on role_id)
                   └─ permissions (JOIN on permission_id)
```

The result is a flat array of permission strings:
```json
["view_dashboard", "view_users", "edit_users", "view_reports"]
```

This array is sent to the frontend in the login response.

---

### Step 3 — Dashboard: Frontend Enforces Visibility

The dashboard reads the permissions array from `localStorage` and conditionally renders panels:

```javascript
// Only SuperAdmins see the "Change Role" panel
if (permissions.includes("edit_roles")) {
    showPanel("changeRolePanel");
}

// Only SuperAdmins see version info
if (permissions.includes("view_system_info")) {
    showPanel("versionPanel");
}
```

Each panel or feature on the dashboard is gated behind a `permissions.includes()` check.

---

### Step 4 — API Routes: Backend Enforces Access

The frontend check above is a usability guard (hides irrelevant UI). But the backend also enforces access for sensitive operations. For example, `POST /sendmessage` checks the sender's role:

```javascript
if (sender_role !== "Viewer" && sender_role !== "Admin") {
    return res.json({ success: false, message: "Only Viewers and Admins can send messages." });
}
```

---

## The Permission Matrix

| Permission | SuperAdmin | Admin | Viewer |
|------------|:----------:|:-----:|:------:|
| `view_dashboard` | ✅ | ✅ | ✅ |
| `view_users` | ✅ | ✅ | ✅ |
| `edit_users` | ✅ | ✅ | ❌ |
| `view_reports` | ✅ | ✅ | ❌ |
| `edit_roles` | ✅ | ❌ | ❌ |
| `view_system_info` | ✅ | ❌ | ❌ |
| `full_access` | ✅ | ❌ | ❌ |

**Total permissions per role:**
- SuperAdmin: 7 (all)
- Admin: 4
- Viewer: 2

---

## Password Security: bcrypt

Passwords are one of the most sensitive pieces of data in any system. The project uses **bcrypt** — the industry-standard algorithm for storing passwords securely.

### The Problem with Plain-Text Passwords

If passwords were stored as-is in the `password_hash` column, a single database breach would expose every user's password. Since people reuse passwords across many services, this would be catastrophic.

### What bcrypt Does

bcrypt is a **one-way hashing function**. It takes a plain-text password and produces a fixed-length scrambled string. The key properties are:

1. **One-way:** You cannot reverse a bcrypt hash to get the original password back
2. **Salted:** bcrypt automatically generates a unique random salt for every hash, meaning two users with the same password will have completely different hashes stored in the database
3. **Computationally expensive:** By design, bcrypt is slow to compute. With `SALT_ROUNDS = 10`, computing one hash takes about 100ms on a modern CPU. This makes brute-force attacks impractical.

### How Registration Works

```javascript
bcrypt.hash(password, SALT_ROUNDS, function(err, hashedPassword) {
    // hashedPassword looks like:
    // "$2b$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LCZXpvKFjWq"
    // This is what gets stored in the database — never the original password
    db.query(insertQuery, [actual_name, username, hashedPassword, email], ...)
});
```

### How Login Works

```javascript
bcrypt.compare(typedPassword, user.password_hash, function(err, isMatch) {
    // bcrypt.compare does NOT decrypt the hash.
    // It re-hashes typedPassword using the salt embedded in user.password_hash
    // and checks if the result matches.
    // isMatch = true → correct password
    // isMatch = false → wrong password
});
```

### Visual Comparison

```
REGISTRATION:
  plain text password → bcrypt.hash() → "$2b$10$..." (stored in DB)

LOGIN:
  typed password + stored hash → bcrypt.compare() → true or false
```

The original password is **never stored anywhere, not even temporarily in memory** beyond the moment of hashing.

---

## SQL Injection Prevention: Parameterized Queries

Every database query in the system uses **parameterized queries** (also called prepared statements). The `mysql2` driver's `db.query()` function accepts `?` placeholders and a separate array of values:

```javascript
// CORRECT — parameterized
const query = "SELECT * FROM users WHERE username = ?";
db.query(query, [username], callback);

// DANGEROUS — never done in this project
const query = "SELECT * FROM users WHERE username = '" + username + "'";
```

**Why this matters:**

If user input is directly concatenated into a SQL string, a malicious user could type:
```
' OR '1'='1
```
...and the resulting SQL would become:
```sql
SELECT * FROM users WHERE username = '' OR '1'='1'
```
...which matches every row in the table — bypassing authentication entirely.

With parameterized queries, the `mysql2` driver ensures the value is always treated as a string literal, never as SQL syntax. The username above would be searched for literally — finding no match and returning an empty result.

---

## The Forgot Password Flow: Security Considerations

The password reset flow is two-step:

**Step 1 — Account Verification (`/forgotpassword`):**
- User provides their username OR email
- System checks if the account exists
- Does NOT reveal which users exist unless you know their exact credentials
- Does NOT modify any data

**Step 2 — Password Update (`/resetpassword`):**
- User provides their identifier again + a new password
- New password is bcrypt-hashed before storage
- Only the `password_hash` column is updated — no other data changes

**Limitation acknowledged:** In a production system, this flow would require sending a time-limited token to the user's email before allowing the password reset. The current implementation trusts that the person making the request knows the username/email — there is no second-factor verification step. This is documented in [System Limitations](System-Limitations).

---

## Enumeration Prevention

When login fails, the server always returns the same error message:

```json
{ "success": false, "message": "Username or Password is incorrect. Please try again." }
```

It does NOT say "Username not found" or "Password is wrong" separately. This prevents an attacker from using the login form to enumerate valid usernames by trying different values and watching for different error messages.

---

## Summary of Security Features

| Feature | How It Is Implemented |
|---------|----------------------|
| Password storage | bcrypt with 10 salt rounds — never plain text |
| SQL injection prevention | Parameterized queries via `mysql2` `?` placeholders |
| Enumeration prevention | Generic error messages on login failure |
| Role enforcement | Permission checks on both frontend (UI) and backend (route validation) |
| Account deactivation | `is_active = 0` blocks login without deleting the account |
| Default least-privilege | New users always start as Viewer (lowest access) |

---

*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
