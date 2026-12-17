# Session 5 — Interview Coding Problem Solving

Use **https://markdownlivepreview.dev/** to show student question in markdown format.

## 1. Long Coding Problem — 50 Minutes

### Build an AI-Powered Study Material Analyzer

### Interview Scenario

You are building a small AI feature for a learning platform. Students can paste study material and ask the application to analyze it.

The application should send the material to an LLM API and return a structured analysis containing a short summary, key concepts, and practice questions.

The focus is on **prompt engineering, secure LLM API integration, structured outputs, and reliable backend handling** rather than building a complete AI product.

---

### Requirements

#### 1. Create the Input UI

The page should contain:

```text
Study Material:
[ Paste your notes here                         ]

Analysis Level: [Beginner ▼]

[ Analyze Material ]
```

- Allow the student to enter or paste study material.
- Allow the student to select an analysis level: Beginner or Intermediate.
- If the input is empty, show a validation message and do not make an API request.

#### 2. Construct an Effective Prompt

When the user clicks **Analyze Material**, construct a prompt that instructs the LLM to:

- Act as a patient technical learning assistant.
- Analyze only the material provided by the student.
- Follow the selected analysis level.
- Create a concise summary.
- Identify 3–5 key concepts with simple explanations.
- Generate 3 practice questions based on the material.
- Return the result in the required JSON structure.

The prompt should be generated dynamically using the user's input and selected level.

Expected response structure:

```json
{
  "summary": "A short summary of the material.",
  "key_concepts": [
    {
      "concept": "API",
      "explanation": "A way for two applications to communicate."
    }
  ],
  "practice_questions": [
    {
      "question": "What is an API?",
      "difficulty": "Beginner"
    }
  ]
}
```

#### 3. Integrate an LLM API

Create or use a backend endpoint such as:

```text
POST /api/analyze
```

The endpoint should:

- Accept the study material and analysis level.
- Validate the incoming data.
- Construct the prompt and send it to the LLM provider demonstrated in class.
- Use the appropriate chat message roles.
- Authenticate the request using an API key stored securely on the backend.
- Return the generated analysis to the frontend.

Do not expose the provider API key in frontend/client-side code.

#### 4. Display the Structured Response

After receiving the response:

- Parse the returned JSON/data.
- Display the summary.
- Display each key concept and its explanation.
- Display the practice questions.
- Handle missing or unexpected fields safely.

Example UI:

```text
Summary
The material explains how APIs allow applications to communicate.

Key Concepts
1. API
   A way for two applications to communicate.

Practice Questions
1. What is an API?
   Difficulty: Beginner
```

#### 5. Loading and Error Handling

While the request is in progress:

- Disable the Analyze Material button.
- Display a loading message such as `Analyzing your material...`.

Handle at least these cases:

- Empty or invalid input.
- Backend/API request failure.
- Invalid or incomplete LLM response.
- Provider rate-limit response.

Display a meaningful message and restore the button after the request finishes.

#### 6. Explain Your Prompting Decisions

Be prepared to explain:

- Which parts of your prompt define the role, task, context, constraints, and output format?
- Why did you choose zero-shot or few-shot prompting?
- How does the requested JSON structure help the application?
- How would you make the output more consistent?

---

### Bonus — Only if Time Permits

1. Add a retry option for a failed request, with a sensible limit.
2. Add streaming so the summary appears progressively, if the provider/API setup supports it.
3. Explain how embeddings could be used to find relevant sections in a large collection of study notes.
4. Explain how a vision API could analyze a diagram or image of handwritten notes.

---

### Expected Concepts

The student should naturally demonstrate:

- Prompt structure and clear instructions
- Role prompting
- Zero-shot and few-shot prompting
- Structured output prompting
- LLM provider APIs
- API key authentication and secure secret handling
- Chat message roles
- Backend request validation
- Asynchronous API handling
- JSON parsing and response validation
- Loading and error states
- Rate-limit handling
- Streaming at a high level
- Awareness of embeddings and vision API use cases

---

### Suggested TA Interview Prompts

**Before coding:**

> "What information should the frontend send to the backend, and what should the backend do before calling the LLM?"

**While constructing the prompt:**

> "How would you divide this prompt into role, task, context, constraints, and output format?"

**While discussing prompting techniques:**

> "When would you use few-shot prompting instead of zero-shot prompting?"

**While integrating the API:**

> "Why should the API key stay on the backend? What could happen if it is included in frontend code?"

**While handling the response:**

> "The model returns valid text, but it is not valid JSON. How would your application handle this?"

**While discussing rate limits:**

> "If many students submit requests at the same time, how could you protect the application and handle provider limits?"

**If they finish early:**

> "How could you use embeddings to search a large set of notes, and how is that different from sending all notes in every prompt?"

> "How would you use a vision API if a student uploads an image of a diagram?"
