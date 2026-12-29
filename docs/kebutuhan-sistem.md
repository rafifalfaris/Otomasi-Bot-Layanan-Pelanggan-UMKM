# Kebutuhan Sistem (SRS) — Vina Kacamata Chatbot

## 1. Informasi Proyek & Ruang Lingkup
- Nama Proyek: Otomasi Bot Layanan Pelanggan UMKM (Vina Kacamata)
- Kanal Implementasi Teknis: Telegram Bot API (prototipe PKL) dengan referensi nomor WA toko (0813 8263 0921)
- Jam Operasional: 07.00–20.00 WIB (di luar jam tersebut, bot menginformasikan jadwal balasan)
- Peran Pengguna: Pelanggan, Admin/Kasir, Pemilik Toko

## 2. Arsitektur Data & Otomatisasi
- Penyimpanan Data: Google Sheets sebagai tampilan pemilik, disinkronkan ke basis data utama
- Jadwal & Pemicu: Polling/webhook status Sheets (O1–O3), cron job harian untuk cek garansi H+25 (O4–O5) dan rekap harian pukul 20.15 WIB (O6–O7)

## 3. Kebutuhan Fungsional
- Modul M (Menu & Sesi): Mode manual (M2), cek sesi aktif (M2b), navigasi 0=Menu & 9=Admin, reset sesi 30 menit, salah input 3x eskalasi ke admin.
- Modul M7/M8 (Katalog & Harga): Referensi Photochromic/Bluechromic; paket frame & estimasi waktu ditandai TBD.
- Modul P (Pemesanan): Alur resep (P1–P3) / periksa mata (P4–P5), urutan P6 -> P7 -> P8 -> P9, wajib lunas di awal (P10/P10b), simpan No. Nota (P11–P13).
- Modul S (Status & Garansi): Cek nota vs kontak (S1–S3), klaim garansi <= 30 hari (S6–S7), servis di luar garansi jasa gratis & komponen berbayar TBD (S8–S9).
- Modul O (Otomatisasi): Notifikasi siap diambil, serah terima, pengingat H+25 (sekali), rekap harian 20.15 WIB.

## 4. Keamanan & Git Workflow
- Kredensial disimpan di .env (wajib ada di .gitignore; tidak boleh di-commit).
- Perubahan dikerjakan di branch fitur dan digabung ke main via Pull Request.

## 5. Checklist Konfirmasi TBD ke Pemilik
| Kode | Item | Draf Saat Ini | Status |
| :--- | :--- | :--- | :--- |
| M7 | Paket frame & estimasi waktu | Bergantung stok toko (TBD) | Menunggu |
| P10b | Batas waktu pembayaran | Wajib lunas; batas jam TBD | Menunggu |
| S8 | Biaya komponen servis | Jasa gratis, komponen berbayar (TBD) | Menunggu |
