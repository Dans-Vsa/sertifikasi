<p align="center">
  <img src="assets/header.svg" alt="Sertifikasi YugabyteDB - Danish Vesa Bintang Parikesit" width="100%">
</p>

<p align="center">
  <a href="#kredensial">Kredensial</a> &nbsp;·&nbsp;
  <a href="#materi">Materi</a> &nbsp;·&nbsp;
  <a href="#sharding-dan-replikasi">Sharding</a> &nbsp;·&nbsp;
  <a href="#cara-kerja-write-raft">Raft</a> &nbsp;·&nbsp;
  <a href="#saat-node-mati-failover">Failover</a> &nbsp;·&nbsp;
  <a href="#contoh-query-ysql">Query YSQL</a> &nbsp;·&nbsp;
  <a href="#referensi">Referensi</a>
</p>

<br>

Repo ini adalah tugas sertifikasi untuk mata kuliah **Sistem Terdistribusi dan Terdesentralisasi**, topik 10: *Basis Data Terdistribusi, Studi Kasus YugabyteDB*. Isinya kredensial resmi yang saya dapatkan dari [Yugabyte University](https://university.yugabyte.com/), ditambah catatan dan animasi yang saya buat untuk menjelaskan ulang konsep yang dipelajari.

<table>
  <tr>
    <td><b>Nama</b></td><td>Danish Vesa Bintang Parikesit</td>
    <td><b>Kelas</b></td><td>IF-1</td>
  </tr>
  <tr>
    <td><b>NIM</b></td><td>235410036</td>
    <td><b>Semester</b></td><td>7 (Ganjil 2026)</td>
  </tr>
  <tr>
    <td><b>Mata Kuliah</b></td><td>Sistem Terdistribusi dan Terdesentralisasi</td>
    <td><b>Dosen</b></td><td>Bambang Purnomosidi D.P.</td>
  </tr>
</table>

<br>

## Kredensial

<p align="center">
  <a href="https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159"><img src="certificates/01-introduction-to-distributed-sql.png" width="120" alt="Introduction to Distributed SQL"></a>
  <a href="https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3"><img src="certificates/02-introduction-to-yugabytedb.png" width="120" alt="Introduction to YugabyteDB"></a>
  <a href="https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441"><img src="certificates/03-yugabytedb-managed-basics.png" width="120" alt="YugabyteDB Managed Basics"></a>
  <a href="https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5"><img src="certificates/04-yugabytedb-fundamentals.png" width="120" alt="YugabyteDB Fundamentals"></a>
  <br>
  <a href="https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac"><img src="certificates/05-ysql-exercises-simple-queries.png" width="120" alt="YSQL Exercises: Simple queries"></a>
  <a href="https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f"><img src="certificates/06-ysql-exercises-joins-and-subqueries.png" width="120" alt="YSQL Exercises: Joins and subqueries"></a>
  <a href="https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167"><img src="certificates/08-ysql-exercises-modifying-data.png" width="120" alt="YSQL Exercises: Modifying data"></a>
  <a href="https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f"><img src="certificates/07-ysql-exercises-aggregation-queries.png" width="120" alt="YSQL Exercises: Aggregation queries"></a>
</p>

<p align="center"><sub>Klik badge untuk membuka halaman verifikasi di Accredible. Semua terbit 7 Desember 2026, berlaku sampai 6 Desember 2028.</sub></p>

| No | Course | Kode | Kelompok | Level | Verifikasi |
|---:|---|---|---|---|---|
| 1 | Introduction to Distributed SQL | UCF100 | Basics of Distributed SQL | Practitioner | [credential.net](https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159) |
| 2 | Introduction to YugabyteDB | UCF101 | Basics of Distributed SQL | Practitioner | [credential.net](https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3) |
| 3 | YugabyteDB Managed Basics | UCF091 | Basics of Distributed SQL | Practitioner | [credential.net](https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441) |
| 4 | YugabyteDB Fundamentals | DBA100 | Administrator | Administrator | [credential.net](https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5) |
| 5 | YSQL Exercises: Simple queries | YSQLE01 | YSQL Exercises | Practitioner | [credential.net](https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac) |
| 6 | YSQL Exercises: Joins and subqueries | YSQLE02 | YSQL Exercises | Practitioner | [credential.net](https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f) |
| 7 | YSQL Exercises: Modifying data | YSQLE03 | YSQL Exercises | Practitioner | [credential.net](https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167) |
| 8 | YSQL Exercises: Aggregation queries | YSQLE04 | YSQL Exercises | Practitioner | [credential.net](https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f) |

<details>
<summary><b>Isi tiap course</b> (klik untuk membuka)</summary>
<br>

| Course | Yang dipelajari |
|---|---|
| Introduction to Distributed SQL | Kenapa aplikasi cloud-native butuh database terdistribusi; perbedaan database tradisional, NoSQL, dan distributed SQL |
| Introduction to YugabyteDB | Arsitektur YugabyteDB: tablet, replikasi Raft, YB-Master dan YB-TServer, API YSQL dan YCQL |
| YugabyteDB Managed Basics | Membuat akun dan cluster gratis di YugabyteDB Aeon, lalu menghubungkannya lewat Cloud Shell |
| YugabyteDB Fundamentals | Sharding, replikasi, load balancing, linear scaling, continuous availability, dan geo-distribution |
| YSQL Exercises: Simple queries | `SELECT`, filter `WHERE`, sorting, dan limit |
| YSQL Exercises: Joins and subqueries | `INNER JOIN`, `LEFT OUTER JOIN`, `UNION`, dan subquery |
| YSQL Exercises: Modifying data | `INSERT`, `UPDATE`, dan `DELETE` |
| YSQL Exercises: Aggregation queries | Fungsi agregat, `GROUP BY`, dan window function untuk ranking |

</details>

<br>

## Materi

### Database tradisional vs distributed SQL

| | Database tradisional | YugabyteDB |
|---|---|---|
| Menambah kapasitas | Server diperbesar (*scale up*) | Node ditambah (*scale out*) |
| Node yang menerima write | Satu primary | Semua node |
| Jika satu server mati | Failover manual atau downtime | Leader baru dipilih otomatis dalam hitungan detik |
| Lokasi data | Satu lokasi | Multi-zone dan multi-region |
| Bahasa query | SQL | SQL (YSQL, kompatibel PostgreSQL) |

### Scale out

Kapasitas YugabyteDB dinaikkan dengan menambah node. Begitu node baru masuk, load balancer di YB-Master memindahkan sebagian tablet ke node tersebut sampai beban tiap node kembali rata. Aplikasi tetap berjalan selama proses ini.

<p align="center">
  <img src="assets/scale-out.svg" alt="Animasi scale out: node baru ditambahkan dan tablet dipindahkan" width="100%">
</p>

### Sharding dan replikasi

Setiap tabel dipecah menjadi beberapa **tablet**. Secara default YugabyteDB memakai *hash sharding*: nilai primary key di-hash, lalu baris disimpan di tablet yang memegang rentang hash tersebut. Ruang hash-nya 16-bit, ditulis dalam heksadesimal dari `0x0000` sampai `0xFFFF` (65.536 nilai), dan dibagi rata ke semua tablet.

<p align="center">
  <img src="assets/sharding.svg" alt="Animasi hash sharding: baris di-hash lalu masuk ke tablet" width="100%">
</p>

Tiap tablet disalin ke beberapa node sesuai *replication factor* (umumnya 3), dan leader tiap tablet disebar ke node yang berbeda:

| | Node 1 | Node 2 | Node 3 |
|---|:-:|:-:|:-:|
| Tablet 1 | **leader** | follower | follower |
| Tablet 2 | follower | **leader** | follower |
| Tablet 3 | follower | follower | **leader** |

Dengan replication factor 3, cluster tetap bisa melayani read dan write walaupun satu node mati, karena dua salinan yang tersisa masih mayoritas.

### Cara kerja write (Raft)

Konsistensi antar salinan dijaga dengan algoritma konsensus **Raft**. Write dikirim ke leader, leader meneruskannya ke follower, dan write baru dianggap berhasil setelah mayoritas salinan menyimpannya.

<p align="center">
  <img src="assets/raft-write.svg" alt="Animasi alur write Raft: client, leader, dua follower" width="100%">
</p>

### Saat node mati (failover)

Kalau node yang memegang leader mati, follower tidak lagi menerima heartbeat. Salah satu follower mencalonkan diri, dan begitu mendapat suara mayoritas ia menjadi leader baru. Prosesnya otomatis, biasanya hanya beberapa detik, dan aplikasi tetap bisa membaca dan menulis.

<p align="center">
  <img src="assets/failover.svg" alt="Animasi failover: leader mati, leader baru dipilih lewat Raft" width="100%">
</p>

### Komponen cluster

| Komponen | Tugas |
|---|---|
| **YB-TServer** | Berjalan di setiap node, menyimpan tablet, dan melayani query dari aplikasi |
| **YB-Master** | Menyimpan metadata (tabel, user, lokasi tablet), mengatur penempatan dan load balancing tablet. Biasanya ada tiga dalam satu cluster |
| **YSQL** | API query yang kompatibel dengan PostgreSQL |
| **YCQL** | API query yang kompatibel dengan Cassandra |
| **YugabyteDB Aeon** | Layanan cloud terkelola dari Yugabyte (dulu YugabyteDB Managed), tempat saya membuat cluster gratis |

<br>

## Contoh query YSQL

Latihan YSQL memakai database contoh `ybu_demo` dengan tabel produk, user, pesanan, dan ulasan. Contoh di bawah menghitung jumlah produk dan rata-rata harga per kategori dari data latihan:

<p align="center">
  <img src="assets/ysql-terminal.svg" alt="Animasi query agregasi YSQL di ysqlsh beserta hasilnya" width="100%">
</p>

Query lain yang dipakai di latihan:

<details>
<summary><b>Membuat tabel</b></summary>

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

</details>

<details>
<summary><b>Join dan subquery</b></summary>

```sql
-- Produk dengan rating di atas rata-rata
SELECT p.title, p.category, p.rating
FROM tbl_products p
WHERE p.rating > (SELECT avg(rating) FROM tbl_products)
ORDER BY p.rating DESC;
```

</details>

<details>
<summary><b>Mengubah data</b></summary>

```sql
-- Diskon 10% untuk kategori Gizmo
UPDATE tbl_products
SET price = price * 0.9
WHERE category = 'Gizmo';
```

</details>

<details>
<summary><b>Agregasi dan window function</b></summary>

```sql
-- Peringkat harga di dalam tiap kategori
SELECT category,
       title,
       price,
       rank() OVER (PARTITION BY category ORDER BY price DESC) AS peringkat
FROM tbl_products;
```

</details>

<br>

## Referensi

- [Yugabyte University](https://university.yugabyte.com/), tempat semua course diambil
- [Dokumentasi YugabyteDB](https://docs.yugabyte.com/), penjelasan arsitektur dan YSQL
- [The Raft Consensus Algorithm](https://raft.github.io/), algoritma replikasi yang dipakai YugabyteDB

## Struktur repo

```
sertifikasi/
├── README.md
├── assets/         animasi SVG untuk README
└── certificates/   badge resmi (PNG, Open Badge 2.0)
```
