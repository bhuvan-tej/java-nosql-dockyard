# 04 · Read (SELECT vs find)

Each example shows the **SQL** version first (PostgreSQL), then the **MongoDB** query to run in `mongosh` (see [00 · Connect](00-connect-with-mongosh.md)), then the **Output** `mongosh` prints.
The comment after each query lists the expected result, so you can check your output.

## 0. Sample data

**SQL**
```sql
CREATE TABLE employees (
  id         INT PRIMARY KEY,
  name       VARCHAR(50),
  dept       VARCHAR(30),
  salary     INT,
  age        INT,
  city       VARCHAR(30),
  pin        VARCHAR(10),
  manager_id INT,            -- NULL for no manager
  bonus      INT,            -- NULL for most employees
  joined     DATE
);
CREATE TABLE employee_skills (employee_id INT REFERENCES employees(id), skill VARCHAR(30));
CREATE TABLE reviews        (employee_id INT REFERENCES employees(id), year INT, rating INT);
-- ...plus the INSERTs for the same rows as below
```

**MongoDB**: one collection, with skills and reviews embedded:
```js
use dockyard
db.employees.insertMany([
  { _id: 1, name: "Alice", dept: "Engineering", salary: 120000, age: 34, address: { city: "Bangalore", pin: "560001" },
    manager: null, bonus: 15000, joined: ISODate("2019-03-01"), skills: ["java", "mongodb", "aws"],
    reviews: [ { year: 2023, rating: 5 }, { year: 2024, rating: 4 } ] },
  { _id: 2, name: "Bob", dept: "Engineering", salary: 95000, age: 28, address: { city: "Hyderabad", pin: "500001" },
    manager: 1, joined: ISODate("2021-07-15"), skills: ["java", "react"],
    reviews: [ { year: 2023, rating: 3 }, { year: 2024, rating: 5 } ] },
  { _id: 3, name: "Carol", dept: "Sales", salary: 70000, age: 41, address: { city: "Mumbai", pin: "400001" },
    joined: ISODate("2015-01-10"), skills: ["negotiation"] },                          // no "manager" field at all
  { _id: 4, name: "Dave", dept: "Sales", salary: 65000, age: 25, address: { city: "Bangalore", pin: "560002" },
    manager: 3, joined: ISODate("2023-02-20"), skills: [] },
  { _id: 5, name: "Eve", dept: "HR", salary: 60000, age: 38, address: { city: "Chennai", pin: "600001" },
    manager: null, joined: ISODate("2018-11-05"), skills: ["recruiting", "excel"] },
  { _id: 6, name: "Frank", dept: "Engineering", salary: 150000, age: 45, address: { city: "Pune", pin: "411001" },
    manager: 1, bonus: 10000, joined: ISODate("2012-06-01"), skills: ["go", "kubernetes", "aws"],
    reviews: [ { year: 2024, rating: 4 } ] }
])
```

## 1. Select everything

**SQL**
```sql
SELECT * FROM employees;
SELECT * FROM employees LIMIT 1;
```

**MongoDB**
```js
db.employees.find()                 // all 6 (shows 20 at a time; type "it" for more)
```
**Output**
```
[
  {
    _id: 1,
    name: 'Alice',
    dept: 'Engineering',
    salary: 120000,
    age: 34,
    address: { city: 'Bangalore', pin: '560001' },
    manager: null,
    bonus: 15000,
    joined: ISODate('2019-03-01T00:00:00.000Z'),
    skills: [ 'java', 'mongodb', 'aws' ],
    reviews: [ { year: 2023, rating: 5 }, { year: 2024, rating: 4 } ]
  },
  {
    _id: 2,
    name: 'Bob',
    dept: 'Engineering',
    salary: 95000,
    age: 28,
    address: { city: 'Hyderabad', pin: '500001' },
    manager: 1,
    joined: ISODate('2021-07-15T00:00:00.000Z'),
    skills: [ 'java', 'react' ],
    reviews: [ { year: 2023, rating: 3 }, { year: 2024, rating: 5 } ]
  },
  {
    _id: 3,
    name: 'Carol',
    dept: 'Sales',
    salary: 70000,
    age: 41,
    address: { city: 'Mumbai', pin: '400001' },
    joined: ISODate('2015-01-10T00:00:00.000Z'),
    skills: [ 'negotiation' ]
  },
  {
    _id: 4,
    name: 'Dave',
    dept: 'Sales',
    salary: 65000,
    age: 25,
    address: { city: 'Bangalore', pin: '560002' },
    manager: 3,
    joined: ISODate('2023-02-20T00:00:00.000Z'),
    skills: []
  },
  {
    _id: 5,
    name: 'Eve',
    dept: 'HR',
    salary: 60000,
    age: 38,
    address: { city: 'Chennai', pin: '600001' },
    manager: null,
    joined: ISODate('2018-11-05T00:00:00.000Z'),
    skills: [ 'recruiting', 'excel' ]
  },
  {
    _id: 6,
    name: 'Frank',
    dept: 'Engineering',
    salary: 150000,
    age: 45,
    address: { city: 'Pune', pin: '411001' },
    manager: 1,
    bonus: 10000,
    joined: ISODate('2012-06-01T00:00:00.000Z'),
    skills: [ 'go', 'kubernetes', 'aws' ],
    reviews: [ { year: 2024, rating: 4 } ]
  }
]
```

