# System Design — план чтения

Книги читаются по очереди, целиком: первая книга даёт базовые карточки, следующие добавляют только то, чего ещё нет.
Внутри книги главы идут в порядке этапов. Практика — сразу после своего этапа.
Ни одна глава не пропущена: неважное стоит в конце, в этапе 5.

## Книги

Номера книг постоянные; порядок чтения — другой.

| Порядок чтения | Книга | |
|---|---|---|
| 1 | **Книга 1** | Rylan Liu, *System Design Interview Fundamentals* (2021) — основа |
| 2 | **Книга 3** | Alex Xu, *System Design Interview — An Insider's Guide*, Volume 1 (2nd ed., 2020) |
| 3 | **Книга 2** | Rafael Chinelato del Nero, *Java Systems Design Interview Challenger* (2024) |
| 4 | **Книга 4** | Alex Xu, Sahn Lam, *System Design Interview — An Insider's Guide*, Volume 2 (2022) |

---

## Этапы

1. **Этап 1 — каркас любого ответа**
   1. System Design Interview → `03_System_Foundations/3_System_Design_Interview`
   2. Нефункциональные требования и оценки → `03_System_Foundations/2_Nonfunctional_Requirements` (оценки — `3.2.8_Capacity_Estimation.md`)
   3. Снижение нагрузки и устойчивость → `06_Resilience`
   4. Сообщения и real-time → `06_Resilience` (6.2, 6.6), `08_Integration`
2. **Этап 2 — данные и корректность**
   1. Дизайн API → `08_Integration`
   2. Хранилище данных → `04_Data_Layer`
   3. Согласованность и идемпотентность → `05_Consistency`
3. **Этап 3 — распределённые системы и обработка данных**
   1. Distributed systems (данные и транзакции) → `07_Distributed_Data`, `05_Consistency/2_Distributed_Transactions`
   2. Пакетная и потоковая обработка → `08_Integration/4_Batch_and_Stream_Processing`
4. **Этап 4 — Operability** → `09_Operability` / проект Operability Learning
5. **Этап 5 — остальное**
   1. Специальные структуры и алгоритмы
   2. Сети и протоколы
   3. Безопасность → `11_Security`

---

## 1. Книга 1 — Liu

### Этап 1
1. **Как вести интервью**
   - Гл. 1 Understanding System Design Interview — целиком
   - Гл. 2 System Design Interview Framework — целиком
   - Гл. 3 Interviewer's Perspective — целиком
   - Гл. 4 Communication Tactics and Common Mistakes — всё, кроме «Math With a Purpose»
   - Appendix 7: System Design Framework Cheat Sheet
2. **Нефункциональные требования и оценки**
   - Гл. 4: Math With a Purpose
   - Гл. 5: Back-of-the-Envelope Math
   - Appendix 1: Number Conversions
   - Appendix 2: Capacity Numbers
   - Appendix 3: Math Number Assumptions
   - Appendix 4: Product Math Assumptions
3. **Снижение нагрузки и устойчивость**
   - Гл. 5: Service Discovery and Request Routing
   - Гл. 5: API Gateway
   - Гл. 5: Cache Strategies
   - Гл. 5: Content Delivery Network
   - Гл. 5: Timeout
   - Гл. 5: Exponential Backoff
   - Гл. 5: Fail to Open
   - Гл. 5: Buffering
   - Гл. 5: Sampling
   - Гл. 5: Compression
   - Гл. 5: Pass Only Needed Data
4. **Сообщения и real-time**
   - Гл. 5: Asynchronous Processing
   - Гл. 5: Queue
   - Гл. 5: Real-Time Data Update
5. **Практика**
   - Гл. 6: Emoji Broadcasting
   - Гл. 6: Rate Limiter
   - Гл. 6: Chat Application

### Этап 2
1. **Дизайн API**
   - Гл. 5: API Design
2. **Хранилище данных**
   - Гл. 5: Schema Design
   - Гл. 5: Indexing Strategies
   - Гл. 5: Databases
   - Гл. 5: Full-Text Search
   - Гл. 5: Cold Storage
3. **Согласованность и идемпотентность**
   - Гл. 5: Concurrency Control and Transaction
4. **Практика**
   - Гл. 6: Distributed Counter
   - Гл. 6: Cloud File Storage
   - Гл. 6: Instagram

### Этап 3
1. **Distributed systems**
   - Гл. 5: Replication
   - Гл. 5: Sharding Strategies
   - Гл. 5: Conflict Resolution
   - Гл. 5: ID Generator
   - Гл. 5: Distributed Transaction
