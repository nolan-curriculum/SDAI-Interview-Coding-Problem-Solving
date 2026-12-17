# Short Interview Questions — 10 Questions

**TA instruction:** Ask the question first, let students attempt it, and only then discuss the answer.

Use **https://markdownlivepreview.dev/** to show student question in markdown format
---

### 1. Guess the Output — Async JavaScript

What will be printed, and in what order?

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timeout");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

**Expected output:**

```text
Start
End
Promise
Timeout
```

**Follow-up:**
Why does the Promise callback execute before the `setTimeout()` callback?

---

### 2. Fetch Error Handling

Consider:

```javascript
fetch("/users/123")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.log("Error:", error));
```

If the server responds with **404**, will `.catch()` necessarily execute?

**Expected:** No.

Ask:

> "Then how would you properly handle HTTP errors?"

Expected approach:

```javascript
if (!response.ok) {
  throw new Error("Request failed");
}
```

---

### 3. Debug This Fetch Code

What's wrong with this code?

```javascript
fetch("/users")
  .then(response => {
    response.json();
  })
  .then(data => {
    console.log(data);
  });
```

**Expected:** `response.json()` returns a Promise, but it isn't returned from the first `.then()`.

Correct:

```javascript
fetch("/users")
  .then(response => {
    return response.json();
  })
  .then(data => {
    console.log(data);
  });
```

---

### 4. DOM + Event Handling

Suppose the DOM contains:

```html
<div class="card">
  <h3>JavaScript</h3>
  <button>Delete</button>
</div>
```

You have:

```javascript
const button = document.querySelector("button");
```

How would you remove the **entire card** when the button is clicked?

**Expected approach:**

```javascript
button.addEventListener("click", () => {
  button.parentElement.remove();
});
```

**Follow-up:**
What would change if the button were nested several levels deeper?

---

### 5. `innerHTML` vs `textContent`

What's the difference between:

```javascript
element.innerHTML = userInput;
```

and

```javascript
element.textContent = userInput;
```

Why is `textContent` generally safer when displaying user-provided text?

**Expected:** `innerHTML` parses HTML, whereas `textContent` treats the value as plain text.

---

### 6. Promise State

What are the possible states of a Promise?

**Expected:**

* Pending
* Fulfilled
* Rejected

**Follow-up:**

> "Can a Promise move from fulfilled back to pending?"

**Expected:** No. Once settled, its state doesn't change.

---

### 7. HTTP Status Codes — Interview Scenario

An API request gives you the following responses:

```text
200
201
400
401
404
500
```

Ask the student to explain what each generally means.

**Expected:**

| Status | Meaning                                |
| ------ | -------------------------------------- |
| 200    | OK / successful request                |
| 201    | Resource created                       |
| 400    | Bad request                            |
| 401    | Unauthorized / authentication required |
| 404    | Resource not found                     |
| 500    | Internal server error                  |

**Follow-up:**

> "If the username doesn't exist and the API gives 404, is that a client-side JavaScript error?"

Expected discussion: **No. It's an HTTP response status indicating the requested resource wasn't found.**

---

### 8. JSON Interview Question

You receive:

```javascript
const response = '{"name":"Rahul","skills":["JS","React"]}';
```

Answer:

**a)** How do you convert it into a JavaScript object?

**b)** How do you access `"React"`?

**c)** How do you convert the object back into JSON?

**Expected:**

```javascript
const user = JSON.parse(response);

console.log(user.skills[1]);

const json = JSON.stringify(user);
```

---

### 9. DOM Output Question

What will this code display?

```html
<div id="app">
  <p>Hello</p>
</div>
```

```javascript
const app = document.querySelector("#app");

app.innerHTML += "<p>World</p>";
```

What happens to the DOM?

**Expected:**

```text
Hello
World
```

**Follow-up:**
Would you prefer `createElement()` or `innerHTML` when creating complex UI from external/user-provided data? Why?

This opens a good discussion around **DOM manipulation and safety**.

---

### 10. Real Interview Scenario — Search Box

Imagine you're building a product search page.

A user types:

```text
laptop
```

You don't want to send an API request after **every single keystroke**.

**Question:**

> How would you design this so that the API request is sent only after the user stops typing for a short period?

Expected concept: **debouncing**.

Ask the student to explain the approach using `setTimeout()` and `clearTimeout()`.

Possible implementation:

```javascript
let timer;

input.addEventListener("input", () => {
  clearTimeout(timer);

  timer = setTimeout(() => {
    // make API request
  }, 500);
});
```

**Follow-up:**

> "Why is debouncing useful here?"

Expected: It reduces unnecessary API requests and improves performance/user experience.

---

