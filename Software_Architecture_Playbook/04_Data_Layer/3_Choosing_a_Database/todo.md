
### Picking storage for new data — which questions, in what order?
<details><summary>Show answer</summary>

Each answer narrows the next question:

- **[What do the queries do?](#which-index-fits-which-kind-of-query)**
  - find a few rows by key → go on to the next question;
  - scan millions of rows for a report → [column storage](2_Analytics/3.4.07_Column_Storage.md);
  - search by [words](3_Multidimensional_and_Full_Text/3.4.10_Full_Text_Search.md),
    [place](3_Multidimensional_and_Full_Text/3.4.09_Multidimensional_Indexes.md) or
    [meaning](3_Multidimensional_and_Full_Text/3.4.11_Vector_Embeddings.md).
- **How much is written vs read, are there transactions?** → B-tree or LSM-tree engine, and with it the database:
  [choosing an engine](1_OLTP/3.4.02_Choosing_an_Engine.md). Small, hot, short-lived data (sessions) →
  [in-memory store](1_OLTP/3.4.05_In_Memory_Databases.md).
- **Which queries need an index, of what type?** → [choosing an index](1_OLTP/3.4.03_Choosing_an_Index.md).
- **Which columns, in what order, what sits next to the key?** → [index design](1_OLTP/3.4.04_Index_Design.md).

**Trigger:** what the queries do → how much is written → which engine → which index → which columns.

From Gemini:
- Structure: Is the data highly relational, a standalone document, a graph, or a time-series stream?
- Query pattern: Is this OLTP (fetching/updating specific rows) or OLAP (aggregating millions of rows)?
- Read/Write ratio: Is it read-heavy (favor B-trees) or ingest-heavy (favor LSM-trees)?
- Access pattern: Do you need simple key lookups, full-text search, or spatial (geographic) queries?

</details>