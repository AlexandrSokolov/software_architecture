### TODO — Choosing a database: steps

**Вопрос:** вот требования — какую базу я беру, почему, и что было альтернативой?

**Цель:** пройти путь «проблема → варианты → их trade-offs → выбор» для любой задачи и уверенно говорить о главных SQL, NoSQL и NewSQL базах: зачем они, чем платим, когда не брать.

**Опирается на:** `1_Data_Modeling` (какая модель) и `2_Storage_Engines` (какой движок). Здесь они соединяются с остальными требованиями.

**Не сюда:**

- как моделировать данные — `1_Data_Modeling`
- как устроены движки — `2_Storage_Engines`
- теория репликации, sharding, consensus — `07_Distributed_Data`; здесь только то, что умеет конкретная база
- транзакции и DB consistency (isolation, lost update, write skew) — `05_Consistency`, тема уже пройдена; здесь только вопрос, умеет ли это конкретная база

**Обозначения:** ★ — ядро, без этого нельзя на system design; без звезды — для полноты. ≈ — примерное число карточек.

---

Шаги:

- **1. Как выбирать** ★ (≈ 6)
  - 1.1. Идти от требований, а не от базы и не от «мне нужен LSM»: модель и движок — это уже выводы
  - 1.2. Порядок вопросов: данные и главный запрос → нагрузка → размер → транзакции → что нельзя потерять → остальное
  - 1.3. Relational как точка отсчёта: какие причины достаточны, чтобы от неё уйти, а какие нет
  - 1.4. Как это объяснить вслух: проблема, два-три варианта, trade-offs, выбор

- **2. Требования, которые решают** ★ (≈ 20)
  - 2.1. Данные и главный запрос → модель
  - 2.2. Чтение и запись → движок; сравнить peak QPS с тем, что выдерживает одна машина
  - 2.3. Объём и рост → одна машина или много
  - 2.4. Транзакции: нужны ли они на одну запись, на несколько, на разных машинах, и какие базы это умеют
  - 2.5. Можно ли прочитать старое из копии на другом сервере: сильная и eventual consistency, выбор на каждый запрос (quorum); это не consistency из ACID
  - 2.6. Можно ли потерять запись
  - 2.7. Машина упала или пропала сеть между серверами:
    - один leader или запись на любой сервер
    - CAP theorem: во время сбоя сети база либо отказывает (CP), либо отвечает, возможно, старым (AP); это не «выбери два из трёх», сбой сети не выбирают
    - почему ярлыка CP или AP мало: MySQL называют CP, но при чтении с асинхронной реплики это уже не так
  - 2.8. Срок жизни данных: TTL, архив
  - 2.9. Особый поиск: слова, карта, смысл; достаточно ли того, что умеет основная база
  - 2.10. Эксплуатация: managed или своя, цена, лицензия, что знает команда, как потом уйти

- **3. SQL, NoSQL, NewSQL** ★ (≈ 11)
  - 3.1. От чего отказывается NoSQL и что получает взамен
  - 3.2. Как растёт обычная реляционная база: машина больше, реплики для чтения, partitioning, sharding вручную
  - 3.3. NewSQL: SQL и транзакции на многих машинах; чем за это платим
  - 3.4. Границы размылись: что умеют сейчас PostgreSQL и MongoDB
  - 3.5. ACID есть не только у реляционных баз: почему «беру SQL, потому что ACID» и «беру NoSQL, потому что он масштабируется» — слабые аргументы, и чем их заменить

