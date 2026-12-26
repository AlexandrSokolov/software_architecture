# Choosing an Index

**Purpose.** For each query: does it need an index, and of which type.

**Covers:**
- What you control when you create an index.
- Index or not.
- Index type per column.

## What you control

### TODO — Which index for which feature?
<details><summary>Show details</summary>

- **Plain values** (numbers, dates, short strings):
  - exact match, range, sorting, text prefix (`'john%'`) — B-tree, the default
  - exact match only, on long values (URL, token) — hash
  - time range in a huge table filled in time order — BRIN
- **Many values inside one column:**
  - a field inside JSON, an element of an array — GIN (an inverted index)
- **Text:**
  - words in a text — full-text index: GIN on `tsvector` in Postgres, `FULLTEXT` in MySQL
  - any part of a string (`'%term%'`) — trigram index: GIN with `pg_trgm` in Postgres
- **Places and intervals:**
  - points inside an area, nearest places — spatial index: GiST in Postgres, `SPATIAL` in MySQL
  - overlapping intervals, e.g. two bookings of one room — GiST
- **Meaning:**
  - similar texts or images — vector index: HNSW with `pgvector` in Postgres

</details>

### TODO — Each index type: lookup cost and storage
<details><summary>Show details</summary>

- **Questions for each type:**
  - how lookup time changes as the number of rows (N) grows
  - how it stores data — and what that costs on reads, writes and disk
- **Types:**
  - B-tree
    - O(log N), but the base is several hundred (keys per page), not 2
    - 1 million → 1 billion rows adds only 1–2 levels: almost constant in practice, but not O(1)
  - Hash
    - O(1) on average
  - BRIN
  - GIN — also as a full-text and a trigram index
  - GiST / spatial
  - Vector (HNSW)

</details>

### Creating an index — what can you choose?
<details><summary>Show answer</summary>

todo

- **Whether** — each index speeds some reads and slows every write.
- **Which columns, in what order** → [index design](3.4.04_Index_Design.md).
- **Unique or not** — unique also blocks duplicate values.
- **Which rows** — a partial index covers only rows that match a `WHERE` (Postgres; SQL Server calls it a filtered
  index).
- **Expression** — index `LOWER(email)` instead of `email`.
- **Extra columns stored with the key** — [covering index](3.4.04_Index_Design.md#what-is-a-covering-index).
- **Type — only if the database offers a choice:**
  - Postgres: `CREATE INDEX ... USING btree | hash | gin | gist | brin` — `btree` is the default;
  - MySQL InnoDB: B-tree for normal indexes; `FULLTEXT` and `SPATIAL` as separate kinds.

Not chosen here: B-tree vs LSM-tree — it came with the database
([where that choice is made](3.4.02_Choosing_an_Engine.md#b-tree-or-lsm--where-is-that-choice-made)).

</details>

## Index or not

### Column appears in a WHERE — index it or not?
<details><summary>Show answer</summary>

Index it when all three hold:

- **The query runs often, or must be fast** — a rare report can afford a full read.
- **It returns a small share of the rows** — a few out of millions; for a large share the database
  [reads the whole table instead](#index-on-a-status-column-is-ignored--why).
- **The table is big** — a few thousand rows fit in a few pages; reading them all is already fast.

Against: every index [slows every write](#table-with-10-indexes-inserts-slow--why) and takes disk.

Check with `EXPLAIN`: is the index used, and how many rows are read?

</details>

## Index type per column

### Match inside a JSON field — which index?
<details><summary>Show answer</summary>

**Verdict:** a GIN index on the `jsonb` column (Postgres).

**Reasoning:** take `WHERE data @> '{"color": "red"}'`. A B-tree on `data` sorts whole documents as one value — that
order says nothing about the `color` inside them. GIN works like the index at the back of a book: it lists every key
and value found inside the documents, each pointing to the rows that contain it.

**Trade-off:**
- slower writes — every insert adds an entry for each key and value in the document;
- queries always on one known field → a B-tree on just that field, `((data->>'color'))`, is smaller and also serves
  ranges and sorting;
- MySQL has no GIN: index one field through a generated column.

</details>

### Huge time-ordered table, queried by time range — which index?
<details><summary>Show answer</summary>

**Verdict:** a BRIN index on the time column (Postgres), or partition the table by time.

**Reasoning:** take 2 billion log rows, inserted in time order, queried for "the last 24 hours".
- rows arrive in time order, so each run of pages holds a narrow time range;
- BRIN stores only the min and max time per run of pages (128 by default) → megabytes, where a B-tree takes
  gigabytes; a query skips every run whose range can't match;
- partitioning by day or month: the query touches only the partitions in range, and
  [old ones are dropped whole](3.4.04_Index_Design.md#old-data-must-expire--how-do-you-remove-it).

**Trade-off:**
- BRIN works only while disk order follows time; updates or late-arriving old rows mix the order and it stops
  skipping;
- it narrows to runs of pages, not rows — every page in a matching run is read; a B-tree finds the exact rows.

</details>
