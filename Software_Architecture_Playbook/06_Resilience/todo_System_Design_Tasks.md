# System Design Tasks

Goal: see and hear the typical system design interview tasks. Each task: the setup, the solution by layers (from the outer edge to the database), and the follow-up questions interviewers usually ask. Many solutions repeat across tasks — that is expected.

---

## 1. Validation gate, 3 successful checks per customer per day

Customers send an ID; we validate it at an external system and reply valid/invalid. Limit: 3 successful validations per customer per day. Millions of requests, many from the same customer.

Layers:

- **Edge (API gateway / Nginx):** coarse per-IP limit per second; cuts floods before they reach the app. Doesn't know what "successful" means.
- **App, local cache (Caffeine):** customers already blocked today → reject without any network call. Only a negative cache with a short TTL, separate per pod.
- **Shared counter (Redis):** successful checks per customer for today; check and reserve atomically (Lua). Reserve before the external call, release if it fails.
- **External call:** timeout, circuit breaker; an idempotency key, so a retry isn't counted twice.
- **Database (Postgres):** durable record of successes, unique per customer + request; source of truth, Redis is rebuilt from it after a loss.

Follow-ups: Redis is down — fail open or fail closed? Why not a counter in the database only? Why does `ConcurrentHashMap` break on 3 pods?

---

## 2. Kafka consumer, skip duplicates before an idempotent service

A consumer reads from an input topic, calls a service that stores the message (idempotent by message ID), and publishes the result to an output topic. The producer of the input topic is unknown and may send the same message several times.

Layers:

- **Producer side (Kafka):** idempotent producer removes broker-level duplicates from producer retries; doesn't help when the application itself sends twice.
- **Consumer, dedup filter (Redis `SET NX` + TTL):** processed message IDs; a duplicate is skipped before any remote call.
- **Downstream service:** unique constraint on message ID; a duplicate returns "already done" as success.
- **Output topic:** result published with the same key; downstream consumers stay idempotent too.

Follow-ups: what if the consumer crashes after the call but before marking the ID? How long should the TTL be? Why is the filter not enough on its own?

---

## 3. URL shortener

Create a short link for a long URL; redirect by short code. Reads far outnumber writes.

Layers:

- **CDN / edge:** cache popular redirects close to users.
- **ID generation:** Snowflake-style or a pre-allocated range per instance, encoded in base62; no collisions, no central bottleneck.
- **Cache (Redis):** short code → URL for hot links.
- **Database:** key-value or relational with a unique code; sharding by code if it grows.

Follow-ups: 301 or 302 redirect (analytics)? Same long URL twice — same code? How to expire links?

---

## 4. Flash sale, limited stock

100 items, 1 million users click "buy" at the same second. No overselling.

Layers:

- **Edge:** rate limit and a waiting room / queue page; drop bots.
- **Stock gate (Redis):** atomic decrement; at zero, reject instantly without touching the database.
- **Queue (Kafka):** accepted orders processed at a pace the database can take.
- **Database:** stock check with a constraint or conditional update (`stock > 0`); final source of truth.
- **Payment timeout:** a reserved item returns to stock if not paid in time.

Follow-ups: Redis says yes, database says no — what does the user see? How to stop one user buying all items?

---

## 5. Webhook receiver

A payment provider sends webhooks. They can come twice, out of order, or not at all.

Layers:

- **Endpoint:** verify signature, store the raw event, reply 200 fast; no business logic before the ack.
- **Dedup:** unique event ID in the database (optionally Redis in front).
- **Async processing:** worker reads stored events; ordering by event timestamp or version, not by arrival.
- **Reconciliation:** periodic job pulls state from the provider's API to find missed events.

Follow-ups: why store before ack? What if processing fails — who retries? How to handle an "update" arriving before "create"?

---

## 6. Sending notifications without duplicates

After an order is placed, send exactly one email or push notification.

Layers:

- **Order service:** outbox table in the same transaction as the order.
- **Relay:** reads the outbox, publishes to Kafka.
- **Notification consumer:** dedup by notification ID; idempotency key at the email provider.
- **Provider limits:** rate limit and retry with backoff.

Follow-ups: why not send the email inside the transaction? Which duplicates still slip through?

---

## 7. Hot product page, cache stampede

A viral product page; its cache entry expires and thousands of requests hit the database at once.

Layers:

- **CDN:** cache the page or its static parts.
- **Cache (Redis):** one request rebuilds the entry (lock or "single flight"), others wait or get the stale value.
- **Expiry:** refresh before expiry; random jitter on TTLs so keys don't expire together.
- **Local cache (L1):** a few seconds of local caching on each pod for the hottest keys.

Follow-ups: stale data for a few seconds — acceptable? How to find hot keys?

---

## 8. Product search

Full-text search with filters over millions of products stored in Postgres.

Layers:

- **Source of truth:** Postgres.
- **Sync:** CDC (Debezium) or outbox → Kafka → indexer.
- **Search (Elasticsearch):** text search, filters, ranking.
- **Read path:** search returns IDs, details are loaded from the database or cache.

Follow-ups: product changed but search shows the old version — how long, is that OK? How to rebuild the index from scratch?

---

## 9. Payment API, no double charge

A client calls "charge" and times out; it retries. The customer must be charged once.

Layers:

