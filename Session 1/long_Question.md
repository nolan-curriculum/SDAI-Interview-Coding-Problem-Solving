## Session 1 — Interview Coding Problem Solving

**Topics covered:** Advanced DOM Manipulation, Asynchronous JavaScript, Client-Server Model/HTTP/JSON, Promises & Fetch API

Use **https://markdownlivepreview.dev/** to show student question in markdown format


---

# Long Coding Problem

### **Build a GitHub-Style Repository Explorer**

### Interview Scenario

You are building a small **Repository Explorer** for a developer dashboard.

The page has:

* A search input for a GitHub username
* A **Search** button
* An empty container where the user's repositories should be displayed

When the user searches for a username, your application should fetch the user's repositories from a public API and dynamically build the UI.

### API

Use:

```text
https://api.github.com/users/{username}/repos
```

For example:

```text
https://api.github.com/users/octocat/repos
```

The API returns repository data in JSON format.

---

### Requirements

#### 1. Handle the search

When the user clicks **Search**:

* Read the username from the input.
* If the input is empty, show an appropriate message.
* Show a `"Loading..."` message while the request is in progress.

#### 2. Fetch repository data

Use `fetch()` to make a **GET request**.

The application should:

* Handle the Promise using `.then()` / `.catch()`.
* Convert the response into JSON.
* Handle unsuccessful HTTP responses appropriately.

**Important:** Don't assume that `fetch()` automatically rejects for a `404` response.

---

#### 3. Dynamically create repository cards

For every repository returned by the API, create a card using JavaScript.

Each card should display:

```text
Repository Name
Description
Language
⭐ Stars
```

Example:

```text
awesome-project
A JavaScript utility library

JavaScript
⭐ 128
```

The cards must be created **dynamically using DOM methods**.

Do not hardcode repository cards in HTML.

---

#### 4. Add an interactive feature

Each repository card should have a:

**"Hide"** button.

When clicked:

* That particular card should be removed from the DOM.
* Other cards should remain unaffected.

---

#### 5. Handle empty results

If the API returns an empty array, display:

> No repositories found.

---

#### 6. Handle errors

If the request fails or the username does not exist, display a meaningful error message instead of leaving the page blank.

---

### Bonus — Only if time permits

Add a **"Show More"** button.

Initially display only the first **5 repositories**.

When the user clicks **Show More**, display the remaining repositories.

---------------------------------------------------------------------------------------------------






### Expected Concepts

The student should naturally use:

* `querySelector`
* `createElement`
* `append` / `appendChild`
* `textContent`
* `classList`
* DOM traversal
* Event listeners
* `fetch()`
* Promises
* `.then()`
* `.catch()`
* `response.ok`
* `response.json()`
* JSON data
* Conditional rendering

### Suggested TA Interview Prompts

The TA can ask these **while the student is solving**, rather than giving the implementation directly:

**Before coding:**

> "Walk me through how you would approach this before you start writing code."

**While implementing the API call:**

> "What exactly does `fetch()` return?"

**When handling the response:**

> "Why do we need `response.json()`?"

**For error handling:**

> "What happens if the API returns a 404? Will `.catch()` automatically run?"

**For DOM creation:**

> "How will you make sure each Hide button removes only its own repository?"

**If they finish early:**

> "How would you modify this if the API returned 100 repositories?"


This is much closer to a real frontend interview because the student has to combine **API consumption + asynchronous JavaScript + JSON + DOM manipulation + event handling**, rather than solving isolated syntax problems.

