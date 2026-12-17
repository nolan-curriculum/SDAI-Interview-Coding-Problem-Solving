# Session 3 — Interview Coding Problem Solving (Batch IITREICT-SE-EN-II-2606)

**Revision of:** Module 2 + Module 3 combined — JavaScript, DOM, Fetch, React (`useState`, `useEffect`), How the Web Works, CORS, FastAPI, Pydantic, SQLAlchemy

**Session duration:** 1.5 hours → Long problem ≈ 50 minutes, Short questions ≈ 40 minutes

Use **https://markdownlivepreview.dev/** to show student question in markdown format

---

## 1. Long Coding Problem

### **Build a Full-Stack Task Board (React + FastAPI)**

### Interview Scenario

You are building a small **Task Board** where a user can add tasks, mark them complete and delete them. The **backend is FastAPI + SQLite (SQLAlchemy)** and the **frontend is React (Vite)**.

The two run on different ports:

```text
Frontend (React / Vite)   → http://localhost:5173
Backend  (FastAPI)        → http://localhost:8000
```

The focus is on getting both sides to **talk to each other correctly**.

---

### Starter Code — Backend (given, partially complete)

```python
# main.py
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel, Field
from sqlalchemy import create_engine, Column, Integer, String, Boolean
from sqlalchemy.orm import declarative_base, sessionmaker, Session

engine = create_engine("sqlite:///tasks.db", connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(bind=engine, autoflush=False)
Base = declarative_base()

class Task(Base):
    __tablename__ = "tasks"
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String, nullable=False)
    done = Column(Boolean, default=False)

Base.metadata.create_all(bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

app = FastAPI()

@app.get("/tasks")
def list_tasks(db: Session = Depends(get_db)):
    return db.query(Task).all()
```

The student receives only this. Everything else must be built.

---

### Requirements — Backend

#### 1. Pydantic schemas

* `TaskCreate` — `title` (required, 3–100 characters)
* `TaskOut` — `id`, `title`, `done`  (configure it to be built from SQLAlchemy objects)
* Use `response_model` on the routes.

#### 2. Create and delete endpoints

```text
POST   /tasks          → create task, return it with status 201
PATCH  /tasks/{id}     → toggle done / not done, return the updated task
DELETE /tasks/{id}     → delete task, return 204 (no body)
```

* Unknown id → **404** with a clear message.
* Title shorter than 3 characters → handled by Pydantic (**422**).

#### 3. Enable CORS

Allow **only** the React origin (`http://localhost:5173`) — do not use `"*"`.

Explain why the browser blocks the request without this.

---

### Requirements — Frontend (React)

#### 4. Load tasks

* Use `useState` for `tasks`, `loading`, `error`
* Use `useEffect` with an **empty dependency array** to fetch `GET /tasks` once on mount
* Show `"Loading..."` while fetching and a readable error message if the request fails
* Check `response.ok`

#### 5. Add a task

* A controlled input and an **Add** button
* Do not send a request if the input is empty (trim it)
* Send a `POST` with:
  * method
  * `Content-Type: application/json` header
  * `JSON.stringify(...)` body
* On success, add the **returned task** to state **without mutating** the existing array
* If the backend returns 422, display its error message in the UI

#### 6. Toggle and delete

* Clicking a task title toggles complete (`PATCH`) and visually shows it as done (e.g. strike-through using a CSS class)
* A **Delete** button removes the task (`DELETE`), and the UI updates only after the API succeeds
* Every list item must have a stable `key`

#### 7. Demonstrate the full flow

Show it working end to end: add → refresh the page → the task is still there (persisted in SQLite). Open the browser **Network tab** and point out the request, status code, and response.

---

### Bonus — Only if Time Permits

1. Add a filter: **All / Active / Completed** (query parameter `?done=true` on the backend, or filter in React).
2. Add an **edit title** feature using `PUT`.
3. Explain how you would add **JWT authentication** so each user sees only their own tasks.
4. Explain how you would deploy the two parts and what would change about the CORS configuration.

---

### Expected Concepts

The student should naturally demonstrate:

* Client–server architecture, request/response cycle, HTTP methods & status codes
* JSON, headers (`Content-Type`), `fetch`, `async/await`, `response.ok`
* CORS and why it is needed
* React: components, JSX, `useState`, `useEffect`, controlled inputs, `key`, immutable state updates
* FastAPI: routes, path parameters, request body, `response_model`, `HTTPException`
* Pydantic validation and 422 responses
* SQLAlchemy models, session dependency, CRUD (add / commit / refresh / delete)
* Persistence in a relational database

### Suggested TA Interview Prompts

**Before coding:**

> "Draw the flow: when I click Add, what happens from the browser to the database and back?"

**While enabling CORS:**

> "The Postman request works but the browser blocks it. Why? Who enforces CORS?"

**While writing the `POST` fetch:**

> "What happens on the backend if you forget the `Content-Type` header or forget `JSON.stringify`?"

**While updating state:**

> "Why do we create a new array with `[...tasks, newTask]` instead of using `push`?"

**While writing `useEffect`:**

> "What would happen if you forgot the `[]` and called `setTasks` inside the effect?"

**While handling the DELETE:**

> "Should the task disappear from the UI before or after the API call succeeds? What are the trade-offs?"

**While discussing validation:**

> "The frontend already checks for an empty title. Why do we still validate with Pydantic?"

**If they finish early:**

> "How would you add login so each user sees only their own tasks? Which parts change — React, FastAPI, the database?"