```js
db.employees.findOne()              // first document, or null
```
**Output**
```
{
  _id: 1,
  name: 'Alice',
  dept: 'Engineering',
  salary: 120000,
  age: 34,
  address: { city: 'Bangalore', pin: '560001' },
  manager: null,
  bonus: 15000,
  joined: ISODate('2019-03-01T00:00:00.000Z'),
  skills: [ 'java', 'mongodb', 'aws' ],
  reviews: [ { year: 2023, rating: 5 }, { year: 2024, rating: 4 } ]
}
```

## 2. WHERE equality

**SQL**
```sql
SELECT * FROM employees WHERE dept = 'Engineering';
SELECT * FROM employees WHERE dept = 'Engineering' AND age = 28;
```

**MongoDB**
```js
db.employees.find({ dept: "Engineering" })              // Alice, Bob, Frank
```
**Output**
```
[
  {
    _id: 1,
    name: 'Alice',
    dept: 'Engineering',
    salary: 120000,
    age: 34,
    address: { city: 'Bangalore', pin: '560001' },
    manager: null,
    bonus: 15000,
    joined: ISODate('2019-03-01T00:00:00.000Z'),
    skills: [ 'java', 'mongodb', 'aws' ],
    reviews: [ { year: 2023, rating: 5 }, { year: 2024, rating: 4 } ]
  },
  {
    _id: 2,
    name: 'Bob',
    dept: 'Engineering',
    salary: 95000,
    age: 28,
    address: { city: 'Hyderabad', pin: '500001' },
    manager: 1,
    joined: ISODate('2021-07-15T00:00:00.000Z'),
    skills: [ 'java', 'react' ],
    reviews: [ { year: 2023, rating: 3 }, { year: 2024, rating: 5 } ]
  },
  {
    _id: 6,
    name: 'Frank',
    dept: 'Engineering',
    salary: 150000,
    age: 45,
    address: { city: 'Pune', pin: '411001' },
    manager: 1,
    bonus: 10000,
    joined: ISODate('2012-06-01T00:00:00.000Z'),
    skills: [ 'go', 'kubernetes', 'aws' ],
    reviews: [ { year: 2024, rating: 4 } ]
  }
]
```

```js
db.employees.find({ dept: "Engineering", age: 28 })     // Bob   (comma = AND)
```
**Output**
```
[
  {
    _id: 2,
    name: 'Bob',
    dept: 'Engineering',
    salary: 95000,
    age: 28,
    address: { city: 'Hyderabad', pin: '500001' },
    manager: 1,
    joined: ISODate('2021-07-15T00:00:00.000Z'),
    skills: [ 'java', 'react' ],
    reviews: [ { year: 2023, rating: 3 }, { year: 2024, rating: 5 } ]
  }
]
```

## 3. Choosing columns (projection)

**SQL**
```sql
SELECT name, salary FROM employees;
SELECT name, city FROM employees;
```

**MongoDB**
```js
db.employees.find({}, { name: 1, salary: 1 })            // _id is included by default
```
**Output**
```
[
  { _id: 1, name: 'Alice', salary: 120000 },
  { _id: 2, name: 'Bob', salary: 95000 },
  { _id: 3, name: 'Carol', salary: 70000 },
  { _id: 4, name: 'Dave', salary: 65000 },
  { _id: 5, name: 'Eve', salary: 60000 },
  { _id: 6, name: 'Frank', salary: 150000 }
]
```

