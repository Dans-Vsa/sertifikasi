<p align="center">
  <img src="assets/header.svg" alt="Sertifikasi YugabyteDB - Danish Vesa Bintang Parikesit" width="100%">
</p>

<h3 align="center">Portofolio Sertifikasi &amp; Dokumentasi Belajar Basis Data Terdistribusi</h3>

<p align="center">
  Danish Vesa Bintang Parikesit · Mahasiswa Informatika · IF-1<br>
  Universitas Teknologi Digital Indonesia<br>
  Sistem Terdistribusi dan Terdesentralisasi · Semester 7 · Ganjil 2026
</p>

<p align="center">
  <code>YugabyteDB</code> &nbsp; <code>Distributed SQL</code> &nbsp; <code>YSQL / PostgreSQL</code> &nbsp; <code>Raft</code> &nbsp; <code>DocDB</code> &nbsp; <code>YugabyteDB Aeon</code>
</p>

<p align="center">
  <a href="#tentang-repo-ini">Tentang</a> &nbsp;·&nbsp;
  <a href="#ringkasan-sertifikasi">Ringkasan</a> &nbsp;·&nbsp;
  <a href="#kredensial">Kredensial</a> &nbsp;·&nbsp;
  <a href="#alur-belajar">Alur belajar</a> &nbsp;·&nbsp;
  <a href="#materi">Materi</a> &nbsp;·&nbsp;
  <a href="#praktik-ysql">YSQL</a> &nbsp;·&nbsp;
  <a href="#diagram-arsitektur">Diagram</a> &nbsp;·&nbsp;
  <a href="#referensi">Referensi</a>
</p>

<br>

