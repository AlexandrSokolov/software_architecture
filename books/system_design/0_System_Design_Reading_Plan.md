# System Design — план чтения

Книги читаются по очереди, целиком: первая книга даёт базовые карточки, следующие добавляют только то, чего ещё нет.
Внутри книги главы идут в порядке этапов. Практика — сразу после своего этапа.
Ни одна глава не пропущена: неважное стоит в конце, в этапе 5.

Путь после `→` — файл в playbook, куда идут карточки. `x` в имени — файла ещё нет, номер временный.
Практика (разбор задач целиком) → `10_Architecture_Traps`, по файлу на задачу; механизмы из задачи — в файлы своего
этапа.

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
   4. Сообщения и real-time → `06_Resilience/1_Load_Management/6.1.05_Queues_&_Async_Processing.md`, `08_Integration/1_API_Design`
2. **Этап 2 — данные и корректность**
   1. Дизайн API → `08_Integration/1_API_Design`
   2. Хранилище данных → `04_Data_Layer`
   3. Согласованность и идемпотентность → `05_Consistency`
3. **Этап 3 — распределённые системы и обработка данных**
   1. Distributed systems (данные и транзакции) → `07_Distributed_Data`, `05_Consistency/2_Distributed_Transactions`
   2. Пакетная и потоковая обработка → `08_Integration/5_Batch_and_Stream_Processing`
4. **Этап 4 — Operability** → проект Operability Learning (вне playbook)
5. **Этап 5 — остальное**
   1. Специальные структуры и алгоритмы
   2. Сети и протоколы
   3. Безопасность → `11_Security`

---

## 1. Книга 1 — Liu

### Этап 1
1. **System Design Interview**
   - Гл. 1 Understanding System Design Interview — целиком → `03_System_Foundations/3_System_Design_Interview/3.3.01_Interview_Framework.md`
   - Гл. 2 System Design Interview Framework — целиком → `03_System_Foundations/3_System_Design_Interview/3.3.01_Interview_Framework.md` … `3.3.06_Interview_Phrases.md` (готово)
   - Гл. 3 Interviewer's Perspective — целиком → `03_System_Foundations/3_System_Design_Interview/3.3.x_Interviewer_Perspective.md`; фразы → `03_System_Foundations/3_System_Design_Interview/3.3.06_Interview_Phrases.md`
   - Гл. 4 Communication Tactics and Common Mistakes — всё, кроме «Math With a Purpose» → `03_System_Foundations/3_System_Design_Interview/3.3.x_Communication_Tactics_&_Mistakes.md`; фразы → `03_System_Foundations/3_System_Design_Interview/3.3.06_Interview_Phrases.md`
   - Appendix 7: System Design Framework Cheat Sheet → сверить с `03_System_Foundations/3_System_Design_Interview/3.3.01_Interview_Framework.md`
2. **Нефункциональные требования и оценки**
   - Гл. 4: Math With a Purpose → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.8_Capacity_Estimation.md`
   - Гл. 5: Back-of-the-Envelope Math → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.8_Capacity_Estimation.md`
   - Appendix 1: Number Conversions → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.8_Capacity_Estimation.md`
   - Appendix 2: Capacity Numbers → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.8_Capacity_Estimation.md`
   - Appendix 3: Math Number Assumptions → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.8_Capacity_Estimation.md`
   - Appendix 4: Product Math Assumptions → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.8_Capacity_Estimation.md`
