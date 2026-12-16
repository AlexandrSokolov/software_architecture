# Coordination & Unique IDs

Goal: coordinate several nodes and generate unique IDs, independent of the data shape. Understanding and application only, no code.

Each item: main tool; alternatives; main trap.

---

- **Distributed lock**
  - Main: Redis (Redisson), etcd, ZooKeeper
  - Alternatives: Consul
  - Trap: the lock can expire while work is still running, so a fencing token is needed
- **Coordination, configuration, leader election**
  - Main: etcd, ZooKeeper
  - Alternatives: Consul
  - Trap: only for small metadata, not for data
- **Unique IDs across many nodes**
  - Main: Snowflake-style generators
  - Alternatives: UUIDv7
  - Trap: clock skew
