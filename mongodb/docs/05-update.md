# 05 · Update (UPDATE vs updateOne / updateMany)

Each example shows the **SQL** version first (PostgreSQL), then the **MongoDB** query to run in `mongosh` (see [00 · Connect](00-connect-with-mongosh.md)).

**Setup:** start from a fresh `employees` collection by running the sample data in [04 · Read, section 0](04-read.md#0-sample-data).
The examples build on each other, so run them **in order**. The comments show the expected result.

## 1. updateOne vs updateMany

**SQL**
```sql
UPDATE employees SET salary = 100000 WHERE id = 2;           -- may touch 0..n rows; here 1 (id is the PK)
UPDATE employees SET region = 'West' WHERE dept = 'Sales';   -- every matching row
```

**MongoDB**
```js
db.employees.updateOne({ _id: 2 }, { $set: { salary: 100000 } })
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

```js
db.employees.updateMany({ dept: "Sales" }, { $set: { region: "West" } })
// Carol, Dave; "region" is a new field, no ALTER TABLE needed
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 2,
  modifiedCount: 2,
  upsertedCount: 0
}
```

```js
db.employees.updateOne({ _id: 2 }, { $set: { salary: 100000 } })
// value already 100000, nothing changed
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 0,
  upsertedCount: 0
}
```

| | SQL | MongoDB |
|---|---|---|
| Update one row | `WHERE` on a unique key | `updateOne`: updates only the **first** match, even if many match |
| Update many rows | `UPDATE ... WHERE` | `updateMany` |
| Result | "UPDATE n" | `matchedCount` (found) and `modifiedCount` (actually changed) |

## 2. $set: several fields and nested fields

**SQL**
```sql
UPDATE employees SET city = 'Mysore', title = 'Senior Associate' WHERE id = 4;
```

**MongoDB**
```js
db.employees.updateOne({ _id: 4 }, { $set: { "address.city": "Mysore", title: "Senior Associate" } })
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

> `{ $set: { address: { city: "Mysore" } } }` would replace the **whole** `address` object and lose `pin`. Use dot notation to change a single nested field.

## 3. $unset: remove a field

**SQL**
```sql
UPDATE employees SET region = NULL WHERE dept = 'Sales';   -- the column stays, the value becomes NULL
ALTER TABLE employees DROP COLUMN region;                  -- remove the column for every row
```

**MongoDB**
```js
db.employees.updateMany({ dept: "Sales" }, { $unset: { region: "" } })
// the field is gone from those documents; the value "" is ignored
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 2,
  modifiedCount: 2,
  upsertedCount: 0
}
```

## 4. $inc and $mul: arithmetic

**SQL**
```sql
UPDATE employees SET salary = salary + 5000 WHERE dept = 'Engineering';
UPDATE employees SET salary = salary * 1.5  WHERE id = 5;
```

**MongoDB**
```js
db.employees.updateMany({ dept: "Engineering" }, { $inc: { salary: 5000 } })
// Alice 125000, Bob 105000, Frank 155000
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 3,
  modifiedCount: 3,
  upsertedCount: 0
}
```

```js
db.employees.updateOne({ _id: 5 }, { $mul: { salary: 1.5 } })
// Eve 90000
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

> Use `$inc: { salary: -5000 }` to decrement. If the field is missing, `$inc` creates it with the given value.
> Numbers are doubles by default, e.g. `100000 * 1.1 = 110000.00000000001`. For money, store `NumberDecimal("110000.00")`, the equivalent of SQL `DECIMAL`.

## 5. $min / $max: only update if smaller/larger

**SQL**
```sql
UPDATE employees SET salary = GREATEST(salary, 80000) WHERE id = 3;
UPDATE employees SET salary = LEAST(salary, 90000)    WHERE id = 3;
```

**MongoDB**
```js
db.employees.updateOne({ _id: 3 }, { $max: { salary: 80000 } })
// Carol 70000 -> 80000
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

```js
db.employees.updateOne({ _id: 3 }, { $min: { salary: 90000 } })
// 80000 is already smaller than 90000
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 0,
  upsertedCount: 0
}
```

## 6. $rename: rename a field

**SQL**
```sql
ALTER TABLE employees RENAME COLUMN bonus TO annual_bonus;
```

**MongoDB**
```js
db.employees.updateMany({}, { $rename: { bonus: "annualBonus" } })
// only Alice and Frank had a bonus field
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 6,
  modifiedCount: 2,
  upsertedCount: 0
}
```

## 7. $currentDate: set a timestamp

**SQL**
```sql
UPDATE employees SET updated_at = NOW() WHERE id = 1;
```

