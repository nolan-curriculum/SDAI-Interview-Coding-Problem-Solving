## Session 2 — Interview Coding Problem Solving (Batch IITREICT-SE-EN-II-2606)

**Revision of:** Module 3 (merged) — FastAPI setup, REST APIs, Pydantic validation, Dependency Injection & Middleware, SQL I & II, SQLAlchemy ORM, JWT authentication, Authorization / RBAC & API security

**Session duration:** 1.5 hours → Long problem ≈ 50 minutes, Short questions ≈ 40 minutes

Use **https://markdownlivepreview.dev/** to show student question in markdown format

---

# 1. Long Coding Problem

### **Build a Secure Leave Management API**

### Interview Scenario

You are building the backend of an **Employee Leave Management** tool.

* **Employees** can log in, apply for leave, and see **only their own** leave requests.
* **Managers** can see **all** leave requests and **approve or reject** them.

Build this with **FastAPI + SQLAlchemy (SQLite) + JWT**.

---

### Database Structure

```text
users                               leave_requests
-----                               --------------
id (PK)                             id (PK)
name                                user_id (FK -> users.id)
email (unique)                      start_date
hashed_password                     end_date
role  ("employee" | "manager")      reason
                                    status ("pending" | "approved" | "rejected")
```

Relationship:

```text
User 1 ────────< LeaveRequest
```

One user can have many leave requests.

---

### Starter Code (provided to save time)

```python
# security_utils.py  (given)
from datetime import datetime, timedelta, timezone
import bcrypt, jwt  # pip install bcrypt pyjwt

SECRET_KEY = "change-me-and-load-from-env"
ALGORITHM = "HS256"

def hash_password(password: str) -> str:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()

def verify_password(password: str, hashed: str) -> bool:
    return bcrypt.checkpw(password.encode(), hashed.encode())

def create_access_token(user_id: int, role: str, minutes: int = 30) -> str:
    payload = {
        "sub": str(user_id),
        "role": role,
        "exp": datetime.now(timezone.utc) + timedelta(minutes=minutes),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def decode_token(token: str) -> dict:
    return jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
```

The student is expected to write everything else.

---

### Requirements

#### 1. SQLAlchemy models

Create `User` and `LeaveRequest` models with the correct primary keys, the foreign key, a `relationship()`, and a **unique** constraint on `email`.

---

#### 2. Pydantic schemas

Create separate schemas for:

* `UserCreate` — `name`, `email`, `password` (password minimum **8** characters)
* `UserOut` — must **not** contain the password or hash
* `LeaveCreate` — `start_date`, `end_date`, `reason` (reason between **5 and 200** characters)
* `LeaveOut`

`end_date` must not be earlier than `start_date`. Reject the request with a validation error if it is.

---

#### 3. Database session as a dependency

Create a `get_db()` dependency that yields a session and **always closes it**. Use it in every route with `Depends`.

---

#### 4. Register and login

```text
POST /register      → creates an employee, returns UserOut (201)
POST /login         → returns { "access_token": "...", "token_type": "bearer" }
```

Rules:

* Store only the **hashed** password.
* Duplicate email → return an appropriate error (**409**).
* Wrong email or password → **401** with the **same** generic message for both cases.

---

#### 5. Authentication dependency

Create `get_current_user` that:

* Reads the `Authorization: Bearer <token>` header
* Decodes the JWT
* Handles an **expired** or **invalid** token → **401**
* Loads and returns the user from the database

---

#### 6. Employee endpoints

```text
POST /leaves        → create a leave request for the logged-in user (status = "pending")
GET  /leaves/me     → list only the logged-in user's requests
```

---

#### 7. Manager-only endpoints (RBAC)

Create a reusable dependency such as `require_manager` and use it on:

```text
GET   /leaves                         → all leave requests (optional ?status=pending)
PATCH /leaves/{leave_id}/status       → body: { "status": "approved" | "rejected" }
```

A logged-in **employee** calling these must receive **403**.
An unknown `leave_id` must return **404**.

---

#### 8. Write one SQL query

Write a SQL query (raw SQL or SQLAlchemy) that returns **each employee's name and the number of approved leave requests**, including employees with **zero** approved leaves:

```text
Name   | Approved Leaves
-------|----------------
Aman   | 3
Priya  | 0
Rahul  | 1
```

---

#### 9. Test using Swagger UI or Postman

Demonstrate at least:

* Register → Login → use the token (Swagger "Authorize" button)
* Employee creates a leave
* Employee tries a manager endpoint → 403
* Manager approves the leave
* Request without a token → 401

---

### Bonus — Only if time permits

1. Add a **middleware** that logs `METHOD PATH STATUS DURATION_MS` for every request.
2. Load `SECRET_KEY` from an **environment variable** instead of the hardcoded value.
3. Add **pagination** to `GET /leaves` using `skip` and `limit`.
4. Add a `BackgroundTasks` call that "sends a notification" (just a `print`) when a leave is approved.

---

### Expected Concepts

The student should naturally demonstrate:

* FastAPI routes, path / query parameters, status codes, `HTTPException`
* Pydantic models, field constraints, validators, response models
* Dependency injection (`Depends`), `yield` dependencies
* Middleware (bonus)
* SQL `JOIN`, `LEFT JOIN`, `COUNT`, `GROUP BY`, filtering
* SQLAlchemy models, relationships, session `add / commit / refresh / query`
* Password hashing with bcrypt
* JWT creation, verification, expiry
* Authentication vs authorization, RBAC, 401 vs 403
* Secure handling of secrets, not leaking sensitive data in responses

### Suggested TA Interview Prompts

**Before coding:**

> "Which routes need authentication, and which routes also need a specific role?"

**While creating schemas:**

> "Why do we have `UserCreate` and `UserOut` as different models instead of one?"

**While writing `/login`:**

> "Why should the API return the same message for 'user not found' and 'wrong password'?"

**While using bcrypt:**

> "Why is hashing better than storing passwords in plain text? Why can't we just encrypt them?"

**While writing `get_current_user`:**

> "What is inside the JWT? Is it encrypted? Who can read it?"

**While discussing 401 vs 403:**

> "A logged-in employee calls the approve endpoint. Is that 401 or 403? Why?"

**While writing `/leaves/me`:**

> "What would happen if you used `GET /leaves/{user_id}` and trusted the id from the URL instead of the token?"

**While writing the SQL:**

> "Why did you choose LEFT JOIN? What would INNER JOIN do to Priya?"

**If they finish early:**

> "Where would you store the JWT in a React frontend, and what are the trade-offs?"
