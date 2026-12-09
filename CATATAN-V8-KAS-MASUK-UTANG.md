# v8 — Kas masuk anggota berutang saldo otomatis melunasi utang

## Masalah
Pelunasan utang saldo hanya terjadi lewat "Approve setoran". Kas masuk yang diinput admin
lewat form transaksi (contoh: Rian Rp6.000, 09 Des 2026) langsung masuk saldo pribadi Rian,
padahal Rian masih berutang Rp28.833 ke Budiyansyah.

## Perbaikan (app.js)
- Form transaksi admin (jenis "Kas masuk") kini memakai logika yang sama dengan Approve setoran:
  uang masuk lebih dulu melunasi utang saldo (ke pemberi pinjaman), sisanya baru ke saldo pribadi.
- Keterangan otomatis, contoh: "Rp6.000 melunasi utang saldo ke Budiyansyah (saldo pribadi Rian tidak bertambah)",
  lengkap dengan baris "Bayar utang saldo ke ..." (peminjam) dan "Terima pelunasan utang saldo dari ..." (pemberi).
- Utang hanya dilunasi jika tanggal kas masuk >= tanggal utang dibuat.
- Hapus transaksi pelunasan: semua baris terkait ikut terhapus dan utang dikembalikan.
- Transaksi pelunasan tidak bisa diubah anggota/jenis/jumlahnya (hapus lalu input ulang).
- sw.js VERSION dinaikkan agar perangkat memuat app.js baru.

## Memperbaiki data lama (Rian Rp6.000 hari ini)
Login admin > Transaksi > Edit baris Rian 09 Des 2026 > Simpan > konfirmasi "Lanjutkan".
Baris itu otomatis diganti menjadi pelunasan ke Budiyansyah.

# v9 — Perbaikan tampilan HP
- Tabel Excel Real Time: pembungkus tabel tidak lagi menjadi area scroll sendiri di HP (<=760px),
  jadi geseran jari langsung menggulung halaman, tidak "terkunci" di dalam tabel.
- Menu Transaksi admin di HP: baris tampil sebagai kartu; tombol Ubah dan Hapus (berlabel, tinggi 44px)
  ada di bawah tiap kartu, tidak lagi tersembunyi di kolom kanan.
- Ruang bawah ditambah agar kartu terakhir tidak tertutup bilah navigasi.

# v10 — Tabel Excel Real Time di HP: tampilan awal ringkas
- HP (<=760px): pilihan "3 Transaksi" (tampilan awal), "9 Transaksi", dan "Buka Semua". Yang tampil adalah transaksi terbaru.
- PC tetap 5 / 10 / 15 / Semua Data.
- Berlaku untuk halaman publik dan menu Transaksi admin.
