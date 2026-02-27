## Project Phases

### Phase 1 — Project Planning & Database Design (Complete)
We did project planning for:
- Finalized project idea, tech stack (MariaDB + Java + HTML/CSS), and designed the ER Diagram covering all 5 tables on paper.
- Successfully set up MariaDB locally on Windows, connected it via IntelliJ, and executed CREATE TABLE SQL for all 5 tables (users, roles, permissions, role_permissions, user_roles).
- Inserted default roles (SuperAdmin, Admin, Viewer) and 7 permissions locally — SuperAdmin linked to all 7, Admin to 4, and Viewer to 2 via the role_permissions table. (Yet to be pushed to GitHub)
- All Phase 1 steps are complete on the local machine — only the role/permission SQL files are pending upload to the repository.

---

### Phase 2 — Backend: Java Server & MariaDB Connection (Not Started)

We will write Java code to:
- Connect to the MariaDB database
- Handle user registration (save to `users` table)
- Handle user login (check username + hashed password)

---

### Phase 3 — RBAC Logic in Java (Not Started)

We will write Java code to:
- After login, fetch the user's role from `user_roles`
- Fetch the permissions for that role from `role_permissions`
- Block access to pages if the user doesn't have permission

---

### Phase 4 — Frontend Web Pages (Not Started)

---

### Phase 5 — Version Check Feature (Not Started)

---

### Phase 6 — Testing & Final Polish (Not Started)

---