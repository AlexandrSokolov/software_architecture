- **JPA and Spring Data: the application sets the ID itself**
  - `save()` calls `merge`, an extra `SELECT`
  - `Persistable`: how `save()` knows that the entity is new
  - a new ID column only for the framework: is it a good reason?

### What are the common ORM problems?
<details><summary>Show answer</summary>

**It leaks** — an ORM cannot fully hide the mismatch.
- You still think in both shapes: objects and tables.
- The table schema still matters. ORMs are used for OLTP only, and data engineers for analytics read the tables, not
  the objects.

**It is narrow** — it works for one kind of store.
- Most ORMs support only relational OLTP databases. Search engines, graph databases and NoSQL stores often lack support.

**It hides cost** — it is easy to write slow queries by accident.
- N+1 query problem: one query for the list, then one more query for each item.
- Lazy loading: reading a plain field in code can fire a SQL query.

</details>

### What are the benefits of an ORM?
<details><summary>Show answer</summary>

**Less code** — translating between objects and rows is needed anyway.
- The ORM removes the repeated code for it. It covers the simple, repetitive cases; complicated queries may still go
  outside the ORM.

**Less database load**
- Some ORMs cache query results.

**Less admin work**
- Some ORMs help with schema migrations and other admin tasks.

**Safer queries**
- Values are sent as parameters, which helps against SQL injection.

</details>
