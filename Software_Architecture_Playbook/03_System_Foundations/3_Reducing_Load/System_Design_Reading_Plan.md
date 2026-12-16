# System Design — план чтения

Порядок изучения четырёх книг по темам, а не книга за книгой.
Схема для каждой темы: книга 2 — лёгкий вход, книга 1 — вглубь, затем практика на задаче.
Практика идёт сразу после 1–3 тем.

## Книги

1. **Книга 1** — Rylan Liu, *System Design Interview Fundamentals* (2021).
2. **Книга 2** — Rafael Chinelato del Nero, *Java Systems Design Interview Challenger* (2024).
3. **Книга 3** — Alex Xu, *System Design Interview — An Insider's Guide*, Volume 1 (2nd ed., 2020).
4. **Книга 4** — Alex Xu, Sahn Lam, *System Design Interview — An Insider's Guide*, Volume 2 (2022).

> Книга 4 ещё не пришла: в план вписана по оглавлению. Её главы — практика, кирпичиков в ней нет.
> Названия глав 8–10 даны по памяти — сверить, когда книга придёт.

Справочники, не читать целиком: Karan Pratap Singh, *System Design*; *Grokking the System Design Interview*.
Потом, отдельный трек «роль архитектора»: Paradkar, *Cracking the IT Architect Interview*.
Не открывать: Bojinca, *How to Become an IT Architect*; Groks King; второй файл Xu (дубль).

---

## Блок A. Рамка

1. **Общая карта**
   1. Книга 3, гл. 1 «Scale from Zero to Millions of Users».
2. **Оценки нагрузки**
   1. Книга 3, гл. 2.
   2. Книга 1, «Back-of-the-Envelope Math», приложения 1–4.
3. **Как вести ответ**
   1. Книга 3, гл. 3.
   2. Книга 1, гл. 2–4.

## Блок B. Снижение нагрузки — `todo_Reducing_Load.md`

4. **Почему локальный кэш в процессе не помогает**
   1. Книга 3, гл. 1, раздел о stateless web tier.
   2. Книга 2, гл. 11, «What is stale Data?».
   3. Книга 1, «Cache Strategies» → «Failure Scenario and Redundancy».
   - Инструменты: локальный — Caffeine, Guava; общий — Redis; гибрид near cache — Redisson local cache, Hazelcast.
5. **Кэш**
   1. Книга 2, гл. 11.
   2. Книга 1, «Cache Strategies», «Content Delivery Network».
   3. **Практика:** книга 3, гл. 13 «Search Autocomplete».
   - Инструменты: Redis, Memcached; альтернатива — Hazelcast; CDN — Cloudflare, CloudFront.
   - Паттерны: cache-aside, write-through, write-behind.
6. **Rate limiting**
   1. Книга 2, гл. 18.
   2. Книга 3, гл. 4.
   3. **Практика:** книга 1, гл. 6, задача «Rate Limiter» (раздел «Data Storage Long Time Horizon» — «три в день»).
   - Инструменты: Redis (INCR + EXPIRE, Lua-скрипт, sorted set); Bucket4j; Resilience4j RateLimiter (только локально);
     на шлюзе — Nginx, Spring Cloud Gateway, Kong.
   - Алгоритмы: token bucket, leaky bucket, fixed window, sliding window.
7. **Очереди, асинхронность, дубли**
   1. Книга 2, гл. 20.
   2. Книга 1, «Asynchronous Processing», «Queue», «Idempotency».
   3. Книга 1, приложение 5: Bloom filter, HyperLogLog.
   4. **Практика:** книга 3, гл. 10 «Notification System» — очередь, повторы, дубли.
   5. **Практика:** книга 1, гл. 6, задача «Distributed Counter».
   6. **Практика:** книга 4, гл. 11 «Payment System» — дубли перед идемпотентным сервисом.
   7. **Практика:** книга 4, гл. 4 «Distributed Message Queue».
   - Инструменты: Kafka, RabbitMQ, SQS.
   - Защита от дублей: Redis SET NX с TTL; таблица idempotency key с уникальным ключом в БД; Bloom filter.