3. **Снижение нагрузки и устойчивость**
   - Гл. 5: Service Discovery and Request Routing → `06_Resilience/1_Load_Management/6.1.01_Load_Balancing_&_Routing.md`
   - Гл. 5: API Gateway → `06_Resilience/1_Load_Management/6.1.01_Load_Balancing_&_Routing.md`
   - Гл. 5: Cache Strategies → `06_Resilience/1_Load_Management/6.1.03_Caching.md`; часть «Failure Scenario and Redundancy» → `06_Resilience/1_Load_Management/6.1.02_Local_vs_Shared_State.md`
   - Гл. 5: Content Delivery Network → `06_Resilience/1_Load_Management/6.1.03_Caching.md`
   - Гл. 5: Timeout → `06_Resilience/2_Dependency_Failures/6.2.01_Timeouts_&_Retries.md`
   - Гл. 5: Exponential Backoff → `06_Resilience/2_Dependency_Failures/6.2.01_Timeouts_&_Retries.md`
   - Гл. 5: Fail to Open → `06_Resilience/1_Load_Management/6.1.07_Overload_Protection.md` (возможно, `06_Resilience/2_Dependency_Failures/6.2.x_Fallbacks_&_Fail_Open.md` — решим при чтении)
   - Гл. 5: Buffering → `06_Resilience/1_Load_Management/6.1.06_Less_Data_Over_the_Network.md`
   - Гл. 5: Sampling → `06_Resilience/1_Load_Management/6.1.06_Less_Data_Over_the_Network.md`
   - Гл. 5: Compression → `06_Resilience/1_Load_Management/6.1.06_Less_Data_Over_the_Network.md`
   - Гл. 5: Pass Only Needed Data → `06_Resilience/1_Load_Management/6.1.06_Less_Data_Over_the_Network.md`
4. **Сообщения и real-time**
   - Гл. 5: Asynchronous Processing → `06_Resilience/1_Load_Management/6.1.05_Queues_&_Async_Processing.md`
   - Гл. 5: Queue → `06_Resilience/1_Load_Management/6.1.05_Queues_&_Async_Processing.md`
   - Гл. 5: Real-Time Data Update → `08_Integration/1_API_Design/8.1.x_Real-Time_Updates.md`
5. **Практика**
   - Гл. 6: Emoji Broadcasting → `10_Architecture_Traps/10.x_Emoji_Broadcasting.md`
   - Гл. 6: Rate Limiter → `10_Architecture_Traps/10.x_Rate_Limiter.md`; механизм → `06_Resilience/1_Load_Management/6.1.04_Rate_Limiting.md`
   - Гл. 6: Chat Application → `10_Architecture_Traps/10.x_Chat_Application.md`

### Этап 2
1. **Дизайн API**
   - Гл. 5: API Design → `08_Integration/1_API_Design/8.1.x_API_Design.md` (проверить пересечение с `08_Integration/2_Encoding_and_Evolution/8.1.4_API_Design_and_Contracts.md`)
2. **Хранилище данных**
   - Гл. 5: Schema Design → `04_Data_Layer/1_Data_Modeling/4.1.0_Choosing_a_Model.md`
   - Гл. 5: Indexing Strategies → `04_Data_Layer/2_Storage_and_Retrieval/1_OLTP/4.2.03_Choosing_an_Index.md`, `04_Data_Layer/2_Storage_and_Retrieval/1_OLTP/4.2.04_Index_Design.md`
   - Гл. 5: Databases → `04_Data_Layer/1_Data_Modeling/4.1.0_Choosing_a_Model.md`
   - Гл. 5: Full-Text Search → `04_Data_Layer/2_Storage_and_Retrieval/3_Multidimensional_and_Full_Text/3.4.11_Full_Text_Search.md`
   - Гл. 5: Cold Storage → `04_Data_Layer/2_Storage_and_Retrieval/4.2.x_Cold_Storage.md`
3. **Согласованность и идемпотентность**
   - Гл. 5: Concurrency Control and Transaction → `05_Consistency/1_DB_Consistency/5.1.01_Transactions.md`, `05_Consistency/1_DB_Consistency/5.1.03_Lost_Updates.md`
4. **Практика**
   - Гл. 6: Distributed Counter → `10_Architecture_Traps/10.x_Distributed_Counter.md`
   - Гл. 6: Cloud File Storage → `10_Architecture_Traps/10.x_Cloud_File_Storage.md`
   - Гл. 6: Instagram → `10_Architecture_Traps/10.x_Instagram.md`