**MongoDB**
```js
db.employees.updateOne({ _id: 1 }, { $currentDate: { updatedAt: true } })
// or $set: { updatedAt: new Date() }
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

## 8. Arrays

In SQL, array values live in child tables, so "updating an array" means INSERTing, DELETEing or UPDATEing rows in those tables.

### Add elements: $push / $addToSet

**SQL**
```sql
INSERT INTO employee_skills (employee_id, skill) VALUES (4, 'excel');
INSERT INTO employee_skills (employee_id, skill) VALUES (4, 'sql'), (4, 'python');
-- add only if not present (needs UNIQUE (employee_id, skill))
INSERT INTO employee_skills (employee_id, skill) VALUES (4, 'sql') ON CONFLICT DO NOTHING;
```

**MongoDB**
```js
db.employees.updateOne({ _id: 4 }, { $push: { skills: "excel" } })
// Dave skills: [ "excel" ]
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

```js
db.employees.updateOne({ _id: 4 }, { $push: { skills: { $each: ["sql", "python"] } } })
// Dave skills: [ "excel", "sql", "python" ]
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

```js
db.employees.updateOne({ _id: 4 }, { $addToSet: { skills: "sql" } })
// "sql" is already there; $addToSet never adds duplicates
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 0,
  upsertedCount: 0
}
```

### Remove elements: $pull / $pop

**SQL**
```sql
DELETE FROM employee_skills WHERE skill = 'java';
-- removing "the last element" has no direct SQL equivalent: rows have no order without an ORDER BY column
```

**MongoDB**
```js
db.employees.updateMany({}, { $pull: { skills: "java" } })
// removed from Alice and Bob
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 6,
  modifiedCount: 2,
  upsertedCount: 0
}
```

```js
db.employees.updateOne({ _id: 4 }, { $pop: { skills: 1 } })
// Dave skills: [ "excel", "sql" ]        (1 = remove last, -1 = remove first)
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### Update elements inside an array: `$`, `$[]`, `$[name]`

**SQL**
```sql
UPDATE reviews SET rating = 4 WHERE employee_id = 2 AND year = 2023;   -- one matching element
UPDATE reviews SET final = TRUE;                                       -- every element
UPDATE reviews SET rating = 5 WHERE year = 2024 AND rating < 5;        -- elements matching a condition
```

**MongoDB**
```js
// $  = the FIRST element that matched the filter
db.employees.updateOne({ _id: 2, "reviews.year": 2023 }, { $set: { "reviews.$.rating": 4 } })
// Bob reviews: [ { year: 2023, rating: 4 }, { year: 2024, rating: 5 } ]
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

```js
// $[] = ALL elements
db.employees.updateMany({ reviews: { $exists: true } }, { $set: { "reviews.$[].final": true } })
// Alice, Bob, Frank
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 3,
  modifiedCount: 3,
  upsertedCount: 0
}
```

```js
// $[r] + arrayFilters = elements matching a condition
db.employees.updateMany(
  { "reviews.year": 2024 },
  { $set: { "reviews.$[r].rating": 5 } },
  { arrayFilters: [ { "r.year": 2024, "r.rating": { $lt: 5 } } ] }
)
// Alice and Frank's 2024 ratings 4 -> 5; Bob's was already 5
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 3,
  modifiedCount: 2,
  upsertedCount: 0
}
```

## 9. Upsert: update, or insert if missing

**SQL**
```sql
INSERT INTO employees (id, name, dept, salary) VALUES (7, 'Grace', 'Engineering', 110000)
ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name, dept = EXCLUDED.dept, salary = EXCLUDED.salary;

-- some columns only on insert, others always
INSERT INTO employees (id, name, dept, salary, joined) VALUES (8, 'Heidi', 'HR', 90000, NOW())
ON CONFLICT (id) DO UPDATE SET salary = EXCLUDED.salary;
```

**MongoDB**
```js
db.employees.updateOne({ _id: 7 }, { $set: { name: "Grace", dept: "Engineering", salary: 110000 } }, { upsert: true })
// inserted
```
**Output**
```
{
  acknowledged: true,
  insertedId: 7,
  matchedCount: 0,
  modifiedCount: 0,
  upsertedCount: 1
}
```

```js
db.employees.updateOne({ _id: 7 }, { $set: { name: "Grace", dept: "Engineering", salary: 110000 } }, { upsert: true })
// exists and unchanged
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 0,
  upsertedCount: 0
}
```

```js
db.employees.updateOne(
  { _id: 8 },
  { $set: { salary: 90000 }, $setOnInsert: { name: "Heidi", dept: "HR", joined: new Date() } },
  { upsert: true }
)
// $setOnInsert fields are written only when inserting
```
**Output**
```
{
  acknowledged: true,
  insertedId: 8,
  matchedCount: 0,
  modifiedCount: 0,
  upsertedCount: 1
}
```

> On an upsert insert, the equality fields from the filter (`_id: 8`) are copied into the new document.

## 10. replaceOne: replace the whole document

**SQL**
```sql
-- SQL has no "replace row" for a fixed schema: columns you don't set keep their values (or use DELETE + INSERT)
UPDATE employees SET name = 'Grace Hopper', dept = 'Engineering', salary = NULL WHERE id = 7;
```

**MongoDB**
```js
db.employees.replaceOne({ _id: 7 }, { name: "Grace Hopper", dept: "Engineering" })
// salary is GONE: everything except _id is replaced
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

