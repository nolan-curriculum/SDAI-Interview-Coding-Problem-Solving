## Session 1 — Interview Coding Problem Solving (Batch IITREICT-SE-EN-II-2606)

**Revision of:** Module 2 — Web Fundamentals + JavaScript (HTML, CSS, CSS Grid, JavaScript I & II, Modern JS, Async JS, DOM & Events, Advanced DOM, How the Web Works, REST APIs, Fetch)

**Session duration:** 1.5 hours → Long problem ≈ 50 minutes, Short questions ≈ 40 minutes

Use **https://markdownlivepreview.dev/** to show student question in markdown format

---

# Long Coding Problem

### **Build a Team Directory with Live Search and Posts Viewer**

### Interview Scenario

You are building a small **Team Directory** page for an internal company portal.

The page should:

* Fetch a list of team members from a public API
* Show them as cards in a responsive grid
* Let the user search members by name
* Let the user expand a member card to view that member's posts (fetched on demand)

Use plain **HTML + CSS + JavaScript** (no frameworks).

### API

Use the free JSONPlaceholder API:

```text
GET https://jsonplaceholder.typicode.com/users
GET https://jsonplaceholder.typicode.com/posts?userId={id}
```

Each user looks like this (only the useful fields are shown):

```json
{
  "id": 1,
  "name": "Leanne Graham",
  "email": "Sincere@april.biz",
  "address": { "city": "Gwenborough" },
  "company": { "name": "Romaguera-Crona" }
}
```

---

### Requirements

#### 1. Semantic HTML structure

Create the page using proper semantic elements:

* A `<header>` with the page title
* A `<main>` containing the search area and the directory
* A `<label>` properly linked to the search `<input>`
* An element (for example `<p>` or `<div>`) for status messages such as loading and errors

Do **not** build the whole page out of `<div>` tags.

---

#### 2. Responsive layout with CSS Grid

Style the directory using **CSS Grid**:

* 3 columns on a large screen
* Equal-width columns with a visible gap
* Each card should have padding, a border, and a rounded corner (box model)

Bonus styling: inside each card, use **Flexbox** to place the member name and the "View Posts" button on the same row.

---

#### 3. Fetch the members

When the page loads:

* Show `"Loading members..."`
* Fetch `/users` using `fetch()` with **async/await**
* Check `response.ok` — do not assume `fetch()` rejects on a bad status
* Wrap the logic in `try/catch` and show a readable message on failure

---

#### 4. Render the cards dynamically

For every user create a card using DOM methods (`createElement`, `append`, `textContent`).

Each card shows:

```text
Name
Email
Company: <company name>
City: <city>
[ View Posts ]
```

Use **destructuring** and **optional chaining** when reading the data, for example when `address` might be missing.

Do not hardcode cards in the HTML.

---

#### 5. Live search

As the user types in the search box:

* Filter members whose name **contains** the typed text (case-insensitive)
* Re-render only the matching cards
* If nothing matches, show `"No members found."`

Use the array method `filter()` rather than a manual loop.

Do **not** call the API again on every keystroke — filter the data you already fetched.

---

#### 6. View posts on demand

Clicking **View Posts** on a card should:

* Fetch `/posts?userId={id}` for that user
* Show the **first 3 post titles** inside that same card
* Change the button text to **"Hide Posts"**
* Clicking again should hide the posts (use `classList.toggle` or remove the element) without re-fetching if the posts were already loaded
* Only affect the card that was clicked

---

#### 7. Handle errors and loading properly

* Show a loading message while any request is in progress
* If a posts request fails, show an error **inside that card only**
* The rest of the page must keep working

---

### Bonus — Only if time permits

1. Add a **Sort A–Z / Z–A** toggle button using `sort()` and `localeCompare()`.
2. Show a total count: `"Showing 4 of 10 members"` that updates while searching.
3. **Debounce** the search input by 300 ms using `setTimeout` / `clearTimeout`.
4. Explain how you would rebuild the same page in **React** (components, props, `useState`, `useEffect`).

---

### Expected Concepts

The student should naturally demonstrate:

* Semantic HTML, `label` + `input` association
* CSS box model, CSS Grid, (optionally) Flexbox
* `let` / `const`, arrow functions, template literals
* Destructuring, optional chaining, `?.` and `??`
* `map`, `filter`, `sort`
* DOM selection, creation, update, removal
* `addEventListener` (`click`, `input`)
* `classList`
* `fetch`, `async/await`, `try/catch`, `response.ok`, `response.json()`
* HTTP GET and query parameters
* Conditional rendering and UI state (loading / error / empty)

### Suggested TA Interview Prompts

**Before coding:**

> "Walk me through the page structure. Which HTML elements will you use and why not just divs?"

**While writing the layout:**

> "What is the difference between Grid and Flexbox? Why did you pick Grid for the directory?"

**While fetching data:**

> "What does `await` actually do here? What would `fetch(url)` give you without it?"

**While rendering cards:**

> "Why `textContent` instead of `innerHTML` for the user's name and email?"

**While implementing search:**

> "Why shouldn't we call the API again on every keystroke? Where is the full list stored?"

**While handling the View Posts button:**

> "How does your click handler know which user's posts to fetch? What would go wrong if you used a shared variable?"

**While discussing errors:**

> "The users API returns 500. Will your `catch` run? Why or why not?"

**If they finish early:**

> "If the users API returned 10,000 records, what would you change? (pagination, virtualisation, debouncing, server-side search)"
