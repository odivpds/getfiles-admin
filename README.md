# GetFiles Admin Panel

Sistem panel admin (Dashboard) untuk aplikasi GetFiles. Proyek ini dibangun menggunakan **Vue 3**, **Vite**, dan **Tailwind CSS**.

## 🛠️ Teknologi yang Digunakan
- **[Vue 3](https://vuejs.org/)** (Composition API & `<script setup>`)
- **[Vite](https://vitejs.dev/)** (Build tool super cepat)
- **[Tailwind CSS v4](https://tailwindcss.com/)** (Utility-first CSS framework)
- **[Vue Router](https://router.vuejs.org/)** (Routing halaman)
- **[Axios](https://axios-http.com/)** (HTTP client untuk API)
- **[HLS.js](https://github.com/video-dev/hls.js/)** (Video streaming player)

---

## 📋 Prasyarat (Prerequisites)

Pastikan sistem Anda sudah menginstal perangkat lunak berikut sebelum memulai:
- **[Node.js](https://nodejs.org/en/)** (Direkomendasikan versi 18.x atau yang lebih baru)
- **NPM** (Bawaan dari Node.js) atau **Yarn**

---

## 🚀 Cara Setup dan Menjalankan Proyek (Development)

Ikuti langkah-langkah di bawah ini untuk mengatur dan menjalankan proyek di komputer lokal.

### 1. Kloning Repository
Jika Anda belum mengunduh kode sumber, silakan lakukan clone repository ini (ganti URL sesuai dengan repository GitHub yang Anda gunakan):
```bash
git clone <url-repository-anda>
cd getfiles-admin
```

### 2. Instalasi Dependensi (Package)
Setelah masuk ke folder proyek, instal semua dependensi yang dibutuhkan dengan menjalankan perintah berikut di terminal:
```bash
npm install
```

### 3. Konfigurasi Environment Variables (Jika ada)
Aplikasi ini mungkin membutuhkan variabel *environment* (seperti URL untuk API backend). 
1. Buat file baru bernama `.env` di *root* folder proyek.
2. Salin isi dari `.env.example` ke dalam `.env` tersebut. (Jika file `.env.example` tidak ada, tanyakan kepada *Lead Developer* variabel apa saja yang dibutuhkan).
3. Sesuaikan nilai di dalam `.env` dengan konfigurasi server lokal Anda.

### 4. Jalankan Server Development
Untuk menjalankan proyek pada mode pengembangan (development):
```bash
npm run dev
```
Secara otomatis, aplikasi akan berjalan pada URL lokal (biasanya `http://localhost:5173`). 
Buka URL tersebut di web browser (Chrome, Firefox, Safari). Setiap kali Anda melakukan perubahan (save) pada kode sumber, halaman di browser akan otomatis diperbarui secara instan (Hot Module Replacement).

---

## 📦 Build untuk Produksi (Deployment)

Jika aplikasi sudah siap dirilis atau di-*deploy* ke server *production*, jalankan perintah berikut:
```bash
npm run build
```
Perintah ini akan melakukan proses *compile* dan optimasi (*minify*) pada kode sumber, lalu menghasilkan folder bernama `dist/`. Anda hanya perlu mengunggah seluruh isi folder `dist/` ke web server (Nginx, Apache) atau layanan cloud hosting (Vercel, Netlify, Cloudflare Pages).

Untuk melihat atau menguji (preview) hasil build lokal sebelum di-deploy, gunakan perintah:
```bash
npm run preview
```

---

## 📂 Struktur Direktori Utama

Agar tidak bingung mencari letak kode, berikut penjelasan singkat mengenai struktur folder di proyek ini:

- `src/` - Tempat semua *source code* (kode sumber) aplikasi berada.
  - `assets/` - File statis seperti gambar logo atau file CSS (*Tailwind*).
  - `components/` - Komponen Vue (UI) kecil yang dapat digunakan ulang di banyak halaman.
  - `views/` - Komponen Vue utama yang berperan sebagai halaman utuh (misal: Dashboard, Player).
  - `router.js` - Konfigurasi rute atau navigasi halaman aplikasi.
  - `main.js` - Titik masuk utama aplikasi (Entry point).
  - `App.vue` - Komponen Vue paling dasar yang membungkus semua komponen.
- `public/` - Aset publik yang tidak akan ikut di-compile oleh Vite (contoh: ikon/favicon).
- `dist/` - Folder hasil build rilis (hanya akan muncul setelah menjalankan `npm run build`).