### Этап 3
1. **Distributed systems**
   - Гл. 5: Replication → `07_Distributed_Data/1_Replication/7.1.1_Single_Leader_Replication.md` … `7.1.5_Leaderless_Replication.md`
   - Гл. 5: Sharding Strategies → `07_Distributed_Data/2_Partitioning/7.2.x_Sharding_Strategies.md`
   - Гл. 5: Conflict Resolution → `07_Distributed_Data/1_Replication/7.1.4_Multi_Leader_Replication.md`
   - Гл. 5: ID Generator → `07_Distributed_Data/4_Consistency_and_Consensus/7.4.x_Unique_IDs.md`
   - Гл. 5: Distributed Transaction → `05_Consistency/2_Distributed_Transactions/5.2.x_Distributed_Transactions.md`
2. **Пакетная и потоковая обработка**
   - Гл. 5: Batch Processing → `08_Integration/5_Batch_and_Stream_Processing/8.5.x_Batch_Processing.md`
   - Гл. 5: Stream Processing → `08_Integration/5_Batch_and_Stream_Processing/8.5.x_Stream_Processing.md`
   - Гл. 5: Lambda Architecture → `08_Integration/5_Batch_and_Stream_Processing/8.5.x_Stream_Processing.md`
3. **Практика**
   - Гл. 6: Ridesharing Service → `10_Architecture_Traps/10.x_Ridesharing_Service.md`
   - Гл. 6: Top Watched YouTube Video → `10_Architecture_Traps/10.x_Top_Watched_YouTube_Video.md`

### Этап 4
- Гл. 5: Monitoring → проект Operability Learning

### Этап 5
1. **Специальные структуры и алгоритмы**
   - Appendix 5: Advanced Concepts — целиком (HyperLogLog, Count-Min Sketch, Collaborative Filtering, Operational Transform, Z-Score, EdgeRank, Bloom Filter, TF / IDF, Page Rank) → `04_Data_Layer/2_Storage_and_Retrieval/4.2.x_Probabilistic_Data_Structures.md` (HyperLogLog, Count-Min Sketch, Bloom Filter); остальное — место уточним при чтении
2. **Сети и протоколы**
   - Гл. 5: Networking → `08_Integration/1_API_Design/8.1.x_Networking_&_Protocols.md`
3. **Безопасность**
   - Гл. 5: Security → `11_Security/11.x_Security_Basics.md`
   - Appendix 6: Security Considerations → `11_Security/11.x_Security_Basics.md`
4. **Прочее**
   - Гл. 5: Product Solutions — по названию неясно, место уточним при чтении
   - What's Next — без карточек

---

## 2. Книга 3 — Xu, Volume 1

### Этап 1
1. **System Design Interview**
   - ✓ Гл. 1 Scale From Zero To Millions Of Users → `06_Resilience/6.0_Load_and_Resilience_Overview.md`, `06_Resilience/1_Load_Management/6.1.01_Load_Balancing_&_Routing.md`, `06_Resilience/1_Load_Management/6.1.02_Local_vs_Shared_State.md`, `06_Resilience/1_Load_Management/6.1.03_Caching.md`
   - Гл. 3 A Framework For System Design Interviews → `03_System_Foundations/3_System_Design_Interview/3.3.01_Interview_Framework.md` … `3.3.06_Interview_Phrases.md`
