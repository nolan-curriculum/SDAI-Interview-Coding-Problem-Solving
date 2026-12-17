# Session 5 — Short Interview Questions (10 Questions) — Module 5 Revision

**TA instruction:** Ask the question first, let students attempt it, and only then discuss the answer.

Use **https://markdownlivepreview.dev/** to show student question in markdown format.

---

### 1. AI as a Pair Programmer — What's Your Role?

A teammate says:

> "I just accept whatever Copilot suggests. It's faster and it's usually right."

What is the risk, and how would you describe a healthier way of working with an AI pair programmer?

**Expected discussion:**

* AI suggestions can be wrong, insecure, outdated, or "plausible but incorrect" — causing silent bugs.
* Treat the AI like a fast junior pair: it drafts, **you** decide.
* Read, understand, run and test before accepting; keep ownership of the final code.

**Follow-up:**

> "Who is responsible if AI-generated code causes a production bug?"

**Expected:** The developer who accepted and merged it.

---

### 2. Spot the Silent Bug in a Copilot Suggestion

You write the comment `# return the average of a list of numbers` and Copilot suggests:

```python
def average(numbers):
    return sum(numbers) / len(numbers)
```

It looks fine and works for `[2, 4, 6]`. What would you check before accepting it?

**Expected:**

* Empty list → `ZeroDivisionError`
* Non-numeric items / `None`
* Whether the spec wants rounding, or `0`/error for empty input

```python
def average(numbers):
    if not numbers:
        raise ValueError("numbers must not be empty")
    return sum(numbers) / len(numbers)
```

**Follow-up:**

> "How would you have gotten a better suggestion — what would you change in your comment or surrounding code?"

**Expected:** Describe edge cases/behaviour, add type hints or a docstring, include examples.

---

### 3. Context Engineering — What Should You Include?

You are asking an AI tool to add a "forgot password" endpoint to an existing FastAPI project with 60 files. Which of these would you give as context, and which would you leave out?

* The existing `auth.py` and `models.py`
* The entire repository, including `node_modules`, `.env` and log files
* A short description of the feature with constraints (rate limit, token expiry)
* The project's coding conventions / existing tests for auth
* A 5,000-line unrelated `reports.py`

**Expected:**

* **Include:** `auth.py`, `models.py`, feature description with constraints, conventions, relevant tests.
* **Leave out:** `node_modules`, `.env` (secrets!), logs, unrelated large files.

**Follow-up:**

> "Why can *too much* context make results worse?"

**Expected:** Noise dilutes the relevant information, wastes the token budget and can mislead the model.

---

### 4. Hallucinated Code

An AI assistant gives you:

```python
from fastapi.auth import SecureRoute

@app.get("/admin", route_class=SecureRoute)
def admin():
    ...
```

You can't find `fastapi.auth.SecureRoute` in the documentation, and the import fails.

**a)** What happened?

**b)** What should you do?

**Expected:**

* **a)** A **hallucination** — the model produced a plausible-looking API that doesn't exist.
* **b)** Check the official docs; run the code; give the AI the real context (the framework version, the relevant docs/existing code) and ask for a solution using documented features (e.g. `Depends` with an auth dependency).

**Follow-up:**

> "How do you reduce hallucinations while working with AI coding tools?"

**Expected:** Ground the model in your codebase/docs, specify versions and constraints, ask it to say when it is unsure, and always verify by running.

---

### 5. Unsafe Suggestions — Reject or Accept?

Copilot suggests the following. For each, accept or reject, and why?

```python
# A
query = f"SELECT * FROM users WHERE email = '{email}'"
cursor.execute(query)

# B
API_KEY = "sk-live-abc123..."   # inline suggestion based on a file you have open

# C
db.query(User).filter(User.email == email).first()
```

**Expected:**

