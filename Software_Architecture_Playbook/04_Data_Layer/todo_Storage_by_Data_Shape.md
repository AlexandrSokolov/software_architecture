# Storage by Data Shape

Goal: pick the store that fits the business task and the shape of its data. Understanding and application only, no code.

Each item: main tool; alternatives; main trap.

---

- **Full-text search**
  - Main: Elasticsearch / OpenSearch
  - Alternatives: Solr, Meilisearch
  - Trap: the index lags behind the database; it is not the source of truth
- **Huge write volume, key-based access**
  - Main: Cassandra, ScyllaDB, DynamoDB
  - Alternatives: HBase, Google Bigtable, Aerospike
  - Trap: queries must be designed up front; there are no JOINs
- **Flexible documents**
  - Main: MongoDB
  - Alternatives: Couchbase, Azure Cosmos DB, Firestore, CouchDB
  - Trap: relations between documents, denormalization
- **Relationships first (social networks, recommendations, fraud)**
  - Main: Neo4j
  - Alternatives: ArangoDB, Amazon Neptune
  - Trap: hard to scale horizontally; not for simple CRUD
- **Analytics over large volumes**
  - Main: ClickHouse, BigQuery
  - Alternatives: Druid, Pinot (real-time), Snowflake
  - Trap: not for OLTP or point updates
- **Metrics, time series**
  - Main: Prometheus
  - Alternatives: InfluxDB, TimescaleDB, VictoriaMetrics; long-term storage: Thanos, Mimir
  - Trap: label cardinality; Prometheus local storage is not meant for long-term retention
- **Files and large objects**
  - Main: S3 + CDN
  - Alternatives: MinIO
  - Trap: store only the reference in the database
- **SQL + horizontal scaling (NewSQL)**
  - Main: CockroachDB, YugabyteDB, Spanner
  - Alternatives: TiDB, SingleStore, Aurora DSQL; close to it: Vitess (MySQL), Citus (Postgres)
  - Trap: latency of distributed transactions; not every Postgres/MySQL feature is supported
- **Embedded storage engine**
  - Main: RocksDB
  - Alternatives: LevelDB
  - Trap: a library, not a server; used inside Kafka Streams (state store), MyRocks, TiKV

---

## Notes

- **BigQuery and Bigtable are different:** BigQuery is analytics, Bigtable is a wide-column store.
- **MySQL default engine is InnoDB:** MyRocks (on RocksDB) is an alternative engine, supported by Percona and MariaDB.
