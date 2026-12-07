# LAPORAN KEGIATAN LINUX-02
## Mengelola User dan Hak Akses Linux

### 1. Ringkasan Kegiatan

Kegiatan yang relevan dengan kompetensi LINUX-02 berfokus pada pemeriksaan identitas kepemilikan file, permission, serta pengendalian akses terhadap file dan direktori pada lingkungan Linux.

Kegiatan dilakukan melalui dua bagian, yaitu audit keamanan permission pada lingkungan OpenCode dan praktik pengaturan permission pada file latihan menggunakan CentOS Stream 10.

### 2. Kegiatan Pertama — Audit Permission dan Keamanan File

**Tanggal log:** 7 Oktober 2026  
**Sumber kegiatan:** Belum dikonfirmasi  
**Lingkungan:** Linux lokal, menggunakan akun `maulana`  
**Objek pemeriksaan:** Direktori data dan konfigurasi OpenCode.

#### Aktivitas yang dilakukan

1. Memeriksa kepemilikan file dan direktori menggunakan `stat`.
2. Memeriksa permission pada file dan direktori.
3. Memeriksa POSIX Access Control List (ACL) menggunakan `getfacl`.
4. Mengidentifikasi hak akses owner, group, dan others.
5. Memeriksa pengaruh permission direktori induk terhadap akses file di dalamnya.
6. Memeriksa keberadaan symbolic link yang dapat memengaruhi jalur akses.
7. Mengidentifikasi file konfigurasi dan data yang memiliki permission terlalu terbuka.
8. Memeriksa apakah terdapat extended ACL pada objek yang diaudit.

#### Hasil pemeriksaan

Audit menemukan beberapa direktori OpenCode memiliki permission `755`, sedangkan sejumlah file data dan log memiliki permission `644`. File autentikasi `auth.json` telah memiliki permission `600`.

Pemeriksaan juga menemukan bahwa direktori induk tertentu memiliki permission `700`. Kondisi tersebut membatasi akses pengguna lain untuk menelusuri direktori di bawahnya, meskipun beberapa file di dalamnya memiliki permission `644`.

Tidak ditemukan symbolic link redirection maupun extended POSIX ACL pada jalur yang diperiksa.

#### Tindakan yang dilakukan

Kegiatan ini merupakan **audit dan analisis**, bukan implementasi perubahan permission. Tidak dilakukan perintah `chmod` atau `chown`, tidak ada perubahan database, dan isi file autentikasi tidak dibaca.

Rekomendasi pengamanan disusun berdasarkan hasil pemeriksaan, tetapi belum boleh dianggap sebagai konfigurasi yang sudah diterapkan.

### 3. Kegiatan Kedua — Praktik Pengaturan Permission File

**Tanggal dokumentasi:** 10 November 2026  
**Sumber kegiatan:** Praktik mandiri  
**Lingkungan:** CentOS Stream 10  
**Perangkat:** Lenovo ThinkPad L480  
**Direktori latihan:** `~/LINUX-01-LATIHAN`

#### Aktivitas yang dilakukan

1. Memeriksa permission awal file menggunakan `ls -l`.
2. Memeriksa metadata file menggunakan `stat`.
3. Mengubah permission file dari `0644` menjadi `0640` menggunakan `chmod`.
4. Menguji perubahan permission dengan notasi simbolik.
5. Menghapus hak baca kategori `others`.
6. Menambahkan kembali hak baca kategori `others` untuk pengujian.
7. Mengembalikan permission akhir menjadi `0640`.
8. Memeriksa kembali hasil perubahan permission.

#### Perintah yang tercatat

```bash
ls -l sumber/data.txt
stat sumber/data.txt

chmod 640 sumber/data.txt

chmod o-r sumber/data.txt
chmod o+r sumber/data.txt
chmod o-r sumber/data.txt

ls -l sumber/data.txt
```

#### Hasil praktik

Permission awal file adalah `0644`, kemudian diubah menjadi `0640`.

Perbedaan kedua permission tersebut:

| Kategori | 0644 | 0640 |
|---|---|---|
| Owner | Baca dan tulis | Baca dan tulis |
| Group | Baca | Baca |
| Others | Baca | Tidak memiliki akses |

Pengujian notasi simbolik digunakan untuk memahami perubahan hak akses pada kategori `others`.

### 4. Kompetensi yang Didukung

| Kompetensi terkait | Aktivitas pendukung | Status bukti |
|---|---|---|
| Memahami owner, group, dan others | Analisis permission file | Terdokumentasi |
| Memeriksa hak akses file dan direktori | `stat`, `ls -l` | Terdokumentasi |
| Memeriksa ACL | `getfacl` | Terdokumentasi |
| Mengubah permission | `chmod 640` | Terdokumentasi |
| Menggunakan notasi simbolik | `chmod o-r` dan `chmod o+r` | Terdokumentasi |
| Memahami pembatasan akses direktori induk | Analisis permission `700` | Terdokumentasi |
| Mengelola user dan group | Belum ditemukan bukti pengelolaan akun atau grup | Belum terbukti |

### 5. Kesimpulan Sementara

Berdasarkan dokumentasi yang tersedia, kegiatan yang telah dilakukan dan relevan dengan LINUX-02 meliputi pemeriksaan kepemilikan file, analisis permission, pemeriksaan ACL, analisis hak akses direktori, serta praktik perubahan permission menggunakan `chmod`.

Kegiatan tersebut memberikan bukti kemampuan dasar dalam memahami dan mengelola hak akses file serta direktori Linux.

Namun, dokumentasi yang tersedia belum membuktikan pelaksanaan administrasi siklus hidup user dan group, seperti pembuatan akun, perubahan keanggotaan grup, penghapusan akun, atau konfigurasi hak akses administratif.

Dengan demikian, ketercapaian LINUX-02 masih perlu dilengkapi dengan bukti praktik administrasi user dan group.
