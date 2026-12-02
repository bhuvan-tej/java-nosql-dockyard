# 08 · Must-Know MongoDB (FAQ and Interview Prep)

The remaining core topics in one place: **data modeling, aggregation, indexing, transactions, replication and sharding**, plus quick FAQs and rapid-fire interview questions.
As in the lessons, the **SQL** version comes first, then **MongoDB**, then the **Output** `mongosh` prints.

**Setup:** start from a fresh `employees` collection by running the sample data in [04 · Read, section 0](04-read.md#0-sample-data).

---

## 1. Data modeling

### Q: Embed or reference?

The rule: **data that's read together is stored together.** Design around your queries, not your entities.

| Relationship | Pattern | Example |
|---|---|---|
| One-to-few, always read with the parent | **Embed** | `address`, `skills`, `reviews` inside an employee |
| One-to-many (hundreds+) | **Reference** the parent from the child | `orders` each store `customerId` |
| One-to-squillions (unbounded) | **Reference** the parent, never an array | `logs` each store `serverId` |
| Many-to-many | **Array of ids** on one or both sides | `projects.members: [1, 2, 6]` ([07 · Joins](07-joins.md#8-many-to-many)) |
| Shared data that changes often | **Reference** | department name and floor |

### Q: What are the limits and anti-patterns?

- A document can be at most **16 MB**, nested at most 100 levels deep.
- **Unbounded arrays** (e.g. every comment ever, inside a post) are the classic anti-pattern: the document keeps growing and every update rewrites it. Use a separate collection instead.
- Too many collections or `$lookup`s on every read usually means you modeled it like SQL. Embed more.

### Q: Common schema design patterns?

| Pattern | Idea | SQL analogy |
|---|---|---|
| **Subset** | Embed only the latest N items (e.g. 10 newest reviews), keep the rest in another collection | Cache table |
| **Computed** | Store precomputed values (`totalComp`, `reviewCount`) and update them on write | Materialized column |
| **Bucket** | Group time-series readings into one document per hour/day | Partitioned table |
| **Extended reference** | Copy the few fields you always need (e.g. `customerName`) next to the reference | Denormalized column |
| **Polymorphic** | Different shapes in one collection, with a `type` field | Single-table inheritance |

### Q: MongoDB is schemaless. Can I still enforce a schema?

Yes. Attach a `$jsonSchema` **validator** to the collection.

**SQL**
```sql
CREATE TABLE wallets (
  id      SERIAL PRIMARY KEY,
  owner   VARCHAR(50) NOT NULL,
  balance NUMERIC     NOT NULL CHECK (balance >= 0),
  type    VARCHAR(10) CHECK (type IN ('savings', 'current'))
);
INSERT INTO wallets (owner, balance, type) VALUES ('alice', 100, 'savings');
INSERT INTO wallets (owner, balance) VALUES ('bob', -5);
-- ERROR: new row violates check constraint "wallets_balance_check"
```

**MongoDB**
```js
db.createCollection("wallets", { validator: { $jsonSchema: {
  bsonType: "object",
  required: ["owner", "balance"],
  properties: {
    owner:   { bsonType: "string" },
    balance: { bsonType: ["int", "long", "double", "decimal"], minimum: 0 },
    type:    { enum: ["savings", "current"] }
  }
} } })
```
**Output**
```
{ ok: 1 }
```

```js
db.wallets.insertOne({ owner: "alice", balance: 100, type: "savings" })
```
**Output**
```
{
  acknowledged: true,
  insertedId: ObjectId('6b0d7923151c8ad4fa16dd4e')
}
```

```js
db.wallets.insertOne({ owner: "bob", balance: -5 })
```
**Output**
```
Uncaught:
MongoServerError: Document failed validation
Additional information: {
  failingDocumentId: ObjectId('6b0d792315eb3f7e2c06b3ae'),
  details: {
    operatorName: '$jsonSchema',
    schemaRulesNotSatisfied: [
      {
        operatorName: 'properties',
        propertiesNotSatisfied: [
          {
            propertyName: 'balance',
            details: [
              {
                operatorName: 'minimum',
                specifiedAs: { minimum: 0 },
                reason: 'comparison failed',
                consideredValue: -5
              }
            ]
          }
        ]
      }
    ]
  }
}
```

> `validationAction: "warn"` logs violations instead of rejecting them. `validationLevel: "moderate"` skips existing invalid documents. Both help when adding a schema to old data.

---

## 2. Aggregation

### Q: What is the aggregation pipeline?

A list of **stages**. Each stage transforms the documents and passes them on. It's MongoDB's answer to `GROUP BY`, `JOIN`, `HAVING` and computed columns.

| SQL clause (logical order) | Stage |
|---|---|
| `FROM ... JOIN` | `$lookup` (+ `$unwind`) |
| `WHERE` | `$match` |
| `GROUP BY` + aggregates | `$group` |
| `HAVING` | `$match` after `$group` |
| `SELECT` (computed columns) | `$project` / `$addFields` |
| `ORDER BY` | `$sort` |
| `OFFSET` / `LIMIT` | `$skip` / `$limit` |

Unlike SQL, **you choose the order**, and stages can repeat. All stages and operators are listed in the [operators reference](operators-reference.md#9-aggregation-stages).

### Q: Write GROUP BY ... HAVING ... ORDER BY

**SQL**
```sql
SELECT dept, COUNT(*) AS n, AVG(salary) AS avg_salary, MAX(salary) AS top
FROM employees
WHERE age > 25
GROUP BY dept
HAVING COUNT(*) > 1
ORDER BY avg_salary DESC;
```

**MongoDB**
```js
db.employees.aggregate([
  { $match: { age: { $gt: 25 } } },
  { $group: { _id: "$dept", n: { $sum: 1 }, avgSalary: { $avg: "$salary" }, top: { $max: "$salary" } } },
  { $match: { n: { $gt: 1 } } },
  { $sort: { avgSalary: -1 } }
])
```
**Output**
```
[
  {
    _id: 'Engineering',
    n: 3,
    avgSalary: 121666.66666666667,
    top: 150000
  }
]
```

### Q: Count something inside arrays (GROUP BY on a child table)

**SQL**
```sql
SELECT skill, COUNT(*) AS people FROM employee_skills GROUP BY skill HAVING COUNT(*) > 1 ORDER BY people DESC, skill;
```

**MongoDB**
```js
db.employees.aggregate([
  { $unwind: "$skills" },
  { $group: { _id: "$skills", people: { $sum: 1 } } },
  { $match: { people: { $gt: 1 } } },
  { $sort: { people: -1, _id: 1 } }
])
```
**Output**
```
[ { _id: 'aws', people: 2 }, { _id: 'java', people: 2 } ]
```

### Q: Group by a computed value (e.g. year)

**SQL**
```sql
SELECT EXTRACT(YEAR FROM joined) AS year, COUNT(*) AS hires FROM employees GROUP BY year ORDER BY year;
```

**MongoDB**
```js
db.employees.aggregate([
  { $group: { _id: { $year: "$joined" }, hires: { $sum: 1 } } },
  { $sort: { _id: 1 } }
])
```
**Output**
```
[
  { _id: 2012, hires: 1 },
  { _id: 2015, hires: 1 },
  { _id: 2018, hires: 1 },
  { _id: 2019, hires: 1 },
  { _id: 2021, hires: 1 },
  { _id: 2023, hires: 1 }
]
```

### Q: Performance tips?

- Put **`$match` and `$sort` first**: they can use indexes, and every later stage sees fewer documents.
- `$project` early only if it removes large fields.
- A stage can use at most **100 MB of RAM**. Since MongoDB 6.0, larger stages spill to disk automatically (`allowDiskUse`).
- Use `find()` for plain filtering. Use `aggregate()` when you need grouping, joins or reshaping.

---

## 3. Indexing

### Q: Index types?

| Type | SQL | MongoDB |
|---|---|---|
| Single field | `CREATE INDEX ON employees (dept)` | `createIndex({ dept: 1 })` |
| Compound | `CREATE INDEX ON employees (dept, salary DESC)` | `createIndex({ dept: 1, salary: -1 })` |
| Unique | `CREATE UNIQUE INDEX ...` | `createIndex({ name: 1 }, { unique: true })` |
| Partial | `CREATE INDEX ... WHERE bonus IS NOT NULL` | `createIndex({ age: 1 }, { partialFilterExpression: { bonus: { $exists: true } } })` |
| Multikey (array) | Index on the child table | Automatic when the field holds arrays: `createIndex({ skills: 1 })` |
| TTL | Cron job | `createIndex({ at: 1 }, { expireAfterSeconds: 3600 })` ([06 · Delete](06-delete.md#7-auto-delete-with-a-ttl-index)) |
| Text | Full-text (`tsvector`) | `createIndex({ name: "text" })`, one per collection |
| Hashed | Hash index | `createIndex({ _id: "hashed" })`, mainly for sharding |
| Geospatial | PostGIS | `createIndex({ location: "2dsphere" })` |
| Wildcard | n/a | `createIndex({ "attributes.$**": 1 })` for unpredictable field names |

**SQL**
```sql
CREATE INDEX idx_dept_salary ON employees (dept, salary DESC);
CREATE UNIQUE INDEX idx_name ON employees (name);
CREATE INDEX idx_age_with_bonus ON employees (age) WHERE bonus IS NOT NULL;
```

**MongoDB**
```js
db.employees.createIndex({ dept: 1, salary: -1 })
```
**Output**
```
dept_1_salary_-1
```

```js
db.employees.createIndex({ name: 1 }, { unique: true })
```
**Output**
```
name_1
```

```js
db.employees.createIndex({ age: 1 }, { partialFilterExpression: { bonus: { $exists: true } } })
```
**Output**
```
age_1
```

```js
db.employees.insertOne({ _id: 99, name: "Alice" })
// rejected: the unique index on name
```
**Output**
```
Uncaught MongoServerError: E11000 duplicate key error collection: dockyard.employees index: name_1 dup key: { name: "Alice" }
```

```js
db.employees.getIndexes().map(i => i.name)
```
**Output**
```
[ '_id_', 'dept_1_salary_-1', 'name_1', 'age_1' ]
```

### Q: Which queries can use a compound index? (prefix rule)

An index on `{ dept: 1, salary: -1 }` supports queries on **`dept`** or on **`dept` + `salary`**, but **not `salary` alone**. It's the same leftmost-prefix rule as SQL.

### Q: How do I order fields in a compound index? (ESR rule)

**E**quality fields first, then **S**ort fields, then **R**ange fields.

```js
// filter: dept equals, salary range; sort by age
db.employees.find({ dept: "Engineering", salary: { $gt: 90000 } }, { _id: 0, name: 1, age: 1 }).sort({ age: 1 })
// best index: { dept: 1, age: 1, salary: 1 }   (E, S, R)
```
**Output**
```
[
  { name: 'Bob', age: 28 },
  { name: 'Alice', age: 34 },
  { name: 'Frank', age: 45 }
]
```

### Q: What is a covered query?

The index alone holds every field the query filters on and returns, so MongoDB never reads the documents. `_id` must be excluded unless it's in the index.

**SQL**
```sql
EXPLAIN ANALYZE SELECT dept, salary FROM employees WHERE dept = 'Engineering';
-- Index Only Scan using idx_dept_salary
```

**MongoDB**
```js
db.employees.find({ dept: "Engineering" }, { _id: 0, dept: 1, salary: 1 }).explain("executionStats")
// winningPlan: { stage: "PROJECTION_COVERED", inputStage: { stage: "IXSCAN", indexName: "dept_1_salary_-1" } }
// executionStats: { nReturned: 3, totalKeysExamined: 3, totalDocsExamined: 0 }   <- 0 documents read
```

### Q: What are the costs of indexes?

- Every insert, update or delete also updates each index. Too many indexes slow down writes.
- Indexes should fit in RAM. A collection can have at most **64** indexes.
- Find unused ones with `db.employees.aggregate([ { $indexStats: {} } ])`. Test removing one safely with `hideIndex()` before `dropIndex()`.

---

## 4. Transactions and consistency

### Q: Is MongoDB ACID?

- **A single-document write is always atomic**, including all its nested fields and arrays. Good modeling (embedding) makes most transactions unnecessary.
- **Multi-document ACID transactions** are available on replica sets (since 4.0) and sharded clusters (since 4.2). Every Atlas cluster, including the free M0, is a replica set.
- A transaction should be short: by default it's aborted after **60 seconds**.

### Q: Transfer money between two accounts

**SQL**
```sql
BEGIN;
UPDATE accounts SET balance = balance - 200 WHERE id = 'A' AND balance >= 200;   -- check 1 row updated
UPDATE accounts SET balance = balance + 200 WHERE id = 'B';
COMMIT;            -- or ROLLBACK on any error
```

**MongoDB**: run it on Atlas. A local standalone server has no transactions.
```js
db.accounts.insertMany([ { _id: "A", balance: 500 }, { _id: "B", balance: 100 } ])

const session = db.getMongo().startSession()
const accounts = session.getDatabase("dockyard").accounts
session.startTransaction({ writeConcern: { w: "majority" } })
try {
  const debit = accounts.updateOne({ _id: "A", balance: { $gte: 200 } }, { $inc: { balance: -200 } })
  if (debit.modifiedCount !== 1) throw new Error("insufficient funds")
  accounts.updateOne({ _id: "B" }, { $inc: { balance: 200 } })
  session.commitTransaction()
} catch (e) {
  session.abortTransaction()
  print("rolled back: " + e.message)
} finally {
  session.endSession()
}

db.accounts.find()
// [ { _id: 'A', balance: 300 }, { _id: 'B', balance: 300 } ]
// run the transaction 2 more times: the 3rd run prints "rolled back: insufficient funds" and nothing changes
```

### Q: What are write concern, read concern and read preference?

| Setting | Controls | Common values |
|---|---|---|
| **Write concern** | When a write is acknowledged | `w: 1` (primary only), `w: "majority"` (default since 5.0, survives failover), `j: true` (written to the journal) |
| **Read concern** | How durable the data you read is | `"local"` (default), `"majority"` (won't be rolled back), `"snapshot"` (transactions) |
| **Read preference** | Which member serves reads | `primary` (default), `primaryPreferred`, `secondary`, `nearest`. Reads from secondaries can be slightly stale |

---

## 5. Replication and sharding

### Q: What is a replica set?

A group of servers holding the **same data**: one **primary** takes all writes, and the **secondaries** copy its **oplog** (operation log). If the primary fails, the secondaries **elect** a new primary in seconds, and drivers reconnect automatically.
SQL equivalent: primary + streaming read replicas with automatic failover.

### Q: What is sharding?

**Horizontal scaling**: a collection is split across several replica sets (**shards**) by a **shard key**. Queries go through a router (`mongos`), and data moves between shards in **chunks** as the balancer evens them out.
SQL equivalent: partitioning across servers (e.g. Citus, Vitess).

| Good shard key | Why |
|---|---|
| High cardinality (many distinct values) | Data can be split finely |
| Even frequency | No single "hot" value |
| Not monotonically increasing (or **hashed**) | Otherwise every insert lands on the last shard |
| Used in most queries | Queries go to one shard instead of all of them (scatter-gather) |

```js
sh.shardCollection("dockyard.orders", { customerId: "hashed" })   // only on a sharded cluster
```

### Q: CAP theorem: where does MongoDB sit?

With the default `w: "majority"` and primary reads, it's **CP**: during a network partition, the side without a majority can't accept writes. Relaxed settings (`w: 1`, secondary reads) trade consistency for availability and latency.

---

## 6. Quick FAQs

**`find()` vs `aggregate()`?** `find` filters, projects, sorts and paginates. `aggregate` also groups, joins, unwinds and reshapes.

**`countDocuments` vs `estimatedDocumentCount` vs `count`?** `countDocuments(filter)` is exact and accepts a filter. `estimatedDocumentCount()` uses metadata, so it's instant but takes no filter. `count()` is deprecated.

**`null` vs missing field?** `{ f: null }` matches both. Use `{ f: { $type: "null" } }` for null only and `{ f: { $exists: false } }` for missing only ([04 · Read](04-read.md#8-null-and-missing-fields)).

**What's inside an ObjectId?** 12 bytes: a 4-byte timestamp, 5 random bytes and a 3-byte counter. `_id.getTimestamp()` returns the creation time, and sorting by `_id` is roughly insertion order.

**How do I store money?** Use `NumberDecimal("19.99")` (Decimal128), not doubles, which give `0.1 + 0.2 = 0.30000000000000004`. It's the equivalent of SQL `DECIMAL`.

**Case-insensitive search that uses an index?** Create the index with a collation, e.g. `createIndex({ name: 1 }, { collation: { locale: "en", strength: 2 } })`, and pass the same collation in the query. Prefer this over `/^alice$/i`, which can't use an index efficiently.

**Best pagination?** Range-based ("keyset") pagination: `find({ _id: { $gt: lastId } }).sort({ _id: 1 }).limit(20)`. `skip(n)` gets slower as `n` grows, just like SQL `OFFSET`.

**`updateOne` vs `replaceOne`?** `updateOne` changes the fields you name with operators (`$set`, ...). `replaceOne` swaps in the whole document, keeping only `_id` ([05 · Update](05-update.md#10-replaceone-replace-the-whole-document)).

**`deleteMany({})` vs `drop()`?** `deleteMany({})` removes documents one by one and keeps the indexes. `drop()` removes the whole collection instantly ([06 · Delete](06-delete.md#4-delete-everything-vs-drop)).

**Triggers / change data capture?** **Change streams**: `db.orders.watch()` streams inserts, updates and deletes in real time. They need a replica set (Atlas has one). Atlas also offers Triggers built on top of them.

**Files larger than 16 MB?** Use **GridFS**, which splits a file into 255 KB chunks across two collections. Usually it's better to store files in object storage (S3) and keep just the URL in MongoDB.

**Capped collection?** A fixed-size collection that keeps insertion order and overwrites the oldest documents, like a circular buffer. Good for logs: `db.createCollection("recent_logs", { capped: true, size: 1048576 })`.

**Schema migrations?** No `ALTER TABLE`: old and new shapes can coexist. Either migrate with `updateMany` (for example a pipeline update, as in [05 · Update, section 12](05-update.md#12-update-from-other-fields-aggregation-pipeline)), or add a `schemaVersion` field and upgrade documents lazily when you read them.

**BSON vs JSON?** BSON is binary JSON with extra types: `ObjectId`, `Date`, `Int32`/`Int64`, `Decimal128`, `Binary`, `Timestamp`. This is why `ISODate(...)` and `NumberDecimal(...)` exist in the shell.

**When NOT to use MongoDB?** Highly relational data with many ad-hoc joins; strict cross-entity constraints (foreign keys, complex CHECKs); heavy multi-row transactional workloads such as accounting ledgers; or teams that rely on mature SQL BI tooling.

**MongoDB vs other NoSQL databases?**

| Type | Example | Best at |
|---|---|---|
| Document | **MongoDB** | Flexible JSON-like records, rich queries |
| Key-value | **Redis** | In-memory caching, sessions, counters, queues |
| Wide-column | Cassandra | Massive write throughput, time-series |
| Graph | Neo4j | Relationship traversal (friends of friends) |

---

## 7. Rapid-fire interview questions

| # | Question | Short answer |
|---|---|---|
| 1 | Collection vs table? | A collection holds documents of any shape; a table has fixed columns |
| 2 | Primary key in MongoDB? | `_id`: unique, indexed, immutable; an ObjectId by default |
| 3 | Max document size? | 16 MB |
| 4 | How do you join? | `$lookup` in an aggregation pipeline, or better, embed |
| 5 | `$elemMatch` vs dot notation? | `$elemMatch` makes all conditions apply to the **same** array element |
| 6 | `$push` vs `$addToSet`? | `$addToSet` skips duplicates |
| 7 | What does upsert do? | Updates if a document matches, inserts otherwise |
| 8 | `$in` vs `$all`? | Any of the values vs all of the values |
| 9 | What is a multikey index? | An index on an array field: one index entry per element |
| 10 | ESR rule? | Equality → Sort → Range field order in compound indexes |
| 11 | Covered query? | Answered from the index alone (`totalDocsExamined: 0`) |
| 12 | `COLLSCAN` in explain? | Full collection scan: no usable index |
| 13 | Is MongoDB ACID? | Single-document always; multi-document via transactions on replica sets |
| 14 | Replica set vs sharding? | Copies for availability vs partitions for scale |
| 15 | What's the oplog? | The operation log that secondaries replay to stay in sync |
| 16 | What's `mongos`? | The query router in a sharded cluster |
| 17 | Bad shard key? | Low cardinality, or monotonically increasing (e.g. a timestamp) |
| 18 | Default write concern? | `w: "majority"` (since 5.0) |
| 19 | Aggregation memory limit? | 100 MB per stage; spills to disk automatically since 6.0 |
| 20 | Why not `skip()` for deep pages? | It still walks every skipped document; use range-based pagination |
| 21 | TTL index? | Automatically deletes documents a set time after a date field |
| 22 | Change streams? | Real-time feed of changes (like triggers/CDC); need a replica set |
| 23 | How to enforce a schema? | `$jsonSchema` validator on the collection |
| 24 | Embed vs reference rule of thumb? | Embed what's read together and bounded; reference what's shared, large or unbounded |
| 25 | Money type? | `Decimal128` (`NumberDecimal`) |

---

## Clean up

**SQL**
```sql
DROP TABLE wallets; DROP TABLE accounts;
```

**MongoDB**
```js
db.wallets.drop()
db.accounts.drop()
db.employees.dropIndexes()
```
