# Reducing Load

Goal: take load off the system and avoid unneeded work. Understanding and application only, no code.

Each item: main tool; alternatives; main trap.

---

## Why a local cache stops working

A local cache (also called an in-process cache) lives inside the application's JVM: `ConcurrentHashMap`, Guava Cache, Caffeine.

Where it breaks:

- **Several instances, each with its own copy:** counters multiply by the number of pods (a limit of 3 requests on 3 pods becomes 9); data on different pods drifts apart.
- **Invalidation:** data was updated through one pod, the other pods keep serving the old version.
- **Restart and deploy:** after a restart the cache is empty, all requests hit the database at once (cold start, thundering herd).
- **Memory is limited by the heap:** GC pressure grows, OOM becomes possible; a bare `ConcurrentHashMap` has no TTL and no eviction, so memory leaks if nobody watches it.
- **Autoscaling:** the more pods, the lower the hit rate, because each pod warms its own cache.

When a local cache is enough:

- **One instance only.**
- **Reference data:** almost never changes and may be slightly stale.
- **First level (L1) in front of Redis.**

Old solutions and what replaces them:

- **`ConcurrentHashMap` as a cache** → Caffeine.
- **Guava Cache** → Caffeine (same author, recommended by Guava itself).
- **Ehcache** (classic Hibernate second-level cache) → Caffeine locally, Redis when distributed.
- **Memcached** → Redis / Valkey.
- **Redis after its license change** → Valkey (open fork).
- **Hazelcast, Infinispan** → still alive; used when a cache inside a JVM cluster is needed.

Spring Cache (`@Cacheable`) switches between Caffeine and Redis by configuration only, without code changes.

---

## Tasks

- **Cache in front of the database**
  - Main: Redis; Caffeine locally
  - Alternatives: Valkey, Memcached, Dragonfly
  - Trap: stale data and invalidation; a local cache is separate on each pod
- **Distributed cache inside the JVM**
  - Main: Hazelcast
  - Alternatives: Apache Ignite, Infinispan
  - Trap: data lives on the application nodes; split-brain is possible
- **Counters and rate limiting across many pods**
  - Main: Redis (`INCR` + TTL, sorted set)
  - Alternatives: Valkey
  - Trap: check and write must be atomic (Lua), otherwise there is a race
- **Deduplication ("have I seen this ID?")**
  - Main: Redis `SET NX` + TTL; Bloom filter
  - Trap: it is only a filter; the truth stays in the database with a constraint
- **Sessions, temporary data**
  - Main: Redis
  - Alternatives: Memcached, Hazelcast
  - Trap: without persistence the data is lost on restart
- **Leaderboards, top-N**
  - Main: Redis sorted set
  - Trap: everything is kept in RAM
- **Queues and events**
  - Main: Kafka, RabbitMQ
  - Alternatives: Pulsar, Redpanda, NATS
  - Trap: ordering, duplicates, consumer lag

---

## Notes

- **Memcached is not a fork of Redis:** an older, simpler cache without data structures or persistence; the Redis fork is Valkey.
- **Redis appears here most often:** study it first.
