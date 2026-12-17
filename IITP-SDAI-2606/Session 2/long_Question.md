## Session 2 — Interview Coding Problem Solving

Use **https://markdownlivepreview.dev/** to show student question in markdown format


# 1. Long Coding Problem 

### **Build a Mini Library Management API**

### Interview Scenario

You are building the backend API for a small **Library Management System**.

The frontend team needs an API that allows them to:

* View all books
* View a particular book
* Add a new book
* Update book details
* Delete a book
* Filter books based on availability/category

Build this API using **FastAPI**.

---

### Starting Data

Use an in-memory list for now:

```python
books = [
    {
        "id": 1,
        "title": "Clean Code",
        "author": "Robert C. Martin",
        "category": "Programming",
        "available": True
    },
    {
        "id": 2,
        "title": "Atomic Habits",
        "author": "James Clear",
        "category": "Self Help",
        "available": False
    }
]
```

No database is required.

---

### Requirements

#### 1. Create the FastAPI application

Set up a basic FastAPI application and run it locally.

The API should be accessible through Swagger UI.

---

#### 2. GET — Fetch all books

Create:

```text
GET /books
```

It should return all books.

Also support an optional query parameter:

```text
GET /books?category=Programming
```

If `category` is provided, return only books belonging to that category.

---

#### 3. GET — Fetch a single book

Create:

```text
GET /books/{book_id}
```

Return the book with the requested ID.

If the book doesn't exist, return an appropriate error response.

---

#### 4. POST — Add a book

Create:

```text
POST /books
```

Accept a JSON request body:

```json
{
  "title": "The Pragmatic Programmer",
  "author": "Andrew Hunt",
  "category": "Programming",
  "available": true
}
```

The API should:

* Generate a new ID.
* Add the book to the list.
* Return the newly created book.

---

#### 5. PUT — Update a book

Create:

```text
PUT /books/{book_id}
```

Allow the client to update the book's details.

For example:

```json
{
  "title": "Clean Code - Updated",
  "author": "Robert C. Martin",
  "category": "Programming",
  "available": false
}
```

If the book doesn't exist, return an appropriate error.

---

#### 6. DELETE — Delete a book

Create:

```text
DELETE /books/{book_id}
```

Delete the requested book and return a meaningful response.

If the book doesn't exist, handle it appropriately.

---

#### 7. Test the API

Use **Swagger UI or Postman** to test:

* GET all books
* GET one book
* POST
* PUT
* DELETE
* Invalid book ID
* Category filtering

---

### Bonus — Only if time permits

Add:

```text
GET /books?available=true
```

so that the API can filter books based on availability.

For example:

```text
/books?available=true&category=Programming
```

should return only **available Programming books**.

---

### Expected Concepts

The student should naturally demonstrate:

* FastAPI application setup
* GET/POST/PUT/DELETE
* Path parameters
* Query parameters
* JSON request bodies
* Structured JSON responses
* HTTP status/error handling
* Pydantic models
* Request validation
* Swagger UI
* API testing

### Suggested TA Interview Prompts

**Before coding:**

> "Before you start, tell me how you would structure the API and what routes you would create."

**While creating the POST endpoint:**

> "Why should we use a Pydantic model instead of directly accepting a dictionary?"

**While working with `/books/{book_id}`:**

> "What's the difference between this `book_id` and a query parameter?"

**While testing invalid input:**

> "What should happen if someone sends a number instead of a string for the book title?"

**While testing a missing book:**

> "Would you return an empty response, or an HTTP error? Which status code would you choose?"

**While discussing PUT:**

> "If the client sends a PUT request with all book fields, what should happen to the existing book?"



