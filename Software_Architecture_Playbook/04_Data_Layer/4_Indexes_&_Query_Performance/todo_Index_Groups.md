### TODO — Ordinary index: steps
<details><summary>Show details</summary>

- + **1. Why an index**
  - + 1.1. Which problem it solves: without it the database reads the whole table
  - + 1.2. What it is: a separate structure next to the table, column value → reference to the row
  - + 1.3. What it costs: slower writes, disk space, memory
- **2. Business case: what do we search for**
  - 2.1. Exact value (order by its number)
  - 2.2. Range (price from 50 to 100)
  - 2.3. Start of a string (suggestions by the first letters)
  - 2.4. Sorting and the first N (20 latest posts)
  - 2.5. A combination (orders of one customer for a month)
  - 2.6. Another group: a word in a text, a map, similar meaning → an ordinary index doesn't fit
- **3. Is an index needed**
  - + 3.1. Is the table large?
  - + 3.2. Does the query return a small part of the rows?
  - deleted: 3.3. Does the query run often, or must it be fast? 
  - 3.4. Does an existing index already serve it?
- + **4. Type**
  - + 4.1. B-tree: everything from 2.1–2.5
  - + 4.2. Hash: only 2.1
- **5. Columns**
  - 5.1. One or several (composite)?
  - 5.2. In what order: equality first, then range or sorting
  - 5.3. Which other queries will the same index serve?
- **6. What is stored next to the key**
  - 6.1. Only a reference to the row
  - 6.2. A few more columns, so the row is not read at all (covering)
- **7. Properties**
  - 7.1. Unique: no duplicates
  - 7.2. Partial: not all rows are in the index
  - 7.3. Expression: index on a computed value, e.g. `LOWER(email)`
- **8. Check**
  - + 8.1. Does the database use the index (`EXPLAIN`)?
  - 8.2. If not, why?
- **9. Cost of this index**
  - 9.1. How much slower are the writes?
  - 9.2. How much space does it take?
  - + 9.3. Are there indexes nobody uses?
- **10. Primary key** — chosen once, when the table is created
  - 10.1. Which key: sequential or random?
  - 10.2. Are the rows stored on disk in its order (clustered)?
- **11. Another database**
  - 11.1. What changes with another engine?
  - 11.2. What changes with another data model?

</details>

### TODO — Index groups, by priority
<details><summary>Show details</summary>

- **Ordinary search by column value** — in almost every task
  - **Files:**
    - `4.4.01_Why_Indexes.md` — what an index gives and what it costs
    - `4.4.02_Choosing_an_Index.md` — index or not, and of which type
    - `4.4.03_Index_Design.md` — which columns, in what order, what is stored next to the key
    - `4.4.04_Index_Design_Scenarios.md` — practice: why is this query slow
  - B-tree — the default: exact match, range, sorting
    - composite — several columns in one key
    - covering — extra columns stored next to the key
    - clustered — the rows themselves are stored in the index
    - unique — no duplicate values
    - partial — only some of the rows
    - expression — on a computed value, e.g. `LOWER(email)`
  - hash — exact match only
- **Search inside a value** — inverted index
  - **Files:**
    - `4.4.05_Full_Text_Search.md` — full-text and trigram
    - `4.4.02_Choosing_an_Index.md` — JSON and array
  - full-text — words in a text
  - trigram — any part of a string
  - JSON and array — a field or an element inside one column
- **Search on a map**
  - **File:** `4.4.06_Geo_Indexes.md`
  - geohash — location as a string, in an ordinary B-tree
  - R-tree — areas and nearest places
  - quadtree — the map split into smaller and smaller squares
- **Data on many machines** — secondary index
  - **File:** `4.4.07_Secondary_Indexes_&_Sharding.md`
  - local — each machine indexes only its own data
  - global — the index is spread over the machines separately from the data
- **Search by meaning**
  - **File:** `4.4.08_Vector_Indexes.md`
  - vector (HNSW, IVF) — similar texts or images
- **Huge tables, analytics** — skip the blocks that can't match
  - **File:** `4.4.02_Choosing_an_Index.md`, no file of its own yet
  - BRIN, min/max per block — e.g. a time range
  - bitmap — columns with few different values
- **Not an index, but also makes queries fast**
  - **File:** `4.4.09_Materialized_Views.md`
  - materialized view — the result is computed in advance

</details>

### TODO — Indexing Strategies (Liu, ch. 5): cards to make
<details><summary>Show details</summary>

- **Why an index:**
  - Search by a column without an index — what does the database do?
    - full table scan, O(N); with an index — O(log N)
  - One more index — what does it cost?
    - every write also updates the index; pays off when reads far outnumber writes
  - Schema is ready in an interview — what to say about indexes?
    - name the main query and the index that serves it
- **Primary and secondary:**
  - Search by primary key — why is it fast?
    - clustered index: the table itself is stored sorted by this key (MySQL InnoDB, SQL Server)
  - Primary key values are not sequential — what happens to writes?
    - new rows go into the middle of the sorted table, so writes get slower
  - Search by another column — how to make it fast?
    - secondary index: a separate sorted structure that points to the row
- **Which query an index serves:**
  - 20 latest posts — which index?
    - on `created_time`: already sorted, so no need to read and sort everything
  - Search by the first letters — does an index help?
    - yes: values with the same prefix sit next to each other
  - Top search terms for a typed prefix — is an index fast enough?
    - it finds the prefix, but the matches still have to be sorted by score
- **Composite index:**
  - Index on `(status, location)` — which queries can use it?
    - status, or status + location; not location alone
  - Drivers by city, or by city and status — which column goes first?
    - `location`: the column that is also searched alone
- **Search on a map:**
  - Drivers near a point — how to search with a plain index?
    - geohash: one string for both coordinates, search by prefix
  - Drivers near a point — how to search without geohash?
    - split the map into cells: `cell_id → [drivers]`

</details>