- **Client:** sends an idempotency key with every request, the same key on retry.
- **API:** stores key + result; a repeated key returns the stored result.
- **Concurrency:** two requests with the same key at once — unique constraint or lock on the key.
- **Payment provider:** pass the idempotency key further down.

Follow-ups: how long to keep the keys? Same key, different body — what to answer?

---

## 10. Public API rate limiter by plan

Free plan: 100 requests per minute, paid: 10,000. Many API instances.

Layers:

- **Gateway:** limits per API key, plan read from config/cache.
- **Algorithm:** token bucket or sliding window; fixed window has bursts at the edges.
- **Shared state (Redis):** counters per key, atomic via Lua.
- **Response:** 429 with `Retry-After` and remaining-quota headers.

Follow-ups: Redis latency on every request — how to reduce it? Limits across regions?

---

## 11. Unique ID generator

Many services on many nodes need unique, roughly time-ordered IDs.

Layers:

- **Options:** database sequence, UUID (v4 random / v7 time-ordered), Snowflake (time + node + sequence).
- **Node ID assignment:** from config or a coordinator (ZooKeeper/etcd).
- **Database impact:** random UUIDs fragment B-tree indexes; time-ordered IDs don't.

Follow-ups: clock goes backwards — what happens? Are IDs allowed to reveal order volume?

---

## 12. Scheduled job, run once on many pods

A nightly job must run once, but the app runs on 5 pods.

Layers:

- **Lock:** ShedLock (database) or a Redis / etcd lock.
- **Lock timeout:** longer than the job, but not forever if the pod dies.
- **Idempotent job:** safe to run twice anyway.
- **Alternative:** a separate scheduler (Kubernetes CronJob) instead of in-app scheduling.

Follow-ups: the lock expired while the job was still running — now what? Fencing token?

---

## 13. Leaderboard, top-N

A game with millions of players; show the top 100 and each player's own rank in real time.

Layers:

- **Redis sorted set:** score per player, top-N and rank in O(log n).
- **Durability:** scores stored in the database; Redis rebuilt from it.
- **Scale:** shard by region or time period (daily / weekly boards).

Follow-ups: rank of a player among 100 million — exact or approximate? Ties?

---

## 14. Likes and view counters at scale

A popular post receives thousands of likes per second.

Layers:

- **Write path:** increments go to Redis or Kafka, not straight to one database row.
- **Batching:** a job flushes aggregated counts to the database every few seconds.
- **Hot key:** split one counter into several sub-counters and sum them on read.
- **Read path:** the approximate count is fine.

Follow-ups: one user likes twice? Exact or approximate count?

---

## 15. Large file upload

Users upload videos up to 5 GB.

Layers:

- **Upload:** pre-signed URL; client uploads straight to S3, not through the app.
- **Multipart:** upload in parts, resumable.
- **Processing:** S3 event → queue → worker (transcoding, thumbnails).
- **Delivery:** CDN in front of S3.
- **Database:** only metadata and the object key.

Follow-ups: upload interrupted halfway? How to limit file size and type?

---

## 16. Order across several services

Order → payment → stock → shipping; each service has its own database.

Layers:

- **Outbox:** each service publishes events reliably.
- **Saga:** orchestration or choreography; compensating actions on failure.
- **Idempotent steps:** every step can be retried.
- **Status:** the order shows its current state to the user.

Follow-ups: payment succeeded, stock failed — what now? Why not 2PC?

---

## 17. Slow external API with a strict quota

A partner API allows 10 requests per second and sometimes takes 5 seconds to answer.

Layers:

- **Cache:** answers that don't change often.
- **Queue:** requests wait and are sent at the allowed pace.
- **Client protection:** timeout, circuit breaker, bulkhead (own thread pool).
- **Batching:** several items in one call, if the API allows.
- **User side:** async reply ("we'll notify you") instead of waiting.

Follow-ups: the partner is down for an hour — what do users see? Retry storms?

---

## 18. Sessions across many pods

Users log in; any pod must recognize them.

Layers:

- **Stateless:** JWT; no server-side session, but hard to revoke.
- **Stateful:** session in Redis (Spring Session); easy to revoke.
- **Sticky sessions at the load balancer:** simple, but breaks on pod restart.

Follow-ups: how to log out a user immediately with JWT? Redis down — everyone logged out?

---

## 19. Autocomplete (typeahead)

Show suggestions while the user types, under 100 ms.

Layers:

- **Data:** popular queries collected offline (logs → batch job).
- **Storage:** prefix structure (trie) or Elasticsearch completion suggester / Redis sorted sets.
- **Cache:** top suggestions per prefix; CDN for the shortest prefixes.
- **Client:** debounce, don't send on every keystroke.

Follow-ups: how fresh must suggestions be? Filter offensive suggestions?

---

## 20. High-volume event ingestion and analytics

Millions of click events per minute; dashboards by hour and country.

Layers:

- **Ingestion:** lightweight endpoint → Kafka (buffer, absorbs spikes).
- **Processing:** stream processing (Kafka Streams / Flink) for pre-aggregation, or raw load.
- **Storage:** ClickHouse / BigQuery for analytics; raw data in S3.
- **Dashboards:** read pre-aggregated tables.

Follow-ups: late events? Duplicate events? Exact counts vs approximate?
