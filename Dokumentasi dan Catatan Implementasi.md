# LAPORAN, DOKUMENTASI TEKNIS & CATATAN IMPLEMENTASI

Dokumen ini merangkum lingkungan server, konfigurasi operasional, layanan jaringan, metode akses, hasil pengujian, serta catatan troubleshooting selama implementasi praktikum KASJ menggunakan Ubuntu Server pada Oracle VirtualBox. Dokumen ini juga digunakan sebagai panduan teknis untuk menjelaskan cara kerja sistem saat responsi kelompok.

---

## 1. Lingkungan Server dan Akses Layanan

### 1.1 Spesifikasi Server

Server dijalankan menggunakan mesin virtual Oracle VirtualBox dengan spesifikasi berikut:

| Parameter | Konfigurasi |
|---|---|
| Sistem operasi | Ubuntu Server 22.04.5 LTS |
| Kernel | Linux 5.15.0-204-generic |
| Virtualisasi | Oracle VirtualBox |
| Hostname | `ubuntu-server` |
| Username Linux | `labadmin` |
| Arsitektur | x86-64 |
| Network adapter | `enp0s3` |
| IPv4 server | `10.0.2.15/24` |
| Mode jaringan | NAT |

### 1.2 Akses Server dari Windows

VM menggunakan jaringan NAT VirtualBox. Akses SSH dari komputer host dilakukan melalui port forwarding dari `127.0.0.1:2222` menuju port SSH 22 di VM.

Perintah untuk masuk ke server melalui Windows PowerShell:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

Setelah berhasil masuk, administrasi layanan dilakukan melalui terminal Ubuntu Server.

### 1.3 SSH Local Port Forwarding

Port forwarding digunakan untuk mengakses layanan web yang berjalan di dalam VM melalui browser komputer host.

**Webmin**

```powershell
ssh -N -L 10001:127.0.0.1:10000 -p 2222 labadmin@127.0.0.1
```

Alamat browser:

`https://127.0.0.1:10001`

**Website Apache**

```powershell
ssh -N -L 8080:127.0.0.1:80 -p 2222 labadmin@127.0.0.1
```

Alamat browser:

`http://127.0.0.1:8080`

**Prometheus dan Grafana**

```powershell
ssh -N -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090 -p 2222 labadmin@127.0.0.1
```

Alamat browser:
- Prometheus: `http://127.0.0.1:9090`
- Grafana: `http://127.0.0.1:3000`

Jendela PowerShell yang menjalankan tunnel harus tetap terbuka selama layanan digunakan melalui browser.

### 1.4 Pemeriksaan Status Layanan

Untuk melihat layanan aktif:

```bash
systemctl --no-pager --type=service --state=running
```

Untuk memeriksa port yang sedang digunakan:

```bash
sudo ss -tulpn
```

Layanan utama yang telah teridentifikasi aktif meliputi Apache2, MariaDB, BIND DNS, Postfix, vsftpd, Webmin, Prometheus, Node Exporter, dan Grafana.

---

## 2. Daftar Layanan, Port, dan Alamat Akses

| Komponen | Software | Port layanan | Metode akses atau pengujian |
|---|---|---|---|
| Panel administrasi | Webmin | 10000/TCP | `https://127.0.0.1:10001` melalui SSH tunnel |
| DNS | BIND9 (`named`) | 53/TCP dan UDP | `dig @10.0.2.15 lab.local A` |
| Web server | Apache2 | 80/TCP; periksa konfigurasi 443/TCP | `curl` dan browser melalui tunnel |
| SMTP | Postfix | 25/TCP pada localhost | `postfix status` dan `mail -H` |
| Database | MariaDB 10.6.23 | 3306/TCP pada localhost | Login ke `kasj_db` menggunakan `kasj_user` |
| FTP | vsftpd | 21/TCP | Login FTP dan pengujian transfer file |
| Monitoring | Prometheus | 9090/TCP | API target dan health check |
| Exporter sistem | Prometheus Node Exporter | 9100/TCP | Target `node_exporter` pada Prometheus |
| Visualisasi | Grafana | 3000/TCP | Dashboard monitoring melalui browser |

Catatan: port pada tabel menunjukkan port layanan yang digunakan atau telah diidentifikasi selama audit. Keterjangkauan dari komputer lain tidak otomatis terbukti hanya karena sebuah layanan membuka port. SMTP dan MariaDB telah diketahui menggunakan localhost untuk koneksi yang diuji.

---

## 3. Ringkasan Konfigurasi Setiap Komponen

### A. Panel Administrasi Webmin

