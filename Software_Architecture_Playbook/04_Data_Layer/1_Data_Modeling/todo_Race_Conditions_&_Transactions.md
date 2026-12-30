### Which race conditions are possible in the key-value model?
<details><summary>Show answer</summary>

**One command is atomic, but between two commands another request can change the data:**

- **Lost update** — two requests read the same value, change it, and write it back; one change is lost
  - e.g. a cart stored as JSON, changed from two devices
- **Write skew** — two requests check the same rule, then write different keys; together they break the rule
  - e.g. at least one doctor must be on call: both check `doctor:alice` and `doctor:bob`, and each one leaves
- **Phantom** — two requests check that a key doesn't exist, and both create the record
  - e.g. two users sign up with the same email
- **Read skew** — two values are read one after the other, and they change in between, so they don't fit together
  - e.g. a transfer between two accounts: one balance is read before it, the other one after

</details>

### How to avoid race conditions in the key-value model?
<details><summary>Show answer</summary>

**Lost update:**

- **Atomic write** — the store changes the value itself: `HINCRBY cart:42 book 1`
- **Compare-and-set** — if the application computes the new value: write only if the old one hasn't changed, otherwise
  retry. In Redis `WATCH`, in Memcached `cas`, in DynamoDB a conditional write.

**Write skew:**

- **Compare-and-set for all keys that were read**, not only for the written one: `WATCH doctor:alice doctor:bob`

**Phantom:**

- **Create only if the key doesn't exist** — the second request is refused: `SET email:anna@x.com 42 NX`

**Read skew:**

- **Read all keys in one command** — `MGET account:1 account:2`

**For all of them in Redis — a Lua script:** it reads, decides and writes in one step inside the store.

**Last option — a lock with a TTL**, if a part of the work is outside the store, e.g. a call to another service.

</details>

### Are transactions supported in the key-value model?
<details><summary>Show answer</summary>

**Depends on the store:**

- **Redis — only partly, with `MULTI` / `EXEC`:**
  - **Isolation — yes:** no other request gets in between the commands, like serializable
  - **Atomicity — no rollback:** if one command fails, e.g. because of a wrong data type, the others are still executed
  - **No decision inside** — the results are visible only at the end. So the data is read and checked before the
    transaction, and `WATCH` protects it from changes.
- **DynamoDB — yes:** up to 100 records, all or nothing; serializable
- **Memcached — no**

**Limits:**

- **Keys on different machines** — in Redis Cluster, a transaction works only for keys with the same part in braces:
  - `{user:42}:cart`, `{user:42}:profile`
- **Only inside the store** — it doesn't include the main database: one write can succeed, the other fail (dual write)

</details>

### What is atomic in the document model?
<details><summary>Show answer</summary>

**A write to one document**, even if it changes several fields and a nested list, e.g. the status of an order and its
items.

**Not atomic — a write to several documents**, even with one command, e.g. archive all orders of a customer: after a
crash in the middle, only some of them are changed.

**So data that must change together is best kept in one document.**

</details>


### Which race conditions are possible in the document model?
<details><summary>Show answer</summary>

**A write to one document is atomic, but between a read and a write another request can change the data:**

- **Lost update** — two requests read the same document, change it, and save it; one change is lost
  - e.g. one changes the status of an order, the other its address, and each saves the whole order
- **Write skew** — two requests check the same rule, then change different documents; together they break the rule
  - e.g. at least one doctor must be on call: both check it, and each one leaves
- **Phantom** — two requests check that a document doesn't exist, and both create it
  - e.g. two users sign up with the same email
- **Read skew** — two documents are read one after the other, and they change in between, so they don't fit together
  - e.g. a transfer between two accounts: one balance is read before it, the other one after

</details>

### How to avoid race conditions in the document model?
<details><summary>Show answer</summary>

**Lost update:**

- **Atomic write** — the database changes only the needed field itself: `$inc: { stock: -1 }`
- **Compare-and-set** — the document has a version: write only if it hasn't changed, otherwise retry. In Spring Data
  `@Version`.

**Write skew:**

- **Keep the data in one document**, so the rule is checked and the data is changed in one atomic write
  - e.g. `shift 5` → `{ onCall: ["alice", "bob"] }`: remove Alice only if the list has more than one doctor

**Phantom:**

- **Unique index** — the second request is refused, e.g. a unique index on `email`

**Read skew:**

- **Keep the data in one document**, so it is read at once
- **Transaction** — all its reads see the same state

</details>

### Are transactions supported in the document model?
<details><summary>Show answer</summary>

**Depends on the database. MongoDB — yes, over several documents, with snapshot isolation:**

- **Prevents** read skew and lost update: if two transactions change the same document, one of them fails and must be
  retried
- **Doesn't prevent** write skew: the transactions change different documents, so there is no conflict

**Limits:**

- slower than a write to one document
- by default, at most 60 seconds

**If transactions are needed all the time, the model doesn't fit:** either the data belongs in one document, or a
relational database is a better choice.

</details>

## TODO — wide-column (Cassandra)

- Dual write inside one database: the same data in several tables, one write succeeds, the other fails
- Batch: all or nothing, but without isolation, and slower. What exactly is guaranteed, inside one partition and across
  several?
- Last write wins: two requests change the same column, one change is silently lost (lost update). How to avoid it?
- `INSERT ... IF NOT EXISTS`, `UPDATE ... IF`: compare-and-set, like `SET NX` in Redis, but slower. When is it worth it?
- Cassandra 6: ACID transactions over several partitions (alpha in 2026) — check the current state