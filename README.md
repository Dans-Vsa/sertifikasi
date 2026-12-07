<p align="center">
  <img src="assets/header.svg" alt="YugabyteDB Distributed Database Engineering - certification portfolio of Danish Vesa Bintang Parikesit" width="100%">
</p>

<h3 align="center">Certification Portfolio &amp; Technical Learning Documentation</h3>

<p align="center">
  Danish Vesa Bintang Parikesit · Informatics student · IF-1<br>
  Universitas Teknologi Digital Indonesia<br>
  Sistem Terdistribusi dan Terdesentralisasi · Semester 7 · Ganjil 2026
</p>

<p align="center">
  <code>YugabyteDB</code> &nbsp; <code>Distributed SQL</code> &nbsp; <code>YSQL / PostgreSQL</code> &nbsp; <code>Raft</code> &nbsp; <code>DocDB</code> &nbsp; <code>YugabyteDB Aeon</code>
</p>

<p align="center">
  <a href="#about-this-project">About</a> &nbsp;·&nbsp;
  <a href="#certification-overview">Overview</a> &nbsp;·&nbsp;
  <a href="#certification-showcase">Certificates</a> &nbsp;·&nbsp;
  <a href="#learning-roadmap">Roadmap</a> &nbsp;·&nbsp;
  <a href="#technical-knowledge">Technical knowledge</a> &nbsp;·&nbsp;
  <a href="#practical-ysql">YSQL</a> &nbsp;·&nbsp;
  <a href="#architecture-diagrams">Diagrams</a> &nbsp;·&nbsp;
  <a href="#references">References</a>
</p>

<br>

