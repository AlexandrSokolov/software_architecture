# Cache Stampede in Spring — notes

**Problem:** a hot key expires, 10,000 requests miss the cache at the same moment, and all of them send the same query to
the database. Also called thundering herd.

**Idea of the fix (cache blocking, request coalescing):** one request loads the value from the database, the others wait
for its result.

**In short:**

- **Caffeine** — the annotation is enough: `@Cacheable(sync = true)`
- **Redis** — the annotation is not enough: by default `sync = true` locks nothing (Spring Boot 3.4 and newer). A lock
  per key in own code is needed.

---

## Words used here

- **Local cache** — in the memory of one instance. Caffeine is a library for it.
- **Shared cache** — a separate server, one for all instances, e.g. Redis.
- **Local lock** — works only between threads of one instance, e.g. `ReentrantLock` from the JDK.
- **Distributed lock** — works between all instances. The lock is a record in Redis: whoever creates it first holds the
  lock, the others wait until it is deleted.
- **Lock per key** — product 7 has its own lock, product 8 another one, so they don't wait for each other.
- **Lock per cache** — one lock for all products: while product 7 is loaded, product 8 waits too.
- **`Striped`** — a class from Guava (Google's Java library): a fixed set of locks, e.g. 1024. The same key always gets
  the same lock. Why not a `Map` with one lock per key: the map would grow with every new key, and removing old locks
  safely is hard. Rarely two keys share one lock; then one of them just waits a little.
- **Redisson** — a Java library for Redis with ready objects, e.g. distributed locks.
- **`RedissonClient`** — its main object, the connection to Redis. The Spring Boot starter creates it.
- **`RLock`** — the distributed lock from Redisson. It implements the usual JDK interface `Lock`, so it is used like
  `ReentrantLock`.

---

## Minimum effort: only the annotation

```java
import org.springframework.cache.annotation.Cacheable;   // spring-context

@Cacheable(cacheNames = "products", key = "#id", sync = true)
public Product getProduct(long id) {
    return repository.findById(id).orElseThrow();
}
```

### What `sync` changes

- **Without `sync`** — Spring does separate steps: read the cache, call the method, write to the cache. Nothing is locked
  between them, so all parallel requests go to the database.
- **With `sync = true`** — Spring gives the method to the cache: "return the value, and if there is none, load it with
  this method". **The cache decides how to lock, or whether to lock at all.** The Spring Javadoc calls `sync` a hint
  that the cache provider may not support.

### Caffeine + `sync = true` — works

- Lock per key, inside one instance: one thread loads, the others wait and get its result
- 5 instances — up to 5 queries instead of 10,000, usually fine

### Redis + `sync = true` — depends on the version and the setting

- **Spring Boot 3.3 and older** — a local lock (inside one instance), but one per cache: while product 7 is loaded, a
  miss for product 8 waits too
- **Spring Boot 3.4 and newer, default setting** — **no lock at all**. Every thread that misses goes to the database, as
  without `sync`.
- **Spring Boot 3.4 and newer, locking switched on** — a distributed lock, but again one per cache, stored in Redis under
  the key `products~lock`

**Many articles recommend `sync = true` for Redis as a complete solution.** For the default setting of the new versions
this is wrong, and with locking the whole cache waits, not one key.

**Which version is used** — it comes with Spring Boot, class `RedisCache` in the library `spring-data-redis`:

```bash
mvn dependency:tree -Dincludes=org.springframework.data:spring-data-redis
```

### Redis: how to switch the locking on

```java
import java.time.Duration;
import org.springframework.context.annotation.Bean;
import org.springframework.data.redis.cache.BatchStrategies;                // spring-data-redis
import org.springframework.data.redis.cache.RedisCacheConfiguration;        // spring-data-redis
import org.springframework.data.redis.cache.RedisCacheManager;              // spring-data-redis
import org.springframework.data.redis.cache.RedisCacheWriter;               // spring-data-redis
import org.springframework.data.redis.connection.RedisConnectionFactory;    // spring-data-redis

@Bean
RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
    RedisCacheWriter writer = RedisCacheWriter.lockingRedisCacheWriter(
            connectionFactory,
            Duration.ofMillis(50),                                          // how often a waiting thread checks
            RedisCacheWriter.TtlFunction.just(Duration.ofSeconds(10)),      // the lock expires by itself
            BatchStrategies.keys());

    return RedisCacheManager.builder(writer)
            .cacheDefaults(RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(10)))
            .build();
}
```

**Pitfalls:**

- **Short form `lockingRedisCacheWriter(connectionFactory)`** — its lock has no TTL. If the application crashes while
  holding it, the lock stays, and the whole cache is blocked until somebody deletes it.
- **One lock for the whole cache** — acceptable only for a small cache with few misses

### Pitfalls of the annotation in general

- **No timeout for waiting** — if the query hangs, all others wait with it. What helps: a timeout on the database query.
- **`sync = true` has limits** — no `unless`, only one cache name, no other cache annotation on the same method
- **Call from the same class** — doesn't go through the Spring proxy, so there is no caching at all

---

## Own code: Redis + local lock per key

One query per instance: 5 instances — up to 5 queries. Usually enough.

```xml
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>...</version>   <!-- not managed by Spring Boot -->
</dependency>
```

```java
import com.google.common.util.concurrent.Striped;    // guava
import java.util.concurrent.TimeUnit;                // JDK
import java.util.concurrent.locks.Lock;              // JDK
import org.slf4j.Logger;                             // slf4j, comes with Spring Boot
import org.slf4j.LoggerFactory;                      // slf4j
import org.springframework.cache.Cache;              // spring-context
import org.springframework.cache.CacheManager;       // spring-context
import org.springframework.stereotype.Service;       // spring-context

@Service
public class ProductService {

    private static final Logger log = LoggerFactory.getLogger(ProductService.class);

    private final Striped<Lock> locks = Striped.lock(1024);
    private final ProductRepository repository;
    private final Cache cache;                       // the same cache as in @Cacheable("products"), with its TTL

    public ProductService(ProductRepository repository, CacheManager cacheManager) {
        this.repository = repository;
        this.cache = cacheManager.getCache("products");
    }

    public Product getProduct(long id) {
        Product cached = readCache(id);
        if (cached != null) {
            return cached;                           // the usual case: no lock
        }

        Lock lock = locks.get(id);
        if (!tryLock(lock)) {
            throw new ProductUnavailableException(id);   // own exception, e.g. → HTTP 503
        }
        try {
            cached = readCache(id);                  // second check: maybe another thread has loaded it
            if (cached != null) {
                return cached;
            }
            Product product = repository.findById(id).orElseThrow();
            writeCache(id, product);                 // may fail, the product is returned anyway
            return product;
        } finally {
            lock.unlock();
        }
    }

    private boolean tryLock(Lock lock) {
        try {
            return lock.tryLock(500, TimeUnit.MILLISECONDS);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return false;
        }
    }

    private Product readCache(long id) {
        try {
            return cache.get(id, Product.class);
        } catch (RuntimeException e) {               // Redis is not available → as if not found
            log.warn("Cache read failed", e);
            return null;
        }
    }

    private void writeCache(long id, Product product) {
        try {
            cache.put(id, product);
        } catch (RuntimeException e) {               // Redis is full or not available
            log.warn("Cache write failed", e);
        }
    }
}
```

**Why the second check is needed** — while a thread waited for the lock, the first one has already saved the value.
Without the check, all waiting threads still go to the database, only one after another.

**Why not `synchronized`** — it has no timeout: a thread waits forever.

**Timeout must be longer than the query** — otherwise the waiting requests give up before the value is there.

---

## Own code: Redis + distributed lock per key

One query for all instances.

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson-spring-boot-starter</artifactId>
    <version>...</version>   <!-- not managed by Spring Boot -->
</dependency>
```

The code is the same as with the local lock, only the lock comes from another place:

```java
import org.redisson.api.RLock;             // redisson
import org.redisson.api.RedissonClient;    // redisson

private final RedissonClient redissonClient;   // instead of Striped<Lock>, passed in the constructor

// in getProduct:
RLock lock = redissonClient.getLock("lock:product:" + id);
```

**What happens inside:**

- **`tryLock`** — creates the record `lock:product:7` in Redis. If it already exists, the thread waits, at most 500 ms.
- **While the lock is held** — Redisson extends its TTL (30 seconds by default), so a slow query doesn't lose the lock
- **`unlock`** — deletes the record
- **The instance crashes** — nobody extends the TTL, and the lock disappears by itself after at most 30 seconds

**Pitfalls:**

- **Every miss gets slower** — extra calls to Redis to take and release the lock. Use it for a few hot and heavy values,
  not for everything.
- **Redis is not available** — `tryLock` throws an exception. Decide in advance: refuse, or go to the database.

---

## Cache is full, or the write fails

**A cache holds only the hot part of the data, e.g. 20%.** So a miss is normal: the value is read from the database and
returned. The lock matters only when many requests want the same key at the same moment.

- **Caffeine is full** — `put` doesn't fail. It removes an entry that is rarely used; this can even be the new one.
- **Redis is full, eviction is on** (`maxmemory-policy allkeys-lru` or `allkeys-lfu`) — the same, an old key is removed
- **Redis is full, eviction is off** (`noeviction`, the default) — reads work, but the write fails:
  `OOM command not allowed when used memory > 'maxmemory'`

**Does the user still get the product if the write fails?**

- **`@Cacheable`, default — no.** The product is loaded, but Spring throws the cache exception, and the request fails.
- **`@Cacheable` with `LoggingCacheErrorHandler` — yes**, the error is only logged. With `sync = true`, the method can be
  called a second time, so there are two queries.
- **Own code — only with `try/catch` around `cache.put`**, as in `writeCache`. Without it the exception goes to the user.

```java
import org.springframework.cache.annotation.CachingConfigurer;               // spring-context
import org.springframework.cache.annotation.EnableCaching;                   // spring-context
import org.springframework.cache.interceptor.CacheErrorHandler;              // spring-context
import org.springframework.cache.interceptor.LoggingCacheErrorHandler;       // spring-context
import org.springframework.context.annotation.Configuration;                 // spring-context

@Configuration
@EnableCaching
public class CacheConfig implements CachingConfigurer {

    @Override
    public CacheErrorHandler errorHandler() {
        return new LoggingCacheErrorHandler();
    }
}
```

**Trap — the value never gets into the cache** (write fails, or the product doesn't exist): the second check finds
nothing, so the waiting threads go to the database one after another. The timeout limits this.

---

## Which one to choose?

- **Local cache is enough** — Caffeine + `@Cacheable(sync = true)`: the least effort, and it works
- **Redis, a few equal queries are fine** — own code with `Striped`
- **Redis, the query is very heavy or there are many instances** — own code with `RLock`
- **Redis, no hot keys** — plain `@Cacheable`, no lock needed

**Without waiting at all** — don't let a hot key expire: refresh it shortly before its TTL ends (refresh-ahead). In
Caffeine — `refreshAfterWrite`.

---

## What was checked

**Test:** 200 parallel requests for one key, the query takes 200 ms (with a Guava cache as the local cache):

```text
No lock                                   200 queries
Cache loads the value itself              1 query
Striped, with the second check            1 query
Striped, without the second check         200 queries, one after another
Striped, timeout 50 ms (< the query)      1 query, 199 requests refused
```

- **Redis 7.0, full, `noeviction`** — tested: the write fails, the read works
- **Spring and Redisson** — read in the source code, not run: Spring Data Redis 3.2–4.2, Spring Framework 7.0,
  Redisson 4.9
