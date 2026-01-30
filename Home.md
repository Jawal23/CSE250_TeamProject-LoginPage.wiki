# Welcome to the DBMS_TeamProject 
# Login System Project Documentation
# Team Members:
## * Yug Bangoriya | AU2420014
## * Jawal Agrawal | AU2420150
## * Kamya Shah    | AU24....

### 1. Project Overview

**Project Name**: Secure Login Authentication System

**Purpose**: To create a full-stack login system demonstrating database management concepts including CRUD operations, user authentication, password security, and session management.

**Technologies Used**:
- Frontend: HTML5, CSS3, JavaScript
- Backend: Node.js, Express.js
- Database: MySQL/PostgreSQL
- Security: bcrypt, express-session/JWT

---

### 2. Database Schema

#### Users Table Structure

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

#### Sessions Table (if using session-based auth)

```sql
CREATE TABLE sessions (
    session_id VARCHAR(255) PRIMARY KEY,
    user_id INT,
    expires_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

---

### 3. System Architecture

#### Component Diagram

```
[Browser/Client]
       ↓
[HTML/CSS/JS Frontend]
       ↓
[HTTP/HTTPS Request]
       ↓
[Express.js Server]
       ↓
[Authentication Middleware]
       ↓
[Database Layer (MySQL)]
```

---

### 4. Features Implementation

#### 4.1 User Registration
- **Input Fields**: Username, Email, Password, Confirm Password
- **Validation**: 
  - Username: 3-50 characters, alphanumeric
  - Email: Valid email format
  - Password: Minimum 8 characters, includes uppercase, lowercase, number, special character
- **Process**:
  1. Validate input on client-side
  2. Send POST request to `/api/register`
  3. Server validates and checks for duplicate username/email
  4. Hash password using bcrypt (salt rounds: 10)
  5. Insert into database
  6. Return success/error response

#### 4.2 User Login
- **Input Fields**: Username/Email, Password
- **Process**:
  1. Validate input
  2. Send POST request to `/api/login`
  3. Query database for user
  4. Compare password hash using bcrypt
  5. Create session or generate JWT token
  6. Update last_login timestamp
  7. Redirect to dashboard

#### 4.3 Session Management
- **Session-based**: Use express-session with secure cookies
- **Token-based**: Use JWT with httpOnly cookies
- **Logout**: Clear session/invalidate token

---

### 5. Security Measures

#### 5.1 Password Security
- Never store plain text passwords
- Use bcrypt with salt rounds ≥ 10
- Implement password strength requirements

#### 5.2 Input Validation
- Client-side validation for user experience
- Server-side validation for security (mandatory)
- Sanitize inputs to prevent SQL injection
- Use prepared statements/parameterized queries

#### 5.3 Protection Mechanisms
- **HTTPS**: Encrypt data in transit
- **CSRF Protection**: Use csrf tokens
- **Rate Limiting**: Prevent brute force attacks
- **Session Security**: 
  - httpOnly cookies
  - Secure flag in production
  - Session timeout (30 minutes idle)

---

### 6. API Endpoints

#### POST /api/register
**Request Body**:
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response**:
```json
{
  "success": true,
  "message": "User registered successfully",
  "userId": 1
}
```

#### POST /api/login
**Request Body**:
```json
{
  "username": "johndoe",
  "password": "SecurePass123!"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Login successful",
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com"
  }
}
```

#### POST /api/logout
**Response**:
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

#### GET /api/user/profile (Protected Route)
**Headers**: Authorization token or session cookie

**Response**:
```json
{
  "success": true,
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

---

### 7. File Structure & Code Organization

```
project-root/
│
├── frontend/
│   ├── index.html              # Login page
│   ├── register.html           # Registration page
│   ├── dashboard.html          # User dashboard
│   ├── css/
│   │   └── style.css           # Styling
│   └── js/
│       ├── login.js            # Login logic
│       ├── register.js         # Registration logic
│       └── utils.js            # Helper functions
│
├── backend/
│   ├── server.js               # Express server setup
│   ├── routes/
│   │   └── auth.js             # Authentication routes
│   ├── controllers/
│   │   └── authController.js   # Business logic
│   ├── models/
│   │   └── userModel.js        # Database queries
│   ├── middleware/
│   │   ├── authMiddleware.js   # Protect routes
│   │   └── validation.js       # Input validation
│   └── config/
│       ├── db.js               # Database connection
│       └── config.js           # App configuration
│
├── .env                        # Environment variables
├── package.json                # Dependencies
└── README.md                   # Project documentation
```

---

### 8. Database Operations (CRUD)

#### Create (Registration)
```javascript
const insertUser = async (username, email, passwordHash) => {
  const query = 'INSERT INTO users (username, email, password_hash) VALUES (?, ?, ?)';
  const result = await db.execute(query, [username, email, passwordHash]);
  return result;
};
```

#### Read (Login/Profile)
```javascript
const getUserByUsername = async (username) => {
  const query = 'SELECT * FROM users WHERE username = ?';
  const [rows] = await db.execute(query, [username]);
  return rows[0];
};
```

#### Update (Profile Update)
```javascript
const updateLastLogin = async (userId) => {
  const query = 'UPDATE users SET last_login = NOW() WHERE user_id = ?';
  await db.execute(query, [userId]);
};
```

#### Delete (Account Deletion)
```javascript
const deleteUser = async (userId) => {
  const query = 'DELETE FROM users WHERE user_id = ?';
  await db.execute(query, [userId]);
};
```

---

### 9. Testing Checklist

- [ ] User can register with valid credentials
- [ ] Duplicate username/email is rejected
- [ ] Weak passwords are rejected
- [ ] User can login with correct credentials
- [ ] Login fails with incorrect credentials
- [ ] Session persists across page refreshes
- [ ] User can logout successfully
- [ ] Protected routes are inaccessible without authentication
- [ ] SQL injection attempts are blocked
- [ ] XSS attempts are sanitized
- [ ] Password is hashed in database

---

### 10. Deployment Considerations

#### Environment Variables (.env)
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=login_system
SESSION_SECRET=your-secret-key-here
PORT=3000
NODE_ENV=production
```

#### Production Checklist
- [ ] Use HTTPS
- [ ] Set secure cookie flags
- [ ] Enable CORS properly
- [ ] Implement rate limiting
- [ ] Use environment variables for secrets
- [ ] Regular database backups
- [ ] Monitor error logs
- [ ] Implement password reset functionality

---

### 11. Future Enhancements

1. **Two-Factor Authentication (2FA)**
2. **Password Reset via Email**
3. **OAuth Integration** (Google, Facebook login)
4. **User Roles and Permissions**
5. **Account Verification** via email
6. **Activity Logging**
7. **Password History** (prevent reuse)
8. **Account Lockout** after failed attempts

---

### 12. Learning Outcomes

By completing this project, you will understand:
- Database design and normalization
- CRUD operations in a real application
- Secure password storage techniques
- Session management and authentication
- API design and RESTful principles
- Client-server communication
- SQL injection prevention
- Input validation and sanitization
- Practical application of database concepts

---

### 13. Resources

- **bcrypt Documentation**: https://www.npmjs.com/package/bcrypt
- **Express.js Guide**: https://expressjs.com/
- **MySQL Documentation**: https://dev.mysql.com/doc/
- **OWASP Security Guide**: https://owasp.org/www-project-top-ten/

