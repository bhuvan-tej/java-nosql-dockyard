# 03 · Insert

Each example shows the **SQL** version first (PostgreSQL syntax, with MySQL noted where it differs), then the **MongoDB** query, then the **Output** `mongosh` prints.
Run the MongoDB queries in `mongosh` (see [00 · Connect](00-connect-with-mongosh.md)). Everything goes into `dockyard.users`.
Generated `ObjectId`s and dates in your output will differ from the ones shown.

**SQL**
```sql
-- SQL needs the table to exist first
CREATE TABLE users (
  id         VARCHAR(24) PRIMARY KEY,
  name       VARCHAR(100),
  email      VARCHAR(100),
  age        INT,
  created_at TIMESTAMP
);
```

**MongoDB**
```js
use dockyard
// no CREATE needed: the database and collection are created on the first insert
```

## 1. insertOne

**SQL**
```sql
INSERT INTO users (name, email, age) VALUES ('Grace Hopper', 'grace@insert.demo', 45);
```

**MongoDB**
```js
db.users.insertOne({ name: "Grace Hopper", email: "grace@insert.demo", age: 45 })
```
**Output**
```
{
  acknowledged: true,
  insertedId: ObjectId('6b072a9cfc1b4c6cffd1cb1f')
}
```

## 2. `_id`: generated or your own

- Every document **must** have a unique `_id`, and it is always indexed. It's the equivalent of a **PRIMARY KEY**.
- If you omit it, MongoDB generates an **ObjectId**: 12 bytes made of a timestamp, a random value and a counter. It's roughly time-ordered, like an auto-increment id but globally unique.
- You can supply your own `_id` of any type except an array.

**SQL**
```sql
-- explicit primary key
INSERT INTO users (id, name, email, age) VALUES ('user-1001', 'Linus', 'linus@insert.demo', 30);

-- generated key: SERIAL / IDENTITY (PostgreSQL), AUTO_INCREMENT (MySQL)
-- id SERIAL PRIMARY KEY  ->  INSERT ... RETURNING id;
```

**MongoDB**
```js
db.users.insertOne({ _id: "user-1001", name: "Linus", email: "linus@insert.demo", age: 30 })
```
**Output**
```
{ acknowledged: true, insertedId: 'user-1001' }
```

```js
db.users.findOne({ email: "grace@insert.demo" })._id.getTimestamp()
// creation time is embedded in the ObjectId
```
**Output**
```
ISODate('2026-11-25T18:36:12.000Z')
```

## 3. insertMany

**SQL**
```sql
INSERT INTO users (name, email, age) VALUES
  ('Alan Turing',    'alan@insert.demo',    41),
  ('Barbara Liskov', 'barbara@insert.demo', 38);
```

**MongoDB**
```js
db.users.insertMany([
  { name: "Alan Turing",    email: "alan@insert.demo",    age: 41 },
  { name: "Barbara Liskov", email: "barbara@insert.demo", age: 38 }
])
// }
```
**Output**
```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6b072a9ca8a89feb80b514e4'),
    '1': ObjectId('6b072a9ca8a89feb80b514e5')
  }
}
```

## 4. Flexible schema: nested documents and arrays

Documents in the same collection don't need the same fields, and values can be objects or arrays.
In SQL the same data needs extra tables (or an `ALTER TABLE`) and JOINs.

**SQL**
```sql
CREATE TABLE addresses (user_id VARCHAR(24) REFERENCES users(id), city VARCHAR(50), zip VARCHAR(10));
CREATE TABLE skills    (user_id VARCHAR(24) REFERENCES users(id), skill VARCHAR(50));

INSERT INTO users     (id, name, email, age) VALUES ('user-m', 'Margaret Hamilton', 'margaret@insert.demo', 33);
INSERT INTO addresses (user_id, city, zip)   VALUES ('user-m', 'Boston', '02139');
INSERT INTO skills    (user_id, skill)       VALUES ('user-m', 'apollo'), ('user-m', 'software-engineering');

SELECT u.* FROM users u JOIN addresses a ON a.user_id = u.id WHERE a.city = 'Boston';
SELECT u.* FROM users u JOIN skills s    ON s.user_id = u.id WHERE s.skill = 'apollo';
```

**MongoDB**
```js
db.users.insertOne({
  name: "Margaret Hamilton", email: "margaret@insert.demo", age: 33,
  address: { city: "Boston", zip: "02139" },     // embedded document
  skills: ["apollo", "software-engineering"]     // array
})
```
**Output**
```
{
  acknowledged: true,
  insertedId: ObjectId('6b072a9de267ed8705fad57a')
}
```