```js
db.employees.find({}, { name: 1, salary: 1, _id: 0 })    // hide _id
```
**Output**
```
[
  { name: 'Alice', salary: 120000 },
  { name: 'Bob', salary: 95000 },
  { name: 'Carol', salary: 70000 },
  { name: 'Dave', salary: 65000 },
  { name: 'Eve', salary: 60000 },
  { name: 'Frank', salary: 150000 }
]
```

```js
db.employees.find({}, { reviews: 0, skills: 0 })         // everything EXCEPT these
```
**Output**
```
[
  {
    _id: 1,
    name: 'Alice',
    dept: 'Engineering',
    salary: 120000,
    age: 34,
    address: { city: 'Bangalore', pin: '560001' },
    manager: null,
    bonus: 15000,
    joined: ISODate('2019-03-01T00:00:00.000Z')
  },
  {
    _id: 2,
    name: 'Bob',
    dept: 'Engineering',
    salary: 95000,
    age: 28,
    address: { city: 'Hyderabad', pin: '500001' },
    manager: 1,
    joined: ISODate('2021-07-15T00:00:00.000Z')
  },
  {
    _id: 3,
    name: 'Carol',
    dept: 'Sales',
    salary: 70000,
    age: 41,
    address: { city: 'Mumbai', pin: '400001' },
    joined: ISODate('2015-01-10T00:00:00.000Z')
  },
  {
    _id: 4,
    name: 'Dave',
    dept: 'Sales',
    salary: 65000,
    age: 25,
    address: { city: 'Bangalore', pin: '560002' },
    manager: 3,
    joined: ISODate('2023-02-20T00:00:00.000Z')
  },
  {
    _id: 5,
    name: 'Eve',
    dept: 'HR',
    salary: 60000,
    age: 38,
    address: { city: 'Chennai', pin: '600001' },
    manager: null,
    joined: ISODate('2018-11-05T00:00:00.000Z')
  },
  {
    _id: 6,
    name: 'Frank',
    dept: 'Engineering',
    salary: 150000,
    age: 45,
    address: { city: 'Pune', pin: '411001' },
    manager: 1,
    bonus: 10000,
    joined: ISODate('2012-06-01T00:00:00.000Z')
  }
]
```

```js
db.employees.find({}, { name: 1, "address.city": 1, _id: 0 })   // a nested field
```
**Output**
```
[
  { name: 'Alice', address: { city: 'Bangalore' } },
  { name: 'Bob', address: { city: 'Hyderabad' } },
  { name: 'Carol', address: { city: 'Mumbai' } },
  { name: 'Dave', address: { city: 'Bangalore' } },
  { name: 'Eve', address: { city: 'Chennai' } },
  { name: 'Frank', address: { city: 'Pune' } }
]
```

```js
db.employees.find({}, { name: 1, skills: { $slice: 1 } })       // only the first array element
```
**Output**
```
[
  { _id: 1, name: 'Alice', skills: [ 'java' ] },
  { _id: 2, name: 'Bob', skills: [ 'java' ] },
  { _id: 3, name: 'Carol', skills: [ 'negotiation' ] },
  { _id: 4, name: 'Dave', skills: [] },
  { _id: 5, name: 'Eve', skills: [ 'recruiting' ] },
  { _id: 6, name: 'Frank', skills: [ 'go' ] }
]
```

> In one projection, use either `1`s (include) or `0`s (exclude), not both. `_id: 0` is the only exception.

## 4. Comparison operators

| SQL | MongoDB |
|---|---|
| `=` | `{ f: v }` or `{ f: { $eq: v } }` |
| `<>` / `!=` | `$ne` |
| `>` `>=` `<` `<=` | `$gt` `$gte` `$lt` `$lte` |

**SQL**
```sql
SELECT name FROM employees WHERE salary > 90000;
SELECT name FROM employees WHERE salary BETWEEN 60000 AND 70000;
SELECT name FROM employees WHERE dept <> 'Engineering';
SELECT name FROM employees WHERE joined >= DATE '2020-01-01';
```

**MongoDB**
```js
db.employees.find({ salary: { $gt: 90000 } }, { name: 1 })                     // Alice, Bob, Frank
```
**Output**
```
[
  { _id: 1, name: 'Alice' },
  { _id: 2, name: 'Bob' },
  { _id: 6, name: 'Frank' }
]
```

```js
db.employees.find({ salary: { $gte: 60000, $lte: 70000 } }, { name: 1 })       // Carol, Dave, Eve
```
**Output**
```
[
  { _id: 3, name: 'Carol' },
  { _id: 4, name: 'Dave' },
  { _id: 5, name: 'Eve' }
]
```

