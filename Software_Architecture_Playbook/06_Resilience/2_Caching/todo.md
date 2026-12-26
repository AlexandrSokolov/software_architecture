### Tools and alternatives

- Local cache — Caffeine, Guava.
- Shared cache — Redis.
- Hybrid near cache — Redisson local cache, Hazelcast.

### Topics not in the reading plan

- Cache invalidation across instances — pub/sub invalidation (e.g. Redis pub/sub).
- Sticky sessions as an alternative to shared state, and why they break on scaling.
- Per-instance counters (limits, dedup) counted separately on each instance.


### Tools and alternatives

- Redis, Memcached; alternative — Hazelcast.
- CDN — Cloudflare, CloudFront.
- Patterns — cache-aside, write-through, write-behind.

### Topics not in the reading plan

- HTTP caching — Cache-Control, ETag.
- TTL with jitter against mass expiry.
- Hot keys.
- Negative caching (caching "not found").
- Cache warming after restart.