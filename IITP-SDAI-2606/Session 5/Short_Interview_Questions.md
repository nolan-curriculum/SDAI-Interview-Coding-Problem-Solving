# Session 5 — Short Interview Questions (10 Questions)

Use **https://markdownlivepreview.dev/** to show student question in markdown format.

### 1. Prompt Structure — Improve the Prompt

A developer writes:

> "Explain databases."

You need an answer for a beginner preparing for an interview. What details would you add to make this prompt more effective?

**Expected discussion:**

- Role/persona
- Clear task and context
- Target audience or difficulty
- Scope and constraints
- Expected response format

**Follow-up:**

> "Why is a clear output format useful when the response will be displayed in an application?"

---

### 2. Real Interview Scenario — Choosing a Prompting Technique

You need an LLM to classify support messages into `Technical`, `Billing`, or `Account`.

**Approach A:**

> "Classify this message into a category."

**Approach B:**

Provide the same instruction along with examples of messages and their correct categories.

Which approach would you choose if consistent classification is important, and what is the technique called?

**Expected:** Approach B uses few-shot prompting because examples guide the model's response. Approach A is zero-shot prompting.

**Follow-up:**

> "Can few-shot examples guarantee that every response will be correct?"

**Expected:** No. They can guide consistency, but the output still needs validation.

---

### 3. Role Prompting — Same Task, Different Role

Consider these instructions:

```text
Prompt A:
Explain recursion.

Prompt B:
You are a beginner-friendly programming tutor.
Explain recursion using a simple example.
```

How might the responses differ, and what is role prompting?

**Expected:** Role prompting gives the model a persona or perspective that helps shape tone, depth, and style.

**Follow-up:**

> "Does assigning a role guarantee factual correctness?"

**Expected:** No. The response still needs to be checked.

---

### 4. Structured Output — API Response

Your backend expects this response:

```json
{
  "title": "JavaScript Basics",
  "difficulty": "Beginner",
  "topics": ["Variables", "Functions"]
}
```

But the LLM returns a paragraph instead.

What would you change in the prompt, and what should the backend do before using the result?

**Expected:**

- Explicitly request the required JSON structure/schema.
- Parse and validate the response on the backend.
- Handle invalid or missing fields safely.

**Follow-up:**

> "Why should the backend validate the response even after we clearly instructed the model?"

**Expected:** The model may still return malformed or incomplete output.

---

### 5. LLM API — Message Roles

An API request contains:

```javascript
[
  {
    role: "system",
    content: "You are a beginner-friendly Python tutor."
  },
  {
    role: "user",
    content: "Explain lists."
  }
]
```

What is the purpose of each role?

**Expected:**

- `system` provides instructions about the model's behavior.
- `user` contains the user's request.

**Follow-up:**

> "What is the benefit of keeping the assistant's behavior instructions separate from the user's question?"

**Expected:** It keeps the instructions organized and makes the intended behavior clearer.

---

### 6. API Key Security — Find the Problem

A developer writes this in frontend JavaScript:

```javascript
const API_KEY = "my-secret-api-key";

fetch("https://api.example.com/chat", {
  headers: {
    Authorization: `Bearer ${API_KEY}`
  }
});
```

What is the security issue, and how should the application be designed instead?

**Expected:**

- A frontend secret can be inspected or extracted by users.
- Store the key in a secure backend environment variable.
- Let the frontend call the application's backend, which calls the provider.

**Follow-up:**

> "Is putting the key in a frontend `.env` file enough to make it secret?"

**Expected:** No. Frontend environment variables can be included in the built client bundle.

---

### 7. Rate Limits — Handle HTTP 429

Your application works for one user. When many users submit requests, the provider starts returning HTTP `429`.

What does this status usually mean, and how could you handle it?

**Expected:**

- `429` means Too Many Requests or a rate limit has been reached.
- Apply request limits per user.
- Avoid repeated clicks and unnecessary requests.
- Retry with appropriate backoff when suitable.
- Monitor provider usage and limits.

**Follow-up:**

> "Why is immediately retrying every failed request a bad idea?"

**Expected:** It can increase traffic and make the rate-limit problem worse.

---

### 8. Streaming — Improve User Experience

An AI API takes 8 seconds to generate a response.

- Option A: Show the complete response after 8 seconds.
- Option B: Show parts of the response as they arrive.

Which approach is streaming, and what is its benefit?

**Expected:** Option B is streaming. It lets users start reading before the complete response is generated.

**Follow-up:**

> "What should the frontend handle when displaying a streamed response?"

**Expected discussion:**

- Receiving incremental chunks
- Updating the UI progressively
- Detecting completion
- Handling interruptions or errors

---

### 9. Embeddings and Vision APIs — Choose the Right Feature

For each requirement, identify the more suitable capability:

1. Find notes that are semantically similar to a student's question.
2. Understand the contents of an uploaded image of a flowchart.

**Expected:**

1. Embeddings can represent text as vectors and support semantic similarity search.
2. A vision API can process and understand image content.

**Follow-up:**

> "Are embeddings the same as storing the original text?"

**Expected:** No. Embeddings are numerical vector representations of content; the original text may also need to be stored.

---

### 10. Claude Code — Development Workflow

You are using Claude Code while working on an existing backend project. You ask it to add a new API endpoint, but the generated change causes an error.

How would you use Claude Code responsibly to investigate and fix the issue?

**Expected discussion:**

- Understand the existing project structure before making changes.
- Give clear context and specific instructions.
- Ask it to explain the proposed changes.
- Review the generated code rather than accepting it blindly.
- Run the application/tests and inspect errors.
- Iterate with focused prompts until the issue is resolved.

**Follow-up:**

> "Why should a developer review and test AI-generated code instead of assuming it is correct?"

**Expected:** AI-generated code can contain mistakes, miss project requirements, or introduce regressions. The developer remains responsible for verifying it.
