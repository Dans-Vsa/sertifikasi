# Catatan teknis

Catatan lengkap di balik bagian *Materi* di README. Tiap bagian diakhiri dengan sumbernya. Rujukan utamanya adalah dokumentasi resmi YugabyteDB, dicek pada 7 Desember 2026. Kembali ke [README](../README.md).

## 1. Dua lapisan di tiap node

Setiap node YugabyteDB menjalankan proses **YB-TServer** yang berisi dua lapisan.

| Lapisan | Tugasnya |
|---|---|
| **Query layer (YQL)** | Menerima koneksi klien. YSQL memakai ulang parser, planner, dan executor PostgreSQL; YCQL mengimplementasikan Cassandra Query Language. Lapisan ini tidak menyimpan state, jadi node mana pun bisa melayani query apa pun. |
| **DocDB** | Penyimpanan dokumen terdistribusi di bawahnya. Menyimpan tablet, mereplikasinya dengan Raft, dan menyimpan data di engine berbasis RocksDB di tiap node. |

Kalau node A menerima query untuk baris yang leader tablet-nya ada di node B, query layer di node A meneruskannya ke B. Klien tidak perlu tahu di mana datanya berada.

Sumber: [Architecture overview](https://docs.yugabyte.com/stable/architecture/), [Key concepts](https://docs.yugabyte.com/stable/architecture/key-concepts/).

## 2. YB-Master vs YB-TServer

| | YB-Master | YB-TServer |
|---|---|---|
| Jumlah | Biasanya 3 per cluster (satu per fault domain), membentuk grup Raft dengan satu leader | Satu per node |
| Menyimpan | System catalog: tabel, skema, user, hak akses, peta tablet → TServer | Data pengguna dalam replika tablet |
| Menangani | DDL, pembuatan tablet, penempatan dan load balancing, replikasi ulang setelah gagal | Query klien, baca-tulis, replikasi Raft untuk tablet-nya |
| Ada di jalur I/O? | Tidak | Ya |

TServer mengirim heartbeat ke master leader untuk melaporkan bahwa ia hidup dan tablet apa saja yang dipegangnya. Dari laporan itu master leader menentukan penempatan replika tablet baru, memindahkan replika saat ada node baru, dan membuat ulang replika kalau sebuah node mati terlalu lama.

Sumber: [YB-Master](https://docs.yugabyte.com/stable/architecture/yb-master/), [Key concepts](https://docs.yugabyte.com/stable/architecture/key-concepts/).

## 3. Sharding

| | Hash sharding (default di YSQL) | Range sharding |
|---|---|---|
| Cara baris ditempatkan | Shard key di-hash ke `0x0000`–`0xFFFF`; tiap tablet memegang satu potong rentang | Baris diurutkan menurut key; tiap tablet memegang satu rentang key |
| Kelebihan | Data tersebar rata, tidak ada hot spot dari key yang berurutan | Range scan dan `ORDER BY` pada key jadi efisien |
| Kekurangan | Range scan harus menyentuh semua tablet | Insert berurutan bisa menumpuk di satu tablet |

Ruang hash-nya 2 byte, jadi tabel dengan hash sharding bisa punya sampai sekitar 64 ribu tablet. Tablet **terpecah otomatis** begitu melewati batas ukuran tertentu, dan tablet hasil pecahan bisa dipindah ke node lain.

Sumber: [Sharding](https://docs.yugabyte.com/stable/architecture/docdb-sharding/sharding/), [Tablet splitting](https://docs.yugabyte.com/stable/architecture/docdb-sharding/tablet-splitting/).

## 4. Replikasi dengan Raft

- RF replika tiap tablet membentuk satu grup Raft: satu leader dan RF − 1 follower.
- **Write:**
  1. Leader menambahkan write ke log Raft-nya dan mengirimnya ke follower.
  2. Entri di-commit begitu mayoritas sudah menyimpannya.
  3. Write lalu diterapkan ke DocDB dan klien diberi tahu bahwa write berhasil.
- **Read:** read yang konsisten kuat dilayani leader. Leader memakai **leader lease** untuk memastikan tidak ada leader yang lebih baru, jadi ia bisa menjawab tanpa harus bertanya ke follower dulu.
- **Toleransi kegagalan:** RF = 2f + 1 bertahan dari *f* replika yang gagal. RF 3 tahan satu, RF 5 tahan dua.

Sumber: [Raft replication](https://docs.yugabyte.com/stable/architecture/docdb-replication/replication/), [Single-row transactions: leader leases](https://docs.yugabyte.com/stable/architecture/transactions/single-row-transactions/), [Paper Raft](https://raft.github.io/raft.pdf).

## 5. Pemilihan leader dan failover

1. Leader mengirim heartbeat berkala. Follower yang tidak menerimanya selama *election timeout* menjadi **kandidat**, menaikkan term, lalu mengirim `RequestVote`.
2. Tiap replika memberi paling banyak satu suara per term, dan hanya kalau log kandidat minimal sama baru dengan log-nya sendiri. Karena itu entri yang sudah commit, yang dipegang mayoritas, tidak mungkin hilang.
3. Kandidat yang mendapat mayoritas menjadi leader. Sebelum melayani request, ia menunggu lease leader lama habis.
4. Request ke tablet yang terdampak tertahan sebentar lalu lanjut. Menurut dokumentasi, leader baru terpilih dalam sekitar dua detik, dan transaksi yang sedang berjalan dilanjutkan sesudahnya dengan latensi sedikit lebih tinggi.
5. Kalau node yang gagal tetap mati, master mereplikasi ulang tablet-nya ke node lain supaya jumlah replika kembali sesuai RF. Kalau node itu kembali, ia menyusul sebagai follower.

**Yang tidak tercakup:** kehilangan *mayoritas* replika sebuah tablet, misalnya dua dari tiga node pada RF 3. Dalam kasus itu tablet tidak bisa diakses sampai replikanya pulih. Durasi tiap tahap juga tergantung konfigurasi dan jenis gangguannya.

Sumber: [Distributed transactions: impact of failures](https://docs.yugabyte.com/stable/architecture/transactions/distributed-txns/), [Paper Raft](https://raft.github.io/raft.pdf).

## 6. Kompatibilitas YSQL dan PostgreSQL

- YSQL memakai wire protocol PostgreSQL (port default 5433), jadi driver dan tool PostgreSQL standar bisa langsung dipakai. `ysqlsh` adalah versi `psql`.
- Karena memakai ulang query layer PostgreSQL, sintaks SQL, tipe data, join, subquery, agregat, dan window function bekerja seperti di PostgreSQL. Semua contoh di README adalah SQL PostgreSQL biasa.
- Perbedaan praktisnya datang dari sifat terdistribusi:
  - Primary key menentukan cara data di-shard.
  - Tabel yang sangat kecil bisa di-**colocate** dalam satu tablet supaya tidak ada overhead antar node.
  - Sebagian fitur dan extension PostgreSQL belum didukung. Daftar terbarunya ada di dokumentasi YSQL.

Sumber: [YSQL API](https://docs.yugabyte.com/stable/api/ysql/).

## 7. Koreksi selama menyusun dokumentasi ini

Versi awal repo ini menyatakan beberapa hal terlalu kuat. Semuanya sudah diperbaiki di sini dan di README.

| Pernyataan awal | Kenapa kurang tepat | Pernyataan yang benar |
|---|---|---|
| "YB-Master berjalan di setiap node" | Master membentuk grup Raft kecil, biasanya 3 per cluster; yang ada di setiap node hanya TServer | YB-Master: biasanya 3 per cluster |
| Failover terjadi "tanpa downtime" | Request ke tablet yang terdampak tertahan selama pemilihan, yang menurut dokumentasi butuh ±2 detik | Ada jeda singkat untuk tablet yang terdampak, lalu request lanjut |
| "Load balancer memindahkan tablet ke node baru" | Tidak ada load balancer terpisah; yang memindahkan adalah YB-Master leader | YB-Master memindahkan replika tablet |
| "Semua node menerima write" | Node mana pun menerima request write, tapi tiap baris ditulis lewat leader tablet-nya | Node mana pun menerima request; write-nya lewat leader tablet |
