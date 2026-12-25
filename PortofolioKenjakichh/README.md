# PortofolioKenjakichh

Template portfolio game developer statis untuk **GitHub Pages**. Tidak membutuhkan framework, build command, atau backend.

## Preview lokal
Buka `index.html` langsung di browser, atau jalankan server lokal sederhana:
```bash
python -m http.server 8000
```
Lalu buka `http://localhost:8000`.

## Deploy ke GitHub Pages
1. Buat repository bernama `USERNAME.github.io` (ganti `USERNAME` dengan username GitHub).
2. Upload semua isi folder ini ke root repository: `index.html`, `style.css`, `script.js`, dan `README.md`.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deploy selesai. Website akan tersedia di `https://USERNAME.github.io`.

Jika memakai repository project biasa (bukan `USERNAME.github.io`), URL biasanya menjadi `https://USERNAME.github.io/NAMA-REPOSITORY/`.

## Cara mengedit konten
Buka `index.html` menggunakan VS Code.

### Mengganti nama dan link
- Cari `PortofolioKenjakichh` untuk mengganti nama brand.
- Cari `https://kenjakichh.itch.io/` dan ganti dengan URL profil itch.io milikmu.
- Ganti link GitHub `https://github.com/` dengan profil GitHub milikmu.
- Ganti `hello@example.com` dengan email kontak yang ingin ditampilkan.

### Mengganti game
Di bagian `<!-- KARTU GAME -->`, setiap `<article class="game-card">` adalah satu kartu game.
Edit:
- Nama game pada `<h3>`.
- Deskripsi pada paragraf di bawahnya.
- Kategori pada elemen `.tags`.
- URL pada tautan cover dan tombol `Play game`.
- Untuk menghapus game, hapus satu blok `<article class="game-card">...</article>`.
- Untuk menambah game, duplikat satu blok tersebut lalu edit isinya.

### Mengganti cover
Cover contoh dibuat dengan CSS, jadi tidak perlu file gambar. Ganti kelas `cover-purple`, `cover-orange`, atau `cover-green` untuk memilih tema warna.
Jika ingin memakai gambar sendiri, ganti elemen `<a class="game-cover ...">` dengan:
```html
<a class="game-cover" href="URL_GAME" target="_blank" rel="noreferrer">
  <img src="assets/nama-cover.jpg" alt="Nama game" class="cover-image">
</a>
```
Lalu tambahkan CSS:
```css
.cover-image { width: 100%; height: 100%; object-fit: cover; }
```
Simpan gambar di folder `assets/` yang kamu buat sendiri.

## Catatan
- Semua judul game, deskripsi, cover, dan tautan saat ini adalah placeholder.
- Tombol game diarahkan ke profil itch.io contoh. Ganti setiap URL dengan halaman game yang benar.
- Untuk embed game itch.io di halaman ini, gunakan kode embed resmi dari halaman game itch.io dan perhatikan pengaturan embed game tersebut.
