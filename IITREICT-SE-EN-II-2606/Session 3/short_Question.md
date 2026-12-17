# 2. Short Interview Questions — 10 Questions (Module 2 + 3 Revision)

**TA instruction:** Ask the question first, let students attempt it, and only then discuss the answer.

Use **https://markdownlivepreview.dev/** to show student question in markdown format

---

### 1. Debugging From the Network Tab — Match Symptom to Cause

A React app calls a FastAPI backend. For each symptom, identify the most likely cause:

| # | What you see                                                                   |
| - | ------------------------------------------------------------------------------ |
| A | Console: "blocked by CORS policy: No 'Access-Control-Allow-Origin' header"      |
| B | Network tab: `POST /tasks` → **422**, body has `"Field required"`               |
| C | Network tab: `GET /tasks/99` → **404** `{"detail": "Task not found"}`           |
| D | Network tab: `GET /tasks` → **500 Internal Server Error**                       |

**Expected:**

* **A** → Backend missing / misconfigured `CORSMiddleware` (browser-enforced).
* **B** → Request body doesn't match the Pydantic model (missing field, or JSON not sent properly, e.g. missing `Content-Type` / `JSON.stringify`).
* **C** → Resource doesn't exist; the server correctly raised `HTTPException(404)`.
* **D** → Unhandled exception on the server — check the FastAPI terminal logs.

**Follow-up:**

> "Which of these four are frontend bugs and which are backend bugs?"

---

### 2. Debug the Fetch POST

```javascript
fetch("http://localhost:8000/tasks", {
  method: "POST",
  body: { title: "Buy milk" }
})
  .then(res => res.json())
  .then(data => console.log(data));
```

FastAPI responds with **422**. What is wrong?

**Expected:**

1. Body must be a JSON **string** → `JSON.stringify({ title: "Buy milk" })` (otherwise it is sent as `"[object Object]"`).
2. Missing header `"Content-Type": "application/json"`.

```javascript
fetch("http://localhost:8000/tasks", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Buy milk" })
});
```

**Follow-up:**

> "Why does the server care about the `Content-Type` header?"

**Expected:** It tells the server how to parse the body.

---

### 3. Showing Backend Validation Errors in the UI

FastAPI returns this for an invalid request:

```json
{
  "detail": [
    {
      "loc": ["body", "title"],
      "msg": "String should have at least 3 characters",
      "type": "string_too_short"
    }
  ]
}
```

How would the frontend show a readable message?

**Expected:**

```javascript
const res = await fetch(url, options);
if (!res.ok) {
  const err = await res.json();
  const message = Array.isArray(err.detail)
    ? err.detail[0].msg          // validation errors (422)
    : err.detail;                // HTTPException(detail="...")
  setError(message);
  return;
}
```

**Follow-up:**

> "Why can `detail` be either a list or a string?"

**Expected:** 422 validation errors give a list; `HTTPException` gives whatever `detail` you pass.

---

### 4. Async — Sequential vs Parallel

A dashboard needs data from two independent endpoints:

```javascript
async function loadDashboard() {
  const user = await fetch("/api/user").then(r => r.json());     // takes 1s
  const orders = await fetch("/api/orders").then(r => r.json()); // takes 1s
  return { user, orders };
}
```

**a)** How long does it take?

**b)** How would you make it faster?

**Expected:**

* **a)** About **2 seconds** — the second request starts only after the first finishes.
* **b)** Run them in parallel (~1 second):

```javascript
const [user, orders] = await Promise.all([
  fetch("/api/user").then(r => r.json()),
  fetch("/api/orders").then(r => r.json()),
]);
```

**Follow-up:**

> "What happens to `Promise.all` if one of the requests fails?"

**Expected:** It rejects immediately with that error (use `Promise.allSettled` if you need all results).

---

### 5. Choose the Right Status Code

Match the situation to the best status code:

| Situation                                              | Options                  |
| ------------------------------------------------------ | ------------------------ |
| Task created successfully                              | 200 / 201 / 204          |
| Task deleted, nothing to send back                     | 200 / 204 / 404          |
| Signing up with an email that already exists           | 400 / 409 / 500          |
| Calling a protected route without a token              | 401 / 403 / 404          |
| Logged-in user tries to access another user's resource | 401 / 403 / 422          |

**Expected:** `201`, `204`, `409`, `401`, `403`.

**Follow-up:**

> "How does the frontend decide what to show based on these codes? Where would you centralise that logic?"

**Expected:** A shared API helper / wrapper that checks `res.ok` and status codes (e.g., redirect to login on 401).

---

### 6. JWT Across the Stack — CORS Preflight

The React app logs in and receives a JWT. For later calls it does:

