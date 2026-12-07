# Technical notes

Longer notes behind the README's *Technical knowledge* section. Each section ends with its sources. The primary reference is the official YugabyteDB documentation, as checked on 7 December 2026. Back to the [README](../README.md).

## 1. Two layers per node

Every YugabyteDB node runs a **YB-TServer** process, which hosts two layers.

| Layer | What it does |
|---|---|
| **Query layer (YQL)** | Accepts client connections. YSQL reuses PostgreSQL's parser, planner and executor; YCQL implements the Cassandra Query Language. The layer is stateless, so any node can serve any query. |
| **DocDB** | Distributed document store underneath. Holds tablets, replicates them with Raft, and stores data in a RocksDB-based engine on each node. |

A query arriving at node A for a row whose tablet leader is on node B is forwarded by node A's query layer to B. The client does not need to know where data lives.

Sources: [Architecture overview](https://docs.yugabyte.com/stable/architecture/), [Key concepts](https://docs.yugabyte.com/stable/architecture/key-concepts/).

## 2. YB-Master vs YB-TServer

| | YB-Master | YB-TServer |
|---|---|---|
| Count | Usually 3 per cluster (one per fault domain), a Raft group with one leader | One per node |
| Stores | System catalog: tables, schemas, users, permissions, tablet → TServer map | User data in tablet replicas |
| Handles | DDL, tablet creation, placement and cluster balancing, re-replication after failures | Client queries, reads and writes, Raft replication of its tablets |
| On the I/O path? | No | Yes |

TServers send heartbeats to the master leader, reporting that they are alive and which tablets they host. The master leader uses those reports to place new tablet replicas, move replicas when nodes join, and re-create replicas when a node stays down.

Sources: [YB-Master](https://docs.yugabyte.com/stable/architecture/yb-master/), [Key concepts](https://docs.yugabyte.com/stable/architecture/key-concepts/).

## 3. Sharding

| | Hash sharding (default for YSQL) | Range sharding |
|---|---|---|
| How a row is placed | Hash of the shard key into `0x0000`–`0xFFFF`; each tablet owns one slice | Rows sorted by key; each tablet owns one key range |
| Strength | Even distribution, no hot spot from sequential keys | Efficient range scans and `ORDER BY` on the key |
| Weakness | Range scans touch every tablet | Sequential inserts can concentrate on one tablet |

The hash space is 2 bytes, so the maximum number of tablets for a hash-sharded table is about 64 thousand. Tablets **split automatically** when they pass a size threshold, and the new tablets can be moved to other nodes.

Sources: [Sharding](https://docs.yugabyte.com/stable/architecture/docdb-sharding/sharding/), [Tablet splitting](https://docs.yugabyte.com/stable/architecture/docdb-sharding/tablet-splitting/).

## 4. Replication with Raft

- Each tablet's RF replicas form a Raft group: one leader and RF − 1 followers.
- **Writes:**
  1. The leader appends the write to its Raft log and sends it to the followers.
  2. The entry commits once a majority has persisted it.
  3. The write is then applied to DocDB and acknowledged to the client.
- **Reads:** strongly consistent reads are served by the leader. The leader uses **leader leases** to be sure no newer leader exists, so it can answer without a round-trip to the followers.
- **Fault tolerance:** RF = 2f + 1 survives *f* failed replicas. RF 3 survives one, RF 5 survives two.

Sources: [Raft replication](https://docs.yugabyte.com/stable/architecture/docdb-replication/replication/), [Single-row transactions: leader leases](https://docs.yugabyte.com/stable/architecture/transactions/single-row-transactions/), [The Raft paper](https://raft.github.io/raft.pdf).

## 5. Leader election and failover

1. A leader sends periodic heartbeats. A follower that misses them for an election timeout becomes a **candidate**, increments the term, and sends `RequestVote`.
2. A replica votes for at most one candidate per term, and only if the candidate's log is at least as up to date as its own. This is why a committed entry, which a majority already holds, can never be lost.
3. The candidate with a majority becomes leader. Before serving, it waits for the previous leader's lease to expire.
4. Requests to the affected tablet pause briefly and then resume. The documentation states that a new leader is elected in about two seconds, and that in-flight transactions resume afterwards with somewhat higher latency.
5. If the failed node stays down, the master re-replicates its tablets to other nodes to restore RF. If it returns, it catches up as a follower.

**What this does not cover:** losing a *majority* of a tablet's replicas, for example two of three nodes with RF 3. In that case the tablet becomes unavailable until replicas recover. Timings also depend on configuration and the type of failure.

Sources: [Distributed transactions: impact of failures](https://docs.yugabyte.com/stable/architecture/transactions/distributed-txns/), [Raft paper](https://raft.github.io/raft.pdf).

## 6. YSQL and PostgreSQL compatibility

- YSQL speaks the PostgreSQL wire protocol (default port 5433), so standard PostgreSQL drivers and tools work. `ysqlsh` is a build of `psql`.
- It reuses PostgreSQL's query layer, so SQL syntax, data types, joins, subqueries, aggregates and window functions behave as in PostgreSQL. Every example in the README is plain PostgreSQL SQL.
- Practical differences come from distribution:
  - The primary key decides sharding.
  - Very small tables can be **colocated** in one tablet to avoid cross-node overhead.
  - Some PostgreSQL features and extensions are not supported. Check the YSQL documentation for the current list.

Sources: [YSQL API](https://docs.yugabyte.com/stable/api/ysql/).

## 7. Corrections made during this documentation

Earlier versions of this repository stated a few things too strongly. They are corrected here and in the README.

| Earlier claim | Why it was inaccurate | Corrected statement |
|---|---|---|
| "YB-Master runs on every node" | Masters form a small Raft group, usually 3 per cluster; only TServers run on every node | YB-Master: usually 3 per cluster |
| Failover happens "without downtime" | Requests to the affected tablet pause during the election, which takes about 2 s according to the docs | Short pause for the affected tablets, then requests resume |
| "A load balancer moves tablets to the new node" | There is no separate load balancer; the YB-Master leader's cluster balancer does it | The YB-Master cluster balancer moves tablet replicas |
| "All nodes accept writes" | Any node accepts a client's write, but each row is written through the leader of its tablet | Any node accepts the request; the write goes through the tablet leader |
