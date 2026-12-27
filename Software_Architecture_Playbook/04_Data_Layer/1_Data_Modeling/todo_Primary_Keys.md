### TODO — Primary key in the data model: steps
<details><summary>Show details</summary>

- **1. Kinds of keys**
  - 1.1. Natural (business) key: the value exists outside the database, e.g. an email, an ISBN
  - 1.2. Surrogate key: created only to identify the row, e.g. auto-increment, UUID
  - 1.3. ID from another system, e.g. `messageId` from Kafka: which of the two is it?
- **2. What a primary key must be**
  - 2.1. Unique and never empty
  - 2.2. Never changes
  - 2.3. Under your control: who decides its format and uniqueness?
- **3. Natural or external ID as the primary key: what can go wrong**
  - 3.1. The value changes: all foreign keys change too
  - 3.2. A second source appears: the same ID for different things
  - 3.3. The other system changes the format
  - 3.4. A long key is copied into every table that references it
- **4. When it is still a good choice**
  - 4.1. One source, and no other table references the row
  - 4.2. Idempotency without an extra column and an extra index
- **5. Surrogate key plus a unique constraint on the external ID**
  - 5.1. What it solves: 3.1–3.4, and idempotency stays
  - 5.2. What it costs: one more column and one more index
  - 5.3. The unique constraint is forgotten: duplicates get in
- **6. Who creates the ID**
  - 6.1. The database or the application?
  - 6.2. The ID is needed before the row is saved
  - 6.3. The ID is visible in a URL: can others be guessed?
- **7. Link table for many-to-many**
  - 7.1. Primary key from both foreign keys, or its own ID?
- **8. JPA and Spring Data**
  - 8.1. The application sets the ID itself: `save()` calls `merge`, an extra `SELECT`
  - 8.2. `Persistable`: how `save()` knows that the entity is new
  - 8.3. A new ID column only for the framework: is it a good reason?
- **9. Interview case: `messageId` as the primary key**
  - 9.1. Defend the choice: when it is enough, when it is not
  - 9.2. Answer to criticism: "Which problem do you see with it? I'd like to make sure the design covers it."

**Not here:**

- sequential or random key, its size: index properties, `4.4.03_Index_Properties.md`
- how to handle a duplicate: `5.1.01_Transactions.md`, `5.3.4_Receiver_Side.md`
- `save()` overwrites a duplicate: `5.1.08_Transaction_Consistency_Scenarios_ORM.md`

</details>