- **4. Паспорта баз** (≈ 54)

  У каждой базы один и тот же набор: модель, движок, транзакции, согласованность, как растёт, TTL, в чём сильна, главная ловушка, когда не брать, чем заменить.

  - **Уровень 1, знать хорошо** ★ (≈ 4 карточки на базу)
    - 4.1. PostgreSQL; рядом MySQL: чем отличаются
    - 4.2. Redis; рядом Valkey, Memcached
    - 4.3. MongoDB
    - 4.4. Cassandra; рядом ScyllaDB; для сравнения HBase
      - одновременная запись в разные копии: Cassandra принимает запись на любом сервере, и две записи могут столкнуться; какая победит (last write wins) и что при этом теряется
      - HBase, Bigtable: ключи лежат по порядку, а не по hash; можно читать диапазон ключей, но ключ, который начинается
        со времени, даёт hot partition
      - column family: колонки, которые читают вместе, хранятся отдельно от остальных
    - 4.5. DynamoDB
      - global secondary index: база сама ведёт вторую таблицу с другим ключом, но читать из неё можно только с отставанием
      - single-table design: разные сущности под одним partition key, чтобы прочитать их одним запросом; трудно читать и менять
    - 4.6. Elasticsearch, OpenSearch
    - 4.7. ClickHouse
  - **Уровень 2, понимать и уметь обосновать** (≈ 2 карточки на пункт)
    - 4.8. CockroachDB, YugabyteDB, Spanner; для сравнения Vitess и Citus
    - 4.9. BigQuery, Snowflake
    - 4.10. Neo4j
    - 4.11. Prometheus, TimescaleDB, InfluxDB
    - 4.12. S3 и object storage
    - 4.13. Aurora
    - 4.14. SQLite, RocksDB, DuckDB: база внутри приложения
    - 4.15. ZooKeeper, etcd: маленькие, но критичные данные
      - задачи: общая конфигурация, какой shard на каком сервере, кто сейчас leader
      - почему не обычная база и не Redis; почему сюда нельзя класть обычные данные
      - как работает consensus — `07_Distributed_Data`
  - **Уровень 3, узнавать имя и сказать, на что похоже** (≈ 8 карточек на всё)
    - 4.16. Couchbase, CouchDB, Firestore, Cosmos DB, Amazon DocumentDB; Bigtable; Aerospike; Neptune, ArangoDB; Druid, Pinot; Solr, Meilisearch; VictoriaMetrics, Thanos, Mimir; TiDB, SingleStore, Aurora DSQL; Pinecone, Qdrant

- **5. Одна из двух: частые пары** ★ (≈ 12)
  - 5.1. PostgreSQL или MongoDB; PostgreSQL или MySQL
  - 5.2. MongoDB или DynamoDB; Cassandra или DynamoDB
  - 5.3. Redis или Memcached; Redis или DynamoDB
  - 5.4. Sharding PostgreSQL вручную или CockroachDB
  - 5.5. Поиск в PostgreSQL или Elasticsearch
  - 5.6. Отчёты на реплике, в ClickHouse или в BigQuery
  - 5.7. Recursive query в PostgreSQL или Neo4j
  - 5.8. TimescaleDB, Prometheus или Cassandra для измерений

- **6. По задачам: проблема → варианты → trade-offs → выбор** ★ (≈ 18)
  - 6.1. Заказы и оплаты; каталог товаров; корзина
  - 6.2. Сессии, коды подтверждения, rate limit
  - 6.3. Чат; лента; друзья и рекомендации
  - 6.4. Датчики; метрики; audit log
  - 6.5. Поиск по сайту; места рядом; leaderboard
  - 6.6. Отчёты и дашборды
  - 6.7. Файлы: фото и видео; старые логи; CSV и PDF, которые потом обрабатывает другой сервис
  - 6.8. Счета пользователей по всему миру
  - 6.9. Общая конфигурация и выбор leader для нескольких серверов

- **7. Несколько баз вместе** ★ (≈ 8)
  - 7.1. Где главная копия (source of truth), а где производные: поиск, кэш, аналитика
  - 7.2. Как их обновлять: outbox, change data capture; почему не писать в две базы сразу
  - 7.3. Чего стоит каждая лишняя база, и когда лучше остаться с одной

- **8. База выбрана неправильно** (≈ 8)
  - 8.1. Частые ошибки: NoSQL «на вырост», Redis как единственная база, Elasticsearch как источник правды, очередь на таблице под большой нагрузкой
  - 8.2. Признаки, что база больше не подходит, и что попробовать до переезда
  - 8.3. Переезд без остановки: запись в обе, перенос старых данных, сверка, переключение

- **9. Practice: защита выбора** ★ (≈ 14)
  - 9.1. Задача с числами: оценить нагрузку, предложить два-три варианта, выбрать
  - 9.2. «А почему не MongoDB?»: ответить на возражение интервьюера
  - 9.3. Требование изменилось: нагрузка выросла в 10 раз, нужна вторая страна, нужны отчёты; что меняется в выборе
  - 9.4. Диагностические: дана система и жалоба, найти, что не так с выбором базы

---

**Предлагаемые файлы** (имена обсудим перед началом):

- `4.3.01_Database_Requirements.md` — шаги 1, 2
- `4.3.02_SQL_NoSQL_NewSQL.md` — шаг 3
- `4.3.03_Databases_Relational_&_NewSQL.md` — паспорта 4.1, 4.8, 4.13
- `4.3.04_Databases_NoSQL.md` — паспорта 4.2–4.5, 4.10
- `4.3.05_Databases_Search_Analytics_&_Other.md` — паспорта 4.6, 4.7, 4.9, 4.11, 4.12, 4.14–4.16
- `4.3.06_Choosing_Between_Databases.md` — шаги 5, 6
- `4.3.07_Several_Databases_&_Migration.md` — шаги 7, 8
- `4.3.08_Choosing_a_Database_Practice.md` — шаг 9

