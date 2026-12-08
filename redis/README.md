# Redis

Learning **Redis commands** from the command line, with SQL as the reference point. Each lesson shows the **SQL** version first, then the **Redis** commands to run in `redis-cli`, then the **Output** they print.

## Lessons

0. [Connect to Redis Cloud with redis-cli](docs/00-connect-with-redis-cli.md)
1. [Traditional RDBMS vs Redis](docs/01-rdbms-vs-redis.md)

## Roadmap

- [x] Connect with redis-cli (Redis Cloud free tier)
- [x] Fundamentals: RDBMS vs Redis, data types overview
- [ ] Strings and keys: `SET`/`GET`, counters, `EXPIRE`/TTL, `SCAN`, key naming
- [ ] Hashes: objects/rows
- [ ] Lists: queues and feeds
- [ ] Sets: tags, unique members, set operations
- [ ] Sorted sets: leaderboards, ranges, time-ordered indexes
- [ ] Transactions, pipelining and Lua scripts
- [ ] Pub/Sub and Streams
- [ ] Patterns: caching, sessions, rate limiting, distributed locks
- [ ] Must-know: persistence, eviction, replication, cluster, FAQ and interview questions
- [ ] Spring Boot app (Spring Data Redis)
