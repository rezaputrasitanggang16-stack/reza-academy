<div align="center">

# 🌐 RezaAcademy — Belajar MikroTik dari Nol Sampai Mahir

**Platform Pembelajaran Interaktif RouterOS Berbasis Simulasi Winbox GUI, Terminal CLI, Visualisasi Topologi Live SVG, Latihan Soal, dan Sertifikat Digital.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-RezaAcademy-06b6d4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rezaputrasitanggang16-stack.github.io/reza-academy/)
[![MikroTik](https://img.shields.io/badge/MikroTik-RouterOS-293239?style=for-the-badge&logo=mikrotik&logoColor=white)](#)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)

[🚀 Buka Live Website](https://rezaputrasitanggang16-stack.github.io/reza-academy/) • [💼 Portofolio Utama](https://rezaputrasitanggang16-stack.github.io/) • [📚 Daftar Kurikulum](#-kurikulum-10-bab-lengkap)

</div>

---

## 📖 Tentang Proyek

**RezaAcademy** adalah aplikasi web edukasi interaktif yang dirancang khusus untuk membantu pemula memahami administrasi jaringan **MikroTik RouterOS dari nol** tanpa harus langsung memiliki perangkat fisik. 

Materi disusun dengan pendekatan visual dan praktis—menggabungkan analogi dunia nyata, panduan berdampingan antara **Winbox (GUI)** dan **Terminal (CLI)**, bedah perintah kata-per-kata, serta simulasi lab yang langsung memvalidasi konfigurasi pengguna secara *real-time*.

---

## ✨ Fitur Utama

* **🧭 Kurikulum 10 Bab Terstruktur:** Materi disusun bertahap mulai dari pengenalan perangkat dan akses MAC Address hingga konfigurasi Firewall, Wireless AP, dan Hotspot.
* **🖥️ Simulator Lab Dual-Mode (Winbox & CLI):** Peserta dapat berlatih mengisi form ala **Winbox GUI** maupun mengetik perintah di **Terminal RouterOS CLI**, lengkap dengan **Misi Troubleshooting** nyata.
* **🤖 Koreksi Otomatis & Pembahasan Cerdas:** Jika konfigurasi atau jawaban kuis salah, sistem langsung menjelaskan letak kesalahannya dan menyediakan tombol untuk menerapkan jawaban yang benar.
* **📡 Visualisasi Topologi Jaringan Live (SVG):** Diagram jalur `ISP → MikroTik → Client` berubah otomatis secara *real-time* mengikuti konfigurasi yang berhasil dijalankan di lab (perubahan Identity, IP Address, aliran paket NAT, hingga status proteksi Firewall).
* **📝 40 Soal Latihan + Ujian Akhir & Sertifikat Digital:** Dilengkapi mode ujian akhir acak dengan kartu sertifikat kelulusan yang dapat diisi nama peserta dan disimpan/dicetak dalam format PDF.
* **🎨 3 Mode Tampilan & Mode Fokus:** Mendukung tema **Cyber Neon**, **Aurora Glass**, dan **Clean Daylight**, serta tombol **Mode Fokus** untuk pengalaman membaca tanpa distraksi.
* **🧰 Alat Bantu Belajar Terintegrasi:** Tersedia **Kamus Istilah Jaringan** dan **Kalkulator Subnet Mini (`/24` – `/30`)** langsung di dalam aplikasi, serta penyimpanan progres otomatis via `localStorage`.

---

## 📚 Kurikulum 10 Bab Lengkap

| Bab | Topik Pembelajaran | Fokus Kompetensi |
| :---: | :--- | :--- |
| **01** | **Pengenalan MikroTik & Akses Dasar** | Login via MAC/IP Address, mengubah `System Identity`, dan manajemen user admin. |
| **02** | **IP Addressing & Subnetting Dasar** | Menambahkan alamat IP pada interface LAN/WAN dan memahami prefix `/24` vs `/30`. |
| **03** | **Default Route & Konfigurasi DNS** | Menghubungkan router ke gateway ISP (`0.0.0.0/0`) dan resolusi nama domain. |
| **04** | **NAT Masquerade (Berbagi Internet)** | Translasi IP lokal ke IP publik agar perangkat klien dapat mengakses internet. |
| **05** | **DHCP Client & DHCP Server** | Otomatisasi penerimaan IP dari ISP dan distribusi IP dinamis ke jaringan lokal. |
| **06** | **Manajemen Bandwidth (Simple Queue)** | Membatasi kecepatan *upload/download* (`Max Limit`) per klien atau subnet secara adil. |
| **07** | **Keamanan Dasar (Firewall Filter)** | Mengamankan router dari akses luar menggunakan rule `input` dan `forward`. |
| **08** | **Bridge & Manajemen Port Switch** | Menggabungkan beberapa interface ethernet ke dalam satu segmen jaringan lokal. |
| **09** | **Wireless AP Bridge & Keamanan WiFi** | Mengatur MikroTik sebagai Access Point lengkap dengan *Security Profile* WPA2. |
| **10** | **Hotspot & Manajemen User Login** | Membuat portal autentikasi halaman login WiFi beserta profil pengguna. |

---

## 🛠️ Teknologi yang Digunakan

* **Struktur & Semantik:** HTML5
* **Desain & Animasi:** CSS3 (*Custom Properties*, *Cyber-Glassmorphism*, *Bento Grid Layout*, dan *Inline SVG Animation*)
* **Logika Interaktif:** Vanilla JavaScript (ES6+) tanpa dependensi *framework* eksternal sehingga sangat ringan dan cepat dimuat
* **Penyimpanan Data:** Web Storage API (`localStorage`) untuk menyimpan XP, progres bab, dan preferensi tema pengguna

---

## 🚀 Cara Menjalankan Secara Lokal

1. **Clone repositori ini** atau unduh file proyek:
   ```bash
   git clone [https://github.com/rezaputrasitanggang16-stack/reza-academy.git](https://github.com/rezaputrasitanggang16-stack/reza-academy.git)
   ```
2. **Masuk ke folder proyek:**
   ```bash
   cd reza-academy
   ```
3. **Jalankan aplikasi:**
   Buka file `index.html` langsung menggunakan browser modern (Google Chrome, Microsoft Edge, atau Firefox), atau jalankan menggunakan ekstensi **Live Server** di VS Code.

---

## 📂 Struktur Direktori

```text
reza-academy/
├── index.html      # Aplikasi utama RezaAcademy (HTML, CSS, JS, Kurikulum & Simulator)
└── README.md       # Dokumentasi proyek
```

---

## 👨‍💻 Tentang Pembuat

Dikembangkan oleh **Reza Putra Sitanggang, S.Kom** *(Reza TekajeCyber)* — Lulusan Teknik Informatika dengan sertifikasi kompetensi jaringan **MTCNA (MikroTik Certified Network Associate)** dan **MTCRE (MikroTik Certified Routing Engineer)**.

* 🌐 **Website Portofolio:** [rezaputrasitanggang16-stack.github.io](https://rezaputrasitanggang16-stack.github.io/)
* 🐙 **GitHub:** [@rezaputrasitanggang16-stack](https://github.com/rezaputrasitanggang16-stack)

---

<div align="center">
  <sub>Dibuat untuk mempermudah siapa saja belajar jaringan komputer dari nol • © 2026 RezaAcademy</sub>
</div>