```js
db.employees.find({ dept: { $ne: "Engineering" } }, { name: 1 })               // Carol, Dave, Eve
```
**Output**
```
[
  { _id: 3, name: 'Carol' },
  { _id: 4, name: 'Dave' },
  { _id: 5, name: 'Eve' }
]
```

```js
db.employees.find({ joined: { $gte: ISODate("2020-01-01") } }, { name: 1 })    // Bob, Dave
```
**Output**
```
[ { _id: 2, name: 'Bob' }, { _id: 4, name: 'Dave' } ]
```

> Gotcha: `$ne` also matches documents where the field is **missing**. SQL `<>` never matches `NULL`.

## 5. IN / NOT IN

**SQL**
```sql
SELECT name FROM employees WHERE dept IN ('Sales', 'HR');
SELECT name FROM employees WHERE dept NOT IN ('Sales', 'HR');
```

**MongoDB**
```js
db.employees.find({ dept: { $in: ["Sales", "HR"] } }, { name: 1 })     // Carol, Dave, Eve
```
**Output**
```
[
  { _id: 3, name: 'Carol' },
  { _id: 4, name: 'Dave' },
  { _id: 5, name: 'Eve' }
]
```

```js
db.employees.find({ dept: { $nin: ["Sales", "HR"] } }, { name: 1 })    // Alice, Bob, Frank
```
**Output**
```
[
  { _id: 1, name: 'Alice' },
  { _id: 2, name: 'Bob' },
  { _id: 6, name: 'Frank' }
]
```

## 6. AND / OR / NOT

**SQL**
```sql
SELECT name FROM employees WHERE dept = 'Engineering' AND age < 35;
SELECT name FROM employees WHERE dept = 'HR' OR salary > 130000;
SELECT name FROM employees WHERE (dept = 'Sales' OR dept = 'HR') AND age > 30;
SELECT name FROM employees WHERE NOT (salary > 100000);
SELECT name FROM employees WHERE NOT (dept = 'Engineering' OR age > 40);
```

**MongoDB**
```js
db.employees.find({ dept: "Engineering", age: { $lt: 35 } })                       // Alice, Bob
```
**Output**
```
[
  {
    _id: 1,
    name: 'Alice',
    dept: 'Engineering',
    salary: 120000,
    age: 34,
    address: { city: 'Bangalore', pin: '560001' },
    manager: null,
    bonus: 15000,
    joined: ISODate('2019-03-01T00:00:00.000Z'),
    skills: [ 'java', 'mongodb', 'aws' ],
    reviews: [ { year: 2023, rating: 5 }, { year: 2024, rating: 4 } ]
  },
  {
    _id: 2,
    name: 'Bob',
    dept: 'Engineering',
    salary: 95000,
    age: 28,
    address: { city: 'Hyderabad', pin: '500001' },
    manager: 1,
    joined: ISODate('2021-07-15T00:00:00.000Z'),
    skills: [ 'java', 'react' ],
    reviews: [ { year: 2023, rating: 3 }, { year: 2024, rating: 5 } ]
  }
]
```

```js
db.employees.find({ $or: [ { dept: "HR" }, { salary: { $gt: 130000 } } ] })         // Eve, Frank
```
**Output**
```
[
  {
    _id: 5,
    name: 'Eve',
    dept: 'HR',
    salary: 60000,
    age: 38,
    address: { city: 'Chennai', pin: '600001' },
    manager: null,
    joined: ISODate('2018-11-05T00:00:00.000Z'),
    skills: [ 'recruiting', 'excel' ]
  },
  {
    _id: 6,
    name: 'Frank',
    dept: 'Engineering',
    salary: 150000,
    age: 45,
    address: { city: 'Pune', pin: '411001' },
    manager: 1,
    bonus: 10000,
    joined: ISODate('2012-06-01T00:00:00.000Z'),
    skills: [ 'go', 'kubernetes', 'aws' ],
    reviews: [ { year: 2024, rating: 4 } ]
  }
]
```

```js
db.employees.find({ $or: [ { dept: "Sales" }, { dept: "HR" } ], age: { $gt: 30 } }) // Carol, Eve
```
**Output**
```
[
  {
    _id: 3,
    name: 'Carol',
    dept: 'Sales',
    salary: 70000,
    age: 41,
    address: { city: 'Mumbai', pin: '400001' },
    joined: ISODate('2015-01-10T00:00:00.000Z'),
    skills: [ 'negotiation' ]
  },
  {
    _id: 5,
    name: 'Eve',
    dept: 'HR',
    salary: 60000,
    age: 38,
    address: { city: 'Chennai', pin: '600001' },
    manager: null,
    joined: ISODate('2018-11-05T00:00:00.000Z'),
    skills: [ 'recruiting', 'excel' ]
  }
]
```

