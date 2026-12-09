# Panduan Pengujian dan Demonstrasi KASJ

## 1. Informasi Praktikum

| Komponen | Keterangan |
|---|---|
| Sistem Operasi | Ubuntu Server 22.04.5 LTS |
| Virtualisasi | Oracle VirtualBox |
| Hostname | `ubuntu-server` |
| Username server | `labadmin` |
| IP Address server | `10.0.2.15` |
| Panel administrasi | Webmin |
| DNS Server | BIND9 |
| Web Server | Apache2 + PHP |
| Mail Server | Postfix |
| Database Server | MariaDB |
| FTP Server | vsftpd |
| Monitoring | Prometheus, Node Exporter, Grafana |

Dokumen ini digunakan sebagai panduan pengujian layanan administrasi sistem dan jaringan sebelum dan selama responsi KASJ.

## 2. Persiapan Sebelum Demonstrasi

### 2.1 Menyalakan server dan mengakses SSH

Pastikan virtual machine Ubuntu Server berjalan, kemudian buka PowerShell Windows.

Jalankan:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

Masukkan password akun Ubuntu Server jika diminta.

**Hasil yang diharapkan:** berhasil masuk ke terminal Ubuntu Server dengan akun `labadmin`.

### 2.2 Menyiapkan akses layanan melalui browser

Beberapa layanan diakses melalui SSH tunnel dari Windows menuju Ubuntu Server. Jalankan setiap perintah tunnel pada terminal PowerShell terpisah dan biarkan terminal tetap terbuka.

**Webmin:**

```powershell
ssh -N -L 10001:127.0.0.1:10000 -p 2222 labadmin@127.0.0.1
```

Buka `https://127.0.0.1:10001`.

**Website dan dashboard KASJ:**

```powershell
ssh -N -L 8080:127.0.0.1:80 -p 2222 labadmin@127.0.0.1
```

Buka `http://127.0.0.1:8080/kasj/`.

**Grafana dan Prometheus:**

```powershell
ssh -N -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090 -p 2222 labadmin@127.0.0.1
```

Buka Grafana di `http://127.0.0.1:3000` dan Prometheus di `http://127.0.0.1:9090`.

Catatan: jika muncul pesan `Address already in use`, periksa apakah tunnel sebelumnya masih berjalan. Jangan menjalankan dua tunnel yang menggunakan port lokal sama secara bersamaan.

---

## 3. Urutan Pengujian Layanan

### 3.1 Pengujian Webmin

**Tujuan:** memastikan panel administrasi server dapat diakses melalui browser.

Langkah pengujian:

1. Pastikan tunnel Webmin aktif.
2. Buka `https://127.0.0.1:10001`.
3. Login menggunakan akun yang telah dikonfigurasi.
4. Pastikan halaman utama Webmin berhasil ditampilkan.

**Kriteria keberhasilan:**
- Halaman login dapat dibuka.
- Autentikasi berhasil.
- Halaman administrasi server dapat ditampilkan.

**Penjelasan saat responsi:**

Webmin merupakan antarmuka administrasi berbasis web yang membantu pengelolaan konfigurasi dan layanan server tanpa harus melakukan seluruh pengaturan melalui terminal.

### 3.2 Pengujian DNS menggunakan BIND9

**Tujuan:** memastikan DNS server dapat menerjemahkan nama domain menjadi alamat IP.

Periksa status layanan:

```bash
sudo systemctl status bind9 --no-pager
```

Uji resolusi domain:

```bash
dig @10.0.2.15 lab.local A
```

**Kriteria keberhasilan:**
- BIND9 berjalan.
- Hasil kueri menunjukkan `status: NOERROR`.
- Bagian `ANSWER SECTION` menampilkan:

```text
lab.local.    86400    IN    A    10.0.2.15
```

**Penjelasan saat responsi:**

BIND9 berfungsi sebagai DNS server. Pada pengujian ini, domain `lab.local` berhasil diterjemahkan menjadi alamat IP `10.0.2.15`. Flag `AA` pada hasil `dig` menunjukkan bahwa respons tersebut bersifat otoritatif.

Catatan: peringatan `.local` berkaitan dengan penggunaan akhiran tersebut untuk Multicast DNS (mDNS). Peringatan itu tidak membatalkan keberhasilan kueri DNS unicast yang diuji.

### 3.3 Pengujian Web Server Apache dan PHP

**Tujuan:** memastikan web server berjalan dan mampu menyajikan halaman website.

Periksa status Apache:

```bash
sudo systemctl status apache2 --no-pager
```

Uji respons HTTP pada VirtualHost `lab.local`:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "Host: lab.local" http://127.0.0.1/
```

**Kriteria keberhasilan:**
- Apache berstatus `active (running)`.
- Hasil pengujian HTTP menunjukkan kode `200`.
- Website dapat ditampilkan melalui browser.

Buka dashboard KASJ:

`http://127.0.0.1:8080/kasj/`

