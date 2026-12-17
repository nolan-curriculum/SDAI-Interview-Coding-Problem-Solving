# 2. Short Interview Questions — 10 Questions (Module 3 Revision)

**TA instruction:** Ask the question first, let students attempt it, and only then discuss the answer.

Use **https://markdownlivepreview.dev/** to show student question in markdown format

---

### 1. Pydantic Constraints — What Does the Client Get?

```python
from pydantic import BaseModel, Field

class Signup(BaseModel):
    username: str = Field(min_length=3)
    age: int = Field(ge=18)

@app.post("/signup")
def signup(data: Signup):
    return data
```

The client sends:

```json
{ "username": "ab", "age": 15 }
```

What happens?

**Expected:** FastAPI returns **422 Unprocessable Entity** with a `detail` list describing **both** failures (`username` too short, `age` less than 18). The route function never runs.

**Follow-up:**

> "Who generated this error response — your code or the framework?"

**Expected:** FastAPI / Pydantic automatically.

---

### 2. Dependency Injection — `get_db`

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/users")
def list_users(db: Session = Depends(get_db)):
    return db.query(User).all()
```

**a)** When does `db.close()` run?

**b)** Why use `Depends` instead of creating `SessionLocal()` inside every route?

**Expected:**

* **a)** After the response has been handled, even if the route raised an exception (because of `finally`).
* **b)** Reuse, no duplicated setup, guaranteed cleanup, and easy to replace in tests.

**Follow-up:**

> "What could happen if sessions are never closed under heavy traffic?"

**Expected:** Connection leaks / exhaustion of the connection pool.

---

### 3. Middleware — Guess the Output Order

```python
@app.middleware("http")
async def log_requests(request, call_next):
    print("1. before")
    response = await call_next(request)
    print("3. after")
    return response

@app.get("/ping")
def ping():
    print("2. handler")
    return {"msg": "pong"}
```

What is printed for `GET /ping`?

**Expected:**

```text
1. before
2. handler
3. after
```

**Follow-up:**

> "Name two things middleware is commonly used for."

**Expected:** Logging, timing, CORS headers, authentication checks, adding custom headers.

---

### 4. SQL — The `COUNT(*)` Trap with LEFT JOIN

**customers**

| id | name  |
| -: | ----- |
|  1 | Aman  |
|  2 | Rahul |
|  3 | Priya |

**orders**

| id | customer_id |
| -: | ----------: |
|  1 |           1 |
|  2 |           1 |
|  3 |           2 |

```sql
SELECT c.name, COUNT(*) AS total_orders
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name;
```

What does this return? Is there a bug?

**Expected:**

```text
Aman  | 2
Rahul | 1
Priya | 1   ← wrong
```

`COUNT(*)` counts the single NULL-extended row for Priya. Fix with `COUNT(o.id)` which ignores NULLs:

```text
Priya | 0
```

**Follow-up:**

> "Why does `COUNT(column)` skip NULL values while `COUNT(*)` does not?"

---

### 5. SQLAlchemy — Why Isn't It Saved?

```python
def create_user(db: Session, name: str):
    user = User(name=name)
    db.add(user)
    return user.id
```

The function returns `None` and the row is missing when you check the database. Why?

**Expected:**

* No `db.commit()` → the transaction is never persisted.
* `user.id` is only populated after the INSERT is flushed/committed, then `db.refresh(user)` reloads the generated values.

```python
db.add(user)
db.commit()
db.refresh(user)
return user.id
```

**Follow-up:**

> "What does `db.rollback()` do and when would you call it?"

**Expected:** Undoes uncommitted changes in the current transaction after an error.

---

### 6. Passwords — Hashing vs Encryption

A teammate says:

> "I encrypt the passwords with AES before saving. That's secure enough, right?"

What would you recommend instead?

**Expected:** Use a **slow, salted, one-way hash** such as **bcrypt**. Encryption is reversible: anyone with the key (or a leak of the key) can recover every password. With hashing you can only verify (`checkpw`), never read the original.

**Follow-up:**

> "What does the salt do?"

**Expected:** Makes identical passwords produce different hashes and defeats pre-computed rainbow tables.

---

### 7. JWT — What Is Inside the Token?

A decoded JWT payload is:

```json
{ "sub": "42", "role": "manager", "exp": 1767225600 }
```

**a)** Is the token encrypted?

**b)** Should you put the user's password or card number in it?

**c)** What happens after `exp` passes?

**Expected:**

* **a)** No. It is **signed**, not encrypted — header and payload are only Base64URL-encoded and anyone can read them.
* **b)** Never. Store only non-sensitive identifiers/claims.
* **c)** Verification fails (expired) → the API should return **401**.

**Follow-up:**

> "If anyone can read the payload, why can't a user just change `role` to `admin`?"

**Expected:** The signature would no longer match, and the server verifies the signature with its secret key.

---

### 8. Authentication vs Authorization — 401 or 403?

For each case, choose the correct status code:

**a)** Request to `/profile` with no token.

**b)** Request to `/profile` with an expired token.

**c)** A logged-in **employee** calls `PATCH /leaves/5/status` (manager-only).

**d)** `GET /leaves/999` where the leave doesn't exist.

**Expected:**

* **a)** `401`
* **b)** `401`
* **c)** `403`
* **d)** `404`

**Follow-up:**

> "In one sentence each: what is authentication, and what is authorization?"

**Expected:** Authentication = *who are you*? Authorization = *what are you allowed to do*?

---

### 9. API Security — Find All the Problems

```python
SECRET_KEY = "mysecret123"   # inside main.py, pushed to GitHub

@app.post("/login")
def login(email: str, password: str, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.email == email).first()
    if not user:
        raise HTTPException(404, "No user with this email")
    if user.password != password:
        raise HTTPException(401, "Wrong password")
    return {"token": create_token(user.id), "user": user.__dict__}
```

List the issues.

**Expected (any 4–5):**

1. Secret key hardcoded and committed → use environment variables / `.env` in `.gitignore`.
2. Passwords stored/compared in **plain text** → hash with bcrypt, use `verify_password`.
3. Different messages for unknown email vs wrong password → **user enumeration**; return one generic 401.
4. Returns `user.__dict__` → may leak the password/hash and internal fields; use a response model.
5. `email` / `password` as query parameters → they end up in URLs and logs; use a JSON request body (Pydantic model).
6. Token has no expiry.

---

### 10. Real Interview Scenario — Design the Signup Flow

The product manager says:

> "When a user signs up, we create their account and send a welcome email. The user should not wait for the email to be sent."

Ask the student:

> **"Walk me through the endpoint from request to response."**

**A good answer:**

```text
POST /register
 ↓
Pydantic validates body (email format, password length)
 ↓
Check if email already exists  → 409 Conflict if yes
 ↓
Hash the password (bcrypt)
 ↓
INSERT user via SQLAlchemy → commit → refresh
 ↓
Schedule send_welcome_email(user.email) with BackgroundTasks
 ↓
Return 201 Created with UserOut (no password)
```

Then ask:

> "What if the email sending fails? Should signup fail too?"

**Expected discussion:** No — it runs after the response in the background; log the failure and retry later (a real system would use a queue). Background tasks are for small, non-critical work; heavy or critical work needs a dedicated job queue.