2. **Нефункциональные требования и оценки**
   - Гл. 2 Back-of-the-envelope Estimation → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.8_Capacity_Estimation.md`
3. **Практика**
   - Гл. 4 Design A Rate Limiter → `10_Architecture_Traps/10.x_Rate_Limiter.md`; механизм → `06_Resilience/1_Load_Management/6.1.04_Rate_Limiting.md`
   - Гл. 10 Design A Notification System → `10_Architecture_Traps/10.x_Notification_System.md`
   - Гл. 12 Design A Chat System → `10_Architecture_Traps/10.x_Chat_Application.md`

### Этап 2
1. **Практика**
   - Гл. 8 Design A URL Shortener → `10_Architecture_Traps/10.x_URL_Shortener.md`
   - Гл. 13 Design A Search Autocomplete System → `10_Architecture_Traps/10.x_Search_Autocomplete.md`
   - Гл. 15 Design Google Drive → `10_Architecture_Traps/10.x_Cloud_File_Storage.md`

### Этап 3
1. **Distributed systems**
   - Гл. 5 Design Consistent Hashing → `07_Distributed_Data/2_Partitioning/7.2.x_Consistent_Hashing.md`
   - Гл. 6 Design A Key-value Store → `07_Distributed_Data/1_Replication/7.1.5_Leaderless_Replication.md`, `07_Distributed_Data/2_Partitioning/7.2.x_Consistent_Hashing.md`
   - Гл. 7 Design A Unique ID Generator In Distributed Systems → `07_Distributed_Data/4_Consistency_and_Consensus/7.4.x_Unique_IDs.md`
2. **Практика**
   - Гл. 11 Design A News Feed System → `10_Architecture_Traps/10.x_News_Feed.md`
   - Гл. 9 Design A Web Crawler → `10_Architecture_Traps/10.x_Web_Crawler.md`
   - Гл. 14 Design YouTube → `10_Architecture_Traps/10.x_YouTube.md`

### Этап 5
- Forward — без карточек
- Гл. 16 The Learning Continues — без карточек
- Afterword — без карточек

---

## 3. Книга 2 — del Nero

### Этап 1
1. **System Design Interview**
   - Preface — целиком → `03_System_Foundations/3_System_Design_Interview/3.3.01_Interview_Framework.md`
   - Гл. 1 Introduction → `03_System_Foundations/3_System_Design_Interview/3.3.01_Interview_Framework.md`
2. **Нефункциональные требования и оценки**
   - Гл. 2 Fundamentals of Availability → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.4_Reliability.md`, `03_System_Foundations/2_Nonfunctional_Requirements/3.2.5_Measuring_Reliability.md`
   - Гл. 8 Latency and Throughput → `03_System_Foundations/2_Nonfunctional_Requirements/3.2.1_Performance.md`, `03_System_Foundations/2_Nonfunctional_Requirements/3.2.2_Managing_Throughput.md`, `03_System_Foundations/2_Nonfunctional_Requirements/3.2.3_Measuring_Performance.md`
3. **Снижение нагрузки и устойчивость**
   - Гл. 7 Proxy → `06_Resilience/1_Load_Management/6.1.01_Load_Balancing_&_Routing.md`
   - Гл. 9 Load Balancer → `06_Resilience/1_Load_Management/6.1.01_Load_Balancing_&_Routing.md`
   - Гл. 11 Cache → `06_Resilience/1_Load_Management/6.1.03_Caching.md`; «What is stale Data?» → `06_Resilience/1_Load_Management/6.1.02_Local_vs_Shared_State.md`
   - Гл. 18 Rate Limiting → `06_Resilience/1_Load_Management/6.1.04_Rate_Limiting.md`
4. **Сообщения и real-time**
   - Гл. 16 Periodic Pooling and Streaming → `08_Integration/1_API_Design/8.1.x_Real-Time_Updates.md`
   - Гл. 20 Message Broker → `06_Resilience/1_Load_Management/6.1.05_Queues_&_Async_Processing.md`
5. **Практика**
   - Гл. 24 Design Discord → `10_Architecture_Traps/10.x_Discord.md`

### Этап 2
1. **Дизайн API**
   - Гл. 5 Effective API Design → `08_Integration/1_API_Design/8.1.x_API_Design.md`
