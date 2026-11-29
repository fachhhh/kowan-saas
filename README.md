# SaaS Manajemen Produk Multitenant

Dokumentasi ini menjelaskan implementasi yang tersedia di repositori. Bagian “Pengembangan lanjutan” berisi usulan; komponen yang belum ada di kode ditandai secara eksplisit.

## Ringkasan proyek

Aplikasi web Django ini mendukung pendaftaran tenant, autentikasi pengguna, dan pengelolaan produk. Model `Tenant`, `User`, dan `Product` berada dalam aplikasi Django `core`; produk dan pengguna dihubungkan ke tenant melalui foreign key. View produk memfilter data berdasarkan tenant pengguna yang sedang login.

## Pilihan teknologi dan alasannya

- **Django dan Python** menjadi fondasi aplikasi. Implementasi memakai autentikasi, ORM, formulir, class-based views untuk CRUD produk, dan Django Admin.
- **PostgreSQL** digunakan sebagai basis data pada konfigurasi Docker Compose melalui image `postgres:16-alpine`. Jika `DB_HOST` tidak disetel, konfigurasi Django menggunakan **SQLite**, sehingga aplikasi dapat dijalankan secara lokal tanpa layanan PostgreSQL.
- **Docker Compose** mengatur tiga layanan: PostgreSQL (`db`), aplikasi web (`web`), dan reverse proxy (`caddy`). Data PostgreSQL disimpan pada named volume `pgdata`.
- **Gunicorn** menjalankan aplikasi WSGI di container web dengan dua worker. Dockerfile menggunakan image dasar Python 3.12.
- **Caddy** meneruskan permintaan untuk host `kowan-saas.duckdns.org` ke `web:8000`, sebagaimana dikonfigurasikan dalam `Caddyfile`.
- **Bootstrap 5.3.3** digunakan oleh template melalui CDN. `BootstrapMixin` memberi kelas CSS pada field formulir Django.
- **boto3** digunakan oleh view ekspor untuk memanggil AWS Lambda secara sinkron. Data yang dikirim dibatasi ke produk tenant pengguna yang sedang login; view mengharapkan URL pada respons Lambda, lalu mengarahkan pengguna ke URL tersebut.

## Struktur proyek

```text
config/                 Pengaturan Django, URL, WSGI, dan ASGI
core/                   Model, formulir, view, URL, admin, test, dan migrasi
templates/              Template halaman login, pendaftaran, dan produk
nginx/                  Berkas konfigurasi Nginx yang tidak dirujuk Docker Compose
Caddyfile               Konfigurasi reverse proxy Caddy
docker-compose.yml      Konfigurasi layanan db, web, dan caddy
dockerfile              Image aplikasi web
requirements.txt        Dependensi Python
.env.example            Contoh variabel lingkungan
```

## Model data

- **Tenant**: nama unik dan waktu pembuatan.
- **User**: model autentikasi Django kustom dengan foreign key tenant yang dapat kosong.
- **Product**: foreign key tenant, nama, harga dalam rupiah, stok, deskripsi, serta waktu pembuatan dan perubahan.

## Fitur dan URL

| Fitur | URL | Implementasi |
|---|---|---|
| Daftar produk | `/` | Menampilkan produk milik tenant pengguna |
| Tambah produk | `/produk/tambah/` | Tenant diisi dari pengguna yang login |
| Ubah produk | `/produk/<pk>/edit/` | Queryset dibatasi ke tenant pengguna |
| Hapus produk | `/produk/<pk>/hapus/` | Queryset dibatasi ke tenant pengguna |
| Ekspor produk | `/produk/ekspor/` | Hanya menerima POST dan memanggil Lambda |
| Pendaftaran tenant | `/register/` | Formulir membuat tenant dan pengguna |
| Login | `/login/` | Menggunakan autentikasi Django |
| Logout | `/logout/` | Form template mengirim permintaan POST |
| Admin | `/admin/` | Django Admin untuk model pengguna, tenant, dan produk |

Pendaftaran membuat tenant dan pengguna melalui form `RegisterTenantForm`. View pendaftaran membungkus penyimpanan pengguna dalam transaksi atomik. Dalam view produk, `TenantRequiredMixin` mewajibkan autentikasi dan membatasi queryset ke tenant pengguna. Karena objek tenant lain tidak masuk queryset, permintaan detail terhadap objek tersebut menghasilkan 404.

