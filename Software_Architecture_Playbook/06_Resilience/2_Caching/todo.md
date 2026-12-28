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

## TODO: Local Cache in Java & Spring

### Java — local cache libraries

- **Local cache in Java — which libraries?**
  - Caffeine — the default for new code
  - Guava Cache — older, almost the same API: `maximumSize`, `expireAfterWrite`
- **Caffeine or Guava Cache — how to choose?**
  - New code — Caffeine: Guava's own Javadoc calls it the successor (faster, fewer bugs, async loading)
  - Existing code with Guava — keep it: fast enough for a small cache in front of a database
  - Reads per second, 16 threads: Caffeine ~382M, Guava ~11M by default, ~43M when tuned (Caffeine author's benchmark)

### Spring — `@Cacheable`

- **`@Cacheable` — which cache does Spring Boot use?**
  - `@EnableCaching` is on, no own `CacheManager` bean: Boot checks what is in the dependencies, in a fixed order
  - Redis comes before Caffeine: with both in the project, Redis is used
  - Neither of them nor another provider — a simple cache on `ConcurrentHashMap`
  - Guava is no longer in the list
- **`@Cacheable` without a cache library — what to keep in mind?**
  - It works without an error, but has no TTL and no size limit: old data, growing memory
- **Redis and Caffeine in one project — how to get Caffeine?**
  - `spring.cache.type: caffeine`
- **Caffeine with `@Cacheable` — how to set it up?**
  - Dependencies: `spring-boot-starter-cache` + `caffeine`
  - Size and TTL in `spring.cache.caffeine.spec`, the same for all caches
  - Different TTL per cache — own `CaffeineCacheManager` bean, each cache registered separately

### Sources

- https://github.com/ben-manes/caffeine/wiki/Benchmarks
- https://guava.dev/releases/31.1-jre/api/docs/com/google/common/cache/CacheBuilder.html
- https://docs.spring.io/spring-boot/3.4.3/reference/io/caching.html