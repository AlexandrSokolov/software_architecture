### Tools and alternatives

- Local cache — Caffeine, Guava.
- Shared cache — Redis.
- Hybrid near cache — Redisson local cache, Hazelcast.

### Topics not in the reading plan

- Cache invalidation across instances — pub/sub invalidation (e.g. Redis pub/sub).
- Sticky sessions as an alternative to shared state, and why they break on scaling.
- Per-instance counters (limits, dedup) counted separately on each instance.