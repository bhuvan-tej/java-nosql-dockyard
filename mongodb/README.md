# MongoDB

Learning **MongoDB queries (MQL)** from the command line. Each lesson is an md file. Every example shows the **SQL** version first, then the **MongoDB** query to run in `mongosh`.

## Lessons

0. [Connect to Atlas with mongosh](docs/00-connect-with-mongosh.md)
1. [Traditional RDBMS vs MongoDB](docs/01-rdbms-vs-mongodb.md)
2. [Object Mappers in MongoDB (ODM)](docs/02-object-document-mappers.md)
3. [Insert](docs/03-insert.md)
4. [Read: SELECT vs find](docs/04-read.md)
5. [Update: UPDATE vs updateOne/updateMany](docs/05-update.md)
6. [Delete: DELETE vs deleteOne/deleteMany](docs/06-delete.md)
7. [Joins: SQL JOIN vs $lookup](docs/07-joins.md)
8. [Must-know: modeling, aggregation, indexing, transactions, replication and sharding, FAQ and interview questions](docs/08-must-know-faq.md)

**Reference:** [MongoDB $ operators with SQL equivalents](docs/operators-reference.md)

**Hands-on:** [CRUD app](crud-app/README.md): a small Spring Boot REST API that runs these queries from Java with `MongoTemplate`.

## Roadmap

- [x] Connect with mongosh
- [x] Fundamentals: RDBMS vs MongoDB, ODMs
- [x] Insert
- [x] Read: filters, operators, projections, sorting, pagination
- [x] Update
- [x] Delete
- [x] Joins ($lookup)
- [x] Data modeling, aggregation, indexing, transactions, replication and sharding (must-know)
- [x] Spring Boot CRUD app
