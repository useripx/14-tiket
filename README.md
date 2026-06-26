<div align="center">

# 🎫 SIAT — Sistem Antrian Tiket

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-blue?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Repo Size](https://img.shields.io/github/repo-size/useripx/14-Tiket?style=for-the-badge&color=blue)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-Trial-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Selesai-brightgreen?style=for-the-badge)
![Semester](https://img.shields.io/badge/Semester-1-blueviolet?style=for-the-badge)

**Aplikasi GUI (Tkinter) untuk manajemen antrian pada 5 loket berbeda, lengkap dengan sistem lisensi dan pembatasan uji coba (Trial).**

*Dibuat oleh Yogi Ario — Proyek Semester 1*

---

</div>

## 📖 Deskripsi

**SIAT (Sistem Antrian Tiket)** adalah aplikasi desktop berbasis antarmuka grafis (GUI) menggunakan Python Tkinter. Aplikasi ini mensimulasikan sistem antrian dengan 5 loket pelayanan. Pengguna dapat membuat tiket (Cetak) untuk masing-masing loket dan memanggil antrian tiket tersebut (Print).

Aplikasi ini mendemonstrasikan implementasi struktur data **Queue (Antrian)** secara nyata, di mana tiket yang pertama kali masuk akan dipanggil lebih dulu (FIFO - *First In, First Out*). Selain itu, terdapat fitur aktivasi lisensi (trial limit 10 kali buka) yang mensimulasikan program komersial ringan.

## ✨ Fitur Utama

- 🏢 **Manajemen 5 Loket** — Memiliki antrian mandiri untuk Loket 1 hingga Loket 5.
- 🖨️ **Cetak & Panggil Tiket** — Fitur "Cetak" untuk memasukkan tiket ke dalam antrean, dan "Print" untuk memanggil tiket dari antrean.
- 🔢 **Sistem Kode Tiket Otomatis** — Loket 1 menggunakan kode A (A1, A2, dst), Loket 2 kode B (B1, B2, dst), dst.
- 🛡️ **Auto Admin Privilege (UAC)** — Berjalan dengan hak akses Administrator otomatis.
- 🔑 **Sistem Lisensi (Trial 10x)** — Aplikasi hanya bisa dibuka sebanyak 10 kali. Setelah batas habis, aplikasi membutuhkan kode aktivasi untuk mereset *run count*.
- 🌐 **Redirect Website** — Tombol keluar (Exit) akan mengarahkan pengguna langsung ke website author.

## 📁 Struktur Proyek

```
14 tiket/
├── siat.py                 # Source code utama (Sistem Antrian)
├── ti.py                   # Source code alternatif/lama
├── t.py                    # Script percobaan
├── cadangan + fungsi.py    # Backup script dengan fungsi-fungsi terpisah
├── siat.spec               # Konfigurasi build PyInstaller untuk siat.py
├── build.spec              # Konfigurasi alternatif build
├── img.ico                 # Icon aplikasi
├── run_count.txt           # File log sistem trial (dibuat otomatis saat dijalankan)
├── build/                  # Folder build PyInstaller
└── dist/                   # Folder hasil kompilasi executable
```

## 🚀 Cara Menjalankan

### Prasyarat

Pastikan Anda memiliki Python 3.x terinstal. Aplikasi ini hanya menggunakan modul standar Python (`tkinter`, `queue`, `os`, `webbrowser`, `ctypes`), sehingga tidak perlu melakukan instalasi PIP eksternal.

### Menjalankan Program (Source Code)

Jalankan perintah ini di terminal:

```bash
python siat.py
```
*(Jendela UAC mungkin akan muncul untuk meminta akses Administrator).*

### Cara Penggunaan Aplikasi

1. Saat aplikasi terbuka, Anda akan melihat tampilan 5 baris Loket (Loket 1 s.d. Loket 5).
2. Tekan tombol **Cetak** pada salah satu loket untuk membuat tiket baru. Tiket tersebut akan masuk ke dalam antrean (Queue).
3. Tiket yang sedang menunggu akan muncul di kolom teks kosong.
4. Tekan tombol **Print** untuk memanggil tiket yang saat ini sedang berada di antrean pertama. Jika antrean kosong, aplikasi akan memunculkan peringatan.
5. Ulangi untuk loket lainnya.

### Tentang Lisensi (Aktivasi)

Aplikasi akan mencatat berapa kali Anda membukanya di dalam file `run_count.txt`.
- Batas maksimal uji coba (Trial) adalah 10 kali.
- Jika sudah mencapai batas, Anda harus melakukan registrasi melalui menu: **Registrasi > Activate**.
- Masukkan kode aktivasi untuk mereset batas penggunaan.

*(Hint/Spoiler Kode Lisensi ada di dalam source code fungsi `activate_license()` pada baris ke-176).*

## 📸 Tampilan Menu Aplikasi

Menu navigasi atas meliputi:
- **File** (Simpan, Exit)
- **Edit** (Undo, Cut, Copy - dummy text info)
- **View** (Minimize, Maximize, Close)
- **Registrasi** (Activate, About)

## 🛠️ Teknologi

| Komponen | Detail |
|----------|--------|
| Bahasa | Python 3.x |
| GUI Framework | Tkinter (Standard GUI Python) |
| Struktur Data | `queue.Queue` (Standard library Python) |
| UAC & OS | `ctypes` (Admin Privilege), `os` (File Handling) |
| Web Integration| `webbrowser` (URL Redirect) |
| Platform | Windows |

## 👤 Author & Kontak

**Yogi Ario Pratama**

Jika Anda memiliki pertanyaan seputar kode ini atau ingin berdiskusi, silakan hubungi saya melalui WhatsApp:
📱 **[Chat via WhatsApp (wa.me/6281358113087)](https://wa.me/6281358113087)**

---

### 💖 Donasi
Dukungan Anda sangat berarti agar saya dapat terus semangat belajar dan mengembangkan proyek-proyek open-source lainnya. Jika berkenan memberikan donasi/apresiasi, Anda dapat menyalurkannya melalui:

💳 **Bank Seabank**
- No Rekening: **901497113744**
- Atas Nama: **Yogi Ario Pratama**

<div align="center">
  <br>
  <em>Terima kasih atas kunjungannya. Proyek Mata Kuliah — Semester 1 — Teknik Informatika UNP</em>
</div>
