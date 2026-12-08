# v5 — Bukti transfer, Approve admin, riwayat status, utang saldo

## WAJIB sebelum dipakai: pasang aturan Firestore
Buka Firebase Console > Firestore Database > Rules, tempel isi `firestore.rules`, lalu Publish.
Tanpa ini, kirim setoran akan ditolak server (permission-denied).

## Alur setoran
1. Anggota buka `#/bayar`: pilih nama, shift, nominal, bayar via BCA/QRIS, lalu upload foto bukti.
2. Foto otomatis dikompres dan diubah ke WebP (maks sekitar 300 KB). Foto yang sama tidak bisa dikirim dua kali (hash).
3. Nominal dibaca dari foto (OCR Tesseract.js, dimuat dari CDN jsDelivr saat dibutuhkan):
   - cocok: bisa kirim; tidak sesuai: kirim diblokir; tidak terbaca: bisa kirim, ditandai "cek manual" untuk admin.
4. Tanggal dan jam otomatis (WIB), tidak bisa diubah user.
5. Admin: menu Setoran (ada badge, notifikasi toast, judul tab "(n)", opsional notifikasi browser). Lihat foto bukti lalu Approve/Tolak.
6. Approve: setoran masuk Tabel Excel dan saldo anggota. Jika anggota punya utang saldo, setoran melunasi utang lebih dulu (otomatis, contoh Rian: Rp10.000 menjadi Rp7.000 ke Budi dan Rp3.000 ke saldo Rian).
7. Anggota melihat status di `#/bayar` (bagian bawah) dan `#/riwayat` tab Setoran Kas: Menunggu cek / Disetujui / Ditolak, lengkap dengan alasan dan rincian.

## Patungan: pinjam saldo
- Saldo kurang tidak lagi memblokir pengajuan. Kekurangan otomatis dipinjam dari anggota bersaldo terbanyak (bisa dibagi ke beberapa orang).
- Admin bisa mengganti pemberi pinjaman per baris di menu Pengajuan sebelum ACC, atau tekan "Atur ulang otomatis".
- Saat ACC: pengeluaran dicatat (peminjam sebesar saldonya, pemberi menalangi sisanya), dan utang tercatat di `kas/loans`.
- Notifikasi: banner "Pemberitahuan Utang Saldo" di Peringkat Setoran Anggota dan Tabel Excel Real Time, chip per anggota (Utang saldo / Dipinjam / Lunas), dan tab Utang Saldo di Riwayat.
- Pelunasan tercatat sebagai baris `Transfer saldo` (Peminjam keluar, Pemberi masuk). Baris ini tidak dihitung sebagai kas masuk/keluar di total.

## Struktur data baru
- `kas/payments`: peta `items.{id}`. Tamu hanya menambah 1 item, jadi dua anggota mengirim bersamaan tidak saling menimpa.
- `kas/loans`: daftar utang saldo.
- `proofs/{id}`: foto WebP (base64), hanya admin yang dapat membaca.
Batas dokumen Firestore 1 MB: `kas/payments` hanya menyimpan data ringkas, kira-kira cukup untuk ribuan setoran.
