# LAPORAN KOMPETENSI LINUX-01
## Mengoperasikan Sistem Linux Dasar

**Jenis Kegiatan:** Praktik Mandiri  
**Tanggal Kegiatan:** 10 November 2026  
**Lingkungan Praktik:** CentOS Stream 10  
**Perangkat:** Lenovo ThinkPad L480  
**Kompetensi:** LINUX-01 — Mengoperasikan Sistem Linux Dasar

---

## RINGKASAN KEGIATAN

Kegiatan ini merupakan praktik mandiri untuk mempelajari pengoperasian sistem Linux dasar menggunakan CentOS Stream 10.

Praktik berfokus pada pengenalan lingkungan sistem, penggunaan terminal, pemeriksaan informasi sistem, pengelolaan file dan direktori, serta pengenalan hak akses file.

Kegiatan ini bertujuan membangun pemahaman dasar mengenai administrasi sistem Linux dan penggunaan perintah terminal untuk melakukan pemeriksaan serta pengelolaan sistem.

**Catatan sumber kegiatan:** Kegiatan ini merupakan praktik mandiri, bukan pekerjaan implementasi pada lingkungan industri.

---

# BAB I — PENDAHULUAN

## 1.1 Latar Belakang

Linux merupakan sistem operasi yang banyak digunakan dalam lingkungan server, jaringan, komputasi, dan infrastruktur teknologi informasi.

Penguasaan operasi dasar Linux menjadi salah satu kemampuan penting bagi tenaga teknis di bidang Teknologi Jaringan Komputer dan Telekomunikasi (TJKT).

Melalui praktik ini, peserta mempelajari penggunaan terminal Linux, pengenalan sistem, struktur direktori, serta pengelolaan file dan direktori.

## 1.2 Tujuan Kegiatan

1. Mengenal lingkungan sistem operasi CentOS Stream 10.
2. Memahami penggunaan terminal Linux.
3. Mengetahui informasi sistem dan kernel.
4. Memahami struktur direktori Linux.
5. Melakukan pengelolaan file dan direktori.
6. Mengenal konsep dasar hak akses file Linux.

## 1.3 Ruang Lingkup

Ruang lingkup kegiatan meliputi:

- Pengenalan sistem operasi Linux.
- Penggunaan perintah terminal.
- Pemeriksaan informasi sistem.
- Navigasi direktori.
- Pengelolaan file dan direktori.
- Pemeriksaan hak akses file.

## 1.4 Kompetensi yang Dicapai

Kompetensi yang menjadi fokus kegiatan adalah kemampuan mengoperasikan sistem Linux dasar melalui terminal serta memahami struktur dan pengelolaan file pada sistem Linux.

---

# BAB II — LANDASAN TEORI

## 2.1 Sistem Operasi Linux

Linux merupakan sistem operasi berbasis kernel Linux yang digunakan pada berbagai perangkat, mulai dari komputer pribadi hingga server.

Distribusi Linux menyediakan kernel, utilitas sistem, pengelola paket, dan perangkat lunak pendukung untuk menjalankan sistem operasi.

## 2.2 CentOS Stream 10

CentOS Stream 10 merupakan distribusi Linux yang berada dalam aliran pengembangan Red Hat Enterprise Linux.

Distribusi ini dapat digunakan untuk mempelajari administrasi sistem, pengelolaan layanan, jaringan, dan penggunaan perangkat lunak berbasis Linux.

## 2.3 Terminal Linux

Terminal merupakan antarmuka berbasis teks yang digunakan untuk berinteraksi dengan sistem operasi melalui perintah.

Beberapa perintah dasar Linux:

| Perintah | Fungsi |
|---|---|
| `pwd` | Menampilkan direktori kerja saat ini |
| `ls` | Menampilkan isi direktori |
| `cd` | Berpindah direktori |
| `mkdir` | Membuat direktori |
| `touch` | Membuat file kosong |
| `cp` | Menyalin file |
| `mv` | Memindahkan atau mengganti nama file |
| `rm` | Menghapus file |
| `cat` | Menampilkan isi file |
| `stat` | Menampilkan informasi file |

## 2.4 Struktur Direktori Linux

Linux menggunakan struktur direktori berbentuk hierarki dengan direktori root (`/`) sebagai direktori tertinggi.

Contoh direktori penting:

| Direktori | Fungsi |
|---|---|
| `/` | Direktori utama |
| `/home` | Direktori pengguna |
| `/etc` | Konfigurasi sistem |
| `/var` | Data yang berubah selama operasi sistem |
| `/usr` | Program dan data pendukung |
| `/tmp` | File sementara |
| `/root` | Direktori home pengguna root |

## 2.5 Hak Akses File

Linux memiliki sistem permission untuk mengatur hak akses terhadap file dan direktori.

Terdapat tiga kelompok utama:

- **Owner:** Pemilik file.
- **Group:** Kelompok pemilik file.
- **Others:** Pengguna lain.

Jenis permission:

- `r` — Read, hak membaca.
- `w` — Write, hak mengubah.
- `x` — Execute, hak menjalankan atau menelusuri direktori.

---

# BAB III — PELAKSANAAN KEGIATAN

## 3.1 Identitas Lingkungan Praktik

| Komponen | Keterangan |
|---|---|
| Sistem operasi | CentOS Stream 10 |
| Perangkat | Lenovo ThinkPad L480 |
| RAM | 8 GB |
| Penyimpanan | SSD 256 GB |
| Sumber kegiatan | Praktik mandiri |
| Tanggal | 10 November 2026 |

## 3.2 Alat dan Bahan

1. Laptop Lenovo ThinkPad L480.
2. Sistem operasi CentOS Stream 10.
3. Terminal Linux.
4. Perintah bawaan Linux.

## 3.3 Kegiatan Industri

Tidak terdapat kegiatan implementasi industri yang diklaim dalam laporan ini.

Seluruh aktivitas yang dibahas pada laporan ini berasal dari praktik mandiri.

## 3.4 Praktik Mandiri

### A. Pemeriksaan Informasi Sistem

Praktik dilakukan untuk mengenali identitas sistem operasi dan lingkungan Linux.

Perintah yang digunakan:

```bash
hostnamectl
uname -r
cat /etc/os-release