```js
db.employees.find({ salary: { $not: { $gt: 100000 } } })                            // Bob, Carol, Dave, Eve
```
**Output**
```
[
  {
    _id: 2,
    name: 'Bob',
    dept: 'Engineering',
    salary: 95000,
    age: 28,
    address: { city: 'Hyderabad', pin: '500001' },
    manager: 1,
    joined: ISODate('2021-07-15T00:00:00.000Z'),
    skills: [ 'java', 'react' ],
    reviews: [ { year: 2023, rating: 3 }, { year: 2024, rating: 5 } ]
  },
  {
    _id: 3,
    name: 'Carol',
    dept: 'Sales',
    salary: 70000,
    age: 41,
    address: { city: 'Mumbai', pin: '400001' },
    joined: ISODate('2015-01-10T00:00:00.000Z'),
    skills: [ 'negotiation' ]
  },
  {
    _id: 4,
    name: 'Dave',
    dept: 'Sales',
    salary: 65000,
    age: 25,
    address: { city: 'Bangalore', pin: '560002' },
    manager: 3,
    joined: ISODate('2023-02-20T00:00:00.000Z'),
    skills: []
  },
  {
    _id: 5,
    name: 'Eve',
    dept: 'HR',
    salary: 60000,
    age: 38,
    address: { city: 'Chennai', pin: '600001' },
    manager: null,
    joined: ISODate('2018-11-05T00:00:00.000Z'),
    skills: [ 'recruiting', 'excel' ]
  }
]
```

```js
db.employees.find({ $nor: [ { dept: "Engineering" }, { age: { $gt: 40 } } ] })      // Dave, Eve
```
**Output**
```
[
  {
    _id: 4,
    name: 'Dave',
    dept: 'Sales',
    salary: 65000,
    age: 25,
    address: { city: 'Bangalore', pin: '560002' },
    manager: 3,
    joined: ISODate('2023-02-20T00:00:00.000Z'),
    skills: []
  },
  {
    _id: 5,
    name: 'Eve',
    dept: 'HR',
    salary: 60000,
    age: 38,
    address: { city: 'Chennai', pin: '600001' },
    manager: null,
    joined: ISODate('2018-11-05T00:00:00.000Z'),
    skills: [ 'recruiting', 'excel' ]
  }
]
```

> Use an explicit `$and: [ {...}, {...} ]` only when you need the **same field** twice with different operators, e.g. two `$or`s.

## 7. LIKE (pattern matching): regex

| SQL | MongoDB |
|---|---|
| `LIKE 'A%'` | `/^A/` |
| `LIKE '%e'` | `/e$/` |
| `LIKE '%ar%'` | `/ar/` |
| `ILIKE` (case-insensitive) | `/.../i` |

**SQL**
```sql
SELECT name FROM employees WHERE name LIKE 'A%';
SELECT name FROM employees WHERE name LIKE '%e';
SELECT name FROM employees WHERE name ILIKE '%AR%';
```

**MongoDB**
```js
db.employees.find({ name: /^A/ }, { name: 1 })        // Alice
```
**Output**
```
[ { _id: 1, name: 'Alice' } ]
```

```js
db.employees.find({ name: /e$/ }, { name: 1 })        // Alice, Dave, Eve
```
**Output**
```
[
  { _id: 1, name: 'Alice' },
  { _id: 4, name: 'Dave' },
  { _id: 5, name: 'Eve' }
]
```

```js
db.employees.find({ name: /ar/i }, { name: 1 })       // Carol
```
**Output**
```
[ { _id: 3, name: 'Carol' } ]
```

```js
db.employees.find({ name: { $regex: "^a", $options: "i" } }, { name: 1 })   // long form: Alice
```
**Output**
```
[ { _id: 1, name: 'Alice' } ]
```

> Only a case-sensitive regex anchored with `^` can use an index efficiently, just like `LIKE 'A%'` in SQL.

## 8. NULL and missing fields

MongoDB distinguishes a field that is **null** from a field that is **missing**. SQL only has `NULL`.

