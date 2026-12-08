# Perubahan v4 — Perbaikan tabel + fitur Bayar Kas

## 1. Perbaikan "Tabel Excel Real Time"
- Penyebab: `premium-2026.css` menimpa aturan kartu HP (font-size nomor, garis tiap sel, border kotak pembungkus).
- `premium-2026.css` (blok FIX v4 di akhir file): kartu HP didefinisikan ulang; tabel PC dirapikan.
- `app.js`: `fitExcelWraps()` menghitung tinggi area tabel dari tinggi baris sebenarnya, jadi 5/10/15 data selalu pas, tanpa baris terpotong.

## 2. Fitur Bayar Kas (Transfer BCA + QRIS)
- Halaman baru `#/bayar`. Akses dari kartu "Bayar Setoran Kas" di Home, menu desktop, menu HP, dan dock bawah HP.
- Alur: pilih nama, pilih nominal, pilih Transfer BCA atau QRIS, salin rekening/nominal/catatan, simpan gambar QRIS, lalu kirim konfirmasi ke admin (WhatsApp / bagikan).
- Data rekening dan QRIS ada di konstanta `PAY` di `app.js`. Ganti di sana bila berubah.
- File baru: `bayar-2026.css`, `assets/qris.webp`, `assets/qris.png`.
- `sw.js`: VERSION `p2026bayar01`.
