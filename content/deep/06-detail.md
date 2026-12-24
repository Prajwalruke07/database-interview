## Storage engines and the write ahead log
### Pages and the buffer pool
Databases read and write fixed-size pages, commonly 8 or 16 KB. Hot pages stay in memory, so a query touching cached pages is far faster than one that reads disk.
### Durability settings
Flushing the log on every commit is safest. Delaying the flush improves throughput but can lose the last moments of work in a crash.
### B-tree versus LSM
B-trees update in place and give predictable reads. LSM trees batch writes and compact later, which suits heavy ingest, at the cost of reading several files and extra compaction work.
### Replication link
The same log is often streamed to replicas.

## Connection pooling and query performance
### Why connections cost
Each needs a network handshake, authentication and memory on the server; in PostgreSQL each is a separate process.
### Settings to know
Maximum size, minimum idle, connection timeout, maximum lifetime (shorter than any network or server limit) and leak detection.
### Symptoms of trouble
Threads waiting for a connection, usually caused by long transactions or remote calls made while holding one.
### Performance order
Fix the query count, then indexes, then the plan, then caching, and only then bigger hardware.

## Backup and recovery
### Logical and physical
A logical dump exports statements and data and is portable but slow to restore for large databases. A physical backup copies files and restores faster.
### The 3-2-1 idea
Three copies, on two kinds of storage, one off site. Keep at least one that cannot be altered, as protection against ransomware.
### Example
With a nightly full backup and continuous log archiving, a table dropped at 10:42 can be recovered by restoring the night's copy and replaying the logs to 10:41.

## Redis and caching data structures
### Structures and uses
Strings for values and counters, hashes for objects, lists for simple queues, sets for unique members, sorted sets for rankings, streams for event logs.
### Single threaded core
Commands run one at a time, so each is atomic, and a slow command such as `KEYS *` blocks everyone; use `SCAN`.
### Persistence and availability
RDB snapshots, append-only file, replicas with Sentinel, and Cluster for sharding by hash slots.
### Eviction
`allkeys-lru` or `allkeys-lfu` suit caches.

## Data modelling and schema design
### Steps
List entities and their lifetimes, draw relationships and cardinality, choose keys, normalise, then check the real queries and add indexes.
### Document modelling
Embed data that is read together and belongs to one parent; reference data that is shared or grows without bound.
### Change over time
Store history where it matters, such as the price at the time of sale, and use effective-from dates for values that change.