```javascript
fetch("http://localhost:8000/tasks", {
  headers: { Authorization: `Bearer ${token}` }
});
```

In the Network tab you see an extra `OPTIONS /tasks` request before the `GET`.

**a)** What is this extra request?

**b)** Why did it appear?

**c)** What must the backend allow so the real request succeeds?

**Expected:**

* **a)** A CORS **preflight** request.
* **b)** The browser sends it for "non-simple" cross-origin requests — here, because of the custom `Authorization` header (also JSON content types, methods like `PUT`/`DELETE`).
* **c)** `CORSMiddleware` must allow the origin, the method, and the `Authorization` header (`allow_headers`).

**Follow-up:**

> "Where would you store the JWT in the browser, and what are the trade-offs?"

**Expected:** `localStorage` is simple but readable by injected JavaScript (XSS); an `HttpOnly` cookie isn't readable by JS but needs CSRF consideration.

---

### 7. FastAPI + SQLAlchemy — Returning ORM Objects

```python
class UserOut(BaseModel):
    id: int
    name: str

@app.get("/users/{user_id}", response_model=UserOut)
def get_user(user_id: int, db: Session = Depends(get_db)):
    return db.query(User).filter(User.id == user_id).first()
```

Two things can go wrong. What are they?

**Expected:**

1. The Pydantic model must be allowed to read **ORM objects** (attributes, not dicts): in Pydantic v2, `model_config = ConfigDict(from_attributes=True)` (v1: `orm_mode = True`).
2. If the user doesn't exist, `.first()` returns `None`, which fails response validation / returns a wrong result → check and `raise HTTPException(404, ...)`.

**Follow-up:**

> "Why use `response_model` instead of returning the ORM object directly?"

**Expected:** Controls exactly which fields leave the API (e.g., hides `hashed_password`) and documents the contract.

---

### 8. XSS — Rendering User Data Safely

Users can create tasks with any title. Someone saves this title:

```text
<img src=x onerror="alert('hacked')">
```

**a)** What happens in this vanilla-JS code?

```javascript
li.innerHTML = task.title;
```

**b)** How do you fix it?

**c)** Does React have the same problem in `<li>{task.title}</li>`?

**Expected:**

* **a)** The HTML is parsed, the image fails to load and the script in `onerror` runs → **XSS**.
* **b)** Use `li.textContent = task.title`.
* **c)** No — React **escapes** values in JSX by default. The risk returns with `dangerouslySetInnerHTML`.

**Follow-up:**

> "Is validating the title on the backend enough to prevent this? Where should escaping happen?"

**Expected:** Escape/encode at **output**; validation helps but isn't a substitute.

---

### 9. Pagination — Both Sides

The task list now has 10,000 rows. The UI will show 10 at a time with a **Load More** button.

**a)** Design the backend endpoint.

**b)** Show how React appends the next page to the existing list.

**Expected:**

* **a)**

```python
@app.get("/tasks")
def list_tasks(skip: int = 0, limit: int = Query(10, le=100), db: Session = Depends(get_db)):
    return db.query(Task).offset(skip).limit(limit).all()
```

* **b)**

```javascript
const loadMore = async () => {
  const res = await fetch(`/tasks?skip=${tasks.length}&limit=10`);
  const next = await res.json();
  setTasks(prev => [...prev, ...next]);
};
```

**Follow-up:**

> "Why put a maximum on `limit`? And what is the downside of `offset` pagination for very large tables?"

**Expected:** Stops clients from requesting everything at once. Large offsets are slow and can skip/duplicate rows when data changes (cursor-based pagination is the alternative).

---

### 10. Real Interview Scenario — Trace the Request

The interviewer says:

> **"The user clicks the 'Add Task' button in your React app. Trace everything that happens until the new task appears on screen."**

**A strong answer covers:**

```text
Click event → handler runs (validate input, trim)
 ↓
fetch POST /tasks  (headers + JSON body)
 ↓
Browser: CORS check / preflight if needed
 ↓
FastAPI: middleware → routing → Pydantic validation (422 if invalid)
 ↓
Route function with Depends(get_db) session
 ↓
SQLAlchemy: add → commit → refresh  (INSERT in SQLite)
 ↓
Return TaskOut JSON with status 201
 ↓
Browser: response.ok → response.json()
 ↓
React: setTasks(prev => [...prev, newTask]) → re-render → new <li> in the DOM
```

Then ask:

> "At which of these steps can things fail, and how does the user find out?"

**Expected discussion:** Network failure (fetch rejects → catch), CORS block, 422 validation, 500 server error, DB constraint error → show error state in UI instead of leaving the screen blank.
