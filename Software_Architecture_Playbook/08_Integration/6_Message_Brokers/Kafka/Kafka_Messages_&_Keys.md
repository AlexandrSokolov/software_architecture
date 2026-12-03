### Kafka message — which format?
<details><summary>Show answer</summary>

Any. For Kafka a message is just bytes: it never reads or checks what is inside.

- **Kafka doesn't serialize** — the producer turns an object into bytes, the consumer turns the bytes back into an
  object. Both sides must agree on the format.
- **Common formats:**
  - JSON — readable, no schema;
  - Avro — compact, with a schema;
  - Protobuf — compact, with a schema.

Kafka stores bytes; the format is a contract between producer and consumer.

</details>



### What is a Kafka topic?
<details><summary>Show answer</summary>

A named stream of messages of one kind, e.g. `orders`. Producers write to it by name, consumers read from it by name —
like a table in a database.

</details>

### Kafka — how does it scale?
<details><summary>Show answer</summary>

A topic is split into partitions. This is Kafka's scalability: horizontal scaling — more machines, not a bigger one.

- **Writes and storage spread** — each partition is a separate log and can sit on a different broker, so many machines
  share the load.
- **Reading in parallel** — consumers in one group share the partitions, each reads its own.

Partitions spread one topic over many machines and readers.

</details>

### Kafka message — how is its partition chosen?
<details><summary>Show answer</summary>

By the producer, from the message key.

- **Key set** — the producer computes `hash(key) % number of partitions`, so the same key always lands in the same
  partition.
- **No key** — the producer spreads messages over partitions itself.

The broker doesn't choose; it stores the message in the partition the producer picked.

</details>

### Kafka scenario: two shops in one partition — what happens?

Topic `orders`, 3 partitions, key = shop ID. Shop A sends 10,000 orders an hour, shop B sends 10. Both shops landed
in partition 1.

<details><summary>Show answer</summary>

Shop B's orders wait behind thousands of shop A's orders.

- **Why** — `hash(shop ID)` put both shops in partition 1. One consumer reads the partition strictly in order, so it
  can't skip ahead to shop B's orders.
- **Name** — a hot key: one key carries far more messages than the others. More consumers don't help, because one
  partition has only one consumer.
- **Fix** — give shop A its own partition with a custom partitioner: your own producer-side code picks the partition
  by business rules instead of `hash(key)`; all other shops are hashed over the remaining partitions.
- **Watch** — all producers of the topic must use the same partitioner; one with the default would send shop A to
  another partition and break its order.

</details>

### Kafka — how is message order kept?
<details><summary>Show answer</summary>

Only inside one partition: there messages are read in the order they were written; across partitions there is no
order.

- **No key** — messages are spread over partitions, so their order is undefined.
- **Key set** — all messages with one key land in one partition and stay in order.

Need order — set the key explicitly.

</details>

### Partitions added to a Kafka topic — what happens?
<details><summary>Show answer</summary>

New messages are spread again: `hash(key) % number of partitions` now gives a different result for most keys — like
adding a bucket to a hash table. Messages already written don't move.

</details>

### Kafka topic — reduce the number of partitions?
<details><summary>Show answer</summary>

Not possible: partitions can only be added, never removed.

The way out is a new topic with fewer partitions: move producers and consumers to it, copying the data over if needed.
So choose the partition count up front, with room to grow.

</details>

### Partitions added — old messages of the same key?
<details><summary>Show answer</summary>

They stay in their old partition, while new messages with that key go to another one.

- **One key, two partitions** — its old and new messages are now read independently.
- **Order per key breaks** — a new message can be handled before older ones of the same key.

</details>

### Kafka consumer or broker dies — what happens to partitions?
<details><summary>Show answer</summary>

They move to other machines; their number stays the same.

- **Consumer dies** — its partitions are handed to the remaining consumers in the group.
- **Broker dies** — another broker that holds a copy of the partition takes it over.

