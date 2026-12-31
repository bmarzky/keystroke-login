# Keystroke Login

Sistem login yang mengenali pengguna dari ritme ketikannya. Selain password, sistem memeriksa berapa lama setiap tombol ditekan dan jeda antartombol, sehingga password yang benar tetap bisa ditolak bila diketik orang lain dengan pola yang berbeda.

Pola ketikan dinilai dengan jarak Mahalanobis dan One-Class SVM.

## Fitur

- Verifikasi dua lapis: password (bcrypt) dan pola ketikan
- Ambang batas yang menyesuaikan jumlah sampel pengguna
- Deteksi replay: rekaman ketikan yang sama persis dengan data lama ditolak
- Pelatihan ulang model secara otomatis di latar belakang
- Dashboard berisi statistik ketikan dan riwayat login
- Panduan interaktif untuk pengguna baru
- Perlindungan CSRF pada semua form

## Cara kerja

1. Browser merekam waktu tekan dan waktu lepas setiap tombol saat password diketik.
2. Server memeriksa password, lalu memeriksa kemungkinan replay.
3. Data ketikan dibersihkan dari pencilan dengan metode IQR Tukey dan diubah menjadi 16 fitur.
4. Jarak Mahalanobis dan One-Class SVM menilai kemiripannya dengan riwayat pengguna.
5. Kedua nilai digabung menjadi keputusan akhir: diterima atau ditolak.

### Fitur ketikan

| Kelompok | Isi | Jumlah |
|---|---|---|
| Dwell | Lama tombol ditekan | 3 |
| Flight | Jeda dari lepas tombol ke tombol berikutnya | 3 |
| Down-to-down | Jeda antarawal penekanan | 3 |
| Up-to-up | Jeda antarpelepasan | 3 |
| Trigraf | Waktu untuk tiga tombol berurutan | 2 |
| Jitter | Ketidakteraturan ketikan | 1 |
| Kecepatan | Karakter per menit | 1 |

Setiap kelompok pada empat baris pertama menghasilkan median, simpangan baku, dan rasio ritme.

### Pelatihan model

Model pertama dilatih setelah tersedia 15 sampel. Sesudahnya, model dilatih ulang setiap 10 sampel baru atau saat skor login sangat tinggi. Tiga versi model terakhir disimpan.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Backend | Python, Flask |
| Analisis | NumPy, scikit-learn |
| Database | MySQL atau MariaDB |
| Frontend | HTML, CSS, JavaScript, Driver.js |

## Instalasi

Perlu Python 3 dan MySQL atau MariaDB (misalnya lewat XAMPP).

1. Unduh kode dan pasang dependensi:

   ```powershell
   git clone https://github.com/bmarzky/keystroke-login.git
   cd keystroke-login
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Buat database `keystroke_db`, lalu impor `src/database/keystroke.sql`.

3. Buat file `.env`:

   ```env
   SECRET_KEY=isi-dengan-teks-acak-yang-panjang
   DB_HOST=localhost
   DB_USER=root
   DB_PASS=
   DB_NAME=keystroke_db
   ```

   Tanpa `SECRET_KEY`, aplikasi memakai kunci acak dan semua sesi berakhir saat server dimulai ulang.

4. Jalankan aplikasi dan buka `http://localhost:8000`:

   ```powershell
   python app.py
   ```

Pengaturan opsional: `FLASK_DEBUG=1` untuk mode debug dan `REPLAY_EPSILON` untuk kepekaan deteksi replay.

## Struktur proyek

```text
keystroke-login/
├── app.py                Rute aplikasi dan pelatihan di latar belakang
├── src/
│   ├── engine/
│   │   ├── core.py       Penggabungan skor dan keputusan akhir
│   │   ├── extractors/   Pengolahan data ketikan menjadi fitur
│   │   ├── gates/        Batas statistik dan jarak Mahalanobis
│   │   └── ml/           One-Class SVM dan pelatihannya
│   ├── services/         Verifikasi, deteksi replay, statistik
│   ├── models/           Akses tabel database
│   ├── config/           Koneksi database
│   └── database/         Skema SQL
├── static/               CSS, JavaScript, panduan interaktif
└── templates/            Halaman login, registrasi, dashboard
```

Folder `models/` dan `logs/` dibuat otomatis saat aplikasi berjalan.

## Batasan

- Proyek ini dibuat untuk penelitian dan pembelajaran, belum diaudit untuk penggunaan produksi.
- Pola ketikan dapat berubah karena keyboard, cedera, atau kelelahan, sehingga pengguna sah bisa tertolak.

## Lisensi

MIT. Lihat [LICENSE](LICENSE).
