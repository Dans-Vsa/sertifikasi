# Alur belajar

Bagaimana course-course ini saling menyambung, dan apa yang berubah dari cara saya memandang database setelah tiap course. Semua kredensial terbit pada 7 Desember 2026, jadi urutan di sini mengikuti materi, bukan waktu terbit. Kembali ke [README](../README.md).

## Tahap 1 · Kenapa distributed SQL (UCF100)

**Pertanyaan:** kenapa satu server database tidak cukup untuk aplikasi cloud-native?

- Scale up akhirnya mentok di batas hardware, dan satu primary adalah *single point of failure*.
- Sistem NoSQL bisa scale out, tapi dulu harus mengorbankan SQL, join, dan konsistensi kuat.
- Distributed SQL mencoba mendapatkan keduanya: SQL dan transaksi ACID di sistem yang bisa scale out.

**Pelajaran:** tujuannya bukan sekadar "server lebih banyak", tapi *tahan gagal dan bisa tumbuh tanpa mengorbankan kebenaran data*.

## Tahap 2 · Cara YugabyteDB dibangun (UCF101)

**Pertanyaan:** bagaimana SQL bisa jalan di banyak mesin dan tetap konsisten?

- Ada dua lapisan: **query layer** berbasis PostgreSQL dan storage layer **DocDB**.
- Tabel dipecah menjadi **tablet**, dan tiap tablet direplikasi dengan **Raft**.
- **YB-Master** menyimpan metadata; **YB-TServer** menyimpan data dan melayani query.

**Pelajaran:** kerumitannya dipecah per tablet. Setiap tablet ibarat database kecil yang direplikasi sendiri-sendiri.

## Tahap 3 · Menjalankan cluster di cloud (UCF091)

**Pertanyaan:** apa saja yang dibutuhkan untuk menyalakan sebuah cluster?

- Membuat akun YugabyteDB Aeon dan cluster gratis.
- Terhubung lewat Cloud Shell dan menjalankan SQL di sana.

**Pelajaran:** layanan terkelola menghilangkan sebagian besar pekerjaan operasional, tapi arsitektur di bawahnya tetap sama.

## Tahap 4 · Replikasi, ketersediaan, dan skala (DBA100)

**Pertanyaan:** apa yang terjadi saat data bertambah atau node mati?

- Hash sharding, range sharding, dan pemecahan tablet otomatis.
- Replication factor, penempatan leader, dan load balancing.
- Continuous availability: leader baru dipilih setelah ada yang gagal, biasanya dalam ±2 detik.
- Geo-distribution lintas zone dan region.

**Pelajaran:** toleransi kegagalan berasal dari aturan mayoritas. Dengan RF 3, satu node mana pun boleh mati.

## Tahap 5 · SQL di database terdistribusi (YSQLE01–04)

**Pertanyaan:** apakah menulis SQL di YugabyteDB terasa berbeda?

| Latihan | Yang dipraktikkan |
|---|---|
| YSQLE01 Simple queries | `SELECT`, `WHERE`, `ORDER BY`, `LIMIT` |
| YSQLE02 Joins and subqueries | `INNER JOIN`, `LEFT OUTER JOIN`, `UNION`, subquery |
| YSQLE03 Modifying data | `INSERT`, `UPDATE`, `DELETE` |
| YSQLE04 Aggregation queries | `count`, `avg`, `GROUP BY`, window function seperti `rank()` |

**Pelajaran:** cara menulis SQL-nya sama dengan PostgreSQL. Yang berubah adalah biayanya: lokasi baris ikut menentukan kecepatan.

## Tahap 6 · Berikutnya: YSQL Development (sedang berjalan)

YSQL101 membahas pembuatan aplikasi di atas YSQL. Course ini masih berjalan dan belum ada kredensialnya, jadi tidak dihitung di mana pun dalam repo ini.

## Peta konsep

| Konsep | Dikenalkan | Diperdalam | Dipraktikkan |
|---|---|---|---|
| Scale out | UCF100 | DBA100 | |
| Tablet dan sharding | UCF101 | DBA100 | YSQLE01–04 (skema) |
| Replikasi Raft | UCF101 | DBA100 | |
| YB-Master / YB-TServer | UCF101 | DBA100 | UCF091 (cluster terkelola) |
| YSQL | UCF101 | | YSQLE01–04 |
