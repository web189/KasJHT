# Redesign Premium 2026 — catatan perubahan

## File yang DIUBAH
- `index.html` — memuat `premium-2026.css`; ikon `ic-wallet`; warna tema awal (anti-flash) disesuaikan: gelap #0b0f17, terang #f3f4f7.
- `app.js` — (1) tiga kartu Saldo akhir / Kas masuk / Kas keluar kini berada tepat di bawah grafik; (2) header grafik KAS-IDX baru; (3) kurva memakai EMA 6 yang lebih halus + garis highlight tipis; (4) update harga tiap 0,8 dtk kini hanya memperbarui candle terakhir, kurva, garis & label harga (tidak membangun ulang seluruh SVG); gambar penuh hanya saat candle baru/ganti timeframe; (5) warna `theme-color` meta.
- `sw.js` — VERSION `p2026prem01` (memaksa pembaruan) + `premium-2026.css` masuk daftar CORE.
## File BARU
- `premium-2026.css` — seluruh lapisan desain (token terang/gelap, grafik, kartu ringkas, header, tabel, leaderboard, responsif).
## TIDAK diubah
`fb.js`, `app.css`, `modern-2026.css`, `manifest.json`, aset, konfigurasi Firebase, autentikasi, struktur data & perhitungan keuangan.

## Diuji (Chromium, data contoh via stub Firebase — situs asli tidak dihubungi)
- Terang & gelap di 1366px, 1024/1280/1920px, 768px, 390px, 360px: tanpa error console, tanpa horizontal scroll.
- Timeframe 1D–ALL, tombol garis tren, harga bergerak, tombol Tampilkan/Sembunyikan Nominal, ganti tema, dropdown Tautan.
## Belum bisa diuji di sini
Chrome 109 / Windows 7 sungguhan, login admin, dan Firebase asli (tidak ada akses). CSS/JS baru sengaja memakai fitur yang didukung Chrome 109 (tanpa backdrop-filter, blur, color-mix, :has baru).
## Kembali ke tampilan lama
Hapus baris `<link ... premium-2026.css>` di index.html (dan kembalikan app.js lama).