```js
db.users.find({ "address.city": "Boston" })      // query a nested field (dot notation, quoted)
```
**Output**
```
[
  {
    _id: ObjectId('6b072a9de267ed8705fad57a'),
    name: 'Margaret Hamilton',
    email: 'margaret@insert.demo',
    age: 33,
    address: { city: 'Boston', zip: '02139' },
    skills: [ 'apollo', 'software-engineering' ]
  }
]
```

```js
db.users.find({ skills: "apollo" })              // matches if the array contains "apollo"
```
**Output**
```
[
  {
    _id: ObjectId('6b072a9de267ed8705fad57a'),
    name: 'Margaret Hamilton',
    email: 'margaret@insert.demo',
    age: 33,
    address: { city: 'Boston', zip: '02139' },
    skills: [ 'apollo', 'software-engineering' ]
  }
]
```

## 5. Duplicate `_id`: insert fails, upsert overwrites

**SQL**
```sql
INSERT INTO users (id, name, email, age) VALUES ('user-2001', 'Ken', 'ken@insert.demo', 50);

INSERT INTO users (id, name) VALUES ('user-2001', 'Ken Again');
-- ERROR: duplicate key value violates unique constraint "users_pkey"

-- insert or overwrite (PostgreSQL)
INSERT INTO users (id, name, email, age) VALUES ('user-2001', 'Ken Thompson', 'ken@insert.demo', 51)
ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name, email = EXCLUDED.email, age = EXCLUDED.age;
-- MySQL: ... ON DUPLICATE KEY UPDATE name = VALUES(name), ...   or   REPLACE INTO users ...
```

**MongoDB**
```js
db.users.insertOne({ _id: "user-2001", name: "Ken", email: "ken@insert.demo", age: 50 })
```
**Output**
```
{ acknowledged: true, insertedId: 'user-2001' }
```

```js
db.users.insertOne({ _id: "user-2001", name: "Ken Again" })
```
**Output**
```
Uncaught MongoServerError: E11000 duplicate key error collection: dockyard.users index: _id_ dup key: { _id: "user-2001" }
```

```js
// insert or overwrite: replaces the whole document if _id exists, inserts if not
db.users.replaceOne(
  { _id: "user-2001" },
  { name: "Ken Thompson", email: "ken@insert.demo", age: 51 },
  { upsert: true }
)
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

## 6. Ordered vs unordered insertMany

When one row/document in a batch fails (e.g. duplicate key):

| | SQL | MongoDB |
|---|---|---|
| Default | The whole statement fails; **nothing** is inserted (atomic) | `ordered: true`: stops at the first error. Documents **before** it are kept. |
| Skip bad rows | `ON CONFLICT DO NOTHING` (PostgreSQL), `INSERT IGNORE` (MySQL) | `ordered: false`: skips failing documents, inserts **all the others** |

**SQL**
```sql
INSERT INTO users (id, email) VALUES ('o-1', 'o1@insert.demo'), ('o-1', 'o1@insert.demo'), ('o-2', 'o2@insert.demo');
-- ERROR: duplicate key ... -> inserted: nothing

INSERT INTO users (id, email) VALUES ('u-1', 'u1@insert.demo'), ('u-1', 'u1@insert.demo'), ('u-2', 'u2@insert.demo')
ON CONFLICT (id) DO NOTHING;
-- inserted: u-1 and u-2
```

**MongoDB**
```js
db.users.insertMany([
  { _id: "o-1", email: "o1@insert.demo" },
  { _id: "o-1", email: "o1@insert.demo" },       // duplicate -> error
  { _id: "o-2", email: "o2@insert.demo" }        // never inserted
])
// inserted: o-1 only   (unlike SQL, the earlier insert is NOT rolled back)
```
**Output**
```
Uncaught:

MongoBulkWriteError: E11000 duplicate key error collection: dockyard.users index: _id_ dup key: { _id: "o-1" }
Result: BulkWriteResult {
  insertedCount: 1,
  matchedCount: 0,
  modifiedCount: 0,
  deletedCount: 0,
  upsertedCount: 0,
  upsertedIds: {},
  insertedIds: { '0': 'o-1' }
}
Write Errors: [
  WriteError {
    err: {
      index: 1,
      code: 11000,
      errmsg: 'E11000 duplicate key error collection: dockyard.users index: _id_ dup key: { _id: "o-1" }',
      errInfo: undefined,
      op: { _id: 'o-1', email: 'o1@insert.demo' }
    }
  }
]
```

```js
db.users.insertMany([
  { _id: "u-1", email: "u1@insert.demo" },
  { _id: "u-1", email: "u1@insert.demo" },       // duplicate -> skipped
  { _id: "u-2", email: "u2@insert.demo" }        // still inserted
], { ordered: false })
// inserted: u-1 and u-2
```
**Output**
```
Uncaught:

MongoBulkWriteError: E11000 duplicate key error collection: dockyard.users index: _id_ dup key: { _id: "u-1" }
Result: BulkWriteResult {
  insertedCount: 2,
  matchedCount: 0,
  modifiedCount: 0,
  deletedCount: 0,
  upsertedCount: 0,
  upsertedIds: {},
  insertedIds: { '0': 'u-1', '2': 'u-2' }
}
Write Errors: [
  WriteError {
    err: {
      index: 1,
      code: 11000,
      errmsg: 'E11000 duplicate key error collection: dockyard.users index: _id_ dup key: { _id: "u-1" }',
      errInfo: undefined,
      op: { _id: 'u-1', email: 'u1@insert.demo' }
    }
  }
]
```

## 7. Dates

**SQL**
```sql
INSERT INTO users (name, email, created_at) VALUES ('Dated', 'dated@insert.demo', NOW());
```

**MongoDB**
```js
db.users.insertOne({ name: "Dated", email: "dated@insert.demo", createdAt: new Date() })
// stored as an ISODate: use real dates instead of strings so you can range-query and sort them
```
**Output**
```
{
  acknowledged: true,
  insertedId: ObjectId('6b072a9f36eb0e999eab468c')
}
```

## 8. Good to know

| | SQL | MongoDB |
|---|---|---|
| Table/collection must exist | Yes (`CREATE TABLE`) | No, it's created on first insert |
| Schema | Fixed columns | Each document can differ |
| Multi-row insert | Atomic | Not all-or-nothing; use a transaction if you need that |
| Single row/document insert | Atomic | Atomic |
| Max size | Per column type | 16 MB per document |

## 9. Check and clean up

**SQL**
```sql
SELECT * FROM users WHERE email LIKE '%@insert.demo';
SELECT COUNT(*) FROM users WHERE email LIKE '%@insert.demo';
DELETE FROM users WHERE email LIKE '%@insert.demo';
```

**MongoDB**
```js
db.users.find({ email: /@insert\.demo$/ })           // everything inserted in this lesson
```
**Output**
```
[
  {
    _id: ObjectId('6b072a9cfc1b4c6cffd1cb1f'),
    name: 'Grace Hopper',
    email: 'grace@insert.demo',
    age: 45
  },
  {
    _id: 'user-1001',
    name: 'Linus',
    email: 'linus@insert.demo',
    age: 30
  },
  {
    _id: ObjectId('6b072a9ca8a89feb80b514e4'),
    name: 'Alan Turing',
    email: 'alan@insert.demo',
    age: 41
  },
  {
    _id: ObjectId('6b072a9ca8a89feb80b514e5'),
    name: 'Barbara Liskov',
    email: 'barbara@insert.demo',
    age: 38
  },
  {
    _id: ObjectId('6b072a9de267ed8705fad57a'),
    name: 'Margaret Hamilton',
    email: 'margaret@insert.demo',
    age: 33,
    address: { city: 'Boston', zip: '02139' },
    skills: [ 'apollo', 'software-engineering' ]
  },
  {
    _id: 'user-2001',
    name: 'Ken Thompson',
    email: 'ken@insert.demo',
    age: 51
  },
  { _id: 'o-1', email: 'o1@insert.demo' },
  { _id: 'u-1', email: 'u1@insert.demo' },
  { _id: 'u-2', email: 'u2@insert.demo' },
  {
    _id: ObjectId('6b072a9f36eb0e999eab468c'),
    name: 'Dated',
    email: 'dated@insert.demo',
    createdAt: ISODate('2026-11-25T18:36:15.121Z')
  }
]
```

```js
db.users.countDocuments({ email: /@insert\.demo$/ })
```
**Output**
```
10
```

```js
db.users.deleteMany({ email: /@insert\.demo$/ })     // clean up
```
**Output**
```
{ acknowledged: true, deletedCount: 10 }
```

## Practice

1. Insert yourself with a nested `address` and a `skills` array. Write down how many SQL tables the same data would need.
2. Insert 3 users in one `insertMany`, with one duplicate `_id` in the middle. Try it with and without `ordered: false`, compare the results with `countDocuments`, and compare that with the SQL behaviour.
3. Insert a document with a custom `_id` that's a number (`_id: 42`), then find it with `db.users.findOne({ _id: 42 })`.
