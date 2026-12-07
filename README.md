<h1 align="center">Sertifikasi YugabyteDB</h1>

<p align="center">
  Sistem Terdistribusi dan Terdesentralisasi · IF-1 · Ganjil 2026<br>
  Topik 10: Basis Data Terdistribusi, Studi Kasus YugabyteDB
</p>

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

<p align="center"><sub>8 kredensial dari Yugabyte University. Klik badge untuk verifikasi di Accredible.</sub></p>

---

Repo ini berisi kredensial yang saya dapatkan dari [Yugabyte University](https://university.yugabyte.com/) untuk tugas sertifikasi YugabyteDB, beserta catatan singkat dari materi yang saya pelajari.

| Nama | Danish Vesa Bintang Parikesit |
|---|---|
| NIM | 235410036 |
| Mata Kuliah | Sistem Terdistribusi dan Terdesentralisasi |
| Kelas | IF-1 |
| Semester | 7 (Ganjil 2026) |
| Dosen | Bambang Purnomosidi D.P. |

**Isi:** [Kredensial](#kredensial) · [Catatan materi](#catatan-materi) · [Contoh query YSQL](#contoh-query-ysql) · [Struktur repo](#struktur-repo)

## Kredensial

Semua kredensial terbit 7 Desember 2026 dan berlaku sampai 6 Desember 2028.

**Learning path: Basics of Distributed SQL**

| No | Course | Kode | Level | Verifikasi |
|---:|---|---|---|---|
| 1 | Introduction to Distributed SQL | UCF100 | Practitioner | [credential.net](https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159) |
| 2 | Introduction to YugabyteDB | UCF101 | Practitioner | [credential.net](https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3) |
| 3 | YugabyteDB Managed Basics | UCF091 | Practitioner | [credential.net](https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441) |

**Administrator**

| No | Course | Kode | Level | Verifikasi |
|---:|---|---|---|---|
| 4 | YugabyteDB Fundamentals | DBA100 | Administrator | [credential.net](https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5) |

**YSQL Exercises**

| No | Course | Kode | Level | Verifikasi |
|---:|---|---|---|---|
| 5 | Simple queries | YSQLE01 | Practitioner | [credential.net](https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac) |
| 6 | Joins and subqueries | YSQLE02 | Practitioner | [credential.net](https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f) |
| 7 | Modifying data | YSQLE03 | Practitioner | [credential.net](https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167) |
| 8 | Aggregation queries | YSQLE04 | Practitioner | [credential.net](https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f) |

## Catatan materi

### Kenapa distributed SQL

Database relasional biasa menaikkan kapasitas dengan memperbesar satu server (*scale up*). Kalau server itu mati, aplikasi ikut berhenti. Distributed SQL seperti YugabyteDB menyebar data ke banyak node (*scale out*): kapasitas bertambah dengan menambah node, setiap node bisa melayani read dan write, dan cluster tetap jalan walaupun ada node yang gagal.

| | Database tradisional | YugabyteDB |
|---|---|---|
| Cara menambah kapasitas | Server diperbesar | Node ditambah |
| Node yang menerima write | Satu primary | Semua node |
| Jika satu server mati | Butuh failover manual atau downtime | Leader baru dipilih otomatis |
| Lokasi data | Satu lokasi | Bisa multi-zone dan multi-region |

### Sharding dan replikasi

Setiap tabel dipecah menjadi beberapa **tablet**. Contoh di bawah: satu tabel dibagi menjadi tiga tablet dan disebar ke tiga node. Tiap tablet disalin ke beberapa node sesuai *replication factor* (umumnya 3). Konsistensi antar salinan dijaga dengan algoritma konsensus **Raft**: satu salinan menjadi leader, dan sebuah write dianggap berhasil setelah disetujui mayoritas salinan.

```mermaid
flowchart LR
    subgraph N1[Node 1]
        direction TB
        A1[Tablet 1 · leader]
        B1[Tablet 2]
        C1[Tablet 3]
    end
    subgraph N2[Node 2]
        direction TB
        A2[Tablet 1]
        B2[Tablet 2 · leader]
        C2[Tablet 3]
    end
    subgraph N3[Node 3]
        direction TB
        A3[Tablet 1]
        B3[Tablet 2]
        C3[Tablet 3 · leader]
    end
    A1 -. Raft .- A2 -. Raft .- A3
```

Dengan replication factor 3, cluster tetap bisa melayani read dan write walaupun satu node mati, karena dua salinan yang tersisa masih mayoritas.

### Komponen cluster

- **YB-TServer** berjalan di setiap node, menyimpan tablet, dan melayani query dari aplikasi.
- **YB-Master** menyimpan metadata (tabel, user, lokasi tablet) dan mengatur penempatan serta load balancing tablet. Biasanya ada tiga YB-Master dalam satu cluster.
- **YSQL** adalah API query yang kompatibel dengan PostgreSQL. **YCQL** adalah API kedua yang kompatibel dengan Cassandra.

### YugabyteDB Aeon

Layanan cloud terkelola dari Yugabyte, dulu bernama YugabyteDB Managed. Di course *YugabyteDB Managed Basics* saya membuat akun dan cluster gratis di sini, lalu menghubungkannya lewat Cloud Shell.

## Contoh query YSQL

Latihan YSQL memakai database contoh `ybu_demo` yang berisi tabel produk, user, pesanan, dan ulasan. Beberapa query yang saya pakai:

```sql
-- Membuat tabel
CREATE TABLE tbl_products (
    id         bigserial PRIMARY KEY,
    created_at timestamp,
    category   text,
    price      float,
    rating     float,
    title      text,
    vendor     text
);

-- Join dan subquery: produk dengan rating di atas rata-rata
SELECT p.title, p.category, p.rating
FROM tbl_products p
WHERE p.rating > (SELECT avg(rating) FROM tbl_products)
ORDER BY p.rating DESC;

-- Mengubah data
UPDATE tbl_products
SET price = price * 0.9
WHERE category = 'Gizmo';

-- Agregasi dan window function: peringkat harga per kategori
SELECT category,
       title,
       price,
       rank() OVER (PARTITION BY category ORDER BY price DESC) AS peringkat
FROM tbl_products;
```

## Struktur repo

```
sertifikasi/
├── README.md
└── certificates/   badge resmi (PNG, Open Badge 2.0)
```
