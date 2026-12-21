# Database Indexing

An index helps the database **find data faster** without checking every row.

## Without Index vs With Index

```sql
SELECT * FROM employee
WHERE dept_id = 5;
```

| | How DB finds rows | Time Complexity |
|--|-------------------|-----------------|
| **Without index** | Checks every row (**Full Table Scan**) | O(n) |
| **With index** | Uses the index to jump to matching rows | O(log n) |

**Syntax:**

```sql
CREATE INDEX <index_name>
ON <table_name>(<column_name>);

CREATE INDEX idx_employee_dept
ON employee(dept_id);
```

**Note:** `PRIMARY KEY` and `UNIQUE` columns are **indexed automatically** — no need to create an index for them.

---

## How Does an Index Work? (B-Tree)

- DB stores the index as a **B-Tree** (balanced tree with **sorted** values).
- Each entry = **indexed value + reference(s) to the matching row(s)**.
- One value can point to **multiple rows** (e.g., many employees with `dept_id = 5`).

Index on `salary`:

```text
           [5k]
         /      \
     [3k]        [8k]
    /    \      /    \
[1k|2k] [4k] [6k|7k] [9k]
```

Reading **Left → Root → Right** returns values in sorted order (1k, 2k, 3k, … 9k) — this is why indexes help with `ORDER BY` and `GROUP BY`.

---

## Advantages & Disadvantages

| Advantages | Disadvantages |
|------------|---------------|
| Faster `SELECT` | `INSERT` / `UPDATE` / `DELETE` become slower (B-Tree must be updated too) |
| Faster searching & filtering (`WHERE`) | Requires extra storage |
| Faster sorting (`ORDER BY`) and grouping (`GROUP BY`) | |
| Faster `JOIN` | |

---

## Where to Use an Index

Create indexes on columns frequently used in **WHERE, JOIN, ORDER BY, GROUP BY**.

| SQL Clause | Why index helps |
|------------|-----------------|
| `WHERE` | Finds matching rows quickly |
| `JOIN` | Finds matching rows in the other table quickly |
| `ORDER BY` | May avoid an expensive sort because the index is already ordered |
| `GROUP BY` | May reduce or eliminate sorting before grouping |

### 1. WHERE

```sql
CREATE INDEX idx_employee_dept
ON employee(dept_id);

SELECT * FROM employee
WHERE dept_id = 5;
```

The index stores `dept_id = 5` with references to **all** its matching rows, so the DB fetches those employees directly instead of scanning the whole table.

### 2. JOIN

Index the columns used in the **JOIN condition**.

```sql
SELECT e.name, d.department_name
FROM employee e
JOIN department d
ON e.department_id = d.id;
```

```sql
CREATE INDEX idx_employee_dept
ON employee(department_id);

-- Usually NOT needed: department.id is a PRIMARY KEY, already indexed
-- CREATE INDEX idx_department_id ON department(id);
```

For each department `id`, the DB looks up the matching employees in the `employee.department_id` index instead of scanning the `employee` table.

### 3. ORDER BY

```sql
CREATE INDEX idx_salary
ON employee(salary);

SELECT * FROM employee
ORDER BY salary DESC;
```

Sorting large datasets is expensive. The index is already sorted (see the B-Tree above), so the DB can read it in order (backwards for `DESC`) instead of sorting.

### 4. GROUP BY

```sql
CREATE INDEX idx_department
ON employee(department);

SELECT department, COUNT(*)
FROM employee
GROUP BY department;
```

The sorted index keeps the same `department` values **together**, so the DB can identify each group easily.

---

## When NOT to Use an Index

- **Small tables** — a full scan is already fast.
- **Columns modified very frequently** (`INSERT`, `UPDATE`, `DELETE`) — maintaining the index is costly.
- **Columns with very few unique values** (e.g., gender, status) — the index doesn't narrow down rows much.

---

## Types of Indexes

- **B-Tree Index** — default
- **Unique Index** — no duplicate values
- **Composite Index** — combination of multiple columns