**Fungsi:** menyediakan antarmuka berbasis web untuk administrasi server Linux.

**Metode akses:**
- Webmin menggunakan HTTPS pada port 10000 di VM.
- Komputer host mengaksesnya melalui port 10001 menggunakan SSH tunnel.
- Login ke dashboard Webmin telah berhasil dilakukan.

**Pemeriksaan status:**

```bash
sudo systemctl status webmin --no-pager
```

**Alamat akses:**

`https://127.0.0.1:10001`

**Hal yang perlu dijelaskan saat responsi:**

Webmin mempermudah administrasi server melalui browser, sedangkan konfigurasi tingkat sistem tetap dapat dilakukan melalui terminal Linux. SSH tunnel digunakan agar layanan dapat diakses dari komputer host tanpa harus mengekspos seluruh layanan VM secara langsung ke jaringan luar.

Keamanan kata sandi, sertifikat, dan pembatasan akses Webmin harus dijelaskan sesuai konfigurasi yang benar-benar digunakan.

### B. DNS Server — BIND9

**Fungsi:** menerjemahkan nama domain menjadi alamat IP dan menyediakan record DNS untuk layanan jaringan.

**Zona DNS:**

- Domain: `lab.local`
- Tipe zona: `master`
- File zona: `/etc/bind/zones/db.lab.local`
- Konfigurasi zona: `/etc/bind/named.conf.local`
- Alamat IPv4 server: `10.0.2.15`

**Record yang telah dikonfigurasi:**

| Record | Nama | Nilai |
|---|---|---|
| A | `lab.local` | `10.0.2.15` |
| A | `ns1.lab.local` | `10.0.2.15` |
| A | `www.lab.local` | `10.0.2.15` |
| A | `mail.lab.local` | `10.0.2.15` |
| NS | `lab.local` | `ns1.lab.local` |
| CNAME | `server.lab.local` | `ns1.lab.local` |
| CNAME | `web.lab.local` | `www.lab.local` |
| MX | `lab.local` | Prioritas 10, `mail.lab.local` |
| TXT | `lab.local` | Teks identifikasi zona |

**Pemeriksaan konfigurasi:**

```bash
sudo named-checkconf
```

Jika tidak muncul pesan kesalahan, pemeriksaan sintaks konfigurasi berhasil.

**Pengujian resolusi domain:**

```bash
dig @10.0.2.15 lab.local A
```

Hasil aktual menunjukkan `status: NOERROR`, satu jawaban pada bagian `ANSWER SECTION`, dan alamat `10.0.2.15`. Flag `aa` menandakan bahwa jawaban diberikan secara authoritative.

**Catatan teknis:** domain `.local` digunakan untuk lingkungan lokal dan memiliki penggunaan khusus terkait mDNS. Keberhasilan resolusi langsung melalui BIND tidak berarti domain dapat diakses dari internet. Kebutuhan Cloudflare Public perlu disesuaikan dengan ketentuan dosen.

### C. Web Server — Apache2

**Fungsi:** melayani permintaan HTTP dari browser atau klien lain.

**Software:** Apache2.

**Pengujian aktual:**

```bash
curl -I -H "Host: lab.local" http://127.0.0.1/
```

Hasil pengujian:

```text
HTTP/1.1 200 OK
Server: Apache
Content-Type: text/html
```

Respons `200 OK` menunjukkan bahwa Apache berhasil memproses permintaan HTTP menggunakan hostname `lab.local`.

**Akses melalui browser host:**

```powershell
ssh -N -L 8080:127.0.0.1:80 -p 2222 labadmin@127.0.0.1
```

Kemudian buka:

`http://127.0.0.1:8080`

**Hal yang perlu dijelaskan saat responsi:**

Apache menerima permintaan HTTP, menentukan konten yang harus disajikan berdasarkan konfigurasi website atau virtual host, lalu mengirimkan respons kepada klien. Pengujian dengan header `Host` memverifikasi respons Apache untuk hostname `lab.local`.

Akses browser melalui tunnel berbeda dengan akses domain langsung. Konfigurasi SSL dan akses langsung melalui domain masih perlu dibuktikan secara terpisah jika menjadi kriteria penilaian.

### D. Mail Server — Postfix SMTP

**Fungsi:** menangani pengiriman email melalui layanan mail transport.

**Software:** Postfix dengan utilitas `mail`.

**Pemeriksaan status:**

```bash
sudo postfix status
```

Hasil aktual menunjukkan:

```text
postfix/postfix-script: the Postfix mail system is running
```

**Pengiriman email pengujian:**

