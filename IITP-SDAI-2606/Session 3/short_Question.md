# Short Interview Questions — 10 Questions

Use **https://markdownlivepreview.dev/** to show student question in markdown format


### 1. JOIN — Guess the Result

Consider these tables:

**students**

| id | name  |
| -: | ----- |
|  1 | Aman  |
|  2 | Rahul |
|  3 | Priya |

**enrollments**

| student_id | course |
| ---------: | ------ |
|          1 | Python |
|          2 | SQL    |

What will this query return?

```sql
SELECT students.name, enrollments.course
FROM students
INNER JOIN enrollments
ON students.id = enrollments.student_id;
```

**Expected:**

```text
Aman   | Python
Rahul  | SQL
```

**Follow-up:**

> "Why isn't Priya present?"

Because there is no matching enrollment for Priya and `INNER JOIN` returns only matching records.

---

### 2. INNER JOIN vs LEFT JOIN

You need to find **all students**, including students who haven't enrolled in any course.

Which JOIN would you choose?

```text
INNER JOIN
LEFT JOIN
```

**Expected:** `LEFT JOIN`

**Follow-up:**

> "What value would you expect for the course columns for an un-enrolled student?"

**Expected:** `NULL`.

---

### 3. Debug the UPDATE

What's wrong with this query?

```sql
UPDATE students
SET email = 'new@example.com';
```

You only wanted to update student `id = 10`.

**Expected correction:**

```sql
UPDATE students
SET email = 'new@example.com'
WHERE id = 10;
```

**Interview follow-up:**

> "What is the biggest danger of forgetting the WHERE clause in an UPDATE?"

All rows may be updated.

---

### 4. DELETE Interview Scenario

Consider:

```sql
DELETE FROM students
WHERE id = 5;
```

Before executing it, the interviewer asks:

> "What should you check if this student has records in another table that reference them?"

**Expected discussion:**

The student may have related enrollment records. Depending on the database relationship and constraints, deleting the student may fail or related records may need to be deleted/handled.

**Follow-up:**

> "Why are foreign keys important here?"

They maintain referential integrity between related tables.

---

### 5. GROUP BY — Guess the Output

Given:

| course | student |
| ------ | ------- |
| Python | Aman    |
| Python | Rahul   |
| SQL    | Priya   |
| SQL    | Aman    |
| SQL    | Rahul   |

What does this return?

```sql
SELECT course, COUNT(*)
FROM enrollments
GROUP BY course;
```

**Expected:**

```text
Python | 2
SQL    | 3
```

**Follow-up:**

> "What exactly is being counted?"

The number of rows/enrollments belonging to each course.

---

### 6. WHERE vs HAVING

What's wrong with this query?

```sql
SELECT course, COUNT(*)
FROM enrollments
GROUP BY course
WHERE COUNT(*) > 10;
```

**Expected:** `WHERE` cannot be used to filter an aggregate result like `COUNT(*)` after grouping.

Correct:

```sql
SELECT course, COUNT(*)
FROM enrollments
GROUP BY course
HAVING COUNT(*) > 10;
```

**Follow-up:**

> "So when would you use WHERE and when would you use HAVING?"

* `WHERE` → filter individual rows before grouping.
* `HAVING` → filter groups after aggregation.

---

### 7. Many-to-Many Relationship

An interviewer asks:

> "A student can enroll in many courses, and each course can have many students. How would you represent this relationship in a relational database?"

**Expected:** A many-to-many relationship using a **junction/association table**, such as:

```text
students
courses
enrollments
```

**Follow-up:**

> "What two foreign keys would the enrollment table contain?"

```text
student_id
course_id
```

---

### 8. SQLAlchemy ORM

Why might a backend developer use SQLAlchemy instead of writing raw SQL everywhere?

**Expected discussion:**

* Represents database tables as Python models.
* Allows developers to work with Python objects.
* Reduces repetitive SQL.
* Makes database operations easier to integrate with application code.
* Helps manage relationships between models.

**Follow-up:**

> "Does using an ORM mean you never need to understand SQL?"

**Expected:** No. Understanding SQL is still important for writing efficient queries, joins, aggregations, debugging, and understanding what the ORM is doing.

---

### 9. SQLAlchemy — Find the Problem

Consider:

```python
student = session.query(Student).filter(
    Student.id == 10
)
```

The developer expects `student` to be the actual Student object.

What's missing?

**Expected:** A method such as `.first()` or `.one_or_none()` depending on the expected behavior.

For example:

```python
student = session.query(Student).filter(
    Student.id == 10
).first()
```

**Follow-up:**

> "What happens if no student with ID 10 exists when using `.first()`?"

It returns `None`.

---

### 10. Real Interview Scenario — Design the Query

You have:

```text
students
---------
id
name

courses
-------
id
name

enrollments
-----------
student_id
course_id
```

The product manager asks:

> **"Give me the names of all students who are enrolled in at least 2 courses."**

Ask the student:

**"How would you approach this query?"**

A good solution is:

```sql
SELECT s.name, COUNT(e.course_id) AS course_count
FROM students s
JOIN enrollments e
ON s.id = e.student_id
GROUP BY s.id, s.name
HAVING COUNT(e.course_id) >= 2;
```

Then ask:

> "Why are we using HAVING instead of WHERE?"

**Expected:** Because `COUNT(e.course_id)` is an aggregate calculated after grouping, so the condition must be applied using `HAVING`.

This is a good **final interview question** because it combines **JOIN + GROUP BY + COUNT + HAVING** rather than testing each concept independently.