**Старые файлы, что куда:**

- `todo_Storage_by_Data_Shape.md` — все базы и ловушки оттуда разнесены: базы в шаг 4, задачи в шаг 6; LevelDB и MinIO упомянуть рядом с RocksDB и S3
- `4.1.0_Choosing_a_Model.md` — «Relational vs document databases — when?» — в 5.1
- `4.2.01_Why_Indexes.md` — «Picking storage for new data — which questions, in what order?» — в шаг 1.2 (в проекте этой карточки не нашла, проверьте у себя)
- `4.2.02_Choosing_an_Engine.md` — сценарии с названием базы — в шаг 6
- `4.2.06_In_Memory_Databases.md` — «Redis as the only database», «Memcached vs Redis» — в 5.3 и 8.1
- `3.4.13_Search_Engines.md` — «база или поисковый движок» — в 4.6 и 5.5
- `3.4.07_Cloud_Data_Warehouses.md` — пустой, тема в 4.9



### JSON in each database — strengths and limits?
<details><summary>Show answer</summary>

**Works with JSON well:**

- **MongoDB** (document)
  - **Strength** — search, range and sorting by any indexed field, also inside lists; changes a single field
  - **Limit** — 16 MB per document, no foreign keys, joins are weak
- **PostgreSQL, `JSONB`** (relational)
  - **Strength** — joins, constraints and transactions together with other tables; one GIN index finds an exact match in
    any field
  - **Limit** — range and sorting need a separate B-tree index for each field, and it can't be built for a field inside
    a list; a change of one field writes the whole JSON again
- **Redis, JSON type** (key-value)
  - **Strength** — very fast by key, changes a single nested field
  - **Limit** — all data is in memory, the last writes can be lost; search by fields only with Redis Search
- **DynamoDB** (key-value)
  - **Strength** — scales over many machines by itself, changes a single nested field
  - **Limit** — 400 KB per record, indexes only on top-level fields
- **Elasticsearch** (search engine)
  - **Strength** — full-text search
  - **Limit** — usually a copy of the main data, slightly behind it
- **ClickHouse** (analytics)
  - **Strength** — totals over many records, reads only the needed fields
  - **Limit** — not for frequent changes of single records

**Only looks like support:**

- **Cassandra** (wide-column) — `INSERT JSON` exists, but the fields go to columns declared in advance
- **Neo4j** (graph) — nested JSON only as text, no search inside it

JSON-столбец в реляционной базе или document-база
PostgreSQL с `JSONB` и GIN-индексом против document-базы: какие запросы по полям внутри JSON умеет каждая, 
когда хватает PostgreSQL

</details>

### How to store key-value data in a relational database?
<details><summary>Show answer</summary>

**A table with the key as the primary key, and the value, usually JSON:**

```sql
CREATE TABLE sessions (
  token      varchar(64) PRIMARY KEY,   -- key
  data       json NOT NULL,             -- value
  expires_at timestamp NOT NULL
);
```

**The same features, in another way:**

- **Create only if it doesn't exist** — the primary key rejects a duplicate
- **Counter** — `UPDATE ... SET count = count + 1`
- **Sorted data** — a B-tree index
- **TTL** — not built in: queries check `expires_at`, and a cleanup job deletes old rows

**What you get in addition** — transactions together with other tables, and search by other fields.

**When a separate key-value store is better** — a very high load, too much data for one machine, or ready features are
needed, e.g. TTL.

</details>

### Which key-value features are hard to get in a relational database?
<details><summary>Show answer</summary>

**TTL and the rank in a sorted set.**

**TTL (time to live)** — possible, but usually not built in:

- **Rows are related** — e.g. a user expires, but orders still point to this user: delete them too, or keep the user?
  Key-value records are independent, so there is no such question.
- **Deleting is expensive** — each delete changes the table, its indexes and the log on disk. An in-memory key-value
  store only frees the memory.
- **Different purpose** — a relational database usually keeps the main data, which must not disappear by itself. TTL is
  for temporary data, e.g. sessions, codes.

**Rank in a sorted set** — e.g. "what place am I in?", N is the number of players:

- **Relational — O(N):** an index on `score` gives the top 10 fast, but it doesn't know the position of a row. All
  players with a higher score have to be counted.
- **Redis — O(log N):** a sorted set also stores how many items each step skips, so it doesn't count them one by one.

  ```text
  leaderboard   →   1500 Anna, 1200 Ben, 900 Tom

  Relational:   SELECT count(*) + 1 FROM players WHERE score > 900   →   3
  Redis:        ZREVRANK leaderboard Tom                             →   2, counted from 0
  ```

</details>