```bash
printf 'Email pengujian SMTP KASJ berhasil.\n' | mail -s "Uji SMTP KASJ" labadmin
```

**Pemeriksaan mailbox:**

```bash
mail -H
```

Hasil aktual menampilkan pesan dengan subjek `Uji SMTP KASJ` pada mailbox lokal pengguna `labadmin`.

**Kesimpulan pengujian:**

Postfix berjalan dan email pengujian berhasil masuk ke mailbox lokal. Pengujian ini belum membuktikan bahwa email dapat dikirim ke alamat eksternal. SPF dan DKIM juga belum diverifikasi sebagai konfigurasi aktif.

**Poin responsi:** SMTP adalah protokol yang digunakan untuk pengiriman email. Postfix bertindak sebagai mail transport agent, sedangkan utilitas `mail` digunakan untuk mengirim pesan dari terminal dan memeriksa mailbox lokal.

### E. Database — MariaDB

**Fungsi:** menyimpan dan mengelola data terstruktur.

**Software:** MariaDB versi `10.6.23`.

**Nama database:** `kasj_db`.

**Pengguna database:** `kasj_user`.

**Koneksi database:**

```bash
mariadb -u kasj_user -p kasj_db
```

**Pemeriksaan tabel:**

```sql
SHOW TABLES;
```

Hasil aktual:

```text
Tables_in_kasj_db
pengujian
```

**Pemeriksaan data:**

```sql
SELECT * FROM pengujian;
```

Hasil aktual:

```text
id  keterangan
1   Pengujian database KASJ
```

**Kesimpulan pengujian:**

Akun `kasj_user` berhasil terhubung ke database `kasj_db`, menampilkan tabel `pengujian`, dan membaca data di dalamnya. Hasil tersebut membuktikan bahwa koneksi dan operasi pembacaan database berhasil dilakukan.

**Poin responsi:** database digunakan untuk menyimpan data secara terstruktur. User database dapat diberi hak akses sesuai kebutuhan aplikasi sehingga aplikasi tidak harus menggunakan akun administrator database.

Pengujian koneksi dari aplikasi web belum dibuktikan dalam audit yang terdokumentasi.

### F. FTP Server — vsftpd

**Fungsi:** menyediakan layanan transfer file melalui FTP.

**Software:** vsftpd.

**Pemeriksaan status:**

```bash
sudo systemctl status vsftpd --no-pager
```

Hasil aktual menunjukkan:

```text
Active: active (running)
```

**File pengujian:**
- File sumber: `/home/labadmin/ftp-test.txt`
- File hasil unduhan: `/home/labadmin/ftp-download.txt`

**Pemeriksaan ukuran file:**

```bash
ls -l ~/ftp-test.txt ~/ftp-download.txt
```

Kedua file memiliki ukuran 28 byte pada saat pengujian.

**Verifikasi kesamaan isi file:**

```bash
diff -s ~/ftp-test.txt ~/ftp-download.txt
```

Hasil aktual:

```text
Files /home/labadmin/ftp-test.txt and /home/labadmin/ftp-download.txt are identical
```

Hasil tersebut menunjukkan bahwa isi file hasil unduhan sama dengan file sumber.

Login FTP menggunakan akun lokal dan pengujian transfer file telah dilakukan. Pembatasan pengguna agar hanya dapat mengakses direktori tertentu belum diverifikasi dalam audit ini.

**Poin responsi:** FTP digunakan untuk memindahkan file antara klien dan server. Keberhasilan login saja belum cukup untuk membuktikan transfer file berhasil, sehingga pengujian upload dan download perlu disertai verifikasi hasil transfer.

### G. Monitoring — Prometheus dan Node Exporter

**Fungsi:**
- Prometheus mengumpulkan dan menyimpan metrik dari target monitoring.
- Node Exporter menyediakan metrik sistem operasi, seperti penggunaan CPU, memori, disk, dan jaringan.
- Grafana menyajikan metrik melalui dashboard visual.

**Endpoint Prometheus:**

`http://127.0.0.1:9090`

**Endpoint Grafana:**

`http://127.0.0.1:3000`

Kedua layanan diakses melalui SSH tunnel dari komputer host.

**Pemeriksaan kesehatan Prometheus:**

```bash
curl -i http://127.0.0.1:9090/-/healthy
```

Hasil aktual:

```text
HTTP/1.1 200 OK
Prometheus is Healthy.
```

**Pemeriksaan target:**

```bash
curl -s http://127.0.0.1:9090/api/v1/targets | python3 -c "import sys,json; d=json.load(sys.stdin); [print(t['labels']['job'], t['health'], t['lastError']) for t in d['data']['activeTargets']]"
```