**Penjelasan saat responsi:**

Apache berfungsi sebagai web server yang menerima permintaan HTTP. PHP digunakan untuk menjalankan logika aplikasi, sedangkan dashboard KASJ menampilkan informasi server dan hasil pembacaan data database.

### 3.4 Pengujian SMTP menggunakan Postfix

**Tujuan:** memastikan server dapat mengirimkan email lokal dan email tersebut diterima oleh mailbox pengguna.

Periksa layanan:

```bash
sudo systemctl status postfix --no-pager
```

Kirim email uji lokal:

```bash
echo "Email uji SMTP untuk responsi KASJ." | mail -s "Uji SMTP KASJ" labadmin
```

Periksa mailbox:

```bash
sudo ls -l /var/mail/labadmin
```

Verifikasi subjek dan isi email:

```bash
sudo grep -n -A 8 "Uji SMTP KASJ" /var/mail/labadmin
```

**Kriteria keberhasilan:**
- Postfix dapat menjalankan proses pengiriman email.
- Email uji tercatat di mailbox `labadmin`.
- Subjek dan isi email dapat ditemukan.

**Penjelasan saat responsi:**

Postfix merupakan layanan Mail Transfer Agent (MTA) yang menangani pengiriman email. Pengujian ini menggunakan penerima lokal pada server yang sama. Keberhasilan pengiriman ke alamat eksternal belum dibuktikan melalui pengujian ini.

### 3.5 Pengujian Database MariaDB

**Tujuan:** memastikan database aktif dan aplikasi PHP dapat membaca data dari database.

Periksa layanan:

```bash
sudo systemctl status mariadb --no-pager
```

Buka dashboard KASJ:

`http://127.0.0.1:8080/kasj/`

Perhatikan status koneksi database dan tabel data pengujian.

**Kriteria keberhasilan:**
- MariaDB berjalan.
- Dashboard menampilkan status `Terhubung`.
- Data `Pengujian database KASJ` tampil pada halaman.

Informasi database yang digunakan:

| Parameter | Nilai |
|---|---|
| Nama database | `kasj_db` |
| Nama tabel | `pengujian` |
| Kolom data | `id`, `keterangan` |
| Akun aplikasi | `kasj_user` |

**Penjelasan saat responsi:**

MariaDB digunakan untuk menyimpan data terstruktur. Aplikasi PHP membuat koneksi ke database, menjalankan kueri untuk membaca data pada tabel `pengujian`, kemudian menampilkan hasilnya pada dashboard.

Kredensial database tidak dicantumkan dalam dokumentasi ini demi keamanan.

### 3.6 Pengujian FTP menggunakan vsftpd

**Tujuan:** membuktikan autentikasi pengguna FTP serta proses upload dan download file.

#### A. Periksa layanan FTP

```bash
sudo systemctl status vsftpd --no-pager
```

#### B. Login FTP

Jalankan pada terminal Ubuntu:

```bash
ftp 127.0.0.1
```

Masukkan username `labadmin` dan password akun Ubuntu ketika diminta.

Pada prompt `ftp>`, jalankan:

```text
pwd
ls
```

**Kriteria keberhasilan:** login berhasil dan daftar direktori dapat ditampilkan.

#### C. Siapkan file uji

Keluar dari FTP:

```text
bye
```

Kemudian buat file lokal:

```bash
echo "Pengujian FTP KASJ berhasil" > /tmp/ftp-upload-test.txt
cat /tmp/ftp-upload-test.txt
```

#### D. Upload file

Masuk kembali:

```bash
ftp 127.0.0.1
```

Setelah login, jalankan:

```text
put /tmp/ftp-upload-test.txt ftp-upload-test.txt
ls
```

**Kriteria keberhasilan:** transfer selesai dan `ftp-upload-test.txt` terlihat dalam daftar direktori server.

#### E. Download file

Masih pada prompt `ftp>`, jalankan:

```text
get ftp-upload-test.txt /tmp/ftp-download-test.txt
bye
```

#### F. Verifikasi hasil download

Kembali ke terminal Ubuntu biasa:

```bash
cat /tmp/ftp-download-test.txt
diff -s /tmp/ftp-upload-test.txt /tmp/ftp-download-test.txt
```

**Kriteria keberhasilan:**
- Isi file hasil download dapat ditampilkan.
- Perintah `diff` menyatakan kedua file identik.

Contoh hasil:

```text
Pengujian FTP KASJ berhasil
Files /tmp/ftp-upload-test.txt and /tmp/ftp-download-test.txt are identical
```

**Penjelasan saat responsi:**

vsftpd merupakan layanan FTP yang digunakan untuk transfer file. Perintah `put` mengunggah file ke server, sedangkan `get` mengunduh file dari server. Perintah `diff` digunakan untuk membandingkan isi file sumber dengan hasil unduhan.

