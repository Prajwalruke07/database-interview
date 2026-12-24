## Storage engines and the write ahead log
### Recovery
After a crash the engine replays the log and discards unfinished work. Checkpoints limit how much must be replayed.
### LSM trees
Writes go to a memory table, flush to sorted files, and are merged by compaction. Reads use Bloom filters to skip files.

## Connection pooling and query performance
### Find slow queries
Use the slow query log or statistics views, then the plan. External poolers such as PgBouncer help when many app instances connect.

## Backup and recovery
### Practice
Store backups encrypted in another location, automate them, monitor failures and rehearse restores. Point-in-time recovery replays logs up to just before the mistake.

## Redis and caching data structures
### Uses
Caching, sessions, rate limiting, leaderboards, queues and streams, distributed locks (with care). Set a memory limit and an eviction policy.

## Data modelling and schema design
### Extras
Audit columns, soft delete choices, history tables, and multi-tenant designs: a tenant column, a schema per tenant or a database per tenant.

