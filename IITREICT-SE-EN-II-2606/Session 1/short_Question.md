# Short Interview Questions — 10 Questions (Module 2 Revision)

**TA instruction:** Ask the question first, let students attempt it, and only then discuss the answer.

Use **https://markdownlivepreview.dev/** to show student question in markdown format

---

### 1. Guess the Output — `var` vs `let` in loops

What will be printed?

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 0);
}

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let:", j), 0);
}
```

**Expected output:**

```text
var: 3
var: 3
var: 3
let: 0
let: 1
let: 2
```

**Follow-up:**

> "Why does `var` print 3 every time while `let` prints 0, 1, 2?"

**Expected:** `var` is function-scoped, so all callbacks share the same `i`, which is already `3` when the timers run. `let` is block-scoped, so each iteration gets its own `j`.

---

### 2. Array Methods — `map`, `filter`, `reduce`

```javascript
const prices = [100, 250, 40, 500];

const result = prices
  .filter(p => p > 50)
  .map(p => p * 2)
  .reduce((sum, p) => sum + p, 0);

console.log(result);
```

What is printed?

**Expected:** `1700`

* `filter` → `[100, 250, 500]`
* `map` → `[200, 500, 1000]`
* `reduce` → `1700`

**Follow-up:**

> "Does `map` modify the original `prices` array?"

**Expected:** No. `map` and `filter` return new arrays.

---

### 3. Optional Chaining & Nullish Coalescing

```javascript
const user = { name: "Aman", settings: { theme: "" } };

console.log(user.profile?.city);
console.log(user.settings.theme || "dark");
console.log(user.settings.theme ?? "dark");
```

What does each line print?

**Expected:**

```text
undefined
dark
(empty string)
```

**Follow-up:**

> "When is `??` safer than `||`?"

**Expected:** `||` replaces *any* falsy value (`""`, `0`, `false`), while `??` only replaces `null` or `undefined`. Use `??` when `0` or `""` are valid values.

---

### 4. Semantic HTML & Accessibility

An interviewer shows you this form:

```html
<div class="form">
  <div>Email</div>
  <input type="text">
  <div class="btn" onclick="submitForm()">Submit</div>
</div>
```

Improve this markup.

**Expected:**

```html
<form>
  <label for="email">Email</label>
  <input id="email" type="email" name="email" required>
  <button type="submit">Submit</button>
</form>
```

**Follow-up:**

> "Why is a real `<button>` better than a clickable `<div>`?"

**Expected:** Built-in keyboard support (Enter/Space), focus handling, screen-reader role, and default form submit behavior. `<label for>` lets users click the label to focus the input and helps screen readers.

---

### 5. CSS Box Model — Calculate the Size

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
```

**a)** What is the total rendered width of the box (excluding margin)?

**b)** What changes if you add `box-sizing: border-box;`?

**Expected:**

* **a)** `200 + (20 × 2) + (5 × 2) = 250px` (default `content-box`)
* **b)** With `border-box`, the `width` includes padding and border, so the total stays `200px` and the content area shrinks to `150px`.

**Follow-up:**

> "Why do many projects set `box-sizing: border-box` globally?"

---

### 6. Grid vs Flexbox — Pick the Right Tool

For each requirement, which would you choose — **Flexbox** or **Grid**?

**a)** A navbar with a logo on the left and links on the right.

**b)** A product page with 3 equal columns that wraps into rows.

**c)** Write the CSS for **b)**.

**Expected:**

* **a)** Flexbox (one-dimensional, `justify-content: space-between`)
* **b)** Grid (two-dimensional rows + columns)
* **c)**

```css
.products {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

**Follow-up:**

> "What do `1fr` units mean?"

**Expected:** One fraction of the available space in the grid container.

---

### 7. DOM — Dynamic Elements & Event Delegation

```javascript
const items = document.querySelectorAll("li");
items.forEach(li => {
  li.addEventListener("click", () => li.classList.toggle("done"));
});

// Later...
const newLi = document.createElement("li");
newLi.textContent = "New task";
document.querySelector("ul").append(newLi);
```

When the user clicks **"New task"**, nothing happens. Why? How would you fix it?

**Expected:** Listeners were only attached to the `li` elements that existed at that moment. The new `li` has no listener.

Fix with **event delegation**:

```javascript
document.querySelector("ul").addEventListener("click", (event) => {
  const li = event.target.closest("li");
  if (li) li.classList.toggle("done");
});
```

**Follow-up:**

> "Why is event delegation better when a list can have hundreds of items?"

**Expected:** One listener instead of many, and it works for elements added later.

---

### 8. Async/Await — Find the Bug

```javascript
async function loadUser() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users/1");
  const data = response.json();
  console.log(data.name);
}
loadUser();
```

What gets printed and why? How would you fix it and add proper error handling?

**Expected:** Prints `undefined`. `response.json()` returns a **Promise**, so it must be awaited.

```javascript
async function loadUser() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    console.log(data.name);
  } catch (error) {
    console.log("Failed:", error.message);
  }
}
```

**Follow-up:**

> "Which kinds of failures does `fetch` reject on, and which ones does it not?"

**Expected:** It rejects on network failures (offline, DNS, CORS block). It does **not** reject on HTTP error statuses like 404 or 500.

---

### 9. How the Web Works — CORS

A frontend running on `http://localhost:5173` calls an API at `http://localhost:8000/data`. The browser console shows:

```text
Access to fetch at 'http://localhost:8000/data' from origin 'http://localhost:5173'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present.
```

**a)** Who blocks the request — the server or the browser?

**b)** Where is the fix applied?

**c)** Why does the same request work fine in Postman?

**Expected:**

* **a)** The **browser** enforces the same-origin policy; the response is hidden from JavaScript.
* **b)** On the **server**: it must send `Access-Control-Allow-Origin` (for FastAPI, `CORSMiddleware`).
* **c)** Postman is not a browser and does not enforce CORS.

**Follow-up:**

> "Origin is protocol + host + port. Are `http://localhost:5173` and `http://localhost:8000` the same origin?"

**Expected:** No — the port differs.

---

### 10. React — Spot the Two Bugs

```jsx
function Todos() {
  const [todos, setTodos] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/todos?_limit=5")
      .then(res => res.json())
      .then(data => setTodos(data));
  });

  function addTodo() {
    todos.push({ id: Date.now(), title: "New", completed: false });
    setTodos(todos);
  }

  return (
    <div>
      <button onClick={addTodo}>Add</button>
      {todos.map(t => <p>{t.title}</p>)}
    </div>
  );
}
```

Find the problems.

**Expected:**

1. `useEffect` has **no dependency array** → runs after every render → `setTodos` triggers a re-render → infinite fetch loop. Fix: `useEffect(() => {...}, [])`.
2. `todos.push` **mutates state** and `setTodos(todos)` passes the same reference, so React may not re-render. Fix: `setTodos([...todos, newTodo])`.
3. (Bonus) Missing `key` prop in the `map`: `<p key={t.id}>`.

**Follow-up:**

> "What does an empty dependency array `[]` mean? When would you put a value inside it?"

**Expected:** `[]` → run once after the first render. A value in the array → re-run whenever that value changes.
