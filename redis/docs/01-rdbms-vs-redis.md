# 01 · Traditional RDBMS vs Redis

Each example shows the **SQL** version first, then the **Redis** commands to run in `redis-cli` (see [00 · Connect](00-connect-with-redis-cli.md)), then the **Output** they print.

## 1. What is Redis?

**Redis** (REmote DIctionary Server) is an **in-memory key-value store**. Every piece of data lives under a **key**, and the value is one of several **data structures**: string, hash, list, set, sorted set, stream, and more.

- **Fast:** data lives in RAM, so most commands take well under a millisecond.
- **Simple model:** no tables, no SQL. You call commands on keys you already know (`GET`, `HSET`, `ZADD`, ...).
- **Atomic commands:** commands run one at a time, so `INCR` is safe with thousands of concurrent clients.
- **Built-in expiry:** any key can delete itself after a time-to-live (TTL).
- **Optional durability:** it can snapshot or log to disk, but it's designed around memory.

It usually sits **next to** a SQL or MongoDB database (as a cache, session store, counter or queue), not in place of it.

## 2. Vocabulary map

| RDBMS | Redis |
|---|---|
| Database | Logical database number `0`–`15` (`SELECT 1`). Redis Cloud and Redis Cluster only have `0` |
| Table | No tables: a **key prefix** convention, e.g. all `user:*` keys |
| Row | One key, usually a **hash** such as `user:1` |
| Column | A hash **field** |
| Primary key | The key name itself (`user:1`) |
| Index | None automatic: you maintain your own with sets / sorted sets (or the Redis Query Engine) |
| `SELECT ... WHERE` | Read a key you already know; there's no general query language |
| `JOIN` | None: store data denormalized, or do several lookups |
| Transaction | `MULTI` / `EXEC`: commands run together, but there's **no rollback** |
| Scheduled cleanup job | `EXPIRE` / TTL, built in |
| Stored procedure | Lua scripts and functions |
| Triggers / `LISTEN`/`NOTIFY` | Pub/Sub, Streams, keyspace notifications |

## 3. Same data, two shapes

**SQL**
```sql
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100) UNIQUE, age INT);
INSERT INTO users VALUES (1, 'Ada Lovelace', 'ada@dockyard.dev', 36);

SELECT * FROM users WHERE id = 1;
SELECT name FROM users WHERE id = 1;
UPDATE users SET age = age + 1 WHERE id = 1;
SELECT id FROM users WHERE email = 'ada@dockyard.dev';   -- uses the UNIQUE index
```

In Redis: one hash per user, plus a key you maintain yourself to look users up by email.

**Redis**
```redis
HSET user:1 name "Ada Lovelace" email "ada@dockyard.dev" age 36
SET user:email:ada@dockyard.dev 1
HGETALL user:1
HGET user:1 name
HINCRBY user:1 age 1
GET user:email:ada@dockyard.dev
```

**Output**
```
> HSET user:1 name "Ada Lovelace" email "ada@dockyard.dev" age 36
(integer) 3
> SET user:email:ada@dockyard.dev 1
OK
> HGETALL user:1
1) "name"
2) "Ada Lovelace"
3) "email"
4) "ada@dockyard.dev"
5) "age"
6) "36"
> HGET user:1 name
"Ada Lovelace"
> HINCRBY user:1 age 1
(integer) 37
> GET user:email:ada@dockyard.dev
"1"
```

Two differences stand out:
- Redis has **no secondary indexes** by default. To find a user by email, you store an extra key (`user:email:...`) and keep it in sync yourself.
- All values are **strings**. `age` comes back as `"36"`, though `HINCRBY` can still do arithmetic on it.

## 4. Data types at a glance

| Type | Holds | SQL analogy | Typical use | Example |
|---|---|---|---|---|
| **String** | Text, number or bytes (up to 512 MB) | A single cell | Cache entries, counters, flags | `SET page:home "<html>..."`, `INCR views` |
| **Hash** | Field → value map | One row | Objects: users, products, sessions | `HSET user:1 name "Ada" age 36` |
| **List** | Ordered strings, duplicates allowed | Table ordered by insert time | Queues, recent-items feeds | `LPUSH jobs "email:42"` |
| **Set** | Unique unordered strings | `SELECT DISTINCT`, a junction table | Tags, followers, "who's online" | `SADD post:1:tags redis nosql` |
| **Sorted set** | Unique strings, each with a score, kept sorted | `ORDER BY score` with an index | Leaderboards, priority queues, time-ordered index | `ZADD leaderboard 100 alice` |
| **Stream** | Append-only log of entries with ids | Append-only event table | Event sourcing, message queues with consumer groups | `XADD orders * item book qty 1` |
| Others | Bitmap, HyperLogLog, Geo, JSON, vector, time series | n/a | Flags per user, unique counts, nearby search, documents | `PFADD visitors alice` |

