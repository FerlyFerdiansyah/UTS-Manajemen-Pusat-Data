# Sistem Reservasi Klinik Mata Netra Prima

Aplikasi reservasi (booking) online berbasis **Easy!Appointments** yang berjalan di **container AlmaLinux (LXC)** pada **Proxmox VE**. Proxmox sendiri dijalankan sebagai mesin virtual di **VMware Workstation Player 17**.

Dokumen ini menjelaskan semua yang dibutuhkan untuk membangun aplikasi tersebut dari awal sampai bisa dipakai oleh pasien, dokter, dan admin. Fitur backup server **tidak** dibahas di dokumen ini.

> \\\\\\\*\\\\\\\*Penanda screenshot.\\\\\\\*\\\\\\\* Bagian yang diberi label `📸 \\\\\\\[SS-xx]` adalah tempat screenshot. Setelah gambar ditambahkan ke folder `docs/images/`, hapus baris labelnya dan biarkan gambarnya.

## Daftar Isi

1. [Gambaran Umum](#1-gambaran-umum)
2. [Arsitektur](#2-arsitektur)
3. [Komponen dan Spesifikasi](#3-komponen-dan-spesifikasi)
4. [Prasyarat](#4-prasyarat)
5. [Langkah Pembuatan](#5-langkah-pembuatan)

   * [5.1 Menyiapkan VM Proxmox di VMware](#51-menyiapkan-vm-proxmox-di-vmware)
   * [5.2 Membuat Container AlmaLinux (CT100)](#52-membuat-container-almalinux-ct100)
   * [5.3 Memasang Apache, MariaDB, dan PHP](#53-memasang-apache-mariadb-dan-php)
   * [5.4 Menjalankan Service dan Mengamankan MariaDB](#54-menjalankan-service-dan-mengamankan-mariadb)
   * [5.5 Membuat Database dan User](#55-membuat-database-dan-user)
   * [5.6 Mengunduh Easy!Appointments](#56-mengunduh-easyappointments)
   * [5.7 Mengatur config.php](#57-mengatur-configphp)
   * [5.8 Hak Akses dan Restart Service](#58-hak-akses-dan-restart-service)
   * [5.9 Instalasi lewat Browser](#59-instalasi-lewat-browser)
   * [5.10 Mengisi Data Awal](#510-mengisi-data-awal)
   * [5.11 Pengujian](#511-pengujian)
6. [Checklist Akhir](#6-checklist-akhir)
7. [Troubleshooting](#7-troubleshooting)
8. [Batasan](#8-batasan)
9. [Struktur Repositori](#9-struktur-repositori)
10. [Lisensi dan Kredit](#10-lisensi-dan-kredit)

\---

## 1\. Gambaran Umum

Pasien membuka halaman web, memilih layanan, dokter, tanggal, dan jam, lalu mengisi data diri. Admin dan dokter mengelola jadwal lewat dashboard.

|Peran|Login|Yang bisa dilakukan|
|-|-|-|
|**Pasien**|Tidak perlu|Membuat janji lewat halaman booking. Datanya otomatis tersimpan sebagai *customer*|
|**Dokter (Provider)**|Ya|Melihat kalender dan janji miliknya sendiri, serta mengatur akunnya|
|**Admin**|Ya|Mengelola semuanya: layanan, dokter, pasien, kalender, dan pengaturan|

## 2\. Arsitektur

```
Laptop (Windows)
└── VMware Workstation Player 17
    └── VM Proxmox VE  (node: proxmox)   jaringan NAT, bridge vmbr0
        └── CT100  AlmaLinux (container LXC)
            ├── Apache (httpd)        web server, port 80
            ├── PHP-FPM               menjalankan aplikasi PHP
            ├── MariaDB               database "easyappointments"
            └── Easy!Appointments     /var/www/html/ea
```

Alur permintaan:

```
Browser → Apache → PHP-FPM → MariaDB
              ↑                  │
              └── halaman dikirim kembali ke browser
```

## 3\. Komponen dan Spesifikasi

|Komponen|Nilai yang dipakai|Catatan|
|-|-|-|
|VMware|Workstation Player 17|Jaringan VM Proxmox: NAT|
|VM Proxmox|RAM 4 GB, 2 prosesor, disk 40 GB (SCSI)|Booting dari ISO Proxmox VE|
|Proxmox VE|Berbasis Debian 13 "trixie"|Node bernama `proxmox`|
|Container|`CT100`, disk root 8 GiB (`local-lvm`), jaringan `vmbr0` (DHCP)|Contoh; sesuaikan kebutuhan|
|Sistem operasi container|AlmaLinux|Template resmi Proxmox|
|Web server|Apache (`httpd`)||
|PHP|8.3.33 (`php-fpm`)|Easy!Appointments terbaru membutuhkan PHP 8.2 atau lebih baru|
|Database|MariaDB|Kompatibel dengan MySQL|
|Aplikasi|Easy!Appointments **1.6.0**|Diinstal di `/var/www/html/ea`|

## 4\. Prasyarat

* Laptop dengan RAM yang cukup untuk VM Proxmox 4 GB (disarankan RAM laptop 8 GB atau lebih) dan ruang disk kosong minimal sekitar 60 GB.
* VMware Workstation Player 17 terpasang.
* File ISO **Proxmox VE** (unduh dari situs resmi Proxmox).
* Koneksi internet untuk mengunduh template AlmaLinux, paket, dan aplikasi.
* Semua password di dokumen ini adalah **placeholder**. Ganti dengan password milikmu sendiri, dan **jangan pernah meng-commit password asli** ke repositori.

\---

## 5\. Langkah Pembuatan

### 5.1 Menyiapkan VM Proxmox di VMware

1. Di VMware, pilih **Create a New Virtual Machine**, lalu **Installer disc image file (iso)** dan arahkan ke ISO Proxmox VE.
2. Guest OS: **Linux**, versi **Debian 12/13 64-bit**.
3. Atur perangkat keras VM:

|Pengaturan|Nilai|
|-|-|
|Memory|4 GB|
|Processors|2|
|Hard Disk (SCSI)|40 GB|
|Network Adapter|NAT|

4. Nyalakan VM, pilih **Install Proxmox VE (Graphical)**, lalu isi negara dan zona waktu (**Asia/Jakarta**), password `root`, alamat email, dan pengaturan jaringan manajemen.
5. Setelah selesai dan VM direstart, buka dashboard dari browser di laptop:

```
   https://<IP-PROXMOX>:8006
   ```

Login dengan **User** `root`, **Realm** `Linux PAM standard authentication`, dan password `root` yang dibuat saat instalasi. IP Proxmox ditampilkan di layar konsol VM setelah booting.

> \\\\\\\*\\\\\\\*Catatan.\\\\\\\*\\\\\\\* Pesan \\\\\\\*No valid subscription\\\\\\\* dan error `401 Unauthorized` dari `enterprise.proxmox.com` saat `apt update` adalah hal biasa pada Proxmox tanpa langganan dan bisa diabaikan.
>
> \\\\\\\*\\\\\\\*Tip.\\\\\\\*\\\\\\\* Konsol VMware tidak mendukung paste. Gunakan \\\\\\\*\\\\\\\*Node → Shell\\\\\\\*\\\\\\\* di dashboard (paste dengan `Ctrl+Shift+V`) atau SSH ke Proxmox.

### 5.2 Membuat Container AlmaLinux (CT100)

**1. Unduh template AlmaLinux.** Di dashboard: **Node `proxmox` → storage `local` → CT Templates → Templates**, cari `almalinux`, pilih template yang tersedia, lalu klik **Download**.

Alternatif lewat Shell:

```bash
pveam update
pveam available | grep -i almalinux
pveam download local <NAMA-TEMPLATE-DARI-DAFTAR>
```

**2. Buat container.** Klik **Create CT** di pojok kanan atas, lalu isi wizard berikut (nilai bisa disesuaikan):

|Tab|Isi|
|-|-|
|General|CT ID `100`, Hostname (misalnya `webserver-01`), Password root container|
|Template|Template AlmaLinux yang tadi diunduh|
|Disks|Storage `local-lvm`, ukuran 8 GiB|
|CPU|1 sampai 2 core|
|Memory|1024 sampai 2048 MB|
|Network|Bridge `vmbr0`, IPv4 **DHCP**|
|DNS|Biarkan default|

Pada tab **Confirm**, centang **Start after created**, lalu klik **Finish**.





![Screenshot SS-01](./Images/SS-01.png)

**3. Masuk dan cek container.** Buka **CT100 → Console**, login sebagai `root` dengan password yang dibuat di wizard, lalu:

```bash
cat /etc/os-release
ip -4 addr show eth0
dnf update -y
```

Catat IP container (contoh dalam dokumen ini: `192.168.206.138`). IP ini dipakai di langkah selanjutnya.





![Screenshot SS-02](./Images/SS-02.png)

> \\\\\\\*\\\\\\\*Catatan.\\\\\\\*\\\\\\\* IP dari DHCP bisa berubah. Kalau IP container berubah, `BASE\\\\\\\_URL` di `config.php` harus ikut diganti (lihat \\\\\\\[Troubleshooting](#7-troubleshooting)).

**4. Agar container menyala otomatis** setiap VM Proxmox hidup, jalankan di Shell Proxmox:

```bash
pct set 100 --onboot 1
```

> Kalau login console CT100 ditolak, masuk tanpa password dari Shell Proxmox dengan `pct enter 100`, lalu ganti password dengan `passwd`.

### 5.3 Memasang Apache, MariaDB, dan PHP

Semua perintah berikut dijalankan **di dalam CT100** sebagai `root`.

```bash
dnf update -y
dnf install -y httpd mariadb-server unzip wget curl
```

**AlmaLinux 9** hanya menyediakan PHP versi lama secara bawaan, jadi aktifkan dulu modul PHP 8.2. **AlmaLinux 10** menyertakan PHP yang cukup baru (8.3), jadi lewati dua baris ini:

```bash
dnf module reset php -y
dnf module enable php:8.2 -y
```

Pasang PHP dan ekstensinya:

```bash
dnf install -y php php-fpm php-cli php-mysqlnd php-gd php-mbstring php-xml
php -v
php -m | grep -Ei 'curl|fileinfo|gd|json|mbstring|simplexml|openssl|pdo|mysql'
```

Hasil yang diharapkan: versi PHP **8.2 atau lebih baru** (di proyek ini 8.3.33), dan daftar ekstensi berikut muncul:

```
curl  fileinfo  gd  json  mbstring  mysqli  mysqlnd  openssl  PDO  pdo\\\\\\\_mysql  SimpleXML
```



![Screenshot SS-03](./Images/SS-03.png)

### 5.4 Menjalankan Service dan Mengamankan MariaDB

```bash
systemctl enable --now httpd mariadb php-fpm
systemctl status httpd mariadb php-fpm --no-pager
mysql\\\\\\\_secure\\\\\\\_installation
```

Ketiga service harus berstatus `active (running)`. Jawaban untuk `mysql\\\\\\\_secure\\\\\\\_installation`:

|Pertanyaan|Jawaban|
|-|-|
|Enter current password for root|Enter (masih kosong)|
|Switch to unix\_socket authentication?|`n`|
|Change the root password?|`Y`, lalu isi password root MariaDB dan **catat**|
|Remove anonymous users?|`Y`|
|Disallow root login remotely?|`Y`|
|Remove test database?|`Y`|
|Reload privilege tables now?|`Y`|





![Screenshot SS-04](./Images/SS-04.png)

### 5.5 Membuat Database dan User

```bash
mysql -u root -p
```

Di prompt MariaDB:

```sql
CREATE DATABASE easyappointments CHARACTER SET utf8mb4 COLLATE utf8mb4\\\\\\\_unicode\\\\\\\_ci;
CREATE USER 'eauser'@'localhost' IDENTIFIED BY 'GANTI\\\\\\\_DENGAN\\\\\\\_PASSWORD\\\\\\\_KUAT';
GRANT ALL PRIVILEGES ON easyappointments.\\\\\\\* TO 'eauser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Ganti `GANTI\\\\\\\_DENGAN\\\\\\\_PASSWORD\\\\\\\_KUAT` dengan password milikmu. Hindari tanda petik `'` dan garis miring terbalik `\\\\\\\\` di dalam password. Uji login user tersebut:

```bash
mysql -u eauser -p easyappointments
```

Kalau berhasil masuk ke prompt `MariaDB \\\\\\\[easyappointments]>`, ketik `EXIT;`.

### 5.6 Mengunduh Easy!Appointments

Versi yang diuji adalah **1.6.0**:

```bash
mkdir -p /var/www/html/ea \\\\\\\&\\\\\\\& cd /var/www/html/ea
wget -O ea.zip "https://github.com/alextselegidis/easyappointments/releases/download/1.6.0/easyappointments-1.6.0.zip"
unzip ea.zip \\\\\\\&\\\\\\\& rm ea.zip
ls
```

Untuk mengambil versi terbaru, lihat URL rilisnya dengan:

```bash
curl -s https://api.github.com/repos/alextselegidis/easyappointments/releases/latest | grep browser\\\\\\\_download\\\\\\\_url
```

Hasil `ls` yang benar menampilkan file langsung di `/var/www/html/ea`:

```
application  assets  CHANGELOG.md  composer.json  config-sample.php  index.php  LICENSE  README.md  storage  system  vendor
```

Kalau file masuk ke subfolder, pindahkan isinya ke `/var/www/html/ea`.

### 5.7 Mengatur config.php

```bash
cp config-sample.php config.php
grep -n "BASE\\\\\\\_URL =\\\\\\\\|DB\\\\\\\_" config.php
vi config.php
```

Ubah lima nilai berikut (nomor baris pada versi 1.6.0):

|Baris|Nilai awal|Ubah menjadi|
|-|-|-|
|33|`const BASE\\\\\\\_URL = 'http://localhost';`|`const BASE\\\\\\\_URL = 'http://192.168.206.138/ea';`|
|41|`const DB\\\\\\\_HOST = 'mysql';`|`const DB\\\\\\\_HOST = 'localhost';`|
|42|`const DB\\\\\\\_NAME = 'easyappointments';`|Tidak diubah|
|43|`const DB\\\\\\\_USERNAME = 'user';`|`const DB\\\\\\\_USERNAME = 'eauser';`|
|44|`const DB\\\\\\\_PASSWORD = 'password';`|`const DB\\\\\\\_PASSWORD = 'GANTI\\\\\\\_DENGAN\\\\\\\_PASSWORD\\\\\\\_KUAT';`|

Keterangan:

* `BASE\\\\\\\_URL` memakai **IP container** (dari langkah 5.2), tanpa garis miring di akhir.
* `DB\\\\\\\_HOST` harus `localhost`. Nilai `mysql` di file contoh adalah nama host untuk Docker.

Cara memakai `vi`: tekan `i` untuk mengetik, ubah nilainya (tanda petik dan titik koma tetap ada), tekan `Esc`, lalu ketik `:wq` dan Enter untuk menyimpan.

### 5.8 Hak Akses dan Restart Service

```bash
chown -R apache:apache /var/www/html/ea
chmod -R 775 /var/www/html/ea/storage
systemctl restart httpd php-fpm
```

### 5.9 Instalasi lewat Browser

Buka dari browser di laptop:

```
http://192.168.206.138/ea
```

Ikuti wizard instalasi dan isi kolom-kolomnya:

|Kolom|Isi (contoh)|
|-|-|
|Company Name|`Klinik Mata Netra Prima`|
|Company Email|`admin@netraprima.local`|
|Company Link|`http://192.168.206.138/ea`|
|Akun admin (nama, email, username)|Sesuai kebutuhan|
|Password dan Retype Password|Minimal 8 karakter, **ketik manual** (jangan ditempel), lalu catat|

Semua isian ini bisa diubah lagi nanti lewat menu **Settings**.

Halaman login backend: `http://192.168.206.138/ea/index.php/login`.

### 5.10 Mengisi Data Awal

#### a. Layanan (menu *Services*)

Isi minimal kolom bertanda bintang (`\\\\\\\*`). Contoh tiga layanan:

|Name|Duration (menit)|Price|Currency|Slot Interval (menit)|Attendants Number|
|-|-|-|-|-|-|
|Pemeriksaan Mata Umum|30|100000|IDR|30|1|
|Konsultasi Mata Minus/Plus|30|100000|IDR|30|1|
|Pemeriksaan Mata Anak|45|150000|IDR|45|1|

Kolom **Hide From Public** **jangan dicentang**, karena layanan yang disembunyikan tidak muncul di halaman booking. Kolom **Providers** boleh dikosongkan dulu, karena hubungan layanan dan dokter bisa diatur dari sisi dokter.

#### b. Dokter (menu *Users → Providers*)

Contoh isi form dokter pertama:

|Kolom|Isi|
|-|-|
|First Name / Last Name|`Rina` / `Wijaya`|
|Email|`rina@netraprima.local`|
|Username|`drrina`|
|Password / Retype|Password sementara, ketik manual|
|Calendar|`Default`|
|Language|`English`|
|**Timezone**|**`Jakarta (+7:00)`**|
|Hide From Public|Tidak dicentang|
|Receive Notifications|Tidak dicentang (SMTP belum diatur)|
|Services|**Centang** semua layanan yang ditangani dokter ini|

**Timezone wajib diganti** dari `UTC` ke `Jakarta (+7:00)`, kalau tidak jam di kalender bergeser 7 jam dari waktu WIB. Dokter yang tidak mencentang layanan tidak akan muncul di halaman booking.

Atur **Working Plan** (jam kerja) tiap dokter. Contoh agar jadwal kedua dokter berbeda:

|Dokter|Hari|Jam kerja|Istirahat|
|-|-|-|-|
|dr. Rina Wijaya (`drrina`)|Senin sampai Jumat|09:00 sampai 16:00|12:00 sampai 13:00|
|dr. Budi Santoso (`drbudi`)|Senin sampai Jumat|12:00 sampai 19:00|15:00 sampai 16:00|

Simpan dokter terlebih dahulu, lalu cek bahwa jam kerja tersimpan. Pada sebagian versi, bagian jam kerja baru tampil setelah dokter tersimpan.

### 5.11 Pengujian

**1. Booking sebagai pasien.** Buka `http://192.168.206.138/ea` di jendela Incognito, lalu: pilih layanan → pilih dokter → pilih tanggal dan jam → isi data pasien → konfirmasi.

![Screenshot SS-05](./Images/SS-05.png)





![Screenshot SS-06](./Images/SS-06.png)

**2. Cek di dashboard admin.** Menu **Calendar** menampilkan janji tadi pada tanggal dan jam yang dipilih. Menu **Customers** menampilkan nama pasien secara otomatis.





![Screenshot SS-07](./Images/SS-07.png)

**3. Login sebagai dokter.** Buka jendela Incognito, login ke halaman backend dengan akun dokter (misalnya `drrina`). Kalendernya hanya menampilkan janji milik dokter tersebut, sedangkan admin melihat semuanya.

**4. Cek data di database.** Di dalam CT100:

```bash
mysql -u eauser -p easyappointments -e "SHOW TABLES;"
mysql -u eauser -p easyappointments -e "SELECT id, start\\\\\\\_datetime, end\\\\\\\_datetime FROM ea\\\\\\\_appointments;"
```

Tabel janji umumnya bernama `ea\\\\\\\_appointments`. Kalau namanya berbeda, pakai nama dari hasil `SHOW TABLES`.





![Screenshot SS-08](./Images/SS-08.png)

\---

## 6\. Checklist Akhir

* \[ ] Dashboard Proxmox bisa dibuka (`https://<IP-PROXMOX>:8006`)
* \[ ] CT100 berstatus `running` dan IP-nya sudah dicatat
* \[ ] `php -v` menunjukkan PHP 8.2 atau lebih baru, dan semua ekstensi PHP tersedia
* \[ ] `httpd`, `mariadb`, dan `php-fpm` berstatus `active (running)`
* \[ ] `BASE\\\\\\\_URL` di `config.php` sama dengan IP container
* \[ ] Halaman `http://<IP-CT100>/ea` terbuka dan wizard instalasi selesai
* \[ ] Layanan, dokter (Timezone `Jakarta`), dan jam kerja sudah diisi
* \[ ] Booking uji coba berhasil muncul di Calendar dan Customers
* \[ ] Login dokter dan login admin sudah diuji
* \[ ] Semua password default sudah diganti, dan tidak ada password asli di repositori

## 7\. Troubleshooting

|Masalah|Penyebab dan solusi|
|-|-|
|Login console CT100 ditolak|Dari Shell Proxmox: `pct enter 100`, lalu `passwd`. Pakai password tanpa karakter khusus dulu, karena beda layout keyboard di konsol web bisa salah baca|
|Tidak bisa paste di konsol VMware|Pakai **Node → Shell** di dashboard (`Ctrl+Shift+V`) atau SSH|
|`apt update` Proxmox error `401 Unauthorized`|Repository enterprise butuh langganan. Abaikan, atau nonaktifkan lewat **Node → Updates → Repositories**|
|Halaman `/ea` tidak terbuka|Cek `systemctl status httpd php-fpm mariadb`, `tail -n 30 /var/log/httpd/error\\\\\\\_log`, dan IP container. Jika firewalld terpasang: `firewall-cmd --permanent --add-service=http \\\\\\\&\\\\\\\& firewall-cmd --reload`. Jika `getenforce` menunjukkan `Enforcing`: `chcon -R -t httpd\\\\\\\_sys\\\\\\\_rw\\\\\\\_content\\\\\\\_t /var/www/html/ea`|
|Halaman tampil berantakan atau berpindah ke IP lama|IP container berubah. Ubah `BASE\\\\\\\_URL` di `config.php` ke IP baru|
|Installer menolak prasyarat|Versi PHP di bawah 8.2 atau ada ekstensi PHP yang kurang. Ulangi bagian 5.3|
|Password dan Retype ditolak di wizard|Pastikan minimal 8 karakter, ketik manual, dan kolom nama, username, dan email terisi|
|Tidak ada jam yang tersedia saat booking|Cek Working Plan dokter, Timezone dokter (`Jakarta`), centang layanan di form dokter, dan **Hide From Public** tidak dicentang|
|Jam di kalender bergeser 7 jam|Timezone dokter masih `UTC`. Ganti ke `Jakarta (+7:00)`|
|Email konfirmasi tidak sampai|SMTP belum dikonfigurasi. Pesan "email sent" bawaan aplikasi tetap muncul, tetapi emailnya tidak terkirim|
|URL tanpa `index.php` memberi 404|`AllowOverride` Apache bernilai `None`. Cukup pakai alamat berbentuk `/ea/index.php/...`|
|Container tidak menyala setelah VM Proxmox restart|Aktifkan `pct set 100 --onboot 1`, atau nyalakan manual dengan `pct start 100`|

## 8\. Batasan

* Akses hanya dari jaringan NAT VMware (laptop tempat VM berjalan). Perangkat lain di jaringan yang sama tidak bisa membuka alamat `192.168.206.x`.
* Belum memakai HTTPS.
* Pengiriman email (SMTP) belum dikonfigurasi.
* Alamat IP container diperoleh dari DHCP dan bisa berubah. Atur IP statis pada tab **Network** container kalau ingin tetap.

## 9\. Struktur Repositori

```
.
├── README.md
└── docs/
    └── images/
        ├── ss-01-proxmox-ct100.png
        ├── ss-02-ct100-console.png
        ├── ss-03-php-check.png
        ├── ss-04-services-active.png
        ├── ss-05-booking-page.png
        ├── ss-06-booking-success.png
        ├── ss-07-calendar.png
        └── ss-08-db-check.png
```

## 10\. Lisensi dan Kredit

* **Easy!Appointments** adalah proyek open source oleh Alex Tselegidis ([https://github.com/alextselegidis/easyappointments](https://github.com/alextselegidis/easyappointments)). Lihat file `LICENSE` pada rilisnya untuk ketentuan lisensi.
* Proxmox VE, AlmaLinux, Apache, PHP, dan MariaDB adalah perangkat lunak open source masing-masing pemiliknya.
* Dokumentasi ini dibuat oleh **\[NAMA ANDA]** sebagai dokumentasi tugas.

