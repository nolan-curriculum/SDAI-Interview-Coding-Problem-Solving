# Short Interview Questions — 10 Questions

Use **https://markdownlivepreview.dev/** to show student question in markdown format


### 1. Interview Scenario — Backend Developer

A frontend developer tells you:

> "I have a login form. When the user clicks Login, I need to send the email and password to the backend and get a response."

What exactly is the backend responsible for in this flow?

**Expected discussion:**

The backend receives the request, processes/validates the data, performs required business logic, communicates with the database/services if needed, and sends an HTTP response back to the client.

**Follow-up:**

> "Does the frontend directly communicate with the database?"

**Expected:** Normally no. The backend acts as the intermediary.

---

### 2. Guess the Route

You have:

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"id": user_id}
```

What happens when these requests are made?

```text
GET /users/10
GET /users/abc
GET /users
```

**Expected:**

* `/users/10` → works, `user_id = 10`
* `/users/abc` → validation error because `user_id` must be an integer
* `/users` → route doesn't match

**Follow-up:**

> "Which part of FastAPI is responsible for validating `user_id`?"

Expected: FastAPI's parameter validation based on the declared type.

---

### 3. Query Parameter vs Path Parameter

Consider:

```python
@app.get("/products/{product_id}")
def get_product(product_id: int, category: str = None):
    ...
```

For this request:

```text
/products/25?category=electronics
```

Identify:

**a)** Path parameter
**b)** Query parameter

**Expected:**

* Path parameter → `product_id = 25`
* Query parameter → `category = "electronics"`

**Follow-up:**

> "When would you typically use a query parameter instead of adding another path?"

Expected examples: filtering, searching, sorting, pagination, optional criteria.

---

### 4. Debug This FastAPI Endpoint

What's wrong with this code?

```python
@app.post("/users")
def create_user(name: str, age: int):
    return {
        "name": name,
        "age": age
    }
}
```

The frontend is sending:

```json
{
  "name": "Rahul",
  "age": 22
}
```

What would you change if you want FastAPI to treat this as a **JSON request body**?

**Expected:** Use a Pydantic model.

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int

@app.post("/users")
def create_user(user: User):
    return user
```

---

### 5. Pydantic Validation

Consider:

```python
class User(BaseModel):
    name: str
    age: int
```

The client sends:

```json
{
  "name": "Aman",
  "age": "twenty"
}
```

What should happen?

**Expected:** FastAPI/Pydantic should reject the request because `age` cannot be validated as an integer.

**Follow-up:**

> "Why is this validation useful if the frontend already validates the form?"

Expected: Backend validation is still necessary because clients cannot be trusted; APIs can be called directly.

---

### 6. HTTP Method Interview Scenario

You have a user with:

```json
{
  "id": 10,
  "name": "Aman",
  "email": "aman@example.com"
}
```

Which HTTP method would you use for each?

**a)** Get the user
**b)** Create a new user
**c)** Completely replace the user
**d)** Delete the user

**Expected:**

* GET
* POST
* PUT
* DELETE

**Follow-up:**

> "If I only want to change the user's email, would PUT still be the ideal method?"

Use this to discuss **PUT vs PATCH** at a conceptual level.

---

### 7. What Will Swagger Show?

You create:

```python
@app.get("/books/{book_id}")
def get_book(book_id: int):
    return {"id": book_id}
```

When you open Swagger UI, what information would you expect FastAPI to automatically document?

**Expected discussion:**

* HTTP method
* Endpoint
* `book_id` path parameter
* Parameter type
* Request/response information
* Ability to execute/test the endpoint

**Follow-up:**

> "Where does FastAPI get the information about `book_id` being an integer?"

Expected: Python type annotation.

---

### 8. Debug the Response

Consider:

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {
        "id": user_id,
        "name": "Rahul"
    }
```

The interviewer asks:

> "How would you ensure that this endpoint always returns the expected structure?"

What FastAPI feature would you use?

**Expected:** A response model using Pydantic.

Example:

```python
class UserResponse(BaseModel):
    id: int
    name: str

@app.get("/users/{user_id}", response_model=UserResponse)
def get_user(user_id: int):
    ...
```

**Follow-up:**

> "Why is a response model useful?"

Expected: It provides a consistent API contract and validates/controls the response structure.

---

### 9. API Error Scenario

Your endpoint is:

```python
@app.get("/books/{book_id}")
def get_book(book_id: int):
    ...
```

A user requests:

```text
GET /books/999
```

but book `999` doesn't exist.

What should the API return?

**Expected:** An appropriate HTTP error, commonly:

```text
404 Not Found
```

In FastAPI:

```python
from fastapi import HTTPException

raise HTTPException(
    status_code=404,
    detail="Book not found"
)
```

**Follow-up:**

> "Why shouldn't we simply return `{}` with status 200?"

Expected: It incorrectly indicates that the request succeeded and makes the API contract less meaningful for the client.

---

### 10. Real Interview Scenario — Design the API

You're asked to build a **Student Management API**.

The frontend needs to:

* Get all students
* Get one student
* Search students by course
* Add a student
* Update a student's details
* Delete a student

Ask the student:

> "Without writing code, design the endpoints you would create."

A good answer would be:

```text
GET     /students
GET     /students/{student_id}
GET     /students?course=python
POST    /students
PUT     /students/{student_id}
DELETE  /students/{student_id}
```

Then ask:

> "Which of these would use a request body?"

Expected:

* `POST`
* `PUT`

Then:

> "Which would use a path parameter?"

Expected:

* `GET /students/{student_id}`
* `PUT /students/{student_id}`
* `DELETE /students/{student_id}`

This final question gives the TA a good opportunity to evaluate whether students can **design an API from a requirement**, rather than simply remembering CRUD definitions.