Hasil aktual:

```text
node_exporter up
prometheus up
```

Kedua target berstatus `up`, yang menunjukkan bahwa Prometheus dapat melakukan scrape terhadap target yang tercantum tersebut.

**Dashboard Grafana:**

Nama dashboard: `Ubuntu Server Monitoring Dashboard`.

Panel yang telah dibuat:
1. CPU Usage (%).
2. Memory Usage (%).
3. Disk Usage (%).
4. Network Receive.
5. Network Transmit.

Dashboard sebelumnya telah menampilkan metrik CPU, memori, disk, dan jaringan. Screenshot akhir perlu memastikan seluruh panel terlihat dan menampilkan data dengan baik.

**Poin responsi:** Prometheus bertugas mengumpulkan metrik secara berkala, sedangkan Grafana mengambil data dari Prometheus dan menyajikannya dalam bentuk grafik. Status target `up` menunjukkan target dapat dijangkau untuk proses scrape, tetapi belum otomatis membuktikan bahwa semua query dashboard benar.

---

## 4. Catatan Firewall dan Keamanan

Firewall yang teridentifikasi aktif pada server adalah `firewalld`.

Pemeriksaan status:

```bash
sudo systemctl status firewalld --no-pager
```

Pemeriksaan port layanan:

```bash
sudo ss -tulpn
```

Daftar port yang relevan pada konfigurasi layanan meliputi:

- SSH: `22/TCP`
- DNS: `53/TCP` dan `53/UDP`
- FTP: `21/TCP`
- SMTP: `25/TCP`
- HTTP: `80/TCP`
- HTTPS: `443/TCP` jika dikonfigurasi
- MariaDB: `3306/TCP`
- Webmin: `10000/TCP`
- Grafana: `3000/TCP`
- Prometheus: `9090/TCP`
- Node Exporter: `9100/TCP`

Keberadaan port pada daftar tersebut tidak berarti semuanya terbuka untuk koneksi dari luar VM. Beberapa layanan, seperti MariaDB dan SMTP pada pengujian sebelumnya, menerima koneksi melalui localhost.

Pengaturan firewall harus mempertimbangkan kebutuhan layanan, asal koneksi, dan jaringan yang digunakan. Tidak perlu membuka semua port ke jaringan luar apabila akses melalui SSH tunnel sudah memenuhi kebutuhan praktikum.

---

## 5. Catatan Troubleshooting

### 5.1 SSH Tidak Dapat Terhubung

**Gejala:** muncul pesan `Connection reset` atau koneksi SSH gagal.

**Pemeriksaan:**

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

Pastikan VM berjalan, port forwarding SSH VirtualBox aktif, dan layanan SSH di dalam VM berjalan.

**Catatan:** tunnel tidak dapat digunakan jika koneksi SSH dasar gagal. Perbaiki akses SSH terlebih dahulu sebelum memeriksa layanan web.

### 5.2 Webmin Tidak Dapat Diakses

**Pemeriksaan layanan:**

```bash
sudo systemctl status webmin --no-pager
```

Pastikan SSH tunnel berjalan pada PowerShell yang masih terbuka, lalu akses:

`https://127.0.0.1:10001`

Webmin menggunakan HTTPS. Peringatan sertifikat dapat muncul apabila browser tidak mempercayai sertifikat yang digunakan.

### 5.3 DNS Menghasilkan `REFUSED`

DNS pernah menghasilkan `REFUSED` ketika kueri diarahkan ke `127.0.0.1`. Konfigurasi zona membatasi `allow-query` ke jaringan `10.0.2.0/24`.

Pengujian langsung berikut berhasil:

```bash
dig @10.0.2.15 lab.local A
```

Hasilnya menunjukkan `NOERROR` dan alamat `10.0.2.15`.

**Pelajaran:** ketika pengujian DNS gagal, periksa alamat server DNS tujuan, konfigurasi `allow-query`, serta status layanan BIND sebelum mengubah konfigurasi zona.

### 5.4 Website Tidak Dapat Dibuka dari Host

Pengujian HTTP lokal dapat dilakukan menggunakan:

```bash
curl -I -H "Host: lab.local" http://127.0.0.1/
```

Jika hasilnya `200 OK`, Apache telah merespons permintaan lokal dengan hostname yang diberikan.

Untuk mengakses port 80 melalui komputer host, pastikan tunnel port 8080 aktif dan buka `http://127.0.0.1:8080`.