```js
db.employees.updateOne({ _id: 7 }, { name: "Grace Hopper" })
// forgot $set
```
**Output**
```
Uncaught MongoInvalidArgumentError: Update document requires atomic operators
```

## 11. findOneAndUpdate: update and return the document

**SQL**
```sql
UPDATE employees SET salary = salary + 1000 WHERE id = 3 RETURNING name, salary;
```

**MongoDB**
```js
db.employees.findOneAndUpdate(
  { _id: 3 },
  { $inc: { salary: 1000 } },
  { returnDocument: "after", projection: { _id: 0, name: 1, salary: 1 } }
)
// returnDocument: "before" returns the old version
```
**Output**
```
{ name: 'Carol', salary: 81000 }
```

## 12. Update from other fields (aggregation pipeline)

Pass an **array** as the update to compute values from other fields of the same document.

**SQL**
```sql
UPDATE employees SET total_comp = salary + COALESCE(annual_bonus, 0);
```

**MongoDB**
```js
db.employees.updateMany({}, [
  { $set: { totalComp: { $add: ["$salary", { $ifNull: ["$annualBonus", 0] }] } } }
])
```
**Output**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 8,
  modifiedCount: 8,
  upsertedCount: 0
}
```

```js
db.employees.find({ _id: { $in: [1, 6] } }, { _id: 0, name: 1, totalComp: 1 })
```
**Output**
```
[
  { name: 'Alice', totalComp: 140000 },
  { name: 'Frank', totalComp: 165000 }
]
```

## 13. Good to know

| | SQL | MongoDB |
|---|---|---|
| Single row/document update | Atomic | Atomic, including all its nested fields and arrays |
| Multi-row update | Atomic (one statement) | `updateMany` is **not** all-or-nothing; use a transaction if needed |
| Change the primary key | Allowed | `_id` is **immutable** (error) |
| New column/field | `ALTER TABLE` first | Just `$set` it |
| Forgetting `WHERE` / filter | Updates every row | `{}` updates every document, so be careful there too |

## 14. Cheat sheet

| SQL | MongoDB |
|---|---|
| `UPDATE t SET a = 1 WHERE ...` | `updateOne/updateMany({...}, { $set: { a: 1 } })` |
| `SET a = NULL` / `DROP COLUMN` | `$unset: { a: "" }` |
| `SET a = a + 1` | `$inc: { a: 1 }` |
| `SET a = a * 2` | `$mul: { a: 2 }` |
| `SET a = GREATEST(a, 5)` | `$max: { a: 5 }` |
| `RENAME COLUMN a TO b` | `$rename: { a: "b" }` |
| `SET updated_at = NOW()` | `$currentDate: { updatedAt: true }` |
| Child table `INSERT` | `$push` / `$addToSet` |
| Child table `DELETE` | `$pull` / `$pop` |
| Child table `UPDATE ... WHERE` | `"arr.$[x].f"` + `arrayFilters` |
| `INSERT ... ON CONFLICT DO UPDATE` | `{ upsert: true }` (+ `$setOnInsert`) |
| `UPDATE ... RETURNING *` | `findOneAndUpdate(..., { returnDocument: "after" })` |
| `SET c = a + b` | `updateMany({}, [ { $set: { c: { $add: ["$a", "$b"] } } } ])` |

## Practice

1. Give everyone in `Sales` a 10% raise. Check the result for floating-point noise.
2. Add the skill `"mongodb"` to every Engineering employee without creating duplicates.
3. Move everyone in Bangalore to `"Bengaluru"` (nested field).
4. Upsert an employee with `_id: 9`, and set `createdAt` only on insert.
5. Increment Bob's salary by 2000 and return only his new salary.

## Reset

**SQL**
```sql
DROP TABLE reviews; DROP TABLE employee_skills; DROP TABLE employees;
```

**MongoDB**
```js
db.employees.drop()      // then re-run 04 · Read, section 0 to start fresh
```
