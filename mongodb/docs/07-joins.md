# 07 · Joins (SQL JOIN vs $lookup)

Each example shows the **SQL** version first (PostgreSQL), then the **MongoDB** query to run in `mongosh`, then the **Output** `mongosh` prints.

MongoDB has no `JOIN` keyword. Joins are done in an **aggregation pipeline** with the `$lookup` stage, usually followed by `$unwind`.
Often you don't need a join at all, because related data is **embedded** in the document (see section 11).

**Setup:** in the `dockyard` database, run the `employees` sample data from [04 · Read, section 0](04-read.md#0-sample-data) (fresh collection), plus the data below.

## 0. Extra sample data

There is **no HR department** (so Eve has no match) and **Marketing has no employees**, which makes the difference between join types visible.

**SQL**
```sql
CREATE TABLE departments (code VARCHAR(5) PRIMARY KEY, name VARCHAR(30), floor INT);
INSERT INTO departments VALUES ('ENG', 'Engineering', 3), ('SAL', 'Sales', 1), ('MKT', 'Marketing', 4);

CREATE TABLE projects (id VARCHAR(5) PRIMARY KEY, name VARCHAR(30));
CREATE TABLE project_members (project_id VARCHAR(5) REFERENCES projects(id), employee_id INT REFERENCES employees(id));
INSERT INTO projects VALUES ('P1', 'Apollo'), ('P2', 'Gemini'), ('P3', 'Mercury');
INSERT INTO project_members VALUES ('P1', 1), ('P1', 2), ('P1', 6), ('P2', 3), ('P2', 4), ('P3', 1), ('P3', 5);
```

**MongoDB**
```js
db.departments.insertMany([
  { _id: "ENG", name: "Engineering", floor: 3 },
  { _id: "SAL", name: "Sales",       floor: 1 },
  { _id: "MKT", name: "Marketing",   floor: 4 }
])
```
**Output**
```
{
  acknowledged: true,
  insertedIds: { '0': 'ENG', '1': 'SAL', '2': 'MKT' }
}
```

```js
db.projects.insertMany([
  { _id: "P1", name: "Apollo",  members: [1, 2, 6] },     // many-to-many: array of employee _ids
  { _id: "P2", name: "Gemini",  members: [3, 4] },
  { _id: "P3", name: "Mercury", members: [1, 5] }
])
```
**Output**
```
{
  acknowledged: true,
  insertedIds: { '0': 'P1', '1': 'P2', '2': 'P3' }
}
```

## 1. $lookup basics

`$lookup` adds an **array** field holding every matching document from the other collection. If nothing matches, the array is empty.

```
{ $lookup: { from: <other collection>, localField: <field here>, foreignField: <field there>, as: <new array field> } }
```

**SQL**
```sql
SELECT e.name, e.dept, d.* FROM employees e LEFT JOIN departments d ON d.name = e.dept WHERE e.id = 1;
```

**MongoDB**
```js
db.employees.aggregate([
  { $match: { _id: 1 } },
  { $lookup: { from: "departments", localField: "dept", foreignField: "name", as: "department" } },
  { $project: { name: 1, dept: 1, department: 1 } }
])
```
**Output**
```
[
  {
    _id: 1,
    name: 'Alice',
    dept: 'Engineering',
    department: [ { _id: 'ENG', name: 'Engineering', floor: 3 } ]
  }
]
```

## 2. INNER JOIN: $lookup + $unwind

`$unwind` turns the array into one document per element, and **drops documents whose array is empty**. Together that's an inner join.

**SQL**
```sql
SELECT e.name, d.name AS dept, d.floor
FROM employees e
JOIN departments d ON d.name = e.dept
ORDER BY e.id;
```

**MongoDB**
```js
db.employees.aggregate([
  { $lookup: { from: "departments", localField: "dept", foreignField: "name", as: "d" } },
  { $unwind: "$d" },
  { $project: { _id: 0, name: 1, dept: "$d.name", floor: "$d.floor" } }
])
// Eve (HR) is missing: no HR department
```
**Output**
```
[
  { name: 'Alice', dept: 'Engineering', floor: 3 },
  { name: 'Bob', dept: 'Engineering', floor: 3 },
  { name: 'Carol', dept: 'Sales', floor: 1 },
  { name: 'Dave', dept: 'Sales', floor: 1 },
  { name: 'Frank', dept: 'Engineering', floor: 3 }
]
```

## 3. LEFT JOIN: keep unmatched rows

**SQL**
```sql
SELECT e.name, e.dept, d.floor
FROM employees e
LEFT JOIN departments d ON d.name = e.dept
ORDER BY e.id;
```

**MongoDB**
```js
db.employees.aggregate([
  { $lookup: { from: "departments", localField: "dept", foreignField: "name", as: "d" } },
  { $unwind: { path: "$d", preserveNullAndEmptyArrays: true } },
  { $project: { _id: 0, name: 1, dept: 1, floor: "$d.floor" } }
])
// Eve is kept, with no floor (SQL shows NULL)
```
**Output**
```
[
  { name: 'Alice', dept: 'Engineering', floor: 3 },
  { name: 'Bob', dept: 'Engineering', floor: 3 },
  { name: 'Carol', dept: 'Sales', floor: 1 },
  { name: 'Dave', dept: 'Sales', floor: 1 },
  { name: 'Eve', dept: 'HR' },
  { name: 'Frank', dept: 'Engineering', floor: 3 }
]
```

## 4. RIGHT JOIN: start from the other collection

MongoDB has no RIGHT JOIN. Run the `$lookup` from the other side instead, which is what a RIGHT JOIN is anyway.

**SQL**
```sql
SELECT d.name AS dept, COUNT(e.id) AS headcount
FROM employees e
RIGHT JOIN departments d ON d.name = e.dept
GROUP BY d.name;
```

**MongoDB**
```js
db.departments.aggregate([
  { $lookup: { from: "employees", localField: "name", foreignField: "dept", as: "staff" } },
  { $project: { _id: 0, dept: "$name", headcount: { $size: "$staff" } } }
])
// Marketing is kept with 0
```
**Output**
```
[
  { dept: 'Engineering', headcount: 3 },
  { dept: 'Sales', headcount: 2 },
  { dept: 'Marketing', headcount: 0 }
]
```

## 5. Anti-join: rows with NO match

**SQL**
```sql
-- employees whose department doesn't exist
SELECT e.name, e.dept FROM employees e
LEFT JOIN departments d ON d.name = e.dept
WHERE d.code IS NULL;

-- departments with no employees
SELECT d.name FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept = d.name);
```

**MongoDB**
```js
db.employees.aggregate([
  { $lookup: { from: "departments", localField: "dept", foreignField: "name", as: "d" } },
  { $match: { d: { $size: 0 } } },
  { $project: { _id: 0, name: 1, dept: 1 } }
])
```
**Output**
```
[ { name: 'Eve', dept: 'HR' } ]
```

```js
db.departments.aggregate([
  { $lookup: { from: "employees", localField: "name", foreignField: "dept", as: "staff" } },
  { $match: { staff: { $size: 0 } } },
  { $project: { _id: 0, name: 1 } }
])
```
**Output**
```
[ { name: 'Marketing' } ]
```

## 6. FULL OUTER JOIN: LEFT JOIN + unmatched from the other side

MongoDB has no FULL JOIN. Combine a left join with the anti-join from the other side using `$unionWith` (SQL `UNION ALL`).

**SQL**
```sql
SELECT e.name, d.name AS department
FROM employees e
FULL OUTER JOIN departments d ON d.name = e.dept;
```

**MongoDB**
```js
db.employees.aggregate([
  { $lookup: { from: "departments", localField: "dept", foreignField: "name", as: "d" } },
  { $unwind: { path: "$d", preserveNullAndEmptyArrays: true } },
  { $project: { _id: 0, name: 1, department: "$d.name" } },
  { $unionWith: {
      coll: "departments",
      pipeline: [
        { $lookup: { from: "employees", localField: "name", foreignField: "dept", as: "staff" } },
        { $match: { staff: { $size: 0 } } },
        { $project: { _id: 0, name: null, department: "$name" } }
      ]
  } }
])
// Eve has no department; Marketing has no employee
```
**Output**
```
[
  { name: 'Alice', department: 'Engineering' },
  { name: 'Bob', department: 'Engineering' },
  { name: 'Carol', department: 'Sales' },
  { name: 'Dave', department: 'Sales' },
  { name: 'Eve' },
  { name: 'Frank', department: 'Engineering' },
  { name: null, department: 'Marketing' }
]
```

## 7. SELF JOIN: employee and manager

**SQL**
```sql
SELECT e.name, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id
ORDER BY e.id;
```

**MongoDB**
```js
db.employees.aggregate([
  { $lookup: { from: "employees", localField: "manager", foreignField: "_id", as: "m" } },
  { $project: { _id: 0, name: 1, manager: { $first: "$m.name" } } }
])
// Alice, Carol and Eve have no manager
```
**Output**
```
[
  { name: 'Alice' },
  { name: 'Bob', manager: 'Alice' },
  { name: 'Carol' },
  { name: 'Dave', manager: 'Carol' },
  { name: 'Eve' },
  { name: 'Frank', manager: 'Alice' }
]
```

## 8. Many-to-many

SQL needs a junction table (`project_members`) and two JOINs. In MongoDB, store an **array of ids**: `$lookup` matches each element of the array.

**SQL**
```sql
SELECT p.name AS project, STRING_AGG(e.name, ', ' ORDER BY e.id) AS team
FROM projects p
JOIN project_members pm ON pm.project_id = p.id
JOIN employees e        ON e.id = pm.employee_id
GROUP BY p.id, p.name ORDER BY p.id;

-- the other direction: Alice's projects
SELECT p.name FROM projects p
JOIN project_members pm ON pm.project_id = p.id
WHERE pm.employee_id = 1;
```

**MongoDB**
```js
db.projects.aggregate([
  { $lookup: { from: "employees", localField: "members", foreignField: "_id", as: "team" } },
  { $project: { _id: 0, project: "$name", team: "$team.name" } }
])
// careful: $lookup does NOT keep the order of the members array, just like SQL without ORDER BY
```
**Output**
```
[
  { project: 'Apollo', team: [ 'Alice', 'Frank', 'Bob' ] },
  { project: 'Gemini', team: [ 'Carol', 'Dave' ] },
  { project: 'Mercury', team: [ 'Eve', 'Alice' ] }
]
```

```js
// the other direction: foreignField can be an array too
db.employees.aggregate([
  { $match: { _id: 1 } },
  { $lookup: { from: "projects", localField: "_id", foreignField: "members", as: "projects" } },
  { $project: { _id: 0, name: 1, projects: "$projects.name" } }
])
```
**Output**
```
[ { name: 'Alice', projects: [ 'Apollo', 'Mercury' ] } ]
```

## 9. JOIN with extra conditions (sub-pipeline)

Add a `pipeline` to `$lookup` to filter, sort, project or limit the joined documents. It works like a `JOIN ... AND <condition>` or a `LATERAL` subquery.

**SQL**
```sql
-- each department with its employees earning more than 90000
SELECT d.name, e.name AS high_earner, e.salary
FROM departments d
LEFT JOIN employees e ON e.dept = d.name AND e.salary > 90000;

-- each department with its single top earner
SELECT d.name, t.name, t.salary
FROM departments d
LEFT JOIN LATERAL (
  SELECT name, salary FROM employees e WHERE e.dept = d.name ORDER BY salary DESC LIMIT 1
) t ON TRUE;
```

**MongoDB**
```js
db.departments.aggregate([
  { $lookup: {
      from: "employees", localField: "name", foreignField: "dept", as: "highEarners",
      pipeline: [ { $match: { salary: { $gt: 90000 } } }, { $project: { _id: 0, name: 1, salary: 1 } } ]
  } },
  { $project: { _id: 0, name: 1, highEarners: 1 } }
])
```
**Output**
```
[
  {
    name: 'Engineering',
    highEarners: [
      { name: 'Alice', salary: 120000 },
      { name: 'Bob', salary: 95000 },
      { name: 'Frank', salary: 150000 }
    ]
  },
  { name: 'Sales', highEarners: [] },
  { name: 'Marketing', highEarners: [] }
]
```

```js
db.departments.aggregate([
  { $lookup: {
      from: "employees", localField: "name", foreignField: "dept", as: "top",
      pipeline: [ { $sort: { salary: -1 } }, { $limit: 1 }, { $project: { _id: 0, name: 1, salary: 1 } } ]
  } },
  { $project: { _id: 0, name: 1, top: { $first: "$top" } } }
])
```
**Output**
```
[
  { name: 'Engineering', top: { name: 'Frank', salary: 150000 } },
  { name: 'Sales', top: { name: 'Carol', salary: 70000 } },
  { name: 'Marketing' }
]
```

> For conditions comparing fields of **both** collections (non-equi joins), use `let` + `$expr`:
> `{ $lookup: { from: "employees", let: { d: "$name" }, pipeline: [ { $match: { $expr: { $eq: ["$dept", "$$d"] } } } ], as: "staff" } }`.
> `$$d` refers to the outer document's value.

## 10. JOIN + GROUP BY

**SQL**
```sql
SELECT d.name, d.floor, COUNT(e.id) AS headcount, COALESCE(SUM(e.salary), 0) AS payroll
FROM departments d
LEFT JOIN employees e ON e.dept = d.name
GROUP BY d.name, d.floor
ORDER BY payroll DESC;
```

**MongoDB**
```js
db.departments.aggregate([
  { $lookup: { from: "employees", localField: "name", foreignField: "dept", as: "staff" } },
  { $project: { _id: 0, name: 1, floor: 1, headcount: { $size: "$staff" }, payroll: { $sum: "$staff.salary" } } },
  { $sort: { payroll: -1 } }
])
```
**Output**
```
[
  { name: 'Engineering', floor: 3, headcount: 3, payroll: 365000 },
  { name: 'Sales', floor: 1, headcount: 2, payroll: 135000 },
  { name: 'Marketing', floor: 4, headcount: 0, payroll: 0 }
]
```

## 11. Embed or $lookup?

The MongoDB way is to **design documents so most reads need no join**: data that's read together is stored together.

| Embed (no join) | Reference + `$lookup` |
|---|---|
| One-to-few, always read with the parent (`address`, `skills`, `reviews`) | One-to-many with **many** children, or many-to-many |
| Child has no meaning on its own | Child is queried/updated on its own (`departments`, `projects`) |
| Data doesn't change independently | Shared data that changes (department name, floor) |
| One read, atomic update | Extra stage on every read; joins cost more than in SQL |

Our `employees` already embed `skills` and `reviews`. In SQL those needed the `employee_skills` and `reviews` tables plus JOINs, as in [04 · Read, section 10](04-read.md#10-arrays).

## 12. Good to know

| | SQL | MongoDB |
|---|---|---|
| Join keyword | `JOIN ... ON` | `$lookup` stage inside `aggregate()` |
| Result shape | Flat rows | Nested array; `$unwind` to flatten |
| INNER / LEFT | Keywords | `$unwind` drops / `preserveNullAndEmptyArrays: true` keeps unmatched |
| RIGHT / FULL | Keywords | Lookup from the other side / add `$unionWith` |
| Performance | Indexes on join columns | **Index `foreignField`** (`_id` is indexed already), otherwise each lookup scans the collection |
| Scope | Any table in the database | Collections in the **same database** |
| Integrity | Foreign keys enforced | **No foreign keys**: a reference can point to a deleted document |

## 13. Cheat sheet

| SQL | MongoDB |
|---|---|
| `a JOIN b ON b.k = a.k` | `$lookup { from: "b", localField: "k", foreignField: "k", as: "b" }` + `$unwind: "$b"` |
| `a LEFT JOIN b ...` | `$lookup` + `$unwind: { path: "$b", preserveNullAndEmptyArrays: true }` |
| `a RIGHT JOIN b ...` | `db.b.aggregate([ { $lookup: { from: "a", ... } } ])` |
| `FULL OUTER JOIN` | left join + `$unionWith` (unmatched from the other side) |
| `LEFT JOIN ... WHERE b.k IS NULL` | `$lookup` + `$match: { b: { $size: 0 } }` |
| Self join | `$lookup` with `from` = same collection |
| Junction table | Array of ids + `$lookup` on the array field |
| `JOIN ... AND cond` / `LATERAL` | `$lookup` with `pipeline: [...]` (and `let` + `$expr` for cross-field conditions) |
| `JOIN` + `GROUP BY` | `$lookup` + `$size` / `$sum` on the joined array, or `$unwind` + `$group` |

## Practice

1. List each project with the **departments** of its members (two `$lookup`s: projects → employees → departments).
2. Find employees who are in **no** project.
3. For each department, show the average salary and the names of its employees, sorted by salary.
4. Show each employee with their manager's **department** (self join, then use the result).

## Clean up

**SQL**
```sql
DROP TABLE project_members; DROP TABLE projects; DROP TABLE departments;
```

**MongoDB**
```js
db.projects.drop()
```
**Output**
```
true
```

```js
db.departments.drop()
```
**Output**
```
true
```
