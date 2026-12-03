# SAW Guru — prototype penelitian

Aplikasi lokal untuk mendukung evaluasi guru SD berbasis kriteria dan metode Simple Additive Weighting (SAW). Hasilnya adalah rekomendasi berdasarkan parameter penelitian, bukan keputusan mutlak tentang kualitas seorang guru.

Diagram use case aplikasi tersedia dalam format [SVG](docs/use-case-diagram.svg) dan sumber [PlantUML](docs/use-case-diagram.puml). Flowchart alur proses SAW tersedia dalam format [SVG](docs/flowchart-saw.svg) dan sumber [PlantUML](docs/flowchart-saw.puml).

Paket [Black Box Testing dan UAT](Dokumen_Black_Box_Testing_dan_UAT_SAW_Guru.docx) memuat 50 kasus black-box, 15 skenario UAT, hasil smoke test yang telah dijalankan, dan formulir pencatatan/persetujuan pengguna. UAT manual belum dianggap selesai sebelum dieksekusi dan disetujui pemangku kepentingan.

## Prasyarat

- PHP 8.2 atau lebih baru.
- Ekstensi PHP: `pdo_sqlite`, `sqlite3`, `zip`, `xmlreader`, `simplexml`, dan `xmlwriter`.
- Workbook `.xlsx` dengan kolom `kd_guru_an`, `ACH`, `AKC`, `PBR`, `PGP`, dan `ITB`.

## Menyiapkan dataset dan menjalankan

Dataset sumber tidak diedit. Untuk memuat workbook yang disediakan pada komputer lokal:

```powershell
New-Item -ItemType Directory -Force storage\app\datasets
Copy-Item C:\Users\HP\Downloads\kandidat_saw_evaluasi_guru_sdmi.xlsx storage\app\datasets\kandidat_saw_evaluasi_guru_sdmi.xlsx
php -d memory_limit=512M bin\import-dataset.php
php -d upload_max_filesize=50M -d post_max_size=52M -S 127.0.0.1:8080 router.php
```

Buka `http://127.0.0.1:8080`. Di Laragon, document root Apache dapat diarahkan ke folder `public`. Impor workbook lain juga tersedia dari tombol **Impor dataset**. Database SQLite dan salinan workbook tersimpan lokal di `storage/app` dan dikecualikan dari kontrol versi.

## Metode dan reproducibility

- Dataset diimpor dengan streaming dari worksheet XLSX; kolom, nilai numerik, ID, duplikasi, dan rentang 0–100 divalidasi. Satu baris dengan ID kosong, ID duplikat, tipe nonnumerik, atau nilai di luar rentang akan menggagalkan impor dan membatalkan transaksi.
- Nilai hilang disimpan sebagai `NULL`. Complete Case mengecualikan alternatif tidak lengkap hanya dari perhitungan/ranking; Median Imputation menggunakan median setiap kolom dari nilai tersedia. Dataset sumber tetap tersimpan tanpa perubahan.
- Bobot awal 20% per kriteria. Skenario sensitivitas menaikkan satu bobot (parameter awal 40%, dapat diatur) dan membagi sisa bobot secara merata ke empat kriteria lainnya. Bobot aktif wajib berjumlah 1.
- Semua kriteria awalnya Benefit. Cost memakai `min(x)/x` dan ditolak saat populasi analisis memiliki nilai nol karena rumus tersebut tidak terdefinisi untuk nol.
- Skor sama diurutkan berdasarkan `kd_guru_an` secara biner. SHA-256 dataset, waktu pemrosesan UTC, sheet, tipe kriteria, bobot, dan strategi missing values dicantumkan pada laporan.
- Kendall Tau dihitung atas seluruh pasangan alternatif dengan inversi peringkat; Spearman, rank displacement, dan overlap Top 5/10/20 dibandingkan terhadap baseline.
- Ekspor laporan Excel berisi parameter, dataset cleaning, matriks keputusan, matriks normalisasi, bobot, skor/ranking, sensitivitas, dan missing values. Ekspor PDF menggunakan fungsi cetak browser.

## Performa lokal

- Pagination membaca ranking berdasarkan indeks skenario/rank tanpa menggabungkan view ranking untuk setiap baris.
- Statistik normalisasi dihitung sekali dan digunakan bersama oleh semua skenario; median imputasi dan metrik perbandingan strategi dicache berdasarkan hash dataset dan parameter.
- Router PHP bawaan mengompresi HTML/CSS/JavaScript yang didukung gzip serta menyimpan aset statis di cache browser selama 5 menit.

