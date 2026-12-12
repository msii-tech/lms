# MSII TECH For Edu — versi GitHub

Aplikasi ini berjalan sebagai situs statis (GitHub Pages). Semua data disimpan di repositori GitHub Anda:

| Isi | Lokasi di repo |
|---|---|
| Pengguna (username + sandi ter-hash), materi, kuis, tugas, nilai, chat | `data/db.json` |
| Berkas unggahan: PDF, HTML, gambar, video, dokumen | `uploads/` |
| Aplikasi | `index.html` |

## 1. Buat repositori
1. Masuk ke github.com → **New repository**. Nama bebas, misalnya `msii-tech`.
2. Pilih **Public** (GitHub Pages gratis memerlukan repo publik; lihat bagian Keamanan).
3. Klik **Create repository**.

## 2. Unggah isi folder ini
1. Ekstrak zip. Di halaman repo klik **Add file → Upload files**.
2. Seret **isi** folder (bukan foldernya): `index.html`, folder `data`, folder `uploads`, dan `README.md`.
3. Klik **Commit changes**.

## 3. Aktifkan GitHub Pages
1. Di repo: **Settings → Pages**.
2. **Build and deployment → Source: Deploy from a branch**.
3. **Branch: `main`**, folder **`/ (root)`** → **Save**.
4. Tunggu 1–2 menit. Alamatnya: `https://USERNAME.github.io/NAMA-REPO/`

## 4. Buat token akses (agar aplikasi bisa menyimpan data)
1. GitHub → foto profil → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Token name: `msii-tech`. Expiration: pilih (misalnya 90 hari atau 1 tahun).
3. **Repository access → Only select repositories** → pilih repo `msii-tech`.
4. **Permissions → Repository permissions → Contents → Read and write**.
5. **Generate token**, lalu salin (diawali `github_pat_`). Token hanya tampil sekali.

## 5. Sambungkan di aplikasi
1. Buka alamat Pages. Pemilik dan nama repo terisi otomatis.
2. Di layar masuk, buka **⚙ Sambungan GitHub**, tempel token, klik **Simpan & muat ulang**.
3. Masuk dengan akun awal: `admin/admin`, `guru/guru`, `siswa/siswa`. **Segera ganti sandi** (menu profil) atau buat akun baru lewat menu Pengguna.
4. Token harus dimasukkan sekali di tiap perangkat yang ingin menyimpan data (guru dan siswa). Bagikan lewat jalur pribadi, jangan ditulis di tempat publik.
5. Jika branch utama repo Anda bernama `master`, ubah kolom Branch di ⚙.

## Cara kerja
- Tambah materi/kuis/tugas dengan berkas → berkas dikirim ke folder `uploads/`, datanya dicatat di `data/db.json`.
- Perangkat lain memuat ulang data otomatis setiap ±60 detik (jika token terisi).
- Jika dua orang menyimpan hampir bersamaan, aplikasi menggabungkan perubahan secara otomatis.
- Materi tampil sesuai jenisnya: PDF di penampil, HTML interaktif di bingkai terisolasi, gambar, video/audio dengan kontrol putar.

## Kuis interaktif dari paket CSV (setup oleh guru)
**Guru (sekali setup per kuis):**
1. Menu **Kuis** → isi judul → pilih file **paket soal `.csv`** → **Simpan paket soal**.
   Template: tombol **⬇ Template CSV** di form, atau `contoh/template-kuis.csv`.
2. Aplikasi memeriksa CSV, lalu menyimpan ke folder `uploads/`:
   - file `.csv` (paket soal asli, bisa diunduh lagi lewat tombol **📄 CSV**), dan
   - file `.html` kuis interaktif yang sudah memuat soalnya.
3. Data kuis (judul, jumlah soal, kategori, lokasi berkas) dicatat di `data/db.json`.

**Siswa:** menu **Kuis** → pilih kuis → **▶ Kerjakan**. Soal langsung siap, tanpa mengunggah apa pun.
Skor, jumlah benar/salah, dan ringkasan per kategori otomatis tersimpan ke `data/db.json`
(tampil di menu **Nilai** siswa dan **Penilaian** guru). Syarat: siswa login dan token GitHub terisi di perangkatnya.
Guru yang membuka kuis hanya melihat pratinjau, skornya tidak disimpan.

Format kolom CSV: `kategori,tipe,pertanyaan,opsi_a,opsi_b,opsi_c,opsi_d,kunci,pembahasan` (baris berawalan `#` diabaikan).
Untuk mengganti soal: hapus kuis lalu buat ulang dengan CSV baru (berkas lama tetap ada di `uploads/` dan bisa dihapus manual dari GitHub).

## Batas dan keamanan (penting)
- **Repo publik berarti `data/db.json` dan semua berkas di `uploads/` dapat dibaca siapa saja yang tahu alamatnya.** Sandi disimpan sebagai hash PBKDF2 bersalt, bukan teks asli, tetapi jangan unggah materi rahasia atau data pribadi siswa.
- Token memberi akses tulis ke repo. Siapa pun yang memegangnya secara teknis bisa mengubah data. Cocok untuk kelas/sekolah kecil, bukan untuk data sensitif.
- Repo **private** bisa dipakai jika situs dihosting di tempat lain (atau akun GitHub berbayar yang mendukung Pages privat); isi alamat repo dan token di ⚙.
- Ukuran berkas disarankan di bawah 25 MB (maksimum aplikasi 50 MB). Kompres video sebelum diunggah.
- GitHub API dibatasi sekitar 5.000 permintaan per jam per token. Untuk puluhan pengguna aktif sekaligus, sebaiknya pakai backend sungguhan.
