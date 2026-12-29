# Rate Limiting — notes: "max 3 requests per customer in 24 hours"

**Task:** a customer may make at most 3 requests in 24 hours. The load has grown a lot: one customer can send 1,000,000
requests, and almost all of them must be refused.

---

## First question: what does "per day" mean?

- **Calendar day (fixed window)** — the limit resets at midnight:
  - One counter per customer and date is enough
  - Trap: 3 requests at 23:59 and 3 more at 00:01, so 6 in two minutes. Also decide whose midnight it is (time zone).
- **Last 24 hours (sliding window)** — the window moves with the time:
  - A counter is not enough: the time of each allowed request is needed (sliding window log)
  - At most 3 times per customer, so it is cheap. With a limit like 10,000 it is not: then an approximate sliding window
    counter.

---

## How the solution developed

- **Store all requests, allowed and refused** — the table grows with the load: 1,000,000 requests, 1,000,000 rows
- **Store only the allowed ones** — at most 3 rows per customer in 24 hours, however many requests come. 
  Still open: every refused request goes to the database.
- **Put a cache in front of the database** — customer ID → queue with the times of the last 3 allowed requests. If there
  are 3, refuse at once.
- **Remove expired times from the queue with `DelayQueue`** — works, but not needed:
  - A thread has to wait for expired elements and take them out; a queue and a thread per customer don't scale
  - Simpler: on each request, remove times older than 24 hours from the start of the queue
- **Replace the queue with one value, "blocked until"** — the oldest of the 3 times + 24 hours. The database does the
  counting, the cache only knows until when not to ask it.

---

## Solution 1: PostgreSQL only

**Last 24 hours** — check and insert in one transaction, with a lock. Without the lock, two parallel requests both see
"2 of 3", and both are allowed.

```sql
BEGIN;
SELECT id FROM customers WHERE id = 42 FOR UPDATE;   -- a parallel request waits here

SELECT count(*) FROM allowed_requests
WHERE customer_id = 42 AND created_at > now() - interval '24 hours';

-- only if the count is less than 3:
INSERT INTO allowed_requests (customer_id, created_at) VALUES (42, now());
COMMIT;
```

- **Index:** `(customer_id, created_at)`
- **Isolation level:** Read Committed (default), so the count sees the row that the parallel request has just added

**Calendar day** — one row per customer and day, no separate lock:

```sql
INSERT INTO daily_limit (customer_id, day, count) VALUES (42, current_date, 1)
ON CONFLICT (customer_id, day) DO UPDATE SET count = daily_limit.count + 1
WHERE daily_limit.count < 3;
-- 0 rows changed → refused
```

**Good:** no additional system, allowed requests are not lost.

**Bad:** every refused request still goes to the database.

---

## Solution 2: PostgreSQL + local cache

**PostgreSQL decides, the cache only refuses.** The cache (e.g. Caffeine) holds customer ID → "blocked until".

```text
Now 12:00. In PostgreSQL:   A  yesterday 13:00
                            B  today 11:00
                            C  today 11:00

Cache:   customer 42   →   blocked until today 13:00      ← A + 24 hours
```

- **Key is in the cache** — refuse at once, the database is not asked
- **13:00, the key expires** — this means "ask the database again", not "the limit is reset"
- **13:01, new request D** — the database finds only B and C, so D is allowed and saved
- **Now B, C, D** — again 3, so blocked until tomorrow 11:00 (B + 24 hours)

**Why a local cache is acceptable here, even with several instances:**

- **It only refuses, never allows** — if it says "blocked", there really were 3 allowed requests
- **Another instance doesn't know yet** — it asks the database, gets a refusal, and remembers it too
- **A restart empties the cache** — not critical: the data is in PostgreSQL, the next request goes there

**Keep in mind:**

- **TTL is set per key, not per list element** — in Caffeine each key can have its own TTL, and one value "blocked until"
  fits this. With a list, old times have to be removed by the application.
- **Many parallel requests before the cache is filled** — all of them go to the database and wait for the lock. What
  helps: one check per customer at a time in each instance; the others wait for its result.
- **Response to the client** — `429`, and "blocked until" goes to `Retry-After`

**Good:** refusals don't need the network, so the load from one customer stays in the application.

---

## Solution 3: Redis

**Calendar day** — a counter with the date in the key:

- `INCR limit:42:2026-12-29`, more than 3 → refuse
- TTL only cleans up old keys; the limit itself is reset by the date in the key

**Last 24 hours** — a sorted set, the score is the time of the request:

```text
limit:42   →   28.12 10:00   request-1
               28.12 15:00   request-2
               29.12 08:00   request-3
```

The steps run in one Lua script, otherwise two parallel requests both see "2" and are both allowed:

```lua
-- KEYS[1] = limit:42, ARGV = now in ms, window in ms, limit, request ID
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1] - ARGV[2])   -- remove times older than 24 hours

if redis.call('ZCARD', KEYS[1]) >= tonumber(ARGV[3]) then       -- already 3: refuse
    return 0
end

redis.call('ZADD', KEYS[1], ARGV[1], ARGV[4])                   -- save the allowed request
redis.call('PEXPIRE', KEYS[1], ARGV[2])                         -- clean up inactive customers
return 1
```

**Good:** one shared limit for all instances, low latency, the main database is not used at all.

**Keep in mind:**

- **Hot key** — 1,000,000 requests of one customer go to one key. A local cache with "blocked until" helps here too.
- **Last records can be lost** — replication is asynchronous, and with AOF about one second is lost in a crash. The
  customer then gets a few extra requests.
- **Redis is not available** — decide in advance: allow the requests (fail open) or refuse them (fail closed)

---

## Which one to choose?

- **Low load, or a lost record costs money** — PostgreSQL only
- **Many requests, but almost all are refused (this task)** — PostgreSQL + local cache
- **Many customers, and the allowed checks alone are too much for the database** — Redis
- **Limit on every API call, e.g. 100 per second** — Redis; the times of the requests don't need to be kept