Akun tanpa tenant diarahkan ke Django Admin jika merupakan staff atau superuser; akun lain menerima respons 403. View ekspor juga menolak pengguna tanpa tenant dengan respons 403. Test di `core/tests.py` mencakup autentikasi, pembatasan daftar produk, akses lintas tenant, pembuatan produk, serta payload ekspor.

## Menjalankan aplikasi

### Lokal dengan SQLite

Jika `DB_HOST` tidak disetel, aplikasi menggunakan SQLite.

```bash
python -m venv venv
# Aktifkan virtual environment sesuai sistem operasi.
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
python manage.py test
```

### Dengan Docker Compose

Isi variabel yang diperlukan pada `.env` berdasarkan `.env.example`, lalu jalankan:

```bash
docker compose up -d --build
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py test
```

Compose mengatur `DB_HOST=db` untuk layanan web. Perintah startup layanan web menjalankan migrasi sebelum Gunicorn. Compose memublikasikan port 80 dan 443 dari layanan Caddy.

## Konfigurasi dan keamanan

`.env.example` mencantumkan `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, variabel koneksi basis data, `AWS_REGION`, dan `EXPORT_LAMBDA_NAME`. Pengaturan tersebut dibaca dari lingkungan. `SECRET_KEY` memiliki nilai fallback pengembangan di `config/settings.py` dan harus diganti dengan nilai rahasia yang kuat pada lingkungan produksi. Nilai bawaan `DEBUG` adalah `False`.

`.gitignore` mengecualikan `.env`, berkas `*.pem`, basis data lokal `db.sqlite3`, dan virtual environment. Jangan menyimpan kredensial atau rahasia di repositori.

## Integrasi AWS: status dalam repositori

Kode Django membaca `AWS_REGION` dan `EXPORT_LAMBDA_NAME`, lalu memanggil fungsi Lambda menggunakan boto3. Payload berisi ID dan nama tenant serta produk tenant tersebut. Jika pemanggilan atau respons gagal, view mencatat exception dan menampilkan pesan kegagalan.

Repositori **tidak** memuat kode fungsi Lambda, implementasi pembuatan CSV, konfigurasi bucket atau operasi S3, maupun konfigurasi IAM. Karena itu, pembuatan berkas di S3, format presigned URL, masa berlaku URL, dan penggunaan IAM role tidak dapat dipastikan dari kode yang tersedia. Tombol ekspor memerlukan fungsi Lambda dan kredensial AWS yang dapat digunakan pada lingkungan eksekusi.

## Keterbatasan dan pengembangan lanjutan

### Keterbatasan implementasi saat ini

- Isolasi tenant pada view produk bergantung pada filter queryset di tingkat aplikasi; repositori tidak menunjukkan kebijakan isolasi tenant di tingkat basis data.
- Django Admin mendaftarkan model pengguna, tenant, dan produk. Tidak ada pembatasan akses admin khusus per tenant di kode admin.
- Integrasi ekspor berhenti pada pemanggilan Lambda dan pengalihan ke URL dari respons. Handler Lambda dan proses S3 tidak tersedia di repositori.
- Tidak ada skrip atau penjadwal backup otomatis. Berkas `backup.sql` di root tidak mengimplementasikan proses backup terjadwal.
- Docker Compose mendefinisikan satu layanan web dan satu layanan basis data, tanpa konfigurasi penskalaan atau ketersediaan tinggi.
- `nginx/` masih ada di repositori, tetapi layanan reverse proxy pada Docker Compose menggunakan Caddy.
- Nilai fallback `SECRET_KEY` ditujukan untuk pengembangan dan tidak aman untuk produksi; pastikan lingkungan produksi menyediakan secret yang kuat.

### Usulan pengembangan lanjutan

Usulan berikut belum diimplementasikan:

1. Membaca `SECRET_KEY` dari lingkungan dan memastikan pengaturan produksi menetapkan `DEBUG=False`.
2. Menambahkan handler Lambda dan konfigurasi S3, lalu menguji proses ekspor serta bentuk respons yang dikonsumsi Django.
3. Menambahkan proses backup terjadwal dan menguji pemulihan dari hasil backup.
4. Memperluas test isolasi tenant untuk skenario melihat, mengubah, menghapus, dan mengekspor data tenant lain.
5. Mengevaluasi kebutuhan penskalaan, ketersediaan, dan isolasi tenant yang lebih kuat sebelum menambahkan layanan infrastruktur.
