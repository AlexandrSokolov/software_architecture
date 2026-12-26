# Data Layer — New Structure

Four topics, in study order. The first two give the knowledge, the third combines them into a decision, the fourth
makes queries fast in the database already chosen.

- `1_Data_Modeling` — how the data looks to the developer
- `2_Storage_Engines` — how the database keeps the data on disk or in memory
- `3_Choosing_a_Database` — from requirements to a concrete database
- `4_Indexes_&_Query_Performance` — how to find the data fast

### TODO — `1_Data_Modeling`
<details><summary>Show details</summary>

**Question:** which data model fits this data, and how do I model the data in it?

**Not here:** which database to take → `3_Choosing_a_Database`.

- **Models:**
  - relational
  - document
  - key-value
  - wide-column
  - graph
  - dimensional (analytics)
- **The same questions for every model:**
  - which data and which queries fit it
  - how to model in it: keys, relationships, nesting, copies of data
  - what it does badly, and what that costs
  - when the relational model is enough instead
- **Choosing a model:** compare all of them, not only relational and document
- **Existing files:** `4.1.0`–`4.1.6`, `todo_Pitfalls_Schema_&_Migrations.md`

</details>

### TODO — `2_Storage_Engines`
<details><summary>Show details</summary>

**Question:** how does the database keep the data, and what does that make fast or slow?

**Not here:** which database to take → `3_Choosing_a_Database`; how to design an index → `4_Indexes_&_Query_Performance`.

- **Engines:**
  - B-tree — overwrites pages in place
  - LSM-tree — only adds new sorted files and merges them in the background
  - in-memory — all data in RAM, the disk is only for recovery
  - column storage — each column is stored separately, for analytics
- **The same questions for every engine:**
  - what happens on a write
  - what happens on a read
  - what is fast, what is slow, and why
  - what is lost after a crash
  - which databases use it
- **B-tree appears twice:** here — how the database stores data; in `4_Indexes_&_Query_Performance` — an index that I
  create on my columns
- **Depth:** enough to explain why a database is fast or slow; no implementation details (page splits, compaction
  strategies)
- **Existing files:**
  - `4.2.02_Choosing_an_Engine.md` — the cards about B-tree and LSM-tree
  - `4.2.06_In_Memory_Databases.md`
  - `3.4.08_Column_Storage.md`
  - `todo_Storage_by_Data_Shape.md` — embedded storage engine (RocksDB)

</details>

### TODO — `3_Choosing_a_Database`
<details><summary>Show details</summary>

**Question:** these are the requirements — which database do I take, and why?

**Start from the requirements**, not from "I need a document model" or "I need an LSM-tree".

- **Requirements to check:**
  - what the data looks like, what the main query is → data model
  - mostly reads or very heavy writes → storage engine
  - are transactions needed
  - may data be lost, may a read return old data
  - how it scales: replication and sharding built in, or done by hand
  - special search: words in a text, places on a map, similar meaning → index support
  - is there a managed cloud service, what does the team already know
- **For every database:** model, engine, transactions, scaling, main trap
  - relational: PostgreSQL, MySQL, CockroachDB
  - document: MongoDB
  - wide-column: Cassandra
  - key-value: Redis, DynamoDB
  - graph: Neo4j
  - analytics: ClickHouse
  - search: Elasticsearch
- **By task:** the list in `todo_Storage_by_Data_Shape.md` — full-text search, metrics, files, analytics and others
- **Existing files:**
  - `todo_Storage_by_Data_Shape.md`
  - `4.1.0_Choosing_a_Model.md` — "Relational vs document databases — when?"
  - `4.2.01_Why_Indexes.md` — "Picking storage for new data — which questions, in what order?"
  - `4.2.02_Choosing_an_Engine.md` — the scenario cards (sensor readings, balances, product catalog, chat and others)
  - `4.2.06_In_Memory_Databases.md` — the "which store?" cards, "Redis as the only database — when is that OK?"
  - `3.4.07_Cloud_Data_Warehouses.md`, `3.4.13_Search_Engines.md`

</details>

### TODO — `4_Indexes_&_Query_Performance`
<details><summary>Show details</summary>

**Question:** the database is chosen — how do I find the data in it fast?

- **Index types:**
  - which index for which feature
  - how lookup time changes as the number of rows grows
  - how each type stores data, and what that costs on reads, writes and disk
- **Index design:**
  - which columns, in what order
  - what is stored next to the key: covering and clustered index
  - when an index is not worth it
- **Which database supports which index types**
- **Indexes in NoSQL:** what is different from relational; secondary index when data is spread over many machines
- **Slow query:**
  - how to find the cause: execution plan (`EXPLAIN`)
  - result computed in advance: materialized view
- **Existing files:**
  - `4.2.01_Why_Indexes.md`, `4.2.03_Choosing_an_Index.md`, `4.2.04_Index_Design.md`,
    `4.2.05_Index_Design_Scenarios.md`
  - `3.4.10_Multidimensional_Indexes.md`, `3.4.11_Full_Text_Search.md`, `3.4.12_Vector_Embeddings.md`
  - `3.4.09_Materialized_Views.md`

</details>

### TODO — Database topics that live in other folders
<details><summary>Show details</summary>

- Transactions, isolation, locks → `05_Consistency/1_DB_Consistency`
- Replication, sharding → `07_Distributed_Data`
- Cache in front of the database → `06_Resilience/2_Caching`
- Data access from code (N+1, pagination) → `02_Application_Architecture`

</details>
