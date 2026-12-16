# Queues, Async and Duplicates

Queue instead of synchronous work to smooth peaks; filtering duplicates before an idempotent service.

## Sources — reading plan, point 7

1. Book 2, ch. 20.
2. Book 1, "Asynchronous Processing", "Queue", "Idempotency".
3. Book 1, appendix 5 — Bloom filter, HyperLogLog.
4. **Practice:** Book 3, ch. 10 "Notification System" — queue, retries, duplicates.
5. **Practice:** Book 1, ch. 6, "Distributed Counter".
6. **Practice:** Book 4, ch. 11 "Payment System" — duplicates before an idempotent service.
7. **Practice:** Book 4, ch. 4 "Distributed Message Queue".

## Tools and alternatives

- Queues — Kafka, RabbitMQ, SQS.
- Duplicate filtering — Redis SET NX with TTL; idempotency key table with a unique key in the DB; Bloom filter.

## Topics not in the reading plan

- Dead-letter queue.
- Queue depth as a load signal.
- Links: receiver side and outbox are in `05_Consistency/3_Cross-System_Consistency`; Kafka delivery in `message-brokers`.
