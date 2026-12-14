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
4. Token cukup dimasukkan **sekali** (lihat bagian "Token otomatis" di bawah).
5. Jika branch utama repo Anda bernama `master`, ubah kolom Branch di ⚙.

## Cara kerja
- Tambah materi/kuis/tugas dengan berkas → berkas dikirim ke folder `uploads/`, datanya dicatat di `data/db.json`.
- Perangkat lain memuat ulang data otomatis setiap ±60 detik (jika token terisi).
- Jika dua orang menyimpan hampir bersamaan, aplikasi menggabungkan perubahan secara otomatis.
- Materi tampil sesuai jenisnya: PDF di penampil, HTML interaktif di bingkai terisolasi, gambar, video/audio dengan kontrol putar.

## Token otomatis (tanpa mengetik token setiap login)
1. **Sekali saja:** satu orang yang memegang token (biasanya admin) membuka layar masuk → **⚙ Sambungan GitHub** → tempel token → simpan, lalu masuk.
2. Saat itu aplikasi menyimpan token **terenkripsi (AES-GCM) dengan sandi akun tersebut** di `data/db.json`. Token asli tidak pernah ditulis di repo.
3. **Akun baru** yang dibuat admin saat token terisi otomatis mendapat token terenkripsi. Siswa/guru cukup login dengan username dan sandi; token terisi sendiri di perangkat mana pun.
4. Saat **keluar**, token dihapus dari perangkat (aman untuk komputer bersama) dan dipulihkan lagi saat login berikutnya.
5. **Akun lama** (belum punya token otomatis): admin menekan **Reset sandi** pada menu Pengguna (admin memilih sandi baru, token otomatis ikut terpasang), atau pengguna memasukkan token sekali lalu login.
6. Mengganti sandi sendiri (menu profil) atau reset oleh admin otomatis memperbarui token terenkripsi. Jika token GitHub diganti/kedaluwarsa, ulangi langkah 1 dan lakukan Reset sandi bila perlu.

## Siswa hanya melihat folder kelasnya
- Admin/guru memasukkan siswa ke folder lewat menu **Folder → 👥 Anggota** (centang siswa, atau Pilih semua), atau memilih folder saat admin menambah akun siswa.
- Siswa hanya melihat materi, kuis, dan tugas dari folder tempat ia terdaftar. Isi **tanpa folder** tampil sebagai **Umum** dan terlihat oleh semua siswa. Progres belajar dihitung dari isi yang terlihat saja.
- Siswa yang belum masuk folder manapun hanya melihat isi Umum dan diminta menghubungi guru/admin.
- Catatan: ini pembatas tampilan di aplikasi. Karena data tersimpan di repo, siswa yang paham teknis dan repo publik masih dapat membaca berkas mentahnya.

## Folder kelas / mata pelajaran
- **Guru** membuat folder sendiri (contoh: `X`, `XI`, `XII`, atau `DDPK`, `KIK`) lewat menu **Folder** atau kotak "Folder baru" di atas daftar Materi/Kuis/Tugas.
- Saat membuat **materi, kuis, atau tugas**, pilih foldernya. Daftar bisa disaring per folder lewat tombol folder di bagian atas.
- **Admin** tidak lagi menambah kelas/mapel. Admin melihat semua folder buatan guru (pembuat dan jumlah isinya) serta dapat **mengganti nama** dan **menghapus** folder. Isi folder yang dihapus dipindah ke "Tanpa folder".

## Kuis: buat, ubah, acak, gambar & video
**Membuat kuis** (guru): menu **Kuis → ＋ Buat kuis baru**. Soal bisa:
1. **Ditulis langsung di web** (pilihan ganda atau isian, lengkap dengan kategori, kunci, dan pembahasan).
2. **Diimpor** dari Excel (`.xlsx`/`.xls`), CSV, atau Word (`.docx`). Hasil impor muncul sebagai daftar soal yang masih bisa diedit sebelum disimpan. Template ada di tombol **Template Excel / Word / CSV** dan di folder `contoh/`.

**Gambar & video pada soal**
- Di editor web: **Tambah gambar** (otomatis dikecilkan agar ringan), **Tautan video** (YouTube atau URL `.mp4`), atau **unggah video** (hanya di GitHub Pages dengan token; GitHub Pages butuh ±1–2 menit sebelum video bisa diputar).
- Di Word (`.docx`): sisipkan gambar langsung di bawah pertanyaan; video ditulis `Video: https://...`.
- Di Excel/CSV: kolom opsional `media` berisi tautan `https://...` (pisahkan dengan `|`).

**Format Word:** ketik manual `1. Pertanyaan`, `A. Opsi`, `Kunci: B`, `Pembahasan: ...`, serta `Kategori: ...` untuk mengelompokkan. Soal isian: tulis pertanyaan lalu langsung `Kunci: jawaban` tanpa opsi.

**Format Excel/CSV:** `kategori,tipe,pertanyaan,opsi_a,opsi_b,opsi_c,opsi_d,kunci,pembahasan,media`.

**Mengubah kuis tanpa menghapus:** di kartu kuis tekan **✏ Ubah**. Edit soal, judul, folder, atau pengaturan acak, lalu **Simpan**. Skor siswa yang sudah tersimpan tidak berubah. Berkas lama otomatis dibersihkan dari `uploads/`.

**Pengacakan:** centang **Acak urutan soal** dan/atau **Acak urutan opsi**. Setiap siswa dan setiap percobaan mendapat urutan berbeda. Hindari menyebut huruf opsi di pembahasan.

**Ekspor:** tombol **Ekspor ke Excel** di editor mengunduh soal untuk diedit di Excel (gambar yang ditanam tidak ikut, hanya tautan).

**Siswa:** menu **Kuis → ▶ Kerjakan**. Skor, benar/salah, dan ringkasan per kategori otomatis tersimpan ke `data/db.json` (tampil di menu Nilai siswa dan Penilaian guru). Syarat: siswa login dan token GitHub terisi di perangkatnya. Guru yang membuka kuis hanya melihat pratinjau.

Berkas kuis disimpan di `uploads/`: `kuis-*.html` (kuis siap pakai) dan `soal-*.json` (data soal untuk pengubahan).

## Batas dan keamanan (penting)
- **Token terenkripsi di `db.json`:** kekuatannya sama dengan kekuatan sandi pengguna. Sandi lemah (mis. `siswa`) dapat ditebak secara offline dan membuka token. Wajibkan sandi kuat (min. 8 karakter), ganti semua sandi demo, dan beri token masa berlaku pendek. Token hanya berhak atas repo ini (Contents: Read and write) dan dapat dicabut kapan saja di GitHub.
- **Repo publik berarti `data/db.json` dan semua berkas di `uploads/` dapat dibaca siapa saja yang tahu alamatnya.** Sandi disimpan sebagai hash PBKDF2 bersalt, bukan teks asli, tetapi jangan unggah materi rahasia atau data pribadi siswa.
- Token memberi akses tulis ke repo. Siapa pun yang memegangnya secara teknis bisa mengubah data. Cocok untuk kelas/sekolah kecil, bukan untuk data sensitif.
- Repo **private** bisa dipakai jika situs dihosting di tempat lain (atau akun GitHub berbayar yang mendukung Pages privat); isi alamat repo dan token di ⚙.
- Ukuran berkas disarankan di bawah 25 MB (maksimum aplikasi 50 MB). Kompres video sebelum diunggah.
- GitHub API dibatasi sekitar 5.000 permintaan per jam per token. Untuk puluhan pengguna aktif sekaligus, sebaiknya pakai backend sungguhan.