Repo ini berisi kredensial yang saya dapatkan dari [Yugabyte University](https://university.yugabyte.com/), beserta catatan, diagram, dan latihan SQL yang saya buat selama mempelajarinya. Setiap sertifikat terhubung ke halaman verifikasi resminya, dan setiap konsep saya jelaskan ulang dengan kata-kata sendiri lalu dicocokkan dengan dokumentasi resmi YugabyteDB.

<table>
  <tr>
    <td><b>Nama</b></td><td>Danish Vesa Bintang Parikesit</td>
    <td><b>NIM</b></td><td>235410036</td>
  </tr>
  <tr>
    <td><b>Kelas</b></td><td>IF-1</td>
    <td><b>Semester</b></td><td>7 (Ganjil 2026)</td>
  </tr>
  <tr>
    <td><b>Mata Kuliah</b></td><td>Sistem Terdistribusi dan Terdesentralisasi</td>
    <td><b>Dosen</b></td><td>Bambang Purnomosidi D.P.</td>
  </tr>
</table>

<br>

## Tentang repo ini

**Kenapa repo ini ada.** Ini tugas sertifikasi mata kuliah *Sistem Terdistribusi dan Terdesentralisasi*, topik 10: *Basis Data Terdistribusi, Studi Kasus YugabyteDB*. Tugasnya meminta sertifikasi YugabyteDB dikumpulkan dalam repo GitHub bernama `sertifikasi`.

**Isinya.**

- **Arsip sertifikasi.** Setiap kredensial disimpan sebagai gambar Open Badge 2.0 resmi, lengkap dengan tautan ke halaman verifikasinya di Accredible.
- **Portofolio belajar.** Sertifikat membuktikan course sudah selesai. Catatan, diagram, dan latihan di sini menunjukkan apa yang saya pelajari darinya.

**Tujuan belajar.**

1. Menjelaskan kenapa aplikasi cloud-native butuh database yang bisa *scale out* dan tetap jalan saat ada yang rusak.
2. Menjelaskan cara YugabyteDB memecah tabel menjadi tablet dan mereplikasinya dengan Raft.
3. Membedakan peran YB-Master dan YB-TServer.
4. Memahami apa yang terjadi saat node mati dan leader baru dipilih.
5. Menulis SQL yang kompatibel PostgreSQL (YSQL) untuk query, join, agregasi, dan mengubah data.

**Kenapa basis data terdistribusi penting.** Satu server database punya batas kapasitas dan menjadi *single point of failure*. Distributed SQL menyebar data ke banyak mesin dan menyimpan beberapa salinan untuk tiap potongnya. Hasilnya, aplikasi bisa tumbuh dengan menambah node dan tetap jalan saat satu node mati, sambil tetap memakai SQL dan transaksi ACID.

<br>

## Ringkasan sertifikasi

| Item | Nilai |
|---|---|
| Kredensial terverifikasi | **8** |
| Penerbit | Yugabyte, Inc. lewat Yugabyte University |
| Platform kredensial | Accredible (`credential.net`), Open Badge 2.0 |
| Terbit | 7 Desember 2026 |
| Berlaku sampai | 6 Desember 2028 |
| Kategori | Dasar distributed SQL (3) · Administrasi database (1) · Praktik YSQL (4) |
| Verifikasi | Kedelapan halaman verifikasi sudah dicek: semuanya merespons HTTP 200 pada 7 Desember 2026 |

<sub>Jumlah di atas dihitung dari file di <a href="certificates/"><code>certificates/</code></a>. Kalau ada badge baru, tambahkan barisnya di bagian Kredensial dan di <a href="documentation/certification-index.md"><code>documentation/certification-index.md</code></a>, lalu perbarui angka di atas.</sub>

<br>

## Kredensial

<p align="center">
  <a href="https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159"><img src="certificates/01-introduction-to-distributed-sql.png" width="112" alt="Badge Introduction to Distributed SQL"></a>
  <a href="https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3"><img src="certificates/02-introduction-to-yugabytedb.png" width="112" alt="Badge Introduction to YugabyteDB"></a>
  <a href="https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441"><img src="certificates/03-yugabytedb-managed-basics.png" width="112" alt="Badge YugabyteDB Managed Basics"></a>
  <a href="https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5"><img src="certificates/04-yugabytedb-fundamentals.png" width="112" alt="Badge YugabyteDB Fundamentals"></a>
  <br>
  <a href="https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac"><img src="certificates/05-ysql-exercises-simple-queries.png" width="112" alt="Badge YSQL Exercises: Simple queries"></a>
  <a href="https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f"><img src="certificates/06-ysql-exercises-joins-and-subqueries.png" width="112" alt="Badge YSQL Exercises: Joins and subqueries"></a>
  <a href="https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f"><img src="certificates/07-ysql-exercises-aggregation-queries.png" width="112" alt="Badge YSQL Exercises: Aggregation queries"></a>
  <a href="https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167"><img src="certificates/08-ysql-exercises-modifying-data.png" width="112" alt="Badge YSQL Exercises: Modifying data"></a>
</p>

<p align="center"><sub>Klik badge untuk membuka halaman verifikasinya.</sub></p>

Kedelapan kredensial diterbitkan Yugabyte University pada 7 Desember 2026. ID kredensial adalah kode di ujung URL verifikasi masing-masing.

### Dasar distributed SQL

| Course | Kode | ID kredensial | File | Verifikasi |
|---|---|---|---|---|
| Introduction to Distributed SQL | UCF100 | `c00bfc14-cfcc-40c5-95bd-7b28b96e4159` | [PNG](certificates/01-introduction-to-distributed-sql.png) | [credential.net](https://www.credential.net/c00bfc14-cfcc-40c5-95bd-7b28b96e4159) |
| Introduction to YugabyteDB | UCF101 | `04b165c6-000f-4ce7-bb45-c983a740b9b3` | [PNG](certificates/02-introduction-to-yugabytedb.png) | [credential.net](https://www.credential.net/04b165c6-000f-4ce7-bb45-c983a740b9b3) |
| YugabyteDB Managed Basics | UCF091 | `31e877cc-395d-41cf-a3d0-9feefbd43441` | [PNG](certificates/03-yugabytedb-managed-basics.png) | [credential.net](https://www.credential.net/31e877cc-395d-41cf-a3d0-9feefbd43441) |

### Administrasi database

| Course | Kode | ID kredensial | File | Verifikasi |
|---|---|---|---|---|
| YugabyteDB Fundamentals | DBA100 | `37f0d6dd-5303-46b3-82dc-4d105e61c5e5` | [PNG](certificates/04-yugabytedb-fundamentals.png) | [credential.net](https://www.credential.net/37f0d6dd-5303-46b3-82dc-4d105e61c5e5) |

### Praktik YSQL

| Course | Kode | ID kredensial | File | Verifikasi |
|---|---|---|---|---|
| YSQL Exercises: Simple queries | YSQLE01 | `b528ff36-e78d-42db-a838-738f610bcaac` | [PNG](certificates/05-ysql-exercises-simple-queries.png) | [credential.net](https://www.credential.net/b528ff36-e78d-42db-a838-738f610bcaac) |
| YSQL Exercises: Joins and subqueries | YSQLE02 | `55075def-3db0-4901-86f4-3372c948e53f` | [PNG](certificates/06-ysql-exercises-joins-and-subqueries.png) | [credential.net](https://www.credential.net/55075def-3db0-4901-86f4-3372c948e53f) |
| YSQL Exercises: Modifying data | YSQLE03 | `ff857d9b-8462-49cf-9ac4-df6c9f15e167` | [PNG](certificates/08-ysql-exercises-modifying-data.png) | [credential.net](https://www.credential.net/ff857d9b-8462-49cf-9ac4-df6c9f15e167) |
| YSQL Exercises: Aggregation queries | YSQLE04 | `2c1b78b0-d9a1-4381-95ee-6c720fe2583f` | [PNG](certificates/07-ysql-exercises-aggregation-queries.png) | [credential.net](https://www.credential.net/2c1b78b0-d9a1-4381-95ee-6c720fe2583f) |

<details>
<summary><b>Isi tiap course</b> (klik untuk membuka)</summary>
<br>

| Course | Yang dipelajari |
|---|---|
| Introduction to Distributed SQL | Kenapa aplikasi cloud-native butuh database terdistribusi; perbedaan database tradisional, NoSQL, dan distributed SQL |
| Introduction to YugabyteDB | Arsitektur YugabyteDB: tablet, replikasi Raft, YB-Master dan YB-TServer, API YSQL dan YCQL |
| YugabyteDB Managed Basics | Membuat akun dan cluster gratis di YugabyteDB Aeon (dulu YugabyteDB Managed), lalu menghubungkannya lewat Cloud Shell |
| YugabyteDB Fundamentals | Sharding, replikasi, load balancing, linear scaling, continuous availability, dan geo-distribution |
| YSQL Exercises: Simple queries | `SELECT`, filter `WHERE`, sorting, dan `LIMIT` |
| YSQL Exercises: Joins and subqueries | `INNER JOIN`, `LEFT OUTER JOIN`, `UNION`, dan subquery |
| YSQL Exercises: Modifying data | `INSERT`, `UPDATE`, dan `DELETE` |
| YSQL Exercises: Aggregation queries | Fungsi agregat, `GROUP BY`, dan window function untuk ranking |

</details>

<br>

## Alur belajar

Kedelapan kredensial punya tanggal terbit yang sama, jadi urutan di bawah mengikuti alur materinya, bukan waktu terbit.

| Tahap | Fokus | Course | Status |
|:-:|---|---|---|
| 1 | **Dasar basis data terdistribusi**: kenapa scale out; database tradisional vs NoSQL vs distributed SQL | UCF100 | Selesai |
| 2 | **Arsitektur distributed SQL**: tablet, Raft, YB-Master dan YB-TServer, YSQL dan YCQL | UCF101 | Selesai |
| 3 | **Operasi database di cloud**: membuat dan menghubungkan cluster terkelola | UCF091 | Selesai |
| 4 | **Replikasi, high availability, dan scaling**: sharding, rebalancing, failover, geo-distribution | DBA100 | Selesai |
| 5 | **Praktik SQL di database terdistribusi**: query, join, agregasi, mengubah data | YSQLE01–04 | Selesai |
| 6 | **Pengembangan aplikasi dengan YSQL** | YSQL Development (YSQL101) | Sedang berjalan, belum ada kredensial |

Penjelasan lebih panjang tiap tahap ada di [`documentation/learning-journey.md`](documentation/learning-journey.md).

<br>

## Materi

Ringkasan ada di bawah. Catatan lengkap beserta sumbernya ada di [`documentation/technical-notes.md`](documentation/technical-notes.md).

### Database tradisional vs distributed SQL

| | Database tradisional (satu server) | YugabyteDB (distributed SQL) |
|---|---|---|
| Menambah kapasitas | Server diperbesar (*scale up*) | Node ditambah (*scale out*) |
| Yang menerima write | Satu primary | Node mana pun; write tiap baris lewat leader tablet-nya |
| Jika satu server mati | Failover manual atau pakai skrip, sering ada downtime | Tablet yang terdampak memilih leader baru otomatis, biasanya ±2 detik |
| Lokasi data | Satu lokasi | Multi-zone dan multi-region |
| Bahasa query | SQL | SQL (YSQL, kompatibel PostgreSQL) dan YCQL |

**Kompromi yang perlu diingat.**

- Write harus sampai ke mayoritas replika sebelum di-commit, jadi latensinya tergantung jarak antar replika. Ini terasa kalau replika ada di region berbeda.
- Untuk beban kecil di satu region, satu server PostgreSQL bisa lebih cepat dan lebih murah.
- YSQL memakai ulang query layer PostgreSQL, tapi tidak semua fitur dan extension PostgreSQL didukung.

### Scale out

Kapasitas YugabyteDB dinaikkan dengan menambah node. Begitu node baru masuk, YB-Master leader memindahkan sebagian replika tablet ke node tersebut sampai beban tiap node kembali rata. Aplikasi tetap berjalan selama proses ini.

<p align="center">
  <img src="assets/scale-out.svg" alt="Animasi scale out: node baru ditambahkan dan tablet dipindahkan" width="100%">
</p>

### Sharding dan partisi

Setiap tabel dipecah menjadi beberapa **tablet**. Secara default YugabyteDB memakai *hash sharding*: nilai primary key di-hash ke ruang 16-bit yang ditulis dalam heksadesimal, `0x0000` sampai `0xFFFF` (65.536 nilai), lalu tiap tablet memegang satu rentang. Alternatifnya *range sharding*, yang menyimpan baris berurutan sesuai key sehingga cocok untuk range scan. Tablet juga terpecah otomatis saat ukurannya membesar.

<p align="center">
  <img src="assets/sharding.svg" alt="Animasi hash sharding: baris di-hash lalu masuk ke tablet" width="100%">
</p>

### Replikasi

Tiap tablet disalin ke beberapa node sesuai *replication factor* (RF, umumnya 3), dan leader tiap tablet disebar ke node yang berbeda:

| | Node 1 | Node 2 | Node 3 |
|---|:-:|:-:|:-:|
| Tablet 1 | **leader** | follower | follower |
| Tablet 2 | follower | **leader** | follower |
| Tablet 3 | follower | follower | **leader** |

Dengan RF 3, satu node mana pun boleh mati karena tiap tablet masih punya dua dari tiga salinan, yang masih mayoritas. Secara umum, RF = 2f + 1 tahan terhadap *f* kegagalan.

### Konsensus Raft

Replika tiap tablet membentuk satu **grup Raft**.

- Leader menerima write dan menambahkannya ke log.
- Leader mengirim entri log itu ke follower.
- Entri dianggap **committed** setelah mayoritas menyimpannya. Baru setelah itu klien diberi tahu write berhasil.

<p align="center">
  <img src="assets/raft-write.svg" alt="Animasi alur write Raft: client, leader, dua follower" width="100%">
</p>

### Pemilihan leader, toleransi kegagalan, dan failover

1. Leader rutin mengirim heartbeat ke follower.
2. Kalau follower tidak lagi menerima heartbeat, setelah timeout ia menjadi **kandidat** di term baru dan meminta suara.
3. Replika hanya memberi suara kalau log kandidat minimal sama baru dengan log-nya sendiri, jadi write yang sudah commit tidak pernah hilang.
4. Kandidat yang mendapat suara mayoritas menjadi leader baru.

YugabyteDB menambahkan **leader lease**: leader baru menunggu lease leader lama habis dulu, supaya tidak pernah ada dua leader yang melayani read bersamaan. Menurut dokumentasi, leader baru biasanya terpilih dalam ±2 detik. Selama jeda itu request ke tablet yang terdampak tertahan sebentar lalu lanjut. Tablet yang leader-nya ada di node sehat tidak terganggu.

<p align="center">
  <img src="assets/failover.svg" alt="Animasi failover: leader mati, leader baru dipilih lewat Raft" width="100%">
</p>

### Komponen cluster dan high availability

| Komponen | Tugas |
|---|---|
| **YB-TServer** | Berjalan di setiap node. Menyimpan replika tablet dan query layer, serta melayani baca-tulis dari aplikasi |
| **YB-Master** | Menyimpan system catalog (tabel, user, lokasi tablet), menangani DDL, penempatan tablet, dan load balancing. Biasanya tiga per cluster dan membentuk grup Raft sendiri. Tidak berada di jalur baca-tulis biasa |
| **YSQL** | API yang kompatibel PostgreSQL dan memakai ulang query layer PostgreSQL (port default 5433) |
| **YCQL** | API yang kompatibel Cassandra |
| **YugabyteDB Aeon** | Layanan cloud terkelola dari Yugabyte (dulu YugabyteDB Managed), dipakai di UCF091 |

### Kompatibilitas YSQL dan PostgreSQL

YSQL dibangun di atas parser, planner, dan executor PostgreSQL sendiri, dengan storage di bawahnya diganti DocDB. Driver PostgreSQL standar, `psql`/`ysqlsh`, tipe data, join, window function, dan transaksi bekerja seperti biasa. Perbedaannya datang dari desain terdistribusi. Misalnya, pilihan primary key menentukan cara data di-shard, dan sebagian extension serta fitur tidak didukung.

<br>

## Praktik YSQL

Latihan memakai database contoh `ybu_demo` yang berisi tabel produk, user, pesanan, dan ulasan. Animasi di bawah menjalankan query agregasi dari contoh 4 di `ysqlsh`.

<p align="center">
  <img src="assets/ysql-terminal.svg" alt="Animasi query agregasi YSQL di ysqlsh beserta hasilnya" width="100%">
</p>

<details>
<summary><b>1 · Membuat tabel produk</b> (desain skema)</summary>

**Tujuan:** membuat tabel yang dipakai contoh-contoh lain.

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

**Penjelasan:** `bigserial` membuat id yang terus bertambah. Karena `id` adalah primary key, YSQL secara default melakukan hash sharding berdasarkan `id`.<br>
**Perilaku yang diharapkan:** `CREATE TABLE`; tabel dipecah menjadi tablet di seluruh cluster.<br>
**Konsep terkait:** [sharding dan partisi](#sharding-dan-partisi).

</details>

<details>
<summary><b>2 · Produk dengan rating di atas rata-rata</b> (subquery)</summary>

**Tujuan:** menampilkan produk yang rating-nya lebih tinggi dari rata-rata semua produk.

```sql
SELECT p.title, p.category, p.rating
FROM tbl_products p
WHERE p.rating > (SELECT avg(rating) FROM tbl_products)
ORDER BY p.rating DESC;
```

**Penjelasan:** subquery menghitung rata-rata sekali, lalu query luar hanya mengambil baris di atasnya.<br>
**Perilaku yang diharapkan:** baris terurut dari rating tertinggi; isinya tergantung data yang dimuat.<br>
**Konsep terkait:** YSQL memakai planner PostgreSQL, jadi subquery direncanakan sama seperti di PostgreSQL.

</details>

<details>
<summary><b>3 · Diskon 10% untuk satu kategori</b> (mengubah data)</summary>

**Tujuan:** menurunkan harga semua produk `Gizmo` sebesar 10%.

```sql
UPDATE tbl_products
SET price = price * 0.9
WHERE category = 'Gizmo';
```

**Penjelasan:** satu perintah mengubah banyak baris yang bisa tersebar di tablet berbeda. YugabyteDB menjalankannya sebagai transaksi ACID terdistribusi.<br>
**Perilaku yang diharapkan:** `UPDATE n`, dengan *n* jumlah baris Gizmo. Pada data latihan yang berisi 15 produk, nilainya 4.<br>
**Konsep terkait:** [konsensus Raft](#konsensus-raft): tiap baris yang berubah di-commit lewat leader tablet-nya.

</details>

<details open>
<summary><b>4 · Jumlah dan rata-rata harga per kategori</b> (agregasi)</summary>

**Tujuan:** meringkas katalog per kategori.

```sql
SELECT category,
       count(*)                       AS jumlah,
       round(avg(price)::numeric, 2)  AS rata_harga
FROM tbl_products
GROUP BY category
ORDER BY jumlah DESC;
```

**Penjelasan:** `GROUP BY` menggabungkan baris menjadi satu per kategori, lalu `count` dan `avg` dihitung per kelompok.<br>
**Hasil yang diharapkan** pada data latihan 15 produk (sama dengan animasi di atas):

```
 category  | jumlah | rata_harga
-----------+--------+------------
 Doohickey |      6 |      68.19
 Gizmo     |      4 |      53.42
 Widget    |      3 |      36.17
 Gadget    |      2 |      85.52
(4 rows)
```

**Konsep terkait:** agregasi di database SQL terdistribusi.

</details>

<details>
<summary><b>5 · Peringkat harga di dalam tiap kategori</b> (window function)</summary>

**Tujuan:** memberi nomor urut produk dari yang termahal di setiap kategori.

```sql
SELECT category,
       title,
       price,
       rank() OVER (PARTITION BY category ORDER BY price DESC) AS peringkat
FROM tbl_products;
```

**Penjelasan:** `PARTITION BY` mengulang peringkat dari awal untuk tiap kategori; `rank()` memberi peringkat sama untuk harga yang sama.<br>
**Perilaku yang diharapkan:** satu baris per produk, dengan `peringkat = 1` untuk produk termahal di tiap kategori.<br>
**Konsep terkait:** window function PostgreSQL, yang didukung apa adanya di YSQL.

</details>

<br>

## Diagram arsitektur

Diagram buatan sendiri untuk repo ini, semuanya beranimasi. Fakta di dalamnya diambil dari [dokumentasi arsitektur YugabyteDB](https://docs.yugabyte.com/stable/architecture/).

### 1 · Arsitektur distributed SQL

<p align="center"><img src="assets/diagrams/distributed-sql-architecture.svg" alt="Arsitektur distributed SQL: klien, query layer dan DocDB di tiap node, request diteruskan ke leader tablet" width="100%"></p>

Klien boleh terhubung ke node mana pun.

1. Query layer di node itu mem-parse, merencanakan, dan menjalankan SQL.
2. Untuk tiap baris yang dibutuhkan, query layer mencari tablet-nya lalu mengirim baca atau tulis ke leader tablet tersebut, yang bisa saja ada di node lain.
3. Penyimpanan diurus DocDB, tempat setiap tablet direplikasi dengan Raft.

### 2 · Arsitektur cluster YugabyteDB

<p align="center"><img src="assets/diagrams/yugabytedb-cluster-architecture.svg" alt="Arsitektur cluster: tiga YB-Master di control plane, tiga YB-TServer di data plane" width="100%"></p>

**Control plane** adalah grup Raft kecil berisi YB-Master yang memegang metadata. **Data plane** adalah kumpulan YB-TServer yang menyimpan tablet dan menjawab query. Klien hanya bicara dengan TServer. Karena master tidak ada di jalur I/O, gangguan singkat di master hanya menunda DDL dan rebalancing, bukan baca-tulis biasa.

### 3 · Sharding dan replikasi tablet

<p align="center"><img src="assets/diagrams/tablet-sharding-replication.svg" alt="Satu tabel di-hash menjadi tiga tablet, tiap tablet direplikasi ke tiga node" width="100%"></p>

Sharding dan replikasi menyelesaikan masalah yang berbeda.

- **Sharding** membagi data supaya pekerjaan tersebar ke lebih banyak node.
- **Replikasi** menyalin tiap shard supaya kehilangan satu node tidak membuat data hilang atau tidak bisa diakses.

### 4 · Konsensus Raft dan pemilihan leader

<p align="center"><img src="assets/diagrams/raft-consensus-leader-election.svg" alt="Urutan Raft: replikasi log dengan commit mayoritas, lalu pemilihan leader setelah gagal" width="100%"></p>

**Kiri: replikasi log.** Write di-commit begitu leader dan satu follower menyimpannya. Follower yang lambat menyusul belakangan.

**Kanan: pemilihan leader.** Follower kena timeout, meminta suara, menang mayoritas di term baru, lalu mulai mengirim heartbeat sebagai leader.

### 5 · Failover otomatis

<p align="center"><img src="assets/diagrams/automatic-failover.svg" alt="Enam tahap failover: normal, gagal, deteksi, pemilihan, leader baru, pulih" width="100%"></p>

Failover satu tablet, tahap demi tahap. Lama tiap tahap tergantung setelan deteksi kegagalan, penempatan replika, dan jenis gangguannya (crash, jaringan terputus, atau disk lambat). Saat node yang mati kembali, ia bergabung sebagai follower dan menyusul dari log leader.

### 6 · Hubungan YB-Master dan YB-TServer

<p align="center"><img src="assets/diagrams/yb-master-tserver-relationship.svg" alt="Alur pesan antara klien, YB-TServer, dan YB-Master leader" width="100%"></p>

TServer mengirim heartbeat ke master leader untuk melaporkan bahwa ia hidup dan tablet apa saja yang dipegang. Master memakai laporan itu untuk menentukan penempatan replika tablet. TServer bertanya ke master di mana sebuah tablet berada lalu menyimpan jawabannya di cache. Datanya sendiri tidak pernah lewat master.

<br>

## Referensi

**Dokumentasi resmi YugabyteDB**

- [Architecture overview](https://docs.yugabyte.com/stable/architecture/)
- [Key concepts](https://docs.yugabyte.com/stable/architecture/key-concepts/)
- [YB-Master](https://docs.yugabyte.com/stable/architecture/yb-master/)
- [Sharding (DocDB)](https://docs.yugabyte.com/stable/architecture/docdb-sharding/sharding/)
- [Raft replication (DocDB)](https://docs.yugabyte.com/stable/architecture/docdb-replication/replication/)
- [Distributed transactions and failure handling](https://docs.yugabyte.com/stable/architecture/transactions/distributed-txns/)

**Yugabyte University**

- [Yugabyte University](https://university.yugabyte.com/), tempat kedelapan course diambil

**Sistem terdistribusi**

- [The Raft Consensus Algorithm](https://raft.github.io/), termasuk paper asli Ongaro dan Ousterhout

**PostgreSQL / YSQL**

- [YSQL API reference](https://docs.yugabyte.com/stable/api/ysql/)
- [Dokumentasi PostgreSQL](https://www.postgresql.org/docs/), untuk sintaks SQL yang sama dengan YSQL

<br>

## Struktur repo

```
sertifikasi/
├── README.md                       halaman ini
├── certificates/                   8 badge resmi (PNG, Open Badge 2.0)
├── documentation/
│   ├── certification-index.md      daftar lengkap kredensial beserta metadata dan tautannya
│   ├── learning-journey.md         isi tiap tahap belajar dan hubungannya
│   └── technical-notes.md          catatan teknis lengkap beserta sumber
└── assets/
    ├── header.svg                  banner halaman
    ├── *.svg                       animasi penjelasan (scale out, sharding, Raft, failover, ysqlsh)
    └── diagrams/                   enam diagram arsitektur beranimasi
```

<br>

## Rencana belajar berikutnya

Ini target, bukan pencapaian.

- **Sistem terdistribusi:** membaca paper Raft sampai habis dan mempelajari konsensus saat jaringan terpartisi.
- **Rekayasa database:** menyelesaikan *YSQL Development* (YSQL101), lalu mempelajari transaksi terdistribusi dan isolation level.
- **Infrastruktur cloud:** membuat cluster multi-zone dan mengamati sendiri rebalancing tablet.
- **Performa:** mempelajari pengaruh desain primary key, colocation, dan index terhadap latensi di database yang di-shard.
- **Arsitektur tahan gagal:** menguji failover dengan sengaja mematikan node dan mengukur jedanya.

<br>

---

<p align="center">
  <b>Danish Vesa Bintang Parikesit</b> · 235410036 · IF-1<br>
  Sistem Terdistribusi dan Terdesentralisasi · Universitas Teknologi Digital Indonesia · Ganjil 2026<br>
  <a href="https://github.com/Dans-Vsa/sertifikasi">github.com/Dans-Vsa/sertifikasi</a>
</p>

<p align="center"><sub>Sertifikatnya dikumpulkan, konsepnya dipelajari, dan semuanya ditulis ulang supaya benar-benar dipahami.</sub></p>
