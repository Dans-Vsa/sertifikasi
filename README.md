# Sertifikasi YugabyteDB

Repo ini berisi kredensial yang saya dapatkan dari [Yugabyte University](https://university.yugabyte.com/) sebagai tugas mata kuliah Sistem Terdistribusi dan Terdesentralisasi, topik Basis Data Terdistribusi: Studi Kasus YugabyteDB.

| Nama | Danish Vesa Bintang Parikesit |
|---|---|
| NIM | 235410036 |
| Mata Kuliah | Sistem Terdistribusi dan Terdesentralisasi |
| Kelas | IF-1 |
| Semester | 7 (Ganjil 2026) |
| Dosen | Bambang Purnomosidi D.P. |
| Total kredensial | 8 (7 Practitioner, 1 Administrator) |

<br>

<p align="center">
  <a href="https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159"><img src="certificates/01-introduction-to-distributed-sql.png" width="140" alt="Introduction to Distributed SQL"></a>
  <a href="https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3"><img src="certificates/02-introduction-to-yugabytedb.png" width="140" alt="Introduction to YugabyteDB"></a>
  <a href="https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441"><img src="certificates/03-yugabytedb-managed-basics.png" width="140" alt="YugabyteDB Managed Basics"></a>
  <a href="https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5"><img src="certificates/04-yugabytedb-fundamentals.png" width="140" alt="YugabyteDB Fundamentals"></a>
  <br>
  <a href="https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac"><img src="certificates/05-ysql-exercises-simple-queries.png" width="140" alt="YSQL Exercises: Simple queries"></a>
  <a href="https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f"><img src="certificates/06-ysql-exercises-joins-and-subqueries.png" width="140" alt="YSQL Exercises: Joins and subqueries"></a>
  <a href="https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167"><img src="certificates/08-ysql-exercises-modifying-data.png" width="140" alt="YSQL Exercises: Modifying data"></a>
  <a href="https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f"><img src="certificates/07-ysql-exercises-aggregation-queries.png" width="140" alt="YSQL Exercises: Aggregation queries"></a>
</p>

<p align="center"><sub>Klik badge untuk membuka halaman verifikasinya di Accredible.</sub></p>

## Daftar kredensial

| No | Course | Kode | Level | Verifikasi |
|---:|---|---|---|---|
| 1 | Introduction to Distributed SQL | UCF100 | Practitioner | [credential.net](https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159) |
| 2 | Introduction to YugabyteDB | UCF101 | Practitioner | [credential.net](https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3) |
| 3 | YugabyteDB Managed Basics | UCF091 | Practitioner | [credential.net](https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441) |
| 4 | YugabyteDB Fundamentals | DBA100 | Administrator | [credential.net](https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5) |
| 5 | YSQL Exercises: Simple queries | YSQLE01 | Practitioner | [credential.net](https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac) |
| 6 | YSQL Exercises: Joins and subqueries | YSQLE02 | Practitioner | [credential.net](https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f) |
| 7 | YSQL Exercises: Modifying data | YSQLE03 | Practitioner | [credential.net](https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167) |
| 8 | YSQL Exercises: Aggregation queries | YSQLE04 | Practitioner | [credential.net](https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f) |

Semua kredensial terbit 7 Desember 2026 dan berlaku sampai 6 Desember 2028. Course 1 sampai 3 adalah bagian dari learning path *Basics of Distributed SQL*.

## Catatan singkat

**Kenapa distributed SQL.** Database relasional biasa menaikkan kapasitas dengan memperbesar satu server (scale up). Kalau server itu mati, aplikasi ikut berhenti. Distributed SQL seperti YugabyteDB menyebar data ke banyak node (scale out), sehingga kapasitas bisa ditambah dengan menambah node dan cluster tetap jalan walaupun ada node yang gagal.

**Cara YugabyteDB membagi data.** Setiap tabel dipecah menjadi beberapa *tablet* (sharding), lalu tiap tablet direplikasi ke beberapa node. Konsistensi antar replika dijaga dengan algoritma konsensus Raft: satu replika menjadi leader, dan sebuah write dianggap berhasil setelah disetujui mayoritas replika.

**Komponen cluster.** YB-Master menyimpan metadata dan mengatur penempatan tablet. YB-TServer menyimpan data dan melayani query. Keduanya berjalan di setiap node.

**YSQL.** Lapisan query YugabyteDB yang kompatibel dengan PostgreSQL, jadi query yang dipakai di latihan (SELECT, JOIN, subquery, INSERT/UPDATE/DELETE, GROUP BY, window function) sama dengan yang biasa dipakai di PostgreSQL.

**YugabyteDB Aeon.** Layanan cloud terkelola dari Yugabyte (dulu bernama YugabyteDB Managed). Saya membuat cluster gratis di sini saat mengikuti course *YugabyteDB Managed Basics*.

## Isi repo

```
certificates/   badge resmi dalam format PNG (Open Badge 2.0)
README.md       halaman ini
```
