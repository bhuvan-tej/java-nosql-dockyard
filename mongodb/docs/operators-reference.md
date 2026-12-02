# MongoDB `$` Operators: Reference with SQL Equivalents

A lookup table of MongoDB operators. Every example runs against the `employees` sample data from [04 · Read, section 0](04-read.md#0-sample-data).
For full walkthroughs with outputs, see the lessons: [Read](04-read.md), [Update](05-update.md), [Delete](06-delete.md).

> **Where operators go:** query operators go in the **filter** (`find`, `updateX`, `deleteX`, `$match`). Update operators go in the **update** document. Stages, accumulators and expressions go in an **aggregation pipeline**.

## 1. Comparison (query)

| Operator | Meaning | SQL | MongoDB |
|---|---|---|---|
| `$eq` | equal | `dept = 'HR'` | `db.employees.find({ dept: { $eq: "HR" } })` (same as `{ dept: "HR" }`) |
| `$ne` | not equal (also matches missing) | `dept <> 'HR'` | `db.employees.find({ dept: { $ne: "HR" } })` |
| `$gt` | greater than | `salary > 90000` | `db.employees.find({ salary: { $gt: 90000 } })` |
| `$gte` | greater or equal | `salary >= 90000` | `db.employees.find({ salary: { $gte: 90000 } })` |
| `$lt` | less than | `age < 30` | `db.employees.find({ age: { $lt: 30 } })` |
| `$lte` | less or equal | `age <= 30` | `db.employees.find({ age: { $lte: 30 } })` |
| `$in` | in list | `dept IN ('HR','Sales')` | `db.employees.find({ dept: { $in: ["HR", "Sales"] } })` |
| `$nin` | not in list | `dept NOT IN ('HR','Sales')` | `db.employees.find({ dept: { $nin: ["HR", "Sales"] } })` |
| `$gte` + `$lte` | range | `age BETWEEN 30 AND 40` | `db.employees.find({ age: { $gte: 30, $lte: 40 } })` |

## 2. Logical (query)

| Operator | Meaning | SQL | MongoDB |
|---|---|---|---|
| (comma) | implicit AND | `dept = 'Sales' AND age > 30` | `db.employees.find({ dept: "Sales", age: { $gt: 30 } })` |
| `$and` | explicit AND | `age > 30 AND age < 40` | `db.employees.find({ $and: [ { age: { $gt: 30 } }, { age: { $lt: 40 } } ] })` |
| `$or` | OR | `dept = 'HR' OR salary > 130000` | `db.employees.find({ $or: [ { dept: "HR" }, { salary: { $gt: 130000 } } ] })` |
| `$not` | negate one condition | `NOT (salary > 100000)` | `db.employees.find({ salary: { $not: { $gt: 100000 } } })` |
| `$nor` | none of | `NOT (dept = 'HR' OR age > 40)` | `db.employees.find({ $nor: [ { dept: "HR" }, { age: { $gt: 40 } } ] })` |

## 3. Element (query)

| Operator | Meaning | SQL | MongoDB |
|---|---|---|---|
| `$exists` | field present / absent | `bonus IS NOT NULL` (closest) | `db.employees.find({ bonus: { $exists: true } })` |
| `$type` | field has a BSON type | `pg_typeof(x)` (rarely needed) | `db.employees.find({ manager: { $type: "null" } })` |

## 4. Evaluation (query)

| Operator | Meaning | SQL | MongoDB |
|---|---|---|---|
| `$regex` | pattern match | `name LIKE 'A%'` | `db.employees.find({ name: { $regex: "^A" } })` or `{ name: /^A/ }` |
| `$regex` + `i` | case-insensitive | `name ILIKE '%ar%'` | `db.employees.find({ name: { $regex: "ar", $options: "i" } })` |
| `$expr` | compare fields / use expressions | `bonus * 10 > salary` | `db.employees.find({ $expr: { $gt: [ { $multiply: ["$bonus", 10] }, "$salary" ] } })` |
| `$mod` | modulo | `age % 2 = 0` | `db.employees.find({ age: { $mod: [2, 0] } })` |
| `$text` | full-text search (needs a text index) | `to_tsvector(name) @@ to_tsquery('alice')` | `db.employees.createIndex({ name: "text" })` then `db.employees.find({ $text: { $search: "alice" } })` |
| `$jsonSchema` | match a schema | `CHECK` constraints | `db.employees.find({ $jsonSchema: { required: ["bonus"] } })` |
| `$where` | JavaScript condition | n/a | Avoid: slow and unsafe; use `$expr` |

## 5. Array (query)

| Operator | Meaning | SQL (child table) | MongoDB |
|---|---|---|---|
| (value) | array contains | `JOIN skills s ... WHERE s.skill = 'aws'` | `db.employees.find({ skills: "aws" })` |
| `$all` | contains all | `... HAVING COUNT(DISTINCT skill) = 2` | `db.employees.find({ skills: { $all: ["java", "aws"] } })` |
| `$size` | exact length | `HAVING COUNT(*) = 2` | `db.employees.find({ skills: { $size: 2 } })` |
| `$elemMatch` | one element matches **all** conditions | `JOIN reviews r ... WHERE r.year = 2024 AND r.rating = 5` | `db.employees.find({ reviews: { $elemMatch: { year: 2024, rating: 5 } } })` |
| `field.N` | element at position | n/a | `db.employees.find({ "skills.0": "java" })` |

## 6. Projection

| Operator | Meaning | SQL | MongoDB |
|---|---|---|---|
| `1` / `0` | include / exclude fields | `SELECT name, salary` | `db.employees.find({}, { name: 1, salary: 1, _id: 0 })` |
| `$slice` | first/last N array elements | n/a | `db.employees.find({}, { name: 1, skills: { $slice: 2 } })` |
| `$elemMatch` | first element matching a condition | n/a | `db.employees.find({}, { name: 1, reviews: { $elemMatch: { rating: 5 } } })` |
| `$` | first element matched by the filter | n/a | `db.employees.find({ "reviews.year": 2024 }, { name: 1, "reviews.$": 1 })` |

## 7. Field update

| Operator | Meaning | SQL | MongoDB |
|---|---|---|---|
| `$set` | set value (creates field) | `SET salary = 100000` | `db.employees.updateOne({ _id: 2 }, { $set: { salary: 100000 } })` |
| `$unset` | remove field | `SET region = NULL` / `DROP COLUMN` | `db.employees.updateOne({ _id: 2 }, { $unset: { region: "" } })` |
| `$inc` | add | `SET salary = salary + 5000` | `db.employees.updateOne({ _id: 2 }, { $inc: { salary: 5000 } })` |
| `$mul` | multiply | `SET salary = salary * 1.5` | `db.employees.updateOne({ _id: 5 }, { $mul: { salary: 1.5 } })` |
| `$min` | set if smaller | `SET salary = LEAST(salary, 90000)` | `db.employees.updateOne({ _id: 3 }, { $min: { salary: 90000 } })` |
| `$max` | set if larger | `SET salary = GREATEST(salary, 80000)` | `db.employees.updateOne({ _id: 3 }, { $max: { salary: 80000 } })` |
| `$rename` | rename field | `RENAME COLUMN bonus TO annual_bonus` | `db.employees.updateMany({}, { $rename: { bonus: "annualBonus" } })` |
| `$currentDate` | set to now | `SET updated_at = NOW()` | `db.employees.updateOne({ _id: 1 }, { $currentDate: { updatedAt: true } })` |
| `$setOnInsert` | set only when upserting | `INSERT ... ON CONFLICT` (insert-only columns) | `db.employees.updateOne({ _id: 9 }, { $set: { salary: 1 }, $setOnInsert: { name: "New" } }, { upsert: true })` |

## 8. Array update

| Operator | Meaning | SQL (child table) | MongoDB |
|---|---|---|---|
| `$push` | append | `INSERT INTO skills VALUES (4, 'excel')` | `db.employees.updateOne({ _id: 4 }, { $push: { skills: "excel" } })` |
| `$push` + `$each` | append many | `INSERT ... VALUES (...), (...)` | `db.employees.updateOne({ _id: 4 }, { $push: { skills: { $each: ["sql", "python"] } } })` |
| `$position` | insert at index | n/a | `db.employees.updateOne({ _id: 4 }, { $push: { skills: { $each: ["git"], $position: 0 } } })` |
| `$slice` (modifier) | keep only N after push | n/a | `db.employees.updateOne({ _id: 4 }, { $push: { skills: { $each: ["docker"], $slice: -3 } } })` |
| `$sort` (modifier) | sort array after push | n/a | `db.employees.updateOne({ _id: 1 }, { $push: { reviews: { $each: [ { year: 2025, rating: 4 } ], $sort: { year: -1 } } } })` |
| `$addToSet` | append if not present | `INSERT ... ON CONFLICT DO NOTHING` | `db.employees.updateOne({ _id: 4 }, { $addToSet: { skills: "sql" } })` |
| `$pop` | remove first (`-1`) / last (`1`) | n/a | `db.employees.updateOne({ _id: 4 }, { $pop: { skills: 1 } })` |
| `$pull` | remove matching | `DELETE FROM skills WHERE skill = 'java'` | `db.employees.updateMany({}, { $pull: { skills: "java" } })` |
| `$pullAll` | remove all listed values | `DELETE ... WHERE skill IN ('go','aws')` | `db.employees.updateMany({}, { $pullAll: { skills: ["go", "aws"] } })` |
| `$` | first element matched by the filter | `UPDATE reviews ... WHERE year = 2023` | `db.employees.updateOne({ _id: 2, "reviews.year": 2023 }, { $set: { "reviews.$.rating": 4 } })` |
| `$[]` | every element | `UPDATE reviews SET final = TRUE` | `db.employees.updateMany({ reviews: { $exists: true } }, { $set: { "reviews.$[].final": true } })` |
| `$[x]` + `arrayFilters` | elements matching a condition | `UPDATE reviews ... WHERE rating < 5` | `db.employees.updateMany({ "reviews.rating": { $lt: 5 } }, { $set: { "reviews.$[r].rating": 5 } }, { arrayFilters: [ { "r.rating": { $lt: 5 } } ] })` |

## 9. Aggregation stages

A pipeline is a list of stages; each stage's output feeds the next, like a chain of SQL clauses.

| Stage | Meaning | SQL | MongoDB |
|---|---|---|---|
| `$match` | filter | `WHERE` | `db.employees.aggregate([ { $match: { dept: "Sales" } } ])` |
| `$project` | choose / compute fields | `SELECT name, salary / 12 AS monthly` | `db.employees.aggregate([ { $project: { _id: 0, name: 1, monthly: { $divide: ["$salary", 12] } } } ])` |
| `$addFields` / `$set` | add computed fields | `SELECT *, age >= 40 AS senior` | `db.employees.aggregate([ { $addFields: { senior: { $gte: ["$age", 40] } } } ])` |
| `$unset` | drop fields | `SELECT` without those columns | `db.employees.aggregate([ { $unset: ["reviews", "skills"] } ])` |
| `$group` | group & aggregate | `GROUP BY dept` | `db.employees.aggregate([ { $group: { _id: "$dept", total: { $sum: "$salary" }, n: { $sum: 1 } } } ])` |
| `$match` after `$group` | filter groups | `HAVING COUNT(*) > 1` | `db.employees.aggregate([ { $group: { _id: "$dept", n: { $sum: 1 } } }, { $match: { n: { $gt: 1 } } } ])` |
| `$sort` | order | `ORDER BY salary DESC` | `db.employees.aggregate([ { $sort: { salary: -1 } } ])` |
| `$limit` / `$skip` | paginate | `LIMIT 2 OFFSET 2` | `db.employees.aggregate([ { $sort: { _id: 1 } }, { $skip: 2 }, { $limit: 2 } ])` |
| `$count` | count rows | `SELECT COUNT(*)` | `db.employees.aggregate([ { $match: { dept: "Engineering" } }, { $count: "n" } ])` |
| `$sortByCount` | group, count, sort desc | `GROUP BY dept ORDER BY COUNT(*) DESC` | `db.employees.aggregate([ { $sortByCount: "$dept" } ])` |
| `$lookup` | join another collection | `LEFT JOIN employees m ON m.id = e.manager_id` | `db.employees.aggregate([ { $lookup: { from: "employees", localField: "manager", foreignField: "_id", as: "boss" } } ])` |
| `$unwind` | one output doc per array element | `JOIN employee_skills` (one row per skill) | `db.employees.aggregate([ { $unwind: "$skills" } ])` |
| `$bucket` | group into ranges | `CASE WHEN age < 30 ... END` + `GROUP BY` | `db.employees.aggregate([ { $bucket: { groupBy: "$age", boundaries: [20, 30, 40, 50], default: "other" } } ])` |
| `$facet` | several pipelines at once | several queries | `db.employees.aggregate([ { $facet: { byDept: [ { $sortByCount: "$dept" } ], top: [ { $sort: { salary: -1 } }, { $limit: 1 } ] } } ])` |
| `$unionWith` | append another collection | `UNION ALL` | `db.employees.aggregate([ { $project: { name: 1 } }, { $unionWith: { coll: "logs", pipeline: [ { $project: { name: "$user" } } ] } } ])` |
| `$sample` | random documents | `ORDER BY RANDOM() LIMIT 2` | `db.employees.aggregate([ { $sample: { size: 2 } } ])` |
| `$out` | write results to a collection (replace) | `CREATE TABLE engineers AS SELECT ...` | `db.employees.aggregate([ { $match: { dept: "Engineering" } }, { $out: "engineers" } ])` |
| `$merge` | upsert results into a collection | `INSERT ... SELECT ... ON CONFLICT DO UPDATE` | `db.employees.aggregate([ { $group: { _id: "$dept", total: { $sum: "$salary" } } }, { $merge: { into: "dept_totals" } } ])` |

## 10. Accumulators (inside `$group`)

| Operator | SQL | MongoDB (`$group` field) |
|---|---|---|
| `$sum: 1` | `COUNT(*)` | `n: { $sum: 1 }` |
| `$sum` | `SUM(salary)` | `total: { $sum: "$salary" }` |
| `$avg` | `AVG(salary)` | `avg: { $avg: "$salary" }` |
| `$min` / `$max` | `MIN(age)` / `MAX(age)` | `youngest: { $min: "$age" }` |
| `$first` / `$last` | first/last row (after `$sort`) | `top: { $first: "$name" }` |
| `$push` | `ARRAY_AGG(name)` | `names: { $push: "$name" }` |
| `$addToSet` | `ARRAY_AGG(DISTINCT city)` | `cities: { $addToSet: "$address.city" }` |

```js
db.employees.aggregate([
  { $sort: { salary: -1 } },
  { $group: { _id: "$dept", n: { $sum: 1 }, total: { $sum: "$salary" }, avg: { $avg: "$salary" },
              youngest: { $min: "$age" }, topEarner: { $first: "$name" }, names: { $push: "$name" },
              cities: { $addToSet: "$address.city" } } }
])
```

## 11. Expressions (inside `$project`, `$addFields`, `$expr`, ...)

| Operator | SQL | MongoDB |
|---|---|---|
| `$add` / `$subtract` | `salary + bonus` / `a - b` | `{ $add: ["$salary", "$bonus"] }` |
| `$multiply` / `$divide` | `salary * 12` / `salary / 12` | `{ $divide: ["$salary", 12] }` |
| `$round` | `ROUND(x, 2)` | `{ $round: [ { $divide: ["$salary", 7] }, 2 ] }` |
| `$concat` | `CONCAT(name, ' - ', dept)` | `{ $concat: ["$name", " - ", "$dept"] }` |
| `$toUpper` / `$toLower` | `UPPER(name)` | `{ $toUpper: "$name" }` |
| `$substrCP` | `SUBSTRING(name, 1, 3)` | `{ $substrCP: ["$name", 0, 3] }` (0-based) |
| `$ifNull` | `COALESCE(bonus, 0)` | `{ $ifNull: ["$bonus", 0] }` |
| `$cond` | `CASE WHEN salary > 100000 THEN 'high' ELSE 'normal' END` | `{ $cond: [ { $gt: ["$salary", 100000] }, "high", "normal" ] }` |
| `$switch` | `CASE WHEN ... WHEN ... ELSE ... END` | `{ $switch: { branches: [ { case: { $lt: ["$age", 30] }, then: "junior" } ], default: "senior" } }` |
| `$year` / `$month` | `EXTRACT(YEAR FROM joined)` | `{ $year: "$joined" }` |
| `$dateToString` | `TO_CHAR(joined, 'YYYY-MM-DD')` | `{ $dateToString: { format: "%Y-%m-%d", date: "$joined" } }` |
| `$size` | `CARDINALITY(skills)` / `COUNT(*)` of child rows | `{ $size: { $ifNull: ["$skills", []] } }` |
| `$in` (expression) | `'aws' = ANY(skills)` | `{ $in: ["aws", { $ifNull: ["$skills", []] }] }` |

```js
db.employees.aggregate([
  { $project: {
      _id: 0,
      label:     { $concat: ["$name", " - ", "$dept"] },
      initials:  { $toUpper: { $substrCP: ["$name", 0, 3] } },
      totalComp: { $add: ["$salary", { $ifNull: ["$bonus", 0] }] },
      band:      { $cond: [ { $gt: ["$salary", 100000] }, "high", "normal" ] },
      level:     { $switch: { branches: [ { case: { $lt: ["$age", 30] }, then: "junior" } ], default: "senior" } },
      joinedOn:  { $dateToString: { format: "%Y-%m-%d", date: "$joined" } },
      joinYear:  { $year: "$joined" },
      nSkills:   { $size: { $ifNull: ["$skills", []] } },
      knowsAws:  { $in: ["aws", { $ifNull: ["$skills", []] }] }
  } }
])
```

## 12. Quick "which operator?" guide

| I want to... | Use |
|---|---|
| filter rows | query operators in `find()` / `$match` |
| choose columns | projection `{ f: 1 }` / `$project` |
| change values | `$set`, `$inc`, `$unset`, ... in `updateOne/Many` |
| change arrays | `$push`, `$addToSet`, `$pull`, `$[]`, `arrayFilters` |
| GROUP BY / JOIN / computed columns | aggregation pipeline (`$group`, `$lookup`, `$project`) |
| compare two fields in a filter | `$expr` |
