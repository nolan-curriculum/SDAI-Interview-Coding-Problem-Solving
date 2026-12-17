# 2. Short Interview Questions — 10 Questions

Use **https://markdownlivepreview.dev/** to show student question in markdown format


### 1. Guess the Output — Prompt Roles

Suppose an LLM API receives these messages:

```javascript id="8kqv5p"
[
  {
    role: "system",
    content: "You are a strict technical interviewer."
  },
  {
    role: "user",
    content: "Explain closures."
  }
]
```

What role does each message play?

**Expected:**

* `system` → establishes the behavior/context/instructions for the model.
* `user` → contains the user's actual request.

**Follow-up:**

> "Why might role-based prompting produce more consistent responses than putting all instructions into the user message?"

---

### 2. Real Interview Scenario — Zero-Shot vs Few-Shot

You need the model to classify interview questions as:

```text
Conceptual
Coding
Debugging
```

Which approach is more likely to improve consistency?

**Approach A:**

> "Classify the question."

**Approach B:**

> "Classify the question using these categories."

Then provide 2–3 examples.

Which would you choose and why?

**Expected:** Approach B — this is **few-shot prompting** and provides examples of the desired behavior.

**Follow-up:**

> "What would Approach A be called?"

**Expected:** Zero-shot prompting.

---

### 3. Prompt Debugging

Consider this prompt:

> "Give me some questions about Python."

The interviewer asks:

> "What's missing if you want reliable output from an AI system?"

Ask the student to improve the prompt.

**Expected discussion:**

The prompt could specify:

* Role
* Task
* Topic
* Difficulty
* Number of questions
* Question types
* Output format
* Constraints

Example:

> "Act as a Python technical interviewer. Generate 5 medium-difficulty interview questions for a junior developer. Include 3 conceptual and 2 coding questions. Return the result as JSON..."

---

### 4. LLM Fundamentals — Tokenization

An interviewer asks:

> "Before an LLM generates an answer, does it directly process the entire sentence as a human would?"

What happens to the input text at a high level?

**Expected:**

Text is broken into **tokens**, which are converted into representations that the model can process.

**Follow-up:**

> "Are tokens always exactly equal to words?"

**Expected:** No. A token can represent a whole word, part of a word, punctuation, etc., depending on the tokenizer.

---

### 5. Transformer — High-Level Understanding

Why are **Transformers** important for modern LLMs?

Don't ask for mathematical details. Explain at a high level.

**Expected discussion:**

Transformers use mechanisms such as **attention** to process relationships between different parts of the input, allowing the model to effectively use contextual information when generating text.

**Follow-up:**

> "What problem does attention help the model solve?"

Expected: It helps determine which parts of the input are relevant to other parts when processing context.

---

### 6. Structured Output Scenario

You ask an LLM:

> "Give me 5 interview questions."

Sometimes you receive:

```text
1. What is a closure?
2. Explain promises.
3. What is hoisting?
```

But your application expects JSON.

What should you change in your prompt?

**Expected:** Explicitly specify the required schema/format.

For example:

```json id="m0p1x7"
{
  "questions": [
    {
      "question": "...",
      "type": "..."
    }
  ]
}
```

**Follow-up:**

> "Why is structured output important when an AI response is consumed by another program?"

Expected: Code can reliably parse and use the response instead of depending on unpredictable natural-language formatting.

---

### 7. API Security — Interview Scenario

A developer writes:

```javascript id="y1f5v7"
const API_KEY = "sk-xxxxxxxx";

fetch("https://api.example.com/chat", {
  headers: {
    Authorization: `Bearer ${API_KEY}`
  }
});
```

The interviewer asks:

> "What's the problem with this implementation?"

**Expected:** The secret is exposed in client-side code and can potentially be extracted by users.

**Follow-up:**

> "Where should the secret normally live?"

Expected: On a trusted backend/server-side environment, with the frontend calling the application's backend rather than exposing the provider key.

---

### 8. Rate Limit Scenario

Your AI application works perfectly when tested by one developer.

After releasing it to 500 students, many requests start returning **429**.

What does this indicate, and how would you handle it?

**Expected:**

`429` generally indicates **Too Many Requests / rate limiting**.

Possible handling:

* Retry with appropriate backoff where appropriate.
* Limit requests per user.
* Disable repeated button clicks.
* Queue requests if needed.
* Monitor provider limits/usage.

**Follow-up:**

> "Why shouldn't we immediately retry the request 100 times?"

Expected: It can make the rate-limit problem worse and create unnecessary traffic.

---

### 9. Streaming vs Normal Response

Suppose an AI assistant takes 10 seconds to generate a long answer.

**Option A:** Wait 10 seconds and then display everything.

**Option B:** Display the response progressively as it arrives.

What is the advantage of Option B?

**Expected:** Better perceived responsiveness and user experience; the user can start reading while generation continues.

**Follow-up:**

> "What additional complexity does streaming introduce?"

Expected discussion:

* Incremental response handling
* Updating the UI progressively
* Detecting completion
* Handling interrupted streams/errors

---

### 10. Real Interview Scenario — Design the AI Feature

You're asked to build an **AI Resume Feedback API**.

The user sends:

```json id="q4k1zq"
{
  "resume": "...",
  "job_role": "Frontend Developer"
}
```

The AI should return:

```json id="0e7ayh"
{
  "score": 78,
  "strengths": [],
  "improvements": [],
  "interview_questions": []
}
```

Ask the student:

> **"Walk me through how you would design the prompt and API flow from the user's click to the final response."**

A strong answer should cover:

```text id="j8gl8c"
User
 ↓
Frontend
 ↓
Backend API
 ↓
Validate input
 ↓
Construct structured prompt
 ↓
LLM API
 ↓
Receive response
 ↓
Validate/parse structured output
 ↓
Backend → Frontend
 ↓
Display feedback
```

Then ask:

> **"What would you do if the LLM returns an invalid response?"**

Expected discussion:

* Validate the response.
* Handle parsing/validation failure.
* Return a meaningful error.
* Potentially retry with appropriate safeguards.
* Don't blindly render unexpected data.

This final question tests whether the student can think about **LLMs as part of a real software system**, rather than treating the API as a simple `fetch()` call.