2. **Хранилище данных**
   - Гл. 6 Storage and Databases → `04_Data_Layer/1_Data_Modeling/4.1.0_Choosing_a_Model.md`
   - Гл. 12 Specific Storage Paradigms → `04_Data_Layer/1_Data_Modeling/4.1.1_Relational.md` … `4.1.6_Dimensional.md`
3. **Практика**
   - Гл. 23 Design Amazon → `10_Architecture_Traps/10.x_Amazon.md`

### Этап 3
1. **Distributed systems**
   - Гл. 10 Hashing → `07_Distributed_Data/2_Partitioning/7.2.x_Consistent_Hashing.md`
   - Гл. 13 Database Replica and Sharding → `07_Distributed_Data/1_Replication/7.1.1_Single_Leader_Replication.md`, `07_Distributed_Data/2_Partitioning/7.2.x_Sharding_Strategies.md`
   - Гл. 14 Leader Election → `07_Distributed_Data/4_Consistency_and_Consensus/7.4.x_Leader_Election.md`
   - Гл. 15 Peer-to-peer → `07_Distributed_Data/1_Replication/7.1.5_Leaderless_Replication.md` (место уточним при чтении)
2. **Пакетная и потоковая обработка**
   - Гл. 21 Map Reduce → `08_Integration/5_Batch_and_Stream_Processing/8.5.x_Batch_Processing.md`
3. **Практика**
   - Гл. 25 Design Instagram → `10_Architecture_Traps/10.x_Instagram.md`
   - Гл. 26 Design Netflix with Java → `10_Architecture_Traps/10.x_Netflix.md`

### Этап 4
- Гл. 19 Logging and Monitoring → проект Operability Learning
- Гл. 17 Static and Dynamic Configuration → `02_Application_Architecture/2.x_Configuration.md`

### Этап 5
1. **Сети и протоколы**
   - Гл. 3 Client Server Model → `08_Integration/1_API_Design/8.1.x_Networking_&_Protocols.md`
   - Гл. 4 Protocols → `08_Integration/1_API_Design/8.1.x_Networking_&_Protocols.md`
2. **Безопасность**
   - Гл. 22 Security with HTTPS → `11_Security/11.x_HTTPS_&_TLS.md`
3. **Прочее**
   - Гл. 28 Next Steps — без карточек

---

## 4. Книга 4 — Xu & Lam, Volume 2

Все главы — практика.

### Этап 1
- Гл. 4 Distributed Message Queue → `10_Architecture_Traps/10.x_Distributed_Message_Queue.md`
- Гл. 2 Nearby Friends → `10_Architecture_Traps/10.x_Nearby_Friends.md`
- Гл. 10 Real-time Gaming Leaderboard → `10_Architecture_Traps/10.x_Gaming_Leaderboard.md`

### Этап 2
- Гл. 7 Hotel Reservation System → `10_Architecture_Traps/10.x_Hotel_Reservation.md`
- Гл. 1 Proximity Service → `10_Architecture_Traps/10.x_Proximity_Service.md`
- Гл. 8 Distributed Email Service → `10_Architecture_Traps/10.x_Email_Service.md`
- Гл. 9 S3-like Object Storage → `10_Architecture_Traps/10.x_Object_Storage.md`

### Этап 3
- Гл. 11 Payment System → `10_Architecture_Traps/10.x_Payment_System.md`
- Гл. 12 Digital Wallet → `10_Architecture_Traps/10.x_Digital_Wallet.md`
- Гл. 6 Ad Click Event Aggregation → `10_Architecture_Traps/10.x_Ad_Click_Aggregation.md`
- Гл. 3 Google Maps → `10_Architecture_Traps/10.x_Google_Maps.md`

### Этап 4
- Гл. 5 Metrics Monitoring and Alerting System → `10_Architecture_Traps/10.x_Metrics_Monitoring.md`

### Этап 5
- Гл. 13 Stock Exchange → `10_Architecture_Traps/10.x_Stock_Exchange.md`
- Foreword, Acknowledgements, Afterword — без карточек
