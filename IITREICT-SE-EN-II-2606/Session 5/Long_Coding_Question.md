# Session 5 — Interview Coding Problem Solving (Batch IITREICT-SE-EN-II-2606)

**Revision of:** Module 5 — AI Pair Programming & GitHub Copilot, Context Engineering, Specs & UI Design with AI, AI Coding Agents & Personal Workflow (with Module 4 prompt-writing skills)

**Session duration:** 1.5 hours → Long problem ≈ 50 minutes, Short questions ≈ 40 minutes

Use **https://markdownlivepreview.dev/** to show student question in markdown format.

> **Note for TA:** This session is about *working with AI responsibly*, not about memorising syntax. Students may use GitHub Copilot / an AI assistant, but they must **show their prompts, review what the AI produced, and prove it works with tests.** Judge their process as much as the final code.

---

## 1. Long Coding Problem — 50 Minutes

### **Audit, Fix and Test AI-Generated Code (Checkout Calculator)**

### Interview Scenario

A teammate used an AI assistant to generate the price-calculation module for an online store, and it was merged without review. Customers are now reporting wrong totals.

You have been asked to:

1. Write a clear **spec** of the expected behaviour
2. **Review** the AI-generated code like a pull request
3. **Fix** it using AI as a pair programmer — with small, controlled changes
4. Prove it with **tests**

---

### The Specification (what the code *should* do)

```text
calculate_subtotal(items)
  - items is a list of dicts: {"name": str, "price": number, "qty": int}
  - subtotal = sum of price × qty for every item

apply_coupon(subtotal, code)
  - Coupon codes are case-insensitive
  - "SAVE10" → 10% off the subtotal
  - "FLAT50" → ₹50 off, but the amount can never go below 0
  - Unknown code → no discount (subtotal unchanged)

shipping_fee(amount)
  - Free (0) when the amount is ₹500 or more
  - Otherwise ₹40

final_total(items, code=None, history=None)
  - Apply the coupon first, THEN decide shipping on the discounted amount
  - total = discounted amount + shipping, rounded to 2 decimals
  - Returns (total, history)
  - history is a list of totals calculated in this cart session.
    A call without a history argument must start with a NEW empty list.
```

---

### The AI-Generated Code (give this file to the student as `checkout.py`)

```python
COUPONS = {
    "SAVE10": ("percent", 10),
    "FLAT50": ("flat", 50),
}

def calculate_subtotal(items):
    total = 0
    for item in items:
        total += item["price"]
    return total

def apply_coupon(subtotal, code):
    coupon = COUPONS.get(code)
    if coupon is None:
        return subtotal
    kind, value = coupon
    if kind == "percent":
        return subtotal - subtotal * value
    return subtotal - value

def shipping_fee(amount):
    return 0 if amount > 500 else 40

def final_total(items, code=None, history=[]):
    subtotal = calculate_subtotal(items)
    shipping = shipping_fee(subtotal)
    discounted = apply_coupon(subtotal, code) if code else subtotal
    total = discounted + shipping
    history.append(total)
    return round(total, 2), history
```

---

### Requirements

#### 1. Write a context-rich prompt (before touching the code)

Write the prompt you would give an AI assistant to review this module. It should contain:

* **Role** — what the AI should act as
* **Context** — the spec above and the file under review
* **Constraints** — e.g. "don't change function names or signatures", "explain before editing", "make the smallest possible change"
* **Expected output** — e.g. a list of bugs with line references, then a proposed patch

Explain what you **chose to leave out** of the context and why.

---

#### 2. Review it like a pull request

Without running anything, list every defect you can find by comparing the code with the spec. For each, note:

```text
Location → What's wrong → Spec rule violated → Risk
```

*(The module has 7 planted defects — see the TA answer key below.)*

---

#### 3. Prove the bugs with failing tests first

Write tests (plain `assert`, `unittest` or `pytest`) that **fail** on the current code, for example:

```python
def test_subtotal_uses_quantity():
    items = [{"name": "Pen", "price": 100, "qty": 3}]
    assert calculate_subtotal(items) == 300

def test_flat_coupon_never_negative():
    assert apply_coupon(30, "FLAT50") == 0
```

Cover at least: quantity, percent coupon, case-insensitive coupon, flat coupon floor, free-shipping boundary, shipping after discount, and the history list.

---

#### 4. Fix using small, reviewable changes

Use the AI assistant (or fix manually) **one defect at a time**:

* One small change → run the tests → commit-sized diff
* Read every AI suggestion before accepting it
* Reject any suggestion that changes behaviour outside the spec, renames functions, or adds unnecessary dependencies

Show at least one AI suggestion you **rejected or modified** and explain why.

---

#### 5. Re-run and demonstrate

All tests must pass. Show the before/after result for:

```text
final_total([{"name": "Pen", "price": 520, "qty": 1}], "FLAT50")
→ expected (510, [510])
```

---

### Bonus — Only if Time Permits

1. Ask the AI to generate **additional edge-case tests** (empty cart, qty 0, negative price). Run them and decide which of its tests are actually valid.
2. Add **docstrings** with an AI assistant and check that they match real behaviour.
3. Draft a short **PR description** (what changed, why, how tested).
4. Write a short `README`/rules file that would help an AI agent work safely in this repo (conventions, "run tests before finishing", "don't touch X").

---

### TA Answer Key — The 7 Planted Defects

| #  | Where                                | Problem                                                                      | Spec violated                   |
| -- | ------------------------------------ | ---------------------------------------------------------------------------- | ------------------------------- |
| 1  | `calculate_subtotal`                 | Adds `price` only; ignores `qty`                                             | price × qty                     |
| 2  | `apply_coupon`                       | `COUPONS.get(code)` is case-sensitive; `"save10"` gets no discount           | case-insensitive codes          |
| 3  | `apply_coupon` (percent)             | `subtotal - subtotal * value` → missing `/ 100` (₹1000 → ₹-9000)              | 10% off                         |
| 4  | `apply_coupon` (flat)                | Can return a negative amount (₹30 − ₹50 = −₹20)                              | never below 0                   |
| 5  | `shipping_fee`                       | `> 500` should be `>= 500` (boundary)                                        | free at ₹500 or more            |
| 6  | `final_total`                        | Shipping calculated on the **pre-discount** subtotal                         | coupon first, then shipping     |
| 7  | `final_total`                        | Mutable default argument `history=[]` is shared across calls                 | new empty list per call         |

**Quick facts for the TA:** on the buggy code, `calculate_subtotal([{"name":"Pen","price":100,"qty":3}])` returns `100`; `apply_coupon(1000, "SAVE10")` returns `-9000`; `apply_coupon(30, "FLAT50")` returns `-20`; `shipping_fee(500)` returns `40`; the call in step 5 returns `470` instead of `510`; and two consecutive `final_total(...)` calls without `history` return a growing, shared list.

**Reference fix:**

```python
def calculate_subtotal(items):
    return sum(item["price"] * item["qty"] for item in items)

def apply_coupon(subtotal, code):
    coupon = COUPONS.get(code.upper()) if code else None
    if coupon is None:
        return subtotal
    kind, value = coupon
    if kind == "percent":
        return subtotal - subtotal * value / 100
    return max(subtotal - value, 0)

def shipping_fee(amount):
    return 0 if amount >= 500 else 40

def final_total(items, code=None, history=None):
    if history is None:
        history = []
    subtotal = calculate_subtotal(items)
    discounted = apply_coupon(subtotal, code)
    total = round(discounted + shipping_fee(discounted), 2)
    history.append(total)
    return total, history
```

---

### Expected Concepts

The student should naturally demonstrate:

* Using AI as a pair programmer for review, refactoring, debugging and tests
* Context engineering: role, context, constraints, expected output; what to include vs exclude
* Turning a requirement into a spec and acceptance tests
* Reviewing AI-generated code instead of trusting it
* Test-first debugging; small diffs; one change at a time
* Rejecting unsafe, incorrect or out-of-scope suggestions
* Python pitfalls: mutable default arguments, boundary conditions, integer/percentage arithmetic

### Suggested TA Interview Prompts

**Before coding:**

> "What will you give the AI as context, and what will you deliberately not give it?"

**While writing the prompt:**

> "How does telling the AI 'explain before editing' and 'smallest change only' help you stay in control?"

**While reviewing:**

> "If you could only read the code (not run it), how do you know whether it matches the spec?"

**While accepting a suggestion:**

> "The AI rewrote the whole file. Do you accept it? What do you check first?"

**While writing tests:**

> "Why write a failing test before fixing the bug?"

**While discussing AI-generated tests:**

> "The AI's tests all pass on the first run. Does that mean the code is correct?"

**If they finish early:**

> "How would you set up your repo/workflow so an AI coding agent can safely make changes — plan first, small diffs, PR review?"
