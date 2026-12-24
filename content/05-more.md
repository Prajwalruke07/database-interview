# More databases

## Storage engines and the write ahead log
~ Write it in the diary first, tidy the shelves later.
* Data lives in pages cached in memory.
* The log is flushed before a commit is confirmed.
* B-trees favour reads; LSM trees favour writes.
@boxes Memory | Log | Disk
> A change happens in memory. :: *Memory: new value
> It is written to the log. :: *Log: change
> Pages reach disk later. :: *Disk: updated
Q: Why is a log faster than writing pages directly?
A: Appending sequentially is cheap, and pages can be written in batches.
! Log first, crash safely.

## Connection pooling and query performance
~ Share a few bicycles instead of buying one for every trip.
* Opening a connection is costly.
* A pool reuses them.
* N+1 and missing indexes are the usual culprits.
@boxes Requests | Pool | Database
> Many requests arrive. :: *Requests: 100
> They share a few connections. :: *Pool: 10
> The database stays healthy. :: *Database: calm
Q: Why can a bigger pool be slower?
A: Connections compete for the same CPU and disk.
! Small pool, short transactions.

## Backup and recovery
~ Keep a spare copy somewhere else and check that it opens.
* Full, incremental and log backups.
* RPO is how much data you may lose.
* RTO is how long recovery may take.
@boxes Database | Backup | Restore
> A nightly copy. :: *Backup: full
> Logs capture later changes. :: *Backup: full, logs
> Restore to a moment. :: *Restore: 10:41
Q: Is a replica a backup?
A: No. A mistaken delete is replicated too.
! A backup you never restored is a hope.

## Redis and caching data structures
~ A very fast notebook on the desk.
* Redis keeps data in memory.
* It has strings, hashes, lists, sets and sorted sets.
* Keys can expire.
@boxes App | Redis
> Store a score. :: *Redis: asha 90
> Add another. :: *Redis: asha 90, ravi 95
> Ask for the top. :: *App: ravi
```bash
SET session:42 asha EX 1800
ZADD board 90 asha 95 ravi
ZREVRANGE board 0 0
```
Q: Is Redis durable?
A: It can persist with snapshots or an append-only file, with some risk of losing recent writes.
! Fast memory, plan for restarts.

## Data modelling and schema design
~ Plan the rooms by how people walk through them.
* Start from entities and relationships.
* In NoSQL, start from the queries.
* Choose keys carefully.
@boxes Entities | Tables | Queries
> List the things. :: *Entities: kid, order, toy
> Turn them into tables. :: *Tables: kid, orders, order_item
> Check the common questions. :: *Queries: orders of a kid
Q: UUID or auto number?
A: Numbers are small and ordered; UUIDs can be made anywhere. Time-ordered UUIDv7 keeps index locality.
! Model for the truth, index for the questions.

