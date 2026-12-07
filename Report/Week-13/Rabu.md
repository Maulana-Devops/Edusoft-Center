# LAPORAN KEGIATAN HARIAN
## Kompetensi LINUX-02 — Mengelola User dan Hak Akses Linux

**Hari/Tanggal:** Rabu, 11 November 2026  
**Bidang:** Network & System  
**Materi:** Pengelolaan Hak Akses Linux pada CentOS  
**Target Kegiatan:** Menyelesaikan laporan kompetensi LINUX-02.

### 1. Rencana Kegiatan

Kegiatan direncanakan untuk mempelajari dan menyusun laporan mengenai pengelolaan hak akses pada sistem operasi Linux, khususnya CentOS. Materi diarahkan pada pemahaman permission file dan direktori, kepemilikan file, serta pembatasan akses pengguna.

### 2. Kegiatan yang Dikerjakan

Berdasarkan refleksi akhir hari, kegiatan utama adalah mengerjakan laporan mengenai hak akses Linux pada distro CentOS.

Materi yang relevan dengan kompetensi ini mencakup:

- Memahami konsep hak akses file dan direktori.
- Mengenali kategori pemilik file (*owner*), grup (*group*), dan pengguna lain (*others*).
- Memahami hak akses baca (*read*), tulis (*write*), dan eksekusi (*execute*).
- Memahami representasi permission dalam format numerik.
- Mempelajari pemeriksaan dan perubahan permission menggunakan perintah Linux.

### 3. Bukti Praktik yang Tersedia

Dokumentasi praktik mandiri pada CentOS Stream 10 yang telah ditemukan dalam laporan LINUX-01 menunjukkan kegiatan pengelolaan permission file.

Perintah yang tercatat meliputi:

```bash
ls -l sumber/data.txt
stat sumber/data.txt
chmod 640 sumber/data.txt
ls -l sumber/data.txt
stat sumber/data.txt
```

Pengujian permission simbolik juga tercatat:

```bash
chmod o-r sumber/data.txt
chmod o+r sumber/data.txt
chmod o-r sumber/data.txt
ls -l sumber/data.txt
```

Hasil akhir yang didokumentasikan adalah permission `0640`.

**Catatan:** Bukti praktik tersebut tercantum dalam laporan LINUX-01 dan tidak boleh dianggap sebagai bukti bahwa seluruh perintah dijalankan tepat pada 11 November. Tanggal pelaksanaan praktik perlu dibedakan dari tanggal penyusunan laporan.

### 4. Hasil Kegiatan

Berdasarkan refleksi harian, target pengerjaan laporan LINUX-02 dinyatakan tercapai.

Bukti teknis yang tersedia mendukung pemahaman dan praktik dasar pengelolaan permission file. Namun, bukti administrasi user dan group, seperti pembuatan akun, perubahan keanggotaan grup, dan pengelolaan akun, belum teridentifikasi dalam inventarisasi.

### 5. Kesimpulan

Kegiatan pada Rabu, 11 November 2026 berfokus pada pengerjaan laporan kompetensi LINUX-02 mengenai pengelolaan hak akses Linux pada CentOS.

Dokumentasi praktik mandiri yang tersedia dapat digunakan sebagai bukti pendukung untuk aspek pemeriksaan dan perubahan permission file. Untuk menyatakan kompetensi LINUX-02 secara menyeluruh, masih diperlukan bukti kegiatan administrasi user dan group.

### 6. Status Dokumentasi

- Refleksi akhir hari: tersedia.
- Laporan praktik permission CentOS: tersedia sebagai bagian dari dokumen LINUX-01.
- Bukti administrasi user dan group: belum teridentifikasi.
- Laporan khusus LINUX-02: perlu diperiksa atau dilengkapi.