8. **Балансировка и соединения в реальном времени**
   1. Книга 2, гл. 7, 9, 16.
   2. Книга 1, «Service Discovery and Request Routing», «Real-Time Data Update».
   3. **Практика:** книга 1, гл. 6, задача «Emoji Broadcasting».
   - Инструменты: Nginx, HAProxy, Envoy, AWS ALB; service discovery — Consul, Eureka, Kubernetes Service.
   - Протоколы: short poll, long poll, SSE, WebSocket.

## Блок C. Координация и ID — `todo_Coordination_&_Unique_IDs.md`

9. **Хеширование**
   1. Книга 2, гл. 10.
   2. Книга 3, гл. 5 «Consistent Hashing».
   - Где встречается: Cassandra, DynamoDB; в Redis Cluster вместо этого hash slots; альтернатива — rendezvous hashing.
10. **Генерация ID**
    1. Книга 1, «ID Generator».
    2. Книга 3, гл. 7.
    3. **Практика:** книга 3, гл. 8 «URL Shortener».
    - Варианты: UUID (v4, v7), ULID, sequence в БД с шагом, Snowflake, ticket server.
11. **Конкурентный доступ и согласованность**
    1. Книга 2, гл. 14.
    2. Книга 1, «Concurrency Control and Transaction», «Distributed Transaction», «Conflict Resolution».
    3. **Практика:** книга 4, гл. 7 «Hotel Reservation».
    4. **Практика:** книга 4, гл. 12 «Digital Wallet».
    5. **Практика:** книга 1, гл. 6, задача «Ridesharing Service».
    - Инструменты: ZooKeeper, etcd, Consul; блокировки в Redis — Redisson, Redlock;
      блокировки в БД — SELECT FOR UPDATE, оптимистичная через @Version; fencing token.

## Блок D. Хранилище по форме данных — `todo_Storage_by_Data_Shape.md`

12. **Выбор хранилища**
    1. Книга 2, гл. 6, 12, 13.
    2. Книга 1, «Indexing Strategies», «Databases», «Replication», «Sharding Strategies», «Full-Text Search».
    3. Книга 3, гл. 6 «Key-Value Store».
    4. **Практика:** книга 1, гл. 6, задача «Cloud File Storage»; книга 3, гл. 15 «Google Drive».
    5. **Практика:** книга 4, гл. 1–2 (гео), гл. 5 (time series), гл. 9 (S3).
    - Инструменты по форме данных:
      - реляционные — PostgreSQL, MySQL;
      - документы — MongoDB;
      - ключ-значение и wide-column — Redis, DynamoDB, Cassandra;
      - поиск — Elasticsearch, OpenSearch;
      - графы — Neo4j;
      - временные ряды — Prometheus, InfluxDB, TimescaleDB;
      - аналитика — ClickHouse;
      - гео — PostGIS, Redis GEO;
      - файлы — S3, MinIO;
      - NewSQL — CockroachDB, YugabyteDB, Spanner.

## Блок E. Целые системы — повторение

13. Книга 3, гл. 9, 11, 12, 14.
14. Книга 1, гл. 6: «Top Watched YouTube Video», «Instagram», «Chat Application».
15. Книга 4, гл. 3, 6, 8, 10, 13.

---

## Что не вошло и почему

1. **Сети и протоколы** — книга 2, гл. 3, 4, 22; книга 1, «Networking», «Security».
   База бэкенд-разработчика, только справочно.
2. **Пакетная и потоковая обработка** — книга 1, «Batch Processing», «Stream Processing»; книга 2, гл. 21.
   Отдельная большая тема, её закроет изучение Kafka и стриминга.
3. **Надёжность и наблюдаемость** — книга 2, гл. 2, 8, 19; книга 1, «Monitoring», «Timeout», «Exponential Backoff».
   Для этого отдельные треки: Operability и Resilience.
4. **Дизайн API** — книга 2, гл. 5; книга 1, «API Design» (кроме идемпотентности).
   Известно, в плейбуке это `08_Integration`.
5. **Узкие темы** — книга 2, гл. 15 (peer-to-peer, gossip), гл. 17 (конфигурация);
   книга 1, «Compression», «Buffering», «Sampling». На собеседованиях редко.
6. **Слабые разборы** — книга 2, гл. 23–26 (Amazon, Discord, Instagram, Netflix).
   Те же задачи, что в книгах 1 и 3, только поверхностнее.
7. **Вводные и заключения** — книга 2, гл. 1 и 28; книга 3, гл. 16.