Each of the main types gets its own lesson.

## 5. Key differences

| | RDBMS | Redis |
|---|---|---|
| Storage | Disk (with a memory cache) | **Memory** (with optional disk persistence) |
| Speed | Milliseconds | Microseconds to sub-millisecond |
| Data size | Limited by disk (TBs) | Limited by **RAM** |
| Query model | Declarative SQL on any column | Commands on known keys; no ad-hoc queries |
| Schema | Fixed tables and types | None; each key has a type, values are strings |
| Relationships | Foreign keys + JOINs | You model them yourself (sets of ids) |
| Durability | Every committed write is on disk | Configurable: snapshots (RDB), append-only log (AOF), or none |
| Expiry | Needs a cleanup job | Built in: `EXPIRE` / TTL per key |
| Concurrency | Locks, MVCC | Commands run one at a time, so each command is atomic |
| Scaling | Mostly vertical, plus read replicas | Replicas + **Redis Cluster** (sharding by key hash) |

## 6. SQL to Redis cheat sheet

| SQL | Redis |
|---|---|
| `INSERT INTO users (id, name) VALUES (1, 'Ada')` | `HSET user:1 name "Ada"` |
| `SELECT * FROM users WHERE id = 1` | `HGETALL user:1` |
| `SELECT name FROM users WHERE id = 1` | `HGET user:1 name` |
| `UPDATE users SET age = age + 1 WHERE id = 1` | `HINCRBY user:1 age 1` |
| `DELETE FROM users WHERE id = 1` | `DEL user:1` |
| `SELECT EXISTS (SELECT 1 FROM users WHERE id = 1)` | `EXISTS user:1` |
| `UPDATE counters SET n = n + 1 WHERE name = 'views'` | `INCR views` |
| Cleanup job: `DELETE FROM sessions WHERE created_at < NOW() - INTERVAL '30 min'` | `SET session:abc "..." EX 1800` |
| `SELECT DISTINCT tag FROM post_tags WHERE post_id = 1` | `SMEMBERS post:1:tags` |
| `SELECT name FROM scores ORDER BY points DESC LIMIT 3` | `ZRANGE leaderboard 0 2 REV WITHSCORES` |
| `SELECT COUNT(*) FROM users` | `SCARD users` (if you keep a set of all user ids) |
| `SELECT * FROM users WHERE age BETWEEN 30 AND 40` | `ZRANGE users:by_age 30 40 BYSCORE` (if you keep a sorted-set index) |

## 7. Try it: a leaderboard

A typical case where Redis is much simpler than SQL.

**SQL**
```sql
CREATE TABLE scores (player VARCHAR(20) PRIMARY KEY, points INT);
CREATE INDEX idx_points ON scores (points DESC);
INSERT INTO scores VALUES ('alice', 120), ('bob', 95), ('carol', 150), ('dave', 80);
UPDATE scores SET points = points + 40 WHERE player = 'bob';

SELECT player, points FROM scores ORDER BY points DESC LIMIT 3;
SELECT COUNT(*) + 1 AS rank FROM scores WHERE points > (SELECT points FROM scores WHERE player = 'bob');
```

**Redis**
```redis
ZADD leaderboard 120 alice 95 bob 150 carol 80 dave
ZINCRBY leaderboard 40 bob
ZRANGE leaderboard 0 2 REV WITHSCORES
ZREVRANK leaderboard bob
```

**Output**
```
> ZADD leaderboard 120 alice 95 bob 150 carol 80 dave
(integer) 4
> ZINCRBY leaderboard 40 bob
"135"
> ZRANGE leaderboard 0 2 REV WITHSCORES
1) "carol"
2) "150"
3) "bob"
4) "135"
5) "alice"
6) "120"
> ZREVRANK leaderboard bob
(integer) 1
```

`ZREVRANK` is **0-based**, so `1` means 2nd place.

## 8. When to use which (and both together)

**Use Redis for:** caching, sessions, rate limiting, counters, leaderboards, queues, pub/sub, real-time features, and short-lived data with a TTL.

**Use an RDBMS (or MongoDB) for:** the system of record, ad-hoc queries and reporting, relationships and constraints, and data that doesn't fit in RAM.

Most applications use **both**. The most common pattern is **cache-aside**:

```
read:  app ──GET product:42──▶ Redis ──hit──▶ return
                                 │ miss
                                 ▼
       app ──SELECT ... WHERE id = 42──▶ SQL ──▶ SET product:42 "..." EX 300 ──▶ return

write: app ──UPDATE products ...──▶ SQL ──▶ DEL product:42   (the next read refills the cache)
```

## Clean up

**Redis**
```redis
DEL user:1 user:email:ada@dockyard.dev leaderboard
```

**Output**
```
> DEL user:1 user:email:ada@dockyard.dev leaderboard
(integer) 3
```
