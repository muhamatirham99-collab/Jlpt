# 語 Kotoba N5 — Vocab, Grammar & SRS

> Aplikasi web belajar kosakata Jepang N5 dengan sistem Spaced Repetition (SRS).

![HTML5](https://img.shields.io/badge/HTML5-single%20file-orange)
![No Dependencies](https://img.shields.io/badge/dependencies-none-green)
![75 Words](https://img.shields.io/b vocab/75%20kata-blue)

## ✨ Fitur

- **75 kosakata N5** terbagi dalam 6 bab tematik
- **Spaced Repetition System (SRS)** — 6 box interval (10m → 30h)
- **Kuis interaktif** — 3 mode: arti, kana, kanji (anti-bocoran)
- **Blitz 60 detik** — mode cepat dengan bonus streak
- **Catatan grammar** untuk setiap kosakata
- **Responsif mobile** — optimal di semua ukuran layar
- **Keyboard shortcuts** — 1-4 untuk pilih, Enter untuk lanjut
- **Progress tersimpan** di localStorage (aman untuk WebView/sandbox)

## 📖 Bab

| Bab | Topik | Jumlah Kata |
|-----|-------|-------------|
| 01 | Waktu, Hari, Tanggal & Musim | 30 |
| 02 | Angka & Satuan | 6 |
| 03 | Keluarga & Kehidupan Social | 9 |
| 04 | Makanan & Dapur | 9 |
| 05 | Tubuh & Kesehatan | 16 |
| 06 | Hewan & Verba Harian | 5 |

## 🚀 Cara Menggunakan

Cukup buka file `index.html` di browser. Tidak perlu server atau instalasi apapun.

```bash
# Atau serve secara lokal
npx serve .
```

## ⌨️ Shortcut Keyboard

| Tombol | Fungsi |
|--------|--------|
| `1` - `4` | Pilih opsi jawaban |
| `Enter` | Mulai sesi / Lanjut soal |

## 🎨 Desain

Gaya editorial Jepang minimalis — kertas hangat, tinta gelap, segel merah vermilion.

- Font UI: Plus Jakarta Sans
- Font Jepang: Noto Serif JP
- Font Monospace: IBM Plex Mono
- Google Fonts (satu-satunya dependensi eksternal)

## 📱 Kompatibilitas

- ✅ Chrome / Edge / Firefox / Safari
- ✅ Mobile browser
- ✅ WebView / iframe sandbox (safe localStorage)
- ✅ Offline (setelah font di-cache)

## 📂 Struktur

```
├── index.html    ← Satu-satunya file aplikasi (inline CSS & JS)
└── README.md     ← Dokumentasi ini
```

## 📜 Lisensi

MIT — Bebas digunakan untuk belajar.

---

Made with 語 for Japanese N5 learners.