Same number of partitions → same `hash(key) % number of partitions` → keys stay in their partitions, order per key is
kept.

</details>

### Kafka — how does it improve performance?
<details><summary>Show answer</summary>

Batching: messages move in groups, not one by one.

- **Producer** — collects messages for the same partition and sends them in one request.
- **Consumer** — fetches many messages in one request.

Fewer network round trips → more messages per second (higher throughput).

</details>

### Kafka batching — what does it cost?
<details><summary>Show answer</summary>

Speed of each message for the speed of the whole flow.

- **Bigger batch** — more messages per second (higher throughput), but each message waits longer before it is sent
  (higher latency).
- **Compressed batch** — less network and disk, but more CPU to compress and decompress.

</details>

### Kafka — change or delete one message?
<details><summary>Show answer</summary>

Not possible: a partition is log-structured (append-only) — messages are only added to the end and never changed in
place. This keeps every reader's position valid and lets anyone read the same history again.

- **To correct** — write a new message that fixes or cancels the old one; receivers apply it.
- **To remove:**
  - **Retention** — old messages go whole, by age or size, not one by one.
  - **Tombstone** — in a compacted topic (keeps only the latest message per key), a message with the same key and an
    empty value makes Kafka later drop all older messages of that key.

In Kafka you add, never edit.

</details>

### Kafka consumer — how is delivery guaranteed?
<details><summary>Show answer</summary>

By committing only what was handled.

- **Offset** — a growing number Kafka gives each message inside a partition; it marks a position in that partition.
- **Position** — kept in the consumer's memory: where the next `poll()` reads from. It moves forward as soon as
  `poll()` returns messages, before they are handled.
- **Committed offset** — kept by Kafka in the internal topic `__consumer_offsets`: how far the consumer has confirmed
  handling. Used only when the consumer starts or takes over partitions.

Commit only after handling, and after a failure move the position back. Then nothing is lost: after a crash, reading
restarts from the last commit and repeats what came after it. This is at-least-once — the handler must be safe to
repeat.

</details>

### Plain `KafkaConsumer`, handling a message fails — what happens?
<details><summary>Show answer</summary>

The failed messages are skipped, unless your code moves back.

- **Consumer alive** — the next `poll()` reads on from its position, past the failed messages.
- **Auto-commit (on by default)** — commits that position on a later `poll()`, so even after a crash no consumer reads
  them again: they are lost.
- **To get at-least-once** — turn auto-commit off, commit after handling (`commitSync()`), and on failure call `seek()`
  back to the failed message.

Example, committed offset = 100:
1. `poll()` returns messages 100–109; position = 110, committed still 100.
2. Handling fails at message 105.
3. Next `poll()` reads from position 110 — messages 105–109 are skipped.
4. Auto-commit commits 110.
5. The consumer crashes; the next one starts from committed 110 — 105–109 are never read again.

The plain client gives the tools; the guarantee is your code.

</details>

### Spring Kafka, handling a message fails — what happens?
<details><summary>Show answer</summary>

TODO

The failed message is read again.

- **A wrapper around `KafkaConsumer`** — its listener container calls `poll()` and then your `@KafkaListener`.
- **Commit after success** — Spring commits only after the listener returns without an exception; Kafka's
  auto-commit is off.
- **On an exception** — the error handler (`DefaultErrorHandler`) calls `seek()` back to the failed message, so the
  next `poll()` returns it again.
- **Retries run out** (default: 10 tries) — the message is logged and skipped, unless you configure a recoverer that
  sends it to a dead-letter topic.

Example, committed offset = 100:
1. `poll()` returns messages 100–109; position = 110.
2. The listener handles 100–104, then throws on 105.
3. The error handler calls `seek()` → position = 105.
4. Next `poll()` returns 105–109 again.
5. If 105 still fails after 10 tries, it is logged and skipped; position moves to 106 and reading goes on.

At-least-once is built in — but only up to the retry limit.

</details>