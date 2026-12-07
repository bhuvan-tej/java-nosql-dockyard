# MongoDB CRUD App (Spring Boot + MongoTemplate)

A small REST API for employees, to see the queries from the [lessons](../README.md) running from Java.
Every MongoDB call lives in [`EmployeeStore.java`](src/main/java/com/dockyard/crud/EmployeeStore.java), with its `mongosh` equivalent in a comment above it.

Java 21 · Spring Boot 4.2 · Spring Data MongoDB (`MongoTemplate`) · collection `dockyard.crud_employees`

## Setup

1. Copy `src/main/resources/application.example.yml` to `application.yml` in the same folder. That file is git-ignored.
2. Put your Atlas URI in it. If your password has special characters, URL-encode them (`@` becomes `%40`).
3. Run it from this folder:

```bash
./mvnw spring-boot:run
```

```
Connected to MongoDB database 'dockyard' (ping ok=1)
Started CrudAppApplication in ... seconds
```

On startup the app also creates a **unique index on `email`** and a compound index `{ dept: 1, salary: -1 }`.

## Endpoints

| Method & path | What it does | MongoDB |
|---|---|---|
| `POST /employees` | Create | `insertOne` |
| `GET /employees/{id}` | Get one | `findOne({ _id })` |
| `GET /employees?dept=&minSalary=&maxSalary=&city=&skill=&sort=&order=&page=&size=` | Filter, sort, paginate | `find(filter).sort().skip().limit()` |
| `GET /employees/count?dept=...` | Count with the same filters | `countDocuments` |
| `GET /employees/stats/departments` | Headcount, average and max salary per department | `aggregate([$group, $sort])` |
| `PATCH /employees/{id}` | Update only the fields sent | `$set` |
| `PATCH /employees/{id}/raise?amount=5000` | Increase salary | `$inc` |
| `POST /employees/{id}/skills` (body `["aws"]`) | Add skills, no duplicates | `$addToSet` + `$each` |
| `DELETE /employees/{id}/skills/{skill}` | Remove a skill | `$pull` |
| `PUT /employees/{id}` | Replace the whole document | `replaceOne` (fields not sent are removed) |
| `DELETE /employees/{id}` | Delete | `deleteOne` |

Errors: `404` unknown id · `409` duplicate email (E11000) · `400` invalid body or parameters, with per-field messages.

## Try it

- **IntelliJ:** open [`employees.http`](employees.http) and click ▶ next to each request. The first "Create" saves the new id for the requests after it.
- **curl:**

```bash
curl -X POST localhost:8080/employees -H 'Content-Type: application/json' \
  -d '{"name":"Alice","email":"alice@dockyard.dev","dept":"Engineering","salary":120000,"address":{"city":"Bangalore"},"skills":["java"]}'

curl 'localhost:8080/employees?dept=Engineering&minSalary=90000&sort=salary&order=desc'
curl localhost:8080/employees/stats/departments
```

## See the queries

`application.yml` turns on `MongoTemplate` debug logging, so the console prints every query the app sends:

```
find using query: { "dept" : "Engineering", "salary" : { "$gte" : 90000}} fields: Document{{}} sort: { "salary" : -1} ...
findAndModify using query: { "_id" : { "$oid" : "..." }} ... update: { "$inc" : { "salary" : 5000}} ...
```

Check the same data in `mongosh`:

```js
use dockyard
db.crud_employees.find({}, { _id: 0, name: 1, dept: 1, salary: 1 })
db.crud_employees.getIndexes()
```

## Files

| File | Role |
|---|---|
| `Employee.java` | The document shape (`@Document("crud_employees")`, nested `Address`, `skills` array) |
| `EmployeeStore.java` | All `MongoTemplate` calls, each with its mongosh query |
| `EmployeeController.java` | REST endpoints |
| `StartupChecks.java` | Ping + index creation on startup |
| `ApiErrors.java` | Duplicate key / validation errors as HTTP 409 / 400 |