## Codebook

Workbook yang tersedia hanya berisi sheet `Matriks_Kandidat`; codebook definisi indikator tidak tersedia. Antarmuka karenanya menampilkan “Data tidak tersedia — codebook indikator tidak disertakan” dan tidak menafsirkan definisi ACH, AKC, PBR, PGP, atau ITB.

## Pengujian

```powershell
php tests\run.php
php -l public\api.php
```

## Deployment Vercel + Neon

Deployment Vercel memakai Container Runtime (Beta) melalui `Dockerfile.vercel` dan Neon PostgreSQL untuk penyimpanan persisten. File `Dockerfile.vercel` secara eksplisit memilih preset Container; `Dockerfile` tetap digunakan untuk build lokal. SQLite lokal tetap dipakai saat `DATABASE_URL` tidak diatur.

1. Hubungkan repository ke Vercel. Pastikan **Framework Preset** project adalah **Container**; `Dockerfile.vercel` pada root repository juga menandai deployment untuk preset Container.
2. Tambahkan Neon melalui Vercel Marketplace. Atur `DATABASE_URL` memakai connection string PostgreSQL pooled Neon untuk environment Production (dan Preview bila diperlukan).
3. Atur environment `APP_STORAGE_DIR=/tmp/saw-app`, `APP_READ_ONLY=true`, dan `APP_REQUIRE_POSTGRES=true`. Jangan menambahkan connection string atau file dataset ke Git.
4. Deploy. Build sengaja tidak menyertakan SQLite lokal, workbook, dokumen penelitian, atau hasil ekspor. Jika database belum diisi, aplikasi menampilkan data belum tersedia.
5. Isi Neon dari komputer Anda setelah deployment: letakkan workbook di `storage\app\datasets\kandidat_saw_evaluasi_guru_sdmi.xlsx`, pastikan PHP lokal memiliki ekstensi `pdo_pgsql`, lalu jalankan:

   ```powershell
   $secureUrl = Read-Host "Masukkan pooled DATABASE_URL Neon" -AsSecureString
   try {
       $env:APP_REQUIRE_POSTGRES = 'true'
       $env:APP_NEON_ENDPOINT_OPTION = 'true'
       $env:DATABASE_URL = ([System.Net.NetworkCredential]::new('', $secureUrl)).Password
       php -d memory_limit=512M bin\import-dataset.php
   } finally {
       Remove-Item Env:DATABASE_URL -ErrorAction SilentlyContinue
       Remove-Item Env:APP_REQUIRE_POSTGRES -ErrorAction SilentlyContinue
       Remove-Item Env:APP_NEON_ENDPOINT_OPTION -ErrorAction SilentlyContinue
       $secureUrl.Dispose()
   }
   ```

   `APP_NEON_ENDPOINT_OPTION=true` diperlukan untuk client `libpq` lama seperti Laragon; Vercel memakai SNI dan harus membiarkannya `false`. Perintah ini mengirim baris dataset langsung dari komputer Anda ke database Neon dalam transaksi. Jangan membagikan nilai `DATABASE_URL`. Impor mengosongkan data aplikasi yang sudah ada pada database tujuan sebelum memuat dataset baru; gunakan database Neon khusus untuk aplikasi ini.
6. Buka kembali deployment. Ranking dan analisis akan dihitung dari dataset yang tersimpan di Neon. API publik menolak impor dan perubahan pengaturan; cache perhitungan internal tetap dapat ditulis ke database.

Folder penyimpanan di Vercel diarahkan ke `/tmp` dan bersifat sementara; karena itu file persisten disimpan di Neon, bukan filesystem container. Pastikan Anda berwenang memproses dan mempublikasikan ID/data guru sebelum memilih akses publik. Dataset yang diimpor akan tersedia melalui halaman dan API baca aplikasi.

### Menjalankan container secara lokal

Jika Docker tersedia, image yang sama dapat diuji dengan `docker build -t saw-guru .`. Tetapkan `DATABASE_URL` secara lokal dan jalankan container pada port 8080 untuk uji integrasi; jangan pernah menaruh kredensial pada Dockerfile atau commit ke repository. Uji deployment PostgreSQL membutuhkan ekstensi `pdo_pgsql` dan database yang dapat dijangkau.
