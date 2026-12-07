# Learning journey

How the courses build on each other, and what each one changed in how I think about databases. All credentials were issued on 7 December 2026, so this follows the order of the material, not the timestamps. Back to the [README](../README.md).

## Stage 1 · Why distributed SQL (UCF100)

**Question:** why is one database server not enough for a cloud-native application?

- Scaling up hits a hardware ceiling, and a single primary is a single point of failure.
- NoSQL systems scale out but historically gave up SQL, joins and strong consistency.
- Distributed SQL tries to keep both: SQL and ACID transactions on a system that scales out.

**Takeaway:** the goal is not "more servers" but *resilience and scale without giving up correctness*.

## Stage 2 · How YugabyteDB is built (UCF101)

**Question:** how can SQL run on many machines and stay consistent?

- Two layers: a PostgreSQL-based **query layer** and the **DocDB** storage layer.
- Tables are split into **tablets**, and each tablet is replicated with **Raft**.
- **YB-Master** keeps metadata; **YB-TServer** stores data and serves queries.

**Takeaway:** most of the complexity is hidden per tablet. Each tablet is a small, independently replicated database.

## Stage 3 · Running a cluster in the cloud (UCF091)

**Question:** what does it take to get a cluster running?

- Created a YugabyteDB Aeon account and a free cluster.
- Connected through Cloud Shell and ran SQL against it.

**Takeaway:** a managed service removes most operational work, but the same architecture runs underneath.

## Stage 4 · Replication, availability and scale (DBA100)

**Question:** what happens when data grows or a node dies?

- Hash and range sharding, and automatic tablet splitting.
- Replication factor, leader placement and cluster balancing.
- Continuous availability: leader election after a failure, typically in about 2 seconds.
- Geo-distribution across zones and regions.

**Takeaway:** fault tolerance is a property of the majority rule. With RF 3, any one node can fail.

## Stage 5 · SQL on a distributed database (YSQLE01–04)

**Question:** does SQL feel any different on YugabyteDB?

| Exercise | Practised |
|---|---|
| YSQLE01 Simple queries | `SELECT`, `WHERE`, `ORDER BY`, `LIMIT` |
| YSQLE02 Joins and subqueries | `INNER JOIN`, `LEFT OUTER JOIN`, `UNION`, subqueries |
| YSQLE03 Modifying data | `INSERT`, `UPDATE`, `DELETE` |
| YSQLE04 Aggregation queries | `count`, `avg`, `GROUP BY`, window functions such as `rank()` |

**Takeaway:** writing SQL is the same as on PostgreSQL. What changes is the cost model: where the rows live matters.

## Stage 6 · Next: YSQL Development (in progress)

YSQL101 covers building applications on YSQL. It is in progress and has no credential yet, so it is not counted anywhere in this repository.

## Concept map

| Concept | Introduced | Deepened | Practised |
|---|---|---|---|
| Scale out | UCF100 | DBA100 | |
| Tablets and sharding | UCF101 | DBA100 | YSQLE01–04 (schema) |
| Raft replication | UCF101 | DBA100 | |
| YB-Master / YB-TServer | UCF101 | DBA100 | UCF091 (managed cluster) |
| YSQL | UCF101 | | YSQLE01–04 |