**SQL**
```sql
SELECT name FROM employees WHERE manager_id IS NULL;      -- Alice, Carol, Eve
SELECT name FROM employees WHERE manager_id IS NOT NULL;  -- Bob, Dave, Frank
SELECT name FROM employees WHERE bonus IS NOT NULL;       -- Alice, Frank
```

**MongoDB**
```js
db.employees.find({ manager: null }, { name: 1 })                  // Alice, Carol, Eve   (null OR missing)
```
**Output**
```
[
  { _id: 1, name: 'Alice' },
  { _id: 3, name: 'Carol' },
  { _id: 5, name: 'Eve' }
]
```

```js
db.employees.find({ manager: { $type: "null" } }, { name: 1 })     // Alice, Eve          (explicitly null)
```
**Output**
```
[ { _id: 1, name: 'Alice' }, { _id: 5, name: 'Eve' } ]
```

```js
db.employees.find({ manager: { $exists: false } }, { name: 1 })    // Carol                (missing)
```
**Output**
```
[ { _id: 3, name: 'Carol' } ]
```

```js
db.employees.find({ manager: { $ne: null } }, { name: 1 })         // Bob, Dave, Frank
```
**Output**
```
[
  { _id: 2, name: 'Bob' },
  { _id: 4, name: 'Dave' },
  { _id: 6, name: 'Frank' }
]
```

```js
db.employees.find({ bonus: { $exists: true } }, { name: 1 })       // Alice, Frank
```
**Output**
```
[ { _id: 1, name: 'Alice' }, { _id: 6, name: 'Frank' } ]
```

## 9. Nested fields (dot notation)

**SQL**
```sql
SELECT name FROM employees WHERE city = 'Bangalore';
```

**MongoDB**
```js
db.employees.find({ "address.city": "Bangalore" }, { name: 1 })    // Alice, Dave   (quotes are required)
```
**Output**
```
[ { _id: 1, name: 'Alice' }, { _id: 4, name: 'Dave' } ]
```

> `{ address: { city: "Bangalore" } }` is an **exact match on the whole sub-document**. It fails here because `pin` is also present.

## 10. Arrays

In SQL, arrays need a child table and a JOIN. In MongoDB, a query on an array field matches if **any** element matches.

**SQL**
```sql
-- has skill 'aws'
SELECT e.name FROM employees e JOIN employee_skills s ON s.employee_id = e.id WHERE s.skill = 'aws';

-- has BOTH java and aws
SELECT e.name FROM employees e JOIN employee_skills s ON s.employee_id = e.id
WHERE s.skill IN ('java', 'aws') GROUP BY e.name HAVING COUNT(DISTINCT s.skill) = 2;

-- has no skills
SELECT e.name FROM employees e LEFT JOIN employee_skills s ON s.employee_id = e.id WHERE s.skill IS NULL;

-- a review in 2024 with rating 5 (same row)
SELECT e.name FROM employees e JOIN reviews r ON r.employee_id = e.id WHERE r.year = 2024 AND r.rating = 5;
```

**MongoDB**
```js
db.employees.find({ skills: "aws" }, { name: 1 })                          // Alice, Frank
```
**Output**
```
[ { _id: 1, name: 'Alice' }, { _id: 6, name: 'Frank' } ]
```

```js
db.employees.find({ skills: { $in: ["react", "go"] } }, { name: 1 })       // Bob, Frank      (any of)
```
**Output**
```
[ { _id: 2, name: 'Bob' }, { _id: 6, name: 'Frank' } ]
```

```js
db.employees.find({ skills: { $all: ["java", "aws"] } }, { name: 1 })      // Alice           (all of)
```
**Output**
```
[ { _id: 1, name: 'Alice' } ]
```

```js
db.employees.find({ skills: { $size: 0 } }, { name: 1 })                   // Dave            (exact length only)
```
**Output**
```
[ { _id: 4, name: 'Dave' } ]
```

```js
db.employees.find({ "skills.0": "java" }, { name: 1 })                     // Alice, Bob      (by position)
```
**Output**
```
[ { _id: 1, name: 'Alice' }, { _id: 2, name: 'Bob' } ]
```

```js
db.employees.find({ skills: ["java", "react"] }, { name: 1 })              // Bob             (exact array, order matters)
```
**Output**
```
[ { _id: 2, name: 'Bob' } ]
```

```js
// Arrays of objects: $elemMatch makes BOTH conditions apply to the SAME element
db.employees.find({ reviews: { $elemMatch: { year: 2024, rating: 5 } } }, { name: 1 })   // Bob
```
**Output**
```
[ { _id: 2, name: 'Bob' } ]
```