Pengujian menggunakan `127.0.0.1` membuktikan fungsi FTP secara lokal, tetapi belum membuktikan transfer dari komputer lain.

### 3.7 Pengujian Prometheus dan Node Exporter

**Tujuan:** memastikan target monitoring berhasil dijangkau oleh Prometheus.

Periksa status Prometheus:

```bash
sudo systemctl status prometheus --no-pager
```

Periksa status Node Exporter:

```bash
sudo systemctl status prometheus-node-exporter --no-pager
```

Nama unit Node Exporter dapat berbeda sesuai konfigurasi instalasi. Jika nama tersebut tidak ditemukan, periksa nama service yang terpasang sebelum mengambil kesimpulan.

Periksa target melalui API Prometheus:

```bash
curl -s http://127.0.0.1:9090/api/v1/targets \
| python3 -c 'import json,sys; d=json.load(sys.stdin); [print("Job:",t["labels"].get("job"),"| Status:",t["health"],"| Error:",t.get("lastError","")) for t in d["data"]["activeTargets"]]'
```

**Kriteria keberhasilan:**
- Target `node_exporter` berstatus `up`.
- Target `prometheus` berstatus `up`.
- Tidak ada pesan error pada kedua target tersebut.

**Penjelasan saat responsi:**

Prometheus digunakan untuk mengumpulkan dan menyimpan metrik monitoring. Node Exporter menyediakan metrik sistem Ubuntu Server, yang kemudian dapat diambil oleh Prometheus untuk pemantauan performa.

### 3.8 Pengujian Grafana

**Tujuan:** memastikan metrik monitoring dapat ditampilkan dalam bentuk visualisasi.

Langkah pengujian:

1. Pastikan tunnel Grafana aktif.
2. Buka `http://127.0.0.1:3000`.
3. Login menggunakan akun Grafana yang telah dikonfigurasi.
4. Buka dashboard `Ubuntu Server Monitoring Dashboard`.
5. Periksa apakah grafik menampilkan data.

Panel yang diperiksa:

- CPU Usage
- Memory Usage
- Disk Usage
- Network Receive
- Network Transmit

**Kriteria keberhasilan:**
- Dashboard dapat dibuka.
- Panel grafik menampilkan data aktual.
- Data berubah sesuai rentang waktu dan kondisi monitoring.

**Penjelasan saat responsi:**

Grafana digunakan untuk memvisualisasikan metrik yang dikumpulkan oleh Prometheus. Grafik membantu administrator memantau penggunaan CPU, memori, disk, dan jaringan secara lebih mudah.

---

## 4. Ringkasan Hasil Pengujian

| No. | Layanan | Bukti utama |
|---|---|---|
| 1 | Webmin | Login dan panel dapat diakses |
| 2 | DNS / BIND9 | Domain `lab.local` berhasil di-resolve |
| 3 | Apache + PHP | Website dan dashboard dapat diakses |
| 4 | Postfix / SMTP | Email uji lokal diterima |
| 5 | MariaDB | Data berhasil dibaca dan ditampilkan |
| 6 | vsftpd / FTP | Login, upload, dan download terverifikasi |
| 7 | Prometheus | Target berstatus `up` |
| 8 | Node Exporter | Target berstatus `up` |
| 9 | Grafana | Grafik monitoring menampilkan data |

## 5. Urutan Demo Singkat Saat Responsi

Agar demonstrasi berjalan sistematis, gunakan urutan berikut:

1. Tampilkan Webmin dan bukti login.
2. Jalankan `dig` untuk membuktikan resolusi DNS.
3. Periksa status Apache dan tampilkan website.
4. Tunjukkan email uji yang diterima melalui mailbox lokal.
5. Tampilkan dashboard KASJ dan data MariaDB.
6. Praktikkan login FTP, upload, download, dan verifikasi file.
7. Tunjukkan target Prometheus dan Node Exporter yang berstatus `up`.
8. Buka Grafana dan tunjukkan grafik monitoring.

## 6. Catatan Keamanan dan Persiapan

- Jangan mencantumkan password, kredensial database, atau informasi autentikasi pada repository GitHub.
- Jangan mengubah konfigurasi layanan yang sudah berjalan tepat sebelum demonstrasi tanpa melakukan pengujian ulang.
- Simpan screenshot hasil pengujian setiap layanan sebagai dokumentasi.
- Pastikan VM menyala dan SSH tunnel aktif sebelum membuka layanan melalui browser.
- Catat batas pengujian dengan jujur. Pengujian SMTP lokal tidak sama dengan pengujian pengiriman email eksternal, dan pengujian FTP lokal tidak sama dengan pengujian transfer dari komputer lain.

Dokumentasi ini menjadi panduan operasional untuk menjalankan demonstrasi layanan administrasi sistem dan jaringan pada Ubuntu Server selama responsi KASJ.
