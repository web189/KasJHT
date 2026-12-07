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

---
# Tahap 2 (v2)
- Tema terang: latar gading hangat, kartu putih berbayang dua lapis + garis emas tipis, kontras nominal lebih tinggi, grafik lebih tegas (grid, area, candle). Tema gelap: lapisan permukaan lebih terpisah.
- Grafik: crosshair + tooltip OHLC saat hover/sentuh (ringan, requestAnimationFrame), ruang kosong bawah dirapatkan, candle lebih tebal.
- Kartu Saldo/Masuk/Keluar: UKURAN & POSISI TIDAK BERUBAH (tetap sama lebar, urutan sama). Ditambah sparkline kecil dari transaksi asli, hanya tampil saat nominal dibuka dan lebar layar > 640px.
- Peringkat: lencana JUARA 1, rincian 3 kolom rata, progress bar lebih tebal.
- Header: tombol Pasang Aplikasi jadi sekunder; header mengecil saat scroll.
- sw.js VERSION = p2026prem02.

# Tahap 3 (v3) — perbaikan bug Peringkat Setoran Anggota
- Lencana "JUARA 1" sebelumnya terpotong di tepi atas kartu dan menimpa nominal. Kini ikut baris nama; disembunyikan di kolom samping PC dan di HP agar nama tidak terpotong.
- Rincian Setor/Keluar/Sisa kartu juara 1 tidak lagi merenggang selebar kartu.
- sw.js VERSION = p2026prem03.
