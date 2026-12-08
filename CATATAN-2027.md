# Tahap 2027
- BUG PC: halaman Bayar Kas kolom kiri kosong. Penyebab: aturan beranda `.hero:has(.hero-grid)` ikut mengubah .hero jadi grid 2 kolom. Diperbaiki di kas-2027.css.
- Desain: judul/badge baru, kartu lebih lapang, kartu BCA lebih rapi, kosong-state admin HP lebih ringkas.
- Tambah/Ubah Transaksi (app.js, fungsi txFormModal): toggle Kas Masuk/Keluar, input Rp besar + tombol +5rb/+10rb/+20rb/+50rb, chip Shift. Dropdown hanya anggota AKTIF (saat ubah transaksi lama, anggota nonaktif miliknya tetap muncul agar data tidak berubah).
- File baru: kas-2027.css (dimuat terakhir). sw.js VERSION = k2027v1.
- Kembali ke lama: hapus link kas-2027.css dan pakai app.js lama.

# Update: banner utang saldo
- Banner "Pemberitahuan Utang Saldo" dihapus dari Beranda (Tabel Excel Real Time & Peringkat Setoran Anggota). Tetap tampil di Riwayat > tab Utang Saldo. Chip per anggota (Utang saldo / Dipinjam) di peringkat tidak diubah.