* **A — Reject:** SQL injection; use parameterised queries / ORM.
* **B — Reject:** hard-coded secret; use environment variables and never commit keys (also check that you didn't paste secrets into AI context).
* **C — Accept:** safe ORM query (after checking it fits the requirement).

**Follow-up:**

> "What other automated checks can catch bad suggestions that you might miss while reading?"

**Expected:** Tests, linters, type checkers, secret scanners, code review/CI.

---

### 6. Turning a Vague Idea Into a Spec

A product manager says: *"Add a feature so users can save their favourite articles."*

How would you use AI to turn this into something implementable? What would a good result contain?

**Expected:**

* Draft a short **PRD / feature brief** with AI, then refine it with your own judgment.
* **User stories** and **acceptance criteria** ("Given a logged-in user, when they click ♥, the article appears in Favourites after refresh").
* **API contract** (`POST /favourites`, `DELETE /favourites/{id}`, `GET /favourites`) and error cases (duplicate, not found, unauthenticated).
* Edge cases and open questions to confirm with the PM.

**Follow-up:**

> "What must a human check in an AI-generated spec?"

**Expected:** Missing requirements, wrong assumptions, unrealistic scope, conflicts with the existing system.

---

### 7. Using an AI Agent — Plan First

You give an AI coding agent the instruction *"Add pagination to all list endpoints"* and it immediately edits 25 files.

What went wrong with the workflow, and how would you do it differently?

**Expected:**

* Too large, unreviewable change with no plan, and you lost control.
* Better: ask the agent to **propose a plan first**; answer its **clarifying questions**; approve it; then do **small diffs** (one endpoint/one module at a time); run the tests after each step; review via a PR-style checklist.

**Follow-up:**

> "Why are small diffs easier to trust than one huge change?"

**Expected:** Easier to review, test, and roll back; bugs are easier to locate.

---

### 8. Reviewing an AI-Generated Diff — Checklist

You are given a pull request where AI added a new `DELETE /orders/{id}` endpoint. List what you would check.

**Expected (any 5–6):**

* Does it meet the requirement/spec — nothing missing, nothing extra?
* Is authentication/authorization applied (can any user delete any order)?
* Correct status codes (`204`, `404`, `403`)?
* Input validation and error handling?
* Does it follow project conventions and reuse existing helpers?
* Are there tests, and do they actually run and pass?
* Any hard-coded secrets, debug code or unnecessary dependencies?

**Follow-up:**

> "AI wrote the tests too, and all of them pass. Are you done reviewing?"

**Expected:** No — check that the tests assert meaningful behaviour (not just "doesn't crash"), cover edge cases and would fail if the code were wrong.

---

### 9. Prompt Improvement — Debugging With AI

A developer types to the AI: *"My code doesn't work. Fix it."* (pasting 300 lines).

Improve this request.

**Expected:** Include
* The **goal** and expected vs actual behaviour
* The exact **error message / stack trace**
* The **minimal relevant code** (not 300 lines of everything)
* Environment/version details
* What has already been tried
* Constraints: "explain the cause first, then propose the smallest fix; don't refactor unrelated code"

**Follow-up:**

> "Why ask the AI to explain the cause *before* giving the fix?"

**Expected:** It forces reasoning you can verify and prevents blind patching that hides the real problem.

---

### 10. Real Interview Scenario — Your Personal AI-First Workflow

The interviewer asks:

> **"Describe how you would use AI tools when building a new feature end to end, and where you refuse to rely on AI."**

**A strong answer covers:**

```text
Design      → draft PRD/user stories/API contract with AI → refine with human judgment
Context     → give the AI only the relevant files, constraints and conventions
Plan        → agent proposes a plan + clarifying questions → I approve
Implement   → small diffs, Copilot for scaffolding/boilerplate, I read every change
Test        → AI suggests tests → I run them, fix weak ones, add edge cases
Review      → AI-assisted PR review for risks + my own checklist
Ship        → CI passes, no secrets, docs updated, I own the final decision
```

Then ask:

> "Which decisions would you never delegate fully to an AI tool?"

**Expected discussion:** Security-sensitive logic (auth, permissions, payments), data deletion/migrations, architecture trade-offs, handling secrets, and the final merge/release decision — a human must understand and own these.