2. **Пакетная и потоковая обработка**
   - Гл. 5: Batch Processing
   - Гл. 5: Stream Processing
   - Гл. 5: Lambda Architecture
3. **Практика**
   - Гл. 6: Ridesharing Service
   - Гл. 6: Top Watched YouTube Video

### Этап 4
- Гл. 5: Monitoring

### Этап 5
1. **Специальные структуры и алгоритмы**
   - Appendix 5: Advanced Concepts — целиком (HyperLogLog, Count-Min Sketch, Collaborative Filtering, Operational Transform, Z-Score, EdgeRank, Bloom Filter, TF / IDF, Page Rank)
2. **Сети и протоколы**
   - Гл. 5: Networking
3. **Безопасность**
   - Гл. 5: Security
   - Appendix 6: Security Considerations
4. **Прочее**
   - Гл. 5: Product Solutions — по названию неясно, место уточним при чтении
   - What's Next

---

## 2. Книга 3 — Xu, Volume 1

### Этап 1
1. **Как вести интервью**
   - ✓ Гл. 1 Scale From Zero To Millions Of Users
   - Гл. 3 A Framework For System Design Interviews
2. **Нефункциональные требования и оценки**
   - Гл. 2 Back-of-the-envelope Estimation
3. **Практика**
   - Гл. 4 Design A Rate Limiter
   - Гл. 10 Design A Notification System
   - Гл. 12 Design A Chat System

### Этап 2
1. **Практика**
   - Гл. 8 Design A URL Shortener
   - Гл. 13 Design A Search Autocomplete System
   - Гл. 15 Design Google Drive

### Этап 3
1. **Distributed systems**
   - Гл. 5 Design Consistent Hashing
   - Гл. 6 Design A Key-value Store
   - Гл. 7 Design A Unique ID Generator In Distributed Systems
2. **Практика**
   - Гл. 11 Design A News Feed System
   - Гл. 9 Design A Web Crawler
   - Гл. 14 Design YouTube

### Этап 5
- Forward
- Гл. 16 The Learning Continues
- Afterword

---

## 3. Книга 2 — del Nero

### Этап 1
1. **Как вести интервью**
   - Preface — целиком
   - Гл. 1 Introduction
2. **Нефункциональные требования и оценки**
   - Гл. 2 Fundamentals of Availability
   - Гл. 8 Latency and Throughput
3. **Снижение нагрузки и устойчивость**
   - Гл. 7 Proxy
   - Гл. 9 Load Balancer
   - Гл. 11 Cache
   - Гл. 18 Rate Limiting
4. **Сообщения и real-time**
   - Гл. 16 Periodic Pooling and Streaming
   - Гл. 20 Message Broker
5. **Практика**
   - Гл. 24 Design Discord

### Этап 2
1. **Дизайн API**
   - Гл. 5 Effective API Design
2. **Хранилище данных**
   - Гл. 6 Storage and Databases
   - Гл. 12 Specific Storage Paradigms
3. **Практика**
   - Гл. 23 Design Amazon

### Этап 3
1. **Distributed systems**
   - Гл. 10 Hashing
   - Гл. 13 Database Replica and Sharding
   - Гл. 14 Leader Election
   - Гл. 15 Peer-to-peer
2. **Пакетная и потоковая обработка**
   - Гл. 21 Map Reduce
3. **Практика**
   - Гл. 25 Design Instagram
   - Гл. 26 Design Netflix with Java

### Этап 4
- Гл. 19 Logging and Monitoring
- Гл. 17 Static and Dynamic Configuration

### Этап 5
1. **Сети и протоколы**
   - Гл. 3 Client Server Model
   - Гл. 4 Protocols
2. **Безопасность**
   - Гл. 22 Security with HTTPS
3. **Прочее**
   - Гл. 28 Next Steps

---

## 4. Книга 4 — Xu & Lam, Volume 2

Все главы — практика.

### Этап 1
- Гл. 4 Distributed Message Queue
- Гл. 2 Nearby Friends
- Гл. 10 Real-time Gaming Leaderboard

### Этап 2
- Гл. 7 Hotel Reservation System
- Гл. 1 Proximity Service
- Гл. 8 Distributed Email Service
- Гл. 9 S3-like Object Storage

### Этап 3
- Гл. 11 Payment System
- Гл. 12 Digital Wallet
- Гл. 6 Ad Click Event Aggregation
- Гл. 3 Google Maps

### Этап 4
- Гл. 5 Metrics Monitoring and Alerting System

### Этап 5
- Гл. 13 Stock Exchange
- Foreword, Acknowledgements, Afterword