## Project Phases

### Phase 1 — Project Planning & Database Design (Complete)

All 7 steps completed. The database schema is created, all 5 tables exist in MariaDB, and the default roles and permissions have been inserted.

> Steps 1f and 1g (inserting roles and permissions) are done locally and will be pushed to GitHub shortly.

---

### Phase 2 — Backend: Java Server & MariaDB Connection (Not Started)

We will write Java code to:
- Connect to the MariaDB database using JDBC
- Handle user registration (save to `users` table)
- Handle user login (check username + hashed password)
- Hash passwords using SHA-256 before saving

---

### Phase 3 — RBAC Logic in Java (Not Started)

We will write Java code to:
- After login, fetch the user's role from `user_roles`
- Fetch the permissions for that role from `role_permissions`
- Block access to pages if the user doesn't have permission

---

### Phase 4 — Frontend Web Pages (Not Started)

We will build:
- **Login page** — username + password form
- **Register page** — new user sign-up
- **Dashboard** — shows different content depending on role
- **SuperAdmin view** — shows all users and their roles

---

### Phase 5 — Version Check Feature (Not Started)

A special feature for the SuperAdmin dashboard:
- Fetch current Java version using `System.getProperty("java.version")`
- Fetch MariaDB version using `SELECT VERSION()`
- Display both on screen
- Show a warning if the version is below a minimum required version

---

### Phase 6 — Testing & Final Polish (Not Started)

Final steps before submission:
- Test all 3 role types (SuperAdmin, Admin, Viewer)
- Test wrong password → error message shown
- Run the full project locally end-to-end
- Prepare presentation slides

---