This repository collects the credentials I earned from [Yugabyte University](https://university.yugabyte.com/) and the notes, diagrams and SQL exercises I wrote while studying them. Each certificate links to its official verification page. Each concept is explained in my own words and checked against the official YugabyteDB documentation.

<table>
  <tr>
    <td><b>Name</b></td><td>Danish Vesa Bintang Parikesit</td>
    <td><b>Student ID (NIM)</b></td><td>235410036</td>
  </tr>
  <tr>
    <td><b>Class</b></td><td>IF-1</td>
    <td><b>Semester</b></td><td>7 (Ganjil 2026)</td>
  </tr>
  <tr>
    <td><b>Course</b></td><td>Sistem Terdistribusi dan Terdesentralisasi</td>
    <td><b>Lecturer</b></td><td>Bambang Purnomosidi D.P.</td>
  </tr>
</table>

<br>

## About this project

**Why it exists.** It is the certification assignment for *Sistem Terdistribusi dan Terdesentralisasi*, topic 10: *Distributed Databases, a YugabyteDB case study*. The assignment asks for YugabyteDB certifications collected in a GitHub repository named `sertifikasi`.

**What it is.**

- **A certification archive.** Every credential is stored as its official Open Badge 2.0 image, with a link to its verification page on Accredible.
- **A learning portfolio.** The certificates show that I finished the courses. The notes, diagrams and exercises show what I learned from them.

**Learning objectives.**

1. Explain why cloud-native applications need a database that scales out and survives failures.
2. Describe how YugabyteDB shards tables into tablets and replicates them with Raft.
3. Distinguish the roles of YB-Master and YB-TServer.
4. Reason about what happens during node failure and leader election.
5. Write correct PostgreSQL-compatible SQL (YSQL) for querying, joining, aggregating and modifying data.

**Why distributed databases matter.** A single database server has a fixed ceiling on capacity and is a single point of failure. Distributed SQL databases spread data across many machines and keep several copies of each piece. Applications can then grow by adding nodes and keep running when a node fails, while still using SQL and ACID transactions.

<br>

## Certification overview

| Item | Value |
|---|---|
| Verified credentials | **8** |
| Issuer | Yugabyte, Inc. via Yugabyte University |
| Credential platform | Accredible (`credential.net`), Open Badge 2.0 |
| Issued | 7 December 2026 |
| Valid until | 6 December 2028 |
| Categories | Distributed SQL foundations (3) · Database administration (1) · YSQL practice (4) |
| Verification | All 8 verification pages checked: each returned HTTP 200 on 7 December 2026 |

<sub>Counts are taken from the files in <a href="certificates/"><code>certificates/</code></a>. When a new badge is added, add a row to the showcase and to <a href="documentation/certification-index.md"><code>documentation/certification-index.md</code></a>, then update the totals above.</sub>

<br>

## Certification showcase

<p align="center">
  <a href="https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159"><img src="certificates/01-introduction-to-distributed-sql.png" width="112" alt="Introduction to Distributed SQL badge"></a>
  <a href="https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3"><img src="certificates/02-introduction-to-yugabytedb.png" width="112" alt="Introduction to YugabyteDB badge"></a>
  <a href="https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441"><img src="certificates/03-yugabytedb-managed-basics.png" width="112" alt="YugabyteDB Managed Basics badge"></a>
  <a href="https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5"><img src="certificates/04-yugabytedb-fundamentals.png" width="112" alt="YugabyteDB Fundamentals badge"></a>
  <br>
  <a href="https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac"><img src="certificates/05-ysql-exercises-simple-queries.png" width="112" alt="YSQL Exercises: Simple queries badge"></a>
  <a href="https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f"><img src="certificates/06-ysql-exercises-joins-and-subqueries.png" width="112" alt="YSQL Exercises: Joins and subqueries badge"></a>
  <a href="https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f"><img src="certificates/07-ysql-exercises-aggregation-queries.png" width="112" alt="YSQL Exercises: Aggregation queries badge"></a>
  <a href="https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167"><img src="certificates/08-ysql-exercises-modifying-data.png" width="112" alt="YSQL Exercises: Modifying data badge"></a>
</p>

<p align="center"><sub>Click a badge to open its verification page.</sub></p>

All eight credentials were issued by Yugabyte University on 7 December 2026. The credential ID is the identifier in each verification URL.

### Distributed SQL foundations

| Course | Code | Credential ID | File | Verify |
|---|---|---|---|---|
| Introduction to Distributed SQL | UCF100 | `c00bfc14-cfcc-40c5-95bd-7b28b96e4159` | [PNG](certificates/01-introduction-to-distributed-sql.png) | [credential.net](https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159) |
| Introduction to YugabyteDB | UCF101 | `04b165c6-000f-4ce7-bb45-c983a740b9b3` | [PNG](certificates/02-introduction-to-yugabytedb.png) | [credential.net](https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3) |
| YugabyteDB Managed Basics | UCF091 | `31e877cc-395d-41cf-a3d0-9feefbd43441` | [PNG](certificates/03-yugabytedb-managed-basics.png) | [credential.net](https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441) |

### Database administration

| Course | Code | Credential ID | File | Verify |
|---|---|---|---|---|
| YugabyteDB Fundamentals | DBA100 | `37f0d6dd-5303-46b3-82dc-4d105e61c5e5` | [PNG](certificates/04-yugabytedb-fundamentals.png) | [credential.net](https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5) |

### YSQL practice

| Course | Code | Credential ID | File | Verify |
|---|---|---|---|---|
| YSQL Exercises: Simple queries | YSQLE01 | `b528ff36-e78d-42db-a838-738f610bcaac` | [PNG](certificates/05-ysql-exercises-simple-queries.png) | [credential.net](https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac) |
| YSQL Exercises: Joins and subqueries | YSQLE02 | `55075def-3db0-4901-86f4-3372c948e53f` | [PNG](certificates/06-ysql-exercises-joins-and-subqueries.png) | [credential.net](https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f) |
| YSQL Exercises: Modifying data | YSQLE03 | `ff857d9b-8462-49cf-9ac4-df6c9f15e167` | [PNG](certificates/08-ysql-exercises-modifying-data.png) | [credential.net](https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167) |
| YSQL Exercises: Aggregation queries | YSQLE04 | `2c1b78b0-d9a1-4381-95ee-6c720fe2583f` | [PNG](certificates/07-ysql-exercises-aggregation-queries.png) | [credential.net](https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f) |

<details>
<summary><b>What each course covers</b></summary>
<br>

| Course | Topics |
|---|---|
| Introduction to Distributed SQL | Why cloud-native applications need distributed databases; traditional RDBMS vs NoSQL vs distributed SQL |
| Introduction to YugabyteDB | Architecture: tablets, Raft replication, YB-Master and YB-TServer, the YSQL and YCQL APIs |
| YugabyteDB Managed Basics | Creating an account and a free cluster in YugabyteDB Aeon (formerly YugabyteDB Managed) and connecting through Cloud Shell |
| YugabyteDB Fundamentals | Sharding, replication, load balancing, linear scaling, continuous availability and geo-distribution |
| YSQL Exercises: Simple queries | `SELECT`, `WHERE` filters, sorting and `LIMIT` |
| YSQL Exercises: Joins and subqueries | `INNER JOIN`, `LEFT OUTER JOIN`, `UNION` and subqueries |
| YSQL Exercises: Modifying data | `INSERT`, `UPDATE` and `DELETE` |
| YSQL Exercises: Aggregation queries | Aggregate functions, `GROUP BY` and window functions for ranking |

</details>

<br>

## Learning roadmap

All eight credentials carry the same issue date, so the order below follows how the material builds on itself, not the timestamps.

| Stage | Focus | Courses | Status |
|:-:|---|---|---|
| 1 | **Distributed database fundamentals**: why scale out; traditional RDBMS vs NoSQL vs distributed SQL | UCF100 | Completed |
| 2 | **Distributed SQL architecture**: tablets, Raft, YB-Master and YB-TServer, YSQL and YCQL | UCF101 | Completed |
| 3 | **Database operations in the cloud**: provisioning and connecting to a managed cluster | UCF091 | Completed |
| 4 | **Replication, high availability and scaling**: sharding, rebalancing, failover, geo-distribution | DBA100 | Completed |
| 5 | **SQL practice on a distributed database**: queries, joins, aggregation, data changes | YSQLE01–04 | Completed |
| 6 | **Application development with YSQL** | YSQL Development (YSQL101) | In progress, no credential yet |

A longer write-up of each stage is in [`documentation/learning-journey.md`](documentation/learning-journey.md).

<br>

## Technical knowledge

Condensed notes are below. The full notes, with more detail and sources, are in [`documentation/technical-notes.md`](documentation/technical-notes.md).

### Distributed database fundamentals

| | Traditional single-node RDBMS | YugabyteDB (distributed SQL) |
|---|---|---|
| Adding capacity | Bigger server (*scale up*) | More nodes (*scale out*) |
| Who accepts writes | One primary | Any node; each row's write goes to the leader of its tablet |
| One server fails | Manual or scripted failover, often downtime | Affected tablets elect a new leader automatically, typically in about 2 s |
| Data location | One site | Multi-zone and multi-region |
| Query language | SQL | SQL (YSQL, PostgreSQL-compatible) and YCQL |

**Trade-offs.**

- A write must reach a majority of replicas before it commits. Its latency therefore depends on the distance between replicas, which is noticeable when they sit in different regions.
- A small, single-region workload may run faster and cheaper on one PostgreSQL server.
- YSQL reuses the PostgreSQL query layer, but not every PostgreSQL feature or extension is supported.

### Scale out

Capacity grows by adding nodes. When a node joins, the YB-Master leader's cluster balancer moves some tablet replicas onto it until the load is even again. Applications stay online during the move.

<p align="center">
  <img src="assets/scale-out.svg" alt="Animation: a fourth node joins and three tablets move to it" width="100%">
</p>

### Sharding and partitioning

Every table is split into **tablets**. With the default **hash sharding**, the primary key is hashed into a 16-bit space written in hexadecimal, `0x0000` to `0xFFFF`. Each tablet owns one contiguous slice of that space. **Range sharding** is the alternative: it keeps rows sorted by key, which is efficient for range scans. Tablets split automatically as they grow.

<p align="center">
  <img src="assets/sharding.svg" alt="Animation: row ids are hashed and land in the tablet that owns the hash range" width="100%">
</p>

### Replication

Every tablet is copied to *replication factor* (RF) nodes, usually 3, and the leaders are spread so that each node leads some tablets:

| | Node 1 | Node 2 | Node 3 |
|---|:-:|:-:|:-:|
| Tablet 1 | **leader** | follower | follower |
| Tablet 2 | follower | **leader** | follower |
| Tablet 3 | follower | follower | **leader** |

With RF 3, any single node can fail and every tablet still has two of three replicas: still a majority, so reads and writes continue. In general, RF = 2f + 1 tolerates *f* failures.

### Raft consensus

Each tablet's replicas form a **Raft group**.

- The leader accepts writes and appends them to its log.
- It replicates each log entry to the followers.
- An entry is **committed** once a majority stores it; only then is the client told the write succeeded.

<p align="center">
  <img src="assets/raft-write.svg" alt="Animation: client write, replication to two followers, commit, reply" width="100%">
</p>

### Leader election, fault tolerance and automatic failover

1. A leader sends regular heartbeats to its followers.
2. If a follower stops hearing them, it waits for a timeout, becomes a **candidate** in a new term, and asks for votes.
3. A replica grants its vote only if the candidate's log is at least as up to date as its own, so committed writes are never lost.
4. With a majority of votes, the candidate becomes the new leader.

YugabyteDB adds **leader leases**: a new leader waits until the old leader's lease has expired, so two leaders never serve reads at the same time. The documentation gives about 2 seconds as the typical time to elect a new leader. During that window, requests for the affected tablets pause and then continue. Tablets whose leaders were on healthy nodes are not affected.

<p align="center">
  <img src="assets/failover.svg" alt="Animation: leader fails, Node 2 wins an election and writes resume" width="100%">
</p>

### Cluster components and high availability

| Component | Responsibility |
|---|---|
| **YB-TServer** | Runs on every node. Hosts tablet replicas and the query layer, and serves application reads and writes |
| **YB-Master** | Stores the system catalog (tables, users, tablet locations) and handles DDL, tablet placement and cluster balancing. Usually 3 per cluster, forming their own Raft group. Not on the path of ordinary reads and writes |
| **YSQL** | PostgreSQL-compatible API that reuses the PostgreSQL query layer (default port 5433) |
| **YCQL** | Cassandra-compatible API |
| **YugabyteDB Aeon** | Yugabyte's managed cloud service (formerly YugabyteDB Managed), used in UCF091 |

### YSQL and PostgreSQL compatibility

YSQL is built on PostgreSQL's own parser, planner and executor, with the storage underneath replaced by DocDB. Standard PostgreSQL drivers, `psql`/`ysqlsh`, data types, joins, window functions and transactions work as expected. The differences are mostly about the distributed design: for example, primary-key choice controls how data is sharded, and some extensions and features are not supported.

<br>

## Practical YSQL

The exercises use the `ybu_demo` sample database: products, users, orders and reviews. The animation runs the aggregation query from example 4 in `ysqlsh`.

<p align="center">
  <img src="assets/ysql-terminal.svg" alt="Animation: an aggregation query typed into ysqlsh and its four-row result" width="100%">
</p>

<details>
<summary><b>1 · Create the products table</b> (schema design)</summary>

**Objective:** define the table that the other examples query.

```sql
CREATE TABLE tbl_products (
    id         bigserial PRIMARY KEY,
    created_at timestamp,
    category   text,
    price      float,
    rating     float,
    title      text,
    vendor     text
);
```

**Explanation:** `bigserial` generates increasing ids. Because `id` is the primary key, YSQL hash-shards the table on `id` by default.<br>
**Expected behavior:** `CREATE TABLE`; the table is split into tablets across the cluster.<br>
**Related concept:** [sharding and partitioning](#sharding-and-partitioning).

</details>

<details>
<summary><b>2 · Products rated above average</b> (subquery)</summary>

**Objective:** list products whose rating is higher than the average rating of all products.

```sql
SELECT p.title, p.category, p.rating
FROM tbl_products p
WHERE p.rating > (SELECT avg(rating) FROM tbl_products)
ORDER BY p.rating DESC;
```

**Explanation:** the scalar subquery computes the average once, and the outer query keeps only rows above it.<br>
**Expected behavior:** rows sorted from highest rating; the exact set depends on the data loaded.<br>
**Related concept:** YSQL reuses the PostgreSQL planner, so the subquery is planned like in PostgreSQL.

</details>

<details>
<summary><b>3 · Apply a 10% discount to one category</b> (modifying data)</summary>

**Objective:** reduce the price of every `Gizmo` product by 10%.

```sql
UPDATE tbl_products
SET price = price * 0.9
WHERE category = 'Gizmo';
```

**Explanation:** one statement updates many rows, which may live in different tablets. YugabyteDB runs it as a distributed ACID transaction.<br>
**Expected behavior:** `UPDATE n`, where *n* is the number of Gizmo rows. With the lab's 15-product dataset that is 4.<br>
**Related concept:** [Raft consensus](#raft-consensus): every changed row is committed through its tablet's leader.

</details>

<details open>
<summary><b>4 · Count and average price per category</b> (aggregation)</summary>

**Objective:** summarize the catalog by category.

```sql
SELECT category,
       count(*)                       AS jumlah,
       round(avg(price)::numeric, 2)  AS rata_harga
FROM tbl_products
GROUP BY category
ORDER BY jumlah DESC;
```

**Explanation:** `GROUP BY` folds rows into one per category; `count` and `avg` are computed per group.<br>
**Expected output** for the lab's 15-product dataset (also shown in the animation above):

```
 category  | jumlah | rata_harga
-----------+--------+------------
 Doohickey |      6 |      68.19
 Gizmo     |      4 |      53.42
 Widget    |      3 |      36.17
 Gadget    |      2 |      85.52
(4 rows)
```

**Related concept:** aggregation in a distributed SQL database.

</details>

<details>
<summary><b>5 · Rank products by price inside each category</b> (window function)</summary>

**Objective:** number the products from most to least expensive within every category.

```sql
SELECT category,
       title,
       price,
       rank() OVER (PARTITION BY category ORDER BY price DESC) AS peringkat
FROM tbl_products;
```

**Explanation:** `PARTITION BY` restarts the ranking for each category; `rank()` gives tied prices the same rank.<br>
**Expected behavior:** one row per product, with `peringkat = 1` for the most expensive item in each category.<br>
**Related concept:** PostgreSQL window functions, supported unchanged in YSQL.

</details>

<br>

## Architecture diagrams

Original diagrams drawn for this repository. The facts behind them come from the [YugabyteDB architecture documentation](https://docs.yugabyte.com/stable/architecture/).

### 1 · Distributed SQL architecture

<p align="center"><img src="assets/diagrams/distributed-sql-architecture.svg" alt="Distributed SQL architecture: clients, per-node query layer and DocDB, routing to the tablet leader" width="100%"></p>

A client can connect to any node.

1. That node's query layer parses, plans and executes the SQL.
2. For each row it needs, the query layer finds the tablet and sends the read or write to that tablet's leader, which may sit on another node.
3. Storage is handled by DocDB, where every tablet is replicated with Raft.

### 2 · YugabyteDB cluster architecture

<p align="center"><img src="assets/diagrams/yugabytedb-cluster-architecture.svg" alt="Cluster architecture: three YB-Masters in the control plane, three YB-TServers in the data plane" width="100%"></p>

The **control plane** is a small Raft group of YB-Masters that owns metadata. The **data plane** is the set of YB-TServers that store tablets and answer queries. Clients only talk to TServers. Because the masters are off the I/O path, a brief master outage pauses DDL and rebalancing, but not ordinary reads and writes.

### 3 · Tablet sharding and replication

<p align="center"><img src="assets/diagrams/tablet-sharding-replication.svg" alt="A table hashed into three tablets, each replicated to three nodes" width="100%"></p>

Sharding and replication solve different problems.

- **Sharding** divides the data so that more nodes share the work.
- **Replication** copies each shard so that losing a node does not lose data or availability.

### 4 · Raft consensus and leader election

<p align="center"><img src="assets/diagrams/raft-consensus-leader-election.svg" alt="Raft sequence: log replication with majority commit, and leader election after a failure" width="100%"></p>

**Left: log replication.** The write commits after the leader and one follower have it. The slow follower catches up later.

**Right: leader election.** A follower times out, requests votes, wins a majority in the new term, and starts sending heartbeats as leader.

### 5 · Automatic failover

<p align="center"><img src="assets/diagrams/automatic-failover.svg" alt="Six stages of failover: normal, failure, detection, election, new leader, recovery" width="100%"></p>

Failover of one tablet, step by step. How long each stage lasts depends on the failure-detection settings, replica placement and the type of failure (crash, network partition or slow disk). When the failed node returns, it rejoins as a follower and catches up from the leader's log.

### 6 · YB-Master and YB-TServer relationship

<p align="center"><img src="assets/diagrams/yb-master-tserver-relationship.svg" alt="Message flows between client, YB-TServers and the YB-Master leader" width="100%"></p>

TServers send heartbeats to the master leader to report liveness and the tablets they host. The master uses this to decide where tablet replicas go. TServers ask the master where tablets live and cache the answer. The data itself never passes through the master.

<br>

## References

**Official YugabyteDB documentation**

- [Architecture overview](https://docs.yugabyte.com/stable/architecture/)
- [Key concepts](https://docs.yugabyte.com/stable/architecture/key-concepts/)
- [YB-Master](https://docs.yugabyte.com/stable/architecture/yb-master/)
- [Sharding (DocDB)](https://docs.yugabyte.com/stable/architecture/docdb-sharding/sharding/)
- [Raft replication (DocDB)](https://docs.yugabyte.com/stable/architecture/docdb-replication/replication/)
- [Distributed transactions and failure handling](https://docs.yugabyte.com/stable/architecture/transactions/distributed-txns/)

**Yugabyte University**

- [Yugabyte University](https://university.yugabyte.com/), where all eight courses were taken

**Distributed systems**

- [The Raft Consensus Algorithm](https://raft.github.io/), including the original paper by Ongaro and Ousterhout

**PostgreSQL / YSQL**

- [YSQL API reference](https://docs.yugabyte.com/stable/api/ysql/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/), for SQL syntax shared with YSQL

<br>

## Repository structure

```
sertifikasi/
├── README.md                       this page
├── certificates/                   the 8 official badges (PNG, Open Badge 2.0)
├── documentation/
│   ├── certification-index.md      every credential with its metadata and links
│   ├── learning-journey.md         what each stage taught and how it connects
│   └── technical-notes.md          longer technical notes with sources
└── assets/
    ├── header.svg                  page banner
    ├── *.svg                       animated explainers (scale-out, sharding, Raft, failover, ysqlsh)
    └── diagrams/                   six static architecture diagrams
```

<br>

## Future learning goals

These are goals, not achievements.

- **Distributed systems:** read the Raft paper in full and work through consensus under network partitions.
- **Database engineering:** finish *YSQL Development* (YSQL101) and study distributed transactions and isolation levels.
- **Cloud infrastructure:** deploy a multi-zone cluster and observe tablet rebalancing myself.
- **Performance:** learn how primary-key design, colocation and indexes affect latency in a sharded database.
- **Fault-tolerant architecture:** test failover deliberately by stopping a node and measuring the pause.

<br>

---

<p align="center">
  <b>Danish Vesa Bintang Parikesit</b> · 235410036 · IF-1<br>
  Sistem Terdistribusi dan Terdesentralisasi · Universitas Teknologi Digital Indonesia · Ganjil 2026<br>
  <a href="https://github.com/Dans-Vsa/sertifikasi">github.com/Dans-Vsa/sertifikasi</a>
</p>

<p align="center"><sub>Certificates collected, concepts studied, and everything written down to be understood, not just earned.</sub></p>
