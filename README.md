# kasj-hosting-server
Documentation of hosting panel configuration and server services for KASJ practical work

# KASJ — Hosting Server Administration

Dokumentasi praktikum Komputer dan Administrasi Sistem Jaringan (KASJ) mengenai instalasi, konfigurasi, pengujian, dan monitoring layanan hosting menggunakan Ubuntu Server dan Webmin.

## 1. Tujuan Praktikum

Praktikum ini bertujuan untuk memahami proses pengelolaan server melalui panel hosting serta mengonfigurasi layanan pendukung agar dapat berfungsi dan diuji.

Tujuan khusus:

- Menginstal dan mengakses panel Webmin.
- Mengonfigurasi DNS server dan domain uji.
- Menjalankan web server dan menyediakan website uji.
- Mengonfigurasi SMTP untuk pengiriman email uji.
- Membuat database dan user database.
- Mengonfigurasi FTP untuk transfer file.
- Memantau metrik server menggunakan Prometheus dan Grafana.

## 2. Lingkungan Implementasi

| Komponen       | Keterangan                                        |
| -------------- | ------------------------------------------------- |
| Sistem operasi | Ubuntu Server 22.04 LTS                           |
| Virtualisasi   | Oracle VirtualBox                                 |
| Panel hosting  | Webmin                                            |
| Web server     | Apache                                            |
| Website uji    | LabServer                                         |
| Monitoring     | Prometheus dan Grafana; status perlu diverifikasi |

## 3. Arsitektur Sistem

Server dijalankan pada mesin virtual Ubuntu Server di VirtualBox. Administrasi server dilakukan melalui Webmin, sedangkan Apache digunakan untuk menyediakan website uji. Layanan DNS, SMTP, database, FTP, dan monitoring akan didokumentasikan beserta hasil pengujiannya.

## 4. Status Implementasi

Status berikut merupakan catatan awal dan akan diperbarui berdasarkan hasil pengujian aktual.

| Komponen               | Status awal                                   |
| ---------------------- | --------------------------------------------- |
| Panel Webmin           | Berhasil diakses sebelumnya                   |
| Web server Apache      | Website uji berhasil diakses sebelumnya       |
| DNS server             | Sudah diverifikasi                            |
| SMTP / mail server     | Sudah diverifikasi                            |
| Database server        | Sudah diverifikasi                            |
| FTP server             | Sudah diverifikasi                            |
| Prometheus dan Grafana | Instalasi sudah diverifikasi ulang            |

## 5. Dokumentasi

- [Webmin dan Apache](01-webmin-apache/README.md)
- [DNS Server](02-dns-server/README.md)
- [SMTP / Mail Server](03-smtp-mail-server/README.md)
- [Database Server](04-database-server/README.md)
- [FTP Server](05-ftp-server/README.md)
- [Prometheus dan Grafana](06-prometheus-grafana/README.md)
- [Bukti Pengujian](07-bukti-pengujian/README.md)
- [Laporan Individu](08-laporan-individu/README.md)
- [Persiapan Responsi](09-persiapan-responsi/README.md)
- [Troubleshooting](TROUBLESHOOTING.md)

## 6. Metode Pengujian

Setiap layanan akan diuji berdasarkan fungsi yang dipersyaratkan, bukan hanya keberhasilan instalasi. Hasil pengujian, perintah yang digunakan, dan bukti pendukung akan dicatat pada dokumentasi masing-masing layanan.

## 7. Kontribusi dan Pembelajaran

Repository ini digunakan untuk mencatat pekerjaan yang saya lakukan sendiri, termasuk konfigurasi, pengujian, kendala, solusi, dan pembelajaran selama praktikum.

## 8. Keamanan

Kredensial, password, private key, token, dan informasi sensitif lainnya tidak disertakan dalam repository. Konfigurasi yang dipublikasikan harus diperiksa terlebih dahulu agar tidak membocorkan informasi sensitif.
