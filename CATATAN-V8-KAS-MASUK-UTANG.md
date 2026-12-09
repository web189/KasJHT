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
