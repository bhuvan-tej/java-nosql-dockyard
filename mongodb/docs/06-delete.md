# 06 · Delete (DELETE vs deleteOne / deleteMany)

Each example shows the **SQL** version first (PostgreSQL), then the **MongoDB** query to run in `mongosh` (see [00 · Connect](00-connect-with-mongosh.md)), then the **Output** `mongosh` prints.

**Setup:** in the `dockyard` database, run the `employees` sample data from [04 · Read, section 0](04-read.md#0-sample-data) (start from a fresh collection), plus the `logs` collection below.
The examples build on each other, so run them **in order**.

## 0. Extra sample data: logs

**SQL**
```sql
CREATE TABLE logs (id INT PRIMARY KEY, level VARCHAR(10), msg VARCHAR(50), username VARCHAR(30), at DATE);
INSERT INTO logs VALUES
  (1, 'info',  'login',      'alice', '2024-01-10'),
  (2, 'error', 'timeout',    'bob',   '2024-02-15'),
  (3, 'info',  'logout',     'alice', '2024-03-01'),
  (4, 'debug', 'cache miss', 'carol', '2025-01-05'),
  (5, 'error', 'db down',    'dave',  '2025-06-20'),
  (6, 'debug', 'retry',      NULL,    '2025-07-01'),
  (7, 'info',  'signup',     NULL,    '2025-08-15');
```

**MongoDB**
```js
db.logs.insertMany([
  { _id: 1, level: "info",  msg: "login",      user: "alice", at: ISODate("2024-01-10") },
  { _id: 2, level: "error", msg: "timeout",    user: "bob",   at: ISODate("2024-02-15") },
  { _id: 3, level: "info",  msg: "logout",     user: "alice", at: ISODate("2024-03-01") },
  { _id: 4, level: "debug", msg: "cache miss", user: "carol", at: ISODate("2025-01-05") },
  { _id: 5, level: "error", msg: "db down",    user: "dave",  at: ISODate("2025-06-20") },
  { _id: 6, level: "debug", msg: "retry",      user: null,    at: ISODate("2025-07-01") },
  { _id: 7, level: "info",  msg: "signup",                    at: ISODate("2025-08-15") }   // no user field
])
```
**Output**
```
{
  acknowledged: true,
  insertedIds: { '0': 1, '1': 2, '2': 3, '3': 4, '4': 5, '5': 6, '6': 7 }
}
```

## 1. deleteOne vs deleteMany

**SQL**
```sql
DELETE FROM employees WHERE id = 6;
DELETE FROM logs WHERE level = 'debug';
```

**MongoDB**
```js
db.employees.deleteOne({ _id: 6 })
// Frank is gone
```
**Output**
```
{ acknowledged: true, deletedCount: 1 }
```

```js
db.logs.deleteOne({ level: "error" })
// deletes only the FIRST match (_id 2); _id 5 is still there
```
**Output**
```
{ acknowledged: true, deletedCount: 1 }
```

```js
db.logs.deleteMany({ level: "debug" })
// _id 4 and 6
```
**Output**
```
{ acknowledged: true, deletedCount: 2 }
```

> `deleteOne` with a filter that matches several documents removes just one of them, and you don't control which. Use it with a unique filter such as `_id`, or use `findOneAndDelete` with a `sort` (section 5).

## 2. Delete with conditions (same filters as find)

Any filter that works in `find()` works in `deleteMany()`. **Run the `find` first** to see what you're about to delete.

**SQL**
```sql
DELETE FROM logs WHERE username IS NULL;
DELETE FROM logs WHERE at < DATE '2025-01-01';
DELETE FROM logs WHERE level = 'fatal';
```

**MongoDB**
```js
db.logs.deleteMany({ user: null })
// matches null OR missing: _id 7 (no user field). _id 6 had user: null but was already deleted
```
**Output**
```
{ acknowledged: true, deletedCount: 1 }
```

```js
db.logs.find({ at: { $lt: ISODate("2025-01-01") } }, { _id: 1, msg: 1 })
// preview first
```
**Output**
```
[ { _id: 1, msg: 'login' }, { _id: 3, msg: 'logout' } ]
```

```js
db.logs.deleteMany({ at: { $lt: ISODate("2025-01-01") } })
// _id 1 and 3
```
**Output**
```
{ acknowledged: true, deletedCount: 2 }
```

```js
db.logs.deleteMany({ level: "fatal" })
// nothing matched: not an error, just 0
```
**Output**
```
{ acknowledged: true, deletedCount: 0 }
```

```js
db.logs.countDocuments()
// only _id 5 is left
```
**Output**
```
1
```

## 3. Arrays and nested fields

**SQL**
```sql
-- employees with no skills = no rows in the child table
DELETE FROM employees e WHERE NOT EXISTS (SELECT 1 FROM employee_skills s WHERE s.employee_id = e.id);
```

**MongoDB**
```js
db.employees.deleteMany({ skills: { $size: 0 } })
// Dave
```
**Output**
```
{ acknowledged: true, deletedCount: 1 }
```

## 4. Delete everything vs drop

| SQL | MongoDB | Keeps |
|---|---|---|
| `DELETE FROM logs;` / `TRUNCATE logs;` | `db.logs.deleteMany({})` | Collection and its indexes |
| `DROP TABLE logs;` | `db.logs.drop()` | Nothing; the collection and indexes are gone |
| `DROP DATABASE dockyard;` | `db.dropDatabase()` | Nothing |

**SQL**
```sql
DELETE FROM logs;
DROP TABLE logs;
```

**MongoDB**
```js
db.logs.deleteMany({})
// empty filter = every document
```
**Output**
```
{ acknowledged: true, deletedCount: 1 }
```

```js
db.logs.drop()
```
**Output**
```
true
```

> On a big collection, `drop()` is much faster than `deleteMany({})`, which removes documents one by one. Like SQL `TRUNCATE` vs `DELETE`.

## 5. findOneAndDelete: delete and return the document

**SQL**
```sql
DELETE FROM employees WHERE dept = 'Sales' RETURNING name, salary;

-- delete the lowest-paid employee: needs a subquery in SQL
DELETE FROM employees WHERE id = (SELECT id FROM employees ORDER BY salary ASC LIMIT 1) RETURNING name, salary;
```

**MongoDB**
```js
db.employees.findOneAndDelete({ dept: "Sales" }, { projection: { _id: 0, name: 1, salary: 1 } })
// Carol: Dave was already deleted, so she's the only one left in Sales
```
**Output**
```
{ name: 'Carol', salary: 70000 }
```

```js
db.employees.findOneAndDelete({}, { sort: { salary: 1 }, projection: { _id: 0, name: 1, salary: 1 } })
// sort decides WHICH document gets deleted: the lowest salary
```
**Output**
```
{ name: 'Eve', salary: 60000 }
```

## 6. Soft delete: mark instead of remove

Common in both worlds when you need history or undo.

**SQL**
```sql
ALTER TABLE employees ADD COLUMN deleted_at TIMESTAMP;
UPDATE employees SET deleted_at = NOW() WHERE id = 2;
SELECT name FROM employees WHERE deleted_at IS NULL;
```

**MongoDB**
```js
db.employees.updateOne({ _id: 2 }, { $set: { deletedAt: new Date() } })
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
db.employees.find({ deletedAt: { $exists: false } }, { _id: 0, name: 1 })
// only "active" employees
```
**Output**
```
[ { name: 'Alice' } ]
```

## 7. Auto-delete with a TTL index

SQL has no built-in equivalent; you'd schedule a cron job. MongoDB can expire documents automatically.

**SQL**
```sql
-- run periodically (cron / pg_cron)
DELETE FROM sessions WHERE created_at < NOW() - INTERVAL '1 hour';
```

**MongoDB**
```js
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })
// documents are removed ~1 hour after their createdAt (a background job runs every 60 seconds)
```
**Output**
```
createdAt_1
```

```js
db.sessions.insertOne({ _id: "s1", user: "alice", createdAt: new Date() })
```
**Output**
```
{ acknowledged: true, insertedId: 's1' }
```

> The TTL field must hold a **date**, or an array of dates. Documents without that field never expire.

## 8. Good to know

| | SQL | MongoDB |
|---|---|---|
| Delete matching rows/documents | `DELETE ... WHERE` | `deleteMany(filter)` |
| Forgetting `WHERE` / filter | Deletes everything | `deleteMany({})` deletes everything. `deleteMany()` with no argument is an **error**, as a safety net |
| Related rows | `FOREIGN KEY ... ON DELETE CASCADE` | **No cascade.** Delete related documents yourself, or embed them so they go with the parent |
| Multi-row delete | Atomic (one statement) | `deleteMany` is **not** all-or-nothing; use a transaction if needed |
| Undo | `ROLLBACK` inside a transaction | Only inside a transaction; otherwise gone. Back up before big deletes |
| Free disk space | `VACUUM` | Space is reused internally; `drop()` releases it immediately |

## 9. Cheat sheet

| SQL | MongoDB |
|---|---|
| `DELETE FROM t WHERE id = 1` | `deleteOne({ _id: 1 })` |
| `DELETE FROM t WHERE a = 'x'` | `deleteMany({ a: "x" })` |
| `DELETE FROM t WHERE a IS NULL` | `deleteMany({ a: null })` |
| `DELETE FROM t WHERE d < '2025-01-01'` | `deleteMany({ d: { $lt: ISODate("2025-01-01") } })` |
| `DELETE FROM t` / `TRUNCATE t` | `deleteMany({})` |
| `DROP TABLE t` | `db.t.drop()` |
| `DROP DATABASE d` | `db.dropDatabase()` |
| `DELETE ... RETURNING *` | `findOneAndDelete(filter)` |
| Cron `DELETE ... WHERE created_at < NOW() - INTERVAL ...` | TTL index `{ expireAfterSeconds: n }` |

## Practice

1. Re-insert the `logs` data and delete all `error` logs from 2025 only.
2. Delete logs whose `user` field is **explicitly** `null` but keep those where it's missing (hint: `$type`).
3. Delete the employee who joined most recently, and print their name.
4. Create a TTL index that removes `logs` 30 days after `at`. Which of the sample logs would be removed right away?

## Reset

**SQL**
```sql
DROP TABLE logs; DROP TABLE sessions; DROP TABLE employees;
```

**MongoDB**
```js
db.employees.drop()
db.logs.drop()
db.sessions.drop()
// then re-run 04 · Read, section 0 to start fresh
```