### 5.5 Grafana Tidak Dapat Diakses

Pastikan layanan Grafana aktif:

```bash
sudo systemctl status grafana-server --no-pager
```

Periksa apakah port 3000 sedang digunakan:

```bash
sudo ss -tulpn
```

Jika tunnel sebelumnya terputus, jalankan kembali SSH tunnel monitoring di jendela PowerShell baru. Kemudian buka `http://127.0.0.1:3000`.

### 5.6 Pengujian FTP Menghasilkan File Kosong

Ukuran file sumber dan hasil unduhan pernah menunjukkan 0 byte. Pengujian kemudian diulang dan menghasilkan dua file berukuran 28 byte.

Verifikasi dilakukan menggunakan:

```bash
diff -s ~/ftp-test.txt ~/ftp-download.txt
```

Hasil `identical` mengonfirmasi bahwa kedua file memiliki isi yang sama.

**Pelajaran:** jangan hanya mengandalkan status transfer; periksa ukuran file dan bandingkan isinya setelah proses download selesai.

### 5.7 Prometheus Menampilkan Halaman Target pada Path Berbeda

Pada instalasi Prometheus yang digunakan, halaman target dapat diakses melalui path:

`http://127.0.0.1:9090/classic/targets`

API target juga dapat diperiksa melalui:

`http://127.0.0.1:9090/api/v1/targets`

API tersebut digunakan untuk memverifikasi status scrape target `prometheus` dan `node_exporter`.

---

## 6. Status Implementasi dan Hal yang Belum Diverifikasi

Berdasarkan hasil audit yang telah dilakukan, status layanan adalah sebagai berikut:

| Komponen | Status berdasarkan bukti |
|---|---|
| Webmin | Login dan akses dashboard berhasil |
| DNS | `lab.local` berhasil di-resolve ke `10.0.2.15` |
| Apache | Respons `HTTP 200 OK` |
| SMTP | Email pengujian masuk ke mailbox lokal |
| MariaDB | Login, pembacaan tabel, dan pembacaan data berhasil |
| FTP | Layanan aktif; file hasil unduhan identik dengan sumber |
| Prometheus | Health check berhasil; dua target berstatus `up` |
| Grafana | Dashboard sudah dibuat dan menampilkan metrik; verifikasi screenshot akhir diperlukan |

Aspek berikut perlu dipastikan jika termasuk dalam rubrik penilaian:

1. Kata sandi dan pembatasan akses Webmin.
2. Kebutuhan domain publik atau Cloudflare.
3. Akses website melalui domain dan validasi SSL.
4. Pengiriman email eksternal serta SPF/DKIM.
5. Integrasi database dengan aplikasi web.
6. Pembatasan akses direktori FTP.
7. Tampilan seluruh panel dashboard Grafana.

Hal-hal tersebut tidak dinyatakan berhasil atau gagal sebelum ada hasil pengujian yang sesuai.

---

## 7. Panduan Singkat Menjelaskan Alur Sistem Saat Responsi

Alur layanan dapat dijelaskan sebagai berikut:

1. **Administrasi:** administrator mengakses Ubuntu Server melalui SSH atau Webmin.
2. **Resolusi nama:** klien mengirim permintaan DNS ke BIND untuk mendapatkan alamat IP domain lokal.
3. **Layanan web:** Apache menerima permintaan HTTP dan mengirimkan halaman website.
4. **Pengiriman email:** Postfix menangani proses pengiriman email, sedangkan mailbox lokal menyimpan pesan yang diterima dalam pengujian.
5. **Penyimpanan data:** MariaDB menyimpan data dalam database dan menyediakan akses melalui akun yang memiliki hak sesuai konfigurasi.
6. **Transfer file:** vsftpd menyediakan layanan login dan transfer file melalui FTP.
7. **Monitoring:** Node Exporter menyediakan metrik sistem, Prometheus mengumpulkan metrik, dan Grafana menampilkannya dalam dashboard.

## 8. Penutup

Server praktikum KASJ telah menjalankan layanan administrasi, DNS, web server, SMTP, database, FTP, dan monitoring pada Ubuntu Server di Oracle VirtualBox. Pengujian yang terdokumentasi menunjukkan bahwa fungsi dasar layanan tersebut telah berjalan sesuai hasil yang diperoleh.

Dokumen ini menjadi acuan untuk menjelaskan konfigurasi, alur kerja, metode pengujian, serta troubleshooting selama responsi. Setiap klaim mengenai fitur tambahan dan keamanan perlu disesuaikan dengan konfigurasi aktual dan bukti pengujian yang tersedia.