```js
db.employees.find({ "reviews.year": 2024, "reviews.rating": 5 }, { name: 1 })            // Alice, Bob  <- careful!
```
**Output**
```
[ { _id: 1, name: 'Alice' }, { _id: 2, name: 'Bob' } ]
```

> The last query also matches Alice: one of her reviews is from 2024 and a *different* one has rating 5. Use `$elemMatch` when the conditions must hold on the same array element.

## 11. ORDER BY / LIMIT / OFFSET (pagination)

**SQL**
```sql
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 3;
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 3 OFFSET 3;   -- page 2
SELECT name, dept, salary FROM employees ORDER BY dept ASC, salary DESC;
```

**MongoDB**
```js
db.employees.find({}, { name: 1, salary: 1 }).sort({ salary: -1 }).limit(3)            // Frank, Alice, Bob
```
**Output**
```
[
  { _id: 6, name: 'Frank', salary: 150000 },
  { _id: 1, name: 'Alice', salary: 120000 },
  { _id: 2, name: 'Bob', salary: 95000 }
]
```

```js
db.employees.find({}, { name: 1, salary: 1 }).sort({ salary: -1 }).skip(3).limit(3)    // Carol, Dave, Eve
```
**Output**
```
[
  { _id: 3, name: 'Carol', salary: 70000 },
  { _id: 4, name: 'Dave', salary: 65000 },
  { _id: 5, name: 'Eve', salary: 60000 }
]
```

```js
db.employees.find({}, { name: 1, dept: 1, salary: 1 }).sort({ dept: 1, salary: -1 })
// Frank, Alice, Bob (Engineering) -> Eve (HR) -> Carol, Dave (Sales)
```
**Output**
```
[
  { _id: 6, name: 'Frank', dept: 'Engineering', salary: 150000 },
  { _id: 1, name: 'Alice', dept: 'Engineering', salary: 120000 },
  { _id: 2, name: 'Bob', dept: 'Engineering', salary: 95000 },
  { _id: 5, name: 'Eve', dept: 'HR', salary: 60000 },
  { _id: 3, name: 'Carol', dept: 'Sales', salary: 70000 },
  { _id: 4, name: 'Dave', dept: 'Sales', salary: 65000 }
]
```

> `1` = ASC, `-1` = DESC. MongoDB applies sort, then skip, then limit, whatever order you chain them in.
> A large `skip` is slow, as is a large `OFFSET`. For deep pages, filter by the last value seen instead, e.g. `find({ salary: { $lt: lastSalary } }).sort({ salary: -1 }).limit(3)`.
> Null and missing values sort **first** in ascending order. PostgreSQL puts `NULL`s last by default.

### Putting it together: BETWEEN + ORDER BY + LIMIT

**SQL**
```sql
SELECT name, salary FROM employees
WHERE salary BETWEEN 60000 AND 120000
ORDER BY salary DESC
LIMIT 3;
```

**MongoDB**
```js
db.employees.find(
  { salary: { $gte: 60000, $lte: 120000 } },     // BETWEEN (inclusive)
  { _id: 0, name: 1, salary: 1 }                  // SELECT name, salary
)
.sort({ salary: -1 })                             // ORDER BY salary DESC
.limit(3)                                         // LIMIT 3
// Alice 120000, Bob 95000, Carol 70000
```
**Output**
```
[
  { name: 'Alice', salary: 120000 },
  { name: 'Bob', salary: 95000 },
  { name: 'Carol', salary: 70000 }
]
```

The same pattern on the Atlas sample dataset (`sample_analytics.transactions`):

**SQL**
```sql
SELECT account_id, transaction_count FROM transactions
WHERE transaction_count BETWEEN 50 AND 100
ORDER BY transaction_count DESC
LIMIT 5;
```

**MongoDB**
```js
use sample_analytics
db.transactions.find(
  { transaction_count: { $gte: 50, $lte: 100 } },
  { _id: 0, account_id: 1, transaction_count: 1 }
).sort({ transaction_count: -1 }).limit(5)
```

## 12. COUNT and DISTINCT

**SQL**
```sql
SELECT COUNT(*) FROM employees;
SELECT COUNT(*) FROM employees WHERE dept = 'Engineering';
SELECT DISTINCT dept FROM employees;
SELECT DISTINCT city FROM employees WHERE salary > 90000;
```

**MongoDB**
```js
db.employees.countDocuments()                                     // 6
```
**Output**
```
6
```

```js
db.employees.countDocuments({ dept: "Engineering" })              // 3
```
**Output**
```
3
```

```js
db.employees.distinct("dept")                                     // [ "Engineering", "HR", "Sales" ]
```
**Output**
```
[ 'Engineering', 'HR', 'Sales' ]
```

```js
db.employees.distinct("address.city", { salary: { $gt: 90000 } }) // [ "Bangalore", "Hyderabad", "Pune" ]
```
**Output**
```
[ 'Bangalore', 'Hyderabad', 'Pune' ]
```

```js
db.employees.estimatedDocumentCount()                             // fast total count from metadata, no filter
```
**Output**
```
6
```

## 13. Comparing two fields ($expr)

**SQL**
```sql
SELECT name FROM employees WHERE bonus * 10 > salary;
```

**MongoDB**
```js
db.employees.find({ $expr: { $gt: [ { $multiply: ["$bonus", 10] }, "$salary" ] } }, { name: 1 })   // Alice
```
**Output**
```
[ { _id: 1, name: 'Alice' } ]
```

> Inside `$expr`, `"$field"` means "the value of the field". Without the `$`, it's just a string.

## 14. EXPLAIN: how did the query run?

**SQL**
```sql
EXPLAIN ANALYZE SELECT * FROM employees WHERE dept = 'Engineering';
-- Seq Scan on employees  (rows=3)       <- full table scan, no index

CREATE INDEX idx_dept ON employees (dept);
EXPLAIN ANALYZE SELECT * FROM employees WHERE dept = 'Engineering';
-- Index Scan using idx_dept on employees  (rows=3)
```

**MongoDB**
```js
db.employees.find({ dept: "Engineering" }).explain("executionStats")
// queryPlanner.winningPlan.stage: "COLLSCAN"     <- full collection scan, no index
// executionStats: { nReturned: 3, totalKeysExamined: 0, totalDocsExamined: 6 }

db.employees.createIndex({ dept: 1 })

db.employees.find({ dept: "Engineering" }).explain("executionStats")
// queryPlanner.winningPlan: { stage: "FETCH", inputStage: { stage: "IXSCAN", indexName: "dept_1" } }
// executionStats: { nReturned: 3, totalKeysExamined: 3, totalDocsExamined: 3 }
```

| Look at | Meaning | Good sign |
|---|---|---|
| `COLLSCAN` | Read every document (SQL `Seq Scan`) | Avoid on big collections |
| `IXSCAN` | Used an index (SQL `Index Scan`) | ✅ |
| `totalDocsExamined` vs `nReturned` | Documents read vs returned | Close to 1 : 1 |

Indexes are covered in depth in a later lesson.

## 15. Cheat sheet

| SQL | MongoDB |
|---|---|
| `SELECT *` | `find()` |
| `SELECT a, b` | `find({}, { a: 1, b: 1 })` |
| `WHERE a = 1 AND b = 2` | `find({ a: 1, b: 2 })` |
| `WHERE a = 1 OR b = 2` | `find({ $or: [ {a: 1}, {b: 2} ] })` |
| `WHERE a > 5` | `find({ a: { $gt: 5 } })` |
| `WHERE a IN (1,2)` | `find({ a: { $in: [1, 2] } })` |
| `WHERE a LIKE 'x%'` | `find({ a: /^x/ })` |
| `WHERE a IS NULL` | `find({ a: null })` |
| `ORDER BY a DESC` | `.sort({ a: -1 })` |
| `LIMIT 10 OFFSET 20` | `.skip(20).limit(10)` |
| `SELECT COUNT(*)` | `countDocuments({})` |
| `SELECT DISTINCT a` | `distinct("a")` |
| `LIMIT 1` | `findOne()` |
| `EXPLAIN ANALYZE SELECT ...` | `find(...).explain("executionStats")` |

## Practice

1. Names and salaries of employees in Bangalore or Pune, highest salary first.
2. Employees who joined before 2020 **and** have `aws` in their skills.
3. Employees with at least one review rated 4 or more in 2024 (use `$elemMatch`).
4. Employees with no `bonus` field, showing only `name` and `dept`, without `_id`.
5. Page 2 of employees sorted by name, 2 per page.

## Clean up

**SQL**
```sql
DROP TABLE reviews; DROP TABLE employee_skills; DROP TABLE employees;
```

**MongoDB**
```js
db.employees.drop()
```
