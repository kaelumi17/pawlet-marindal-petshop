<p align="center">
  <img src="public/pawlet-clear-text-logo.png" alt="Pawlet" height="52" />
</p>

<h1 align="center">Pawlet — Aplikasi Kasir &amp; Pencatatan Penjualan Petshop</h1>

<p align="center">
  Aplikasi web kasir, kontrol stok, dan pemantauan keuntungan otomatis yang dibangun untuk operasional harian <strong>Marindal Petshop</strong> (Capstone Project <code>A26-CS061</code>).
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3.4" />
  <img src="https://img.shields.io/badge/Chart.js-4.6-FF6384?logo=chartdotjs&logoColor=white" alt="Chart.js 4.6" />
</p>

<p align="center">
  <img src="public/pawlet-mockup.jpg" alt="Tampilan Dashboard Pawlet" width="100%" />
</p>

## Ini Aplikasi Apa?

**Pawlet** membantu toko hewan peliharaan mencatat transaksi kasir dan memantau keuangan toko dari satu tempat. Aplikasi ini dibuat untuk menggantikan pencatatan manual yang rawan selisih stok dan memakan waktu saat rekap bulanan.

Setiap kali kasir menyimpan transaksi, Pawlet otomatis memotong stok barang serta menghitung **modal, total penjualan, dan keuntungan bersih**. Jika suatu hari harga modal barang berubah, catatan transaksi lama tetap aman karena harga modal disimpan sesuai kondisi saat transaksi terjadi.

> Repositori ini berisi bagian **front-end** yang sudah dilengkapi data simulasi bawaan (`localStorage`), sehingga bisa langsung dicoba di browser tanpa perlu menyalakan server back-end.

## Fitur Utama

Aplikasi membagi akses ke dalam dua peran agar operasional harian dan kontrol keuangan tetap rapi:

### Untuk Operasional Harian (Pemilik & Karyawan)
- **Kasir (`/catat-transaksi`)** — Pilih produk dari katalog bergambar, atur jumlah belanja dengan validasi stok otomatis, lalu simpan transaksi dalam satu klik.
- **Kelola Produk (`/produk`)** — Tambah, ubah, dan hapus produk (termasuk hapus massal), pantau status stok **Menipis** atau **Habis**, dan lihat estimasi laba per barang saat mengatur harga.
- **Riwayat Transaksi (`/riwayat-transaksi`)** — Cari nomor struk, filter berdasarkan bulan atau kasir, cetak struk transaksi, dan ekspor data ke CSV.
- **Pencarian Global & Pengaturan (`/pengaturan`)** — Cari produk atau nomor struk dari bilah atas, lihat notifikasi aktivitas, serta kelola profil akun dan toko.

### Khusus Pemilik Usaha
- **Dashboard Performa (`/dashboard`)** — Lihat ringkasan Total Modal, Total Penjualan, dan Total Keuntungan lengkap dengan grafik tren harian, kartu *Insight & Rekomendasi*, serta **Asisten Pawlet** untuk menanyakan rekap penjualan.
- **Cetak Laporan (`/cetak-laporan`)** — Rekap bulanan berisi tabel harian dan daftar produk terlaris yang siap dicetak atau diunduh ke format CSV.
- **Retur & Kelola Pengguna (`/kelola-pengguna`)** — Lakukan retur item atau hapus transaksi dengan pengembalian stok otomatis, serta atur akun aktif/nonaktif karyawan.

## Menjalankan Proyek Secara Lokal

Pastikan **Node.js 18+** sudah terpasang, lalu jalankan perintah berikut:

```bash
git clone https://github.com/kaelumi17/pawlet-marindal-petshop.git
cd pawlet-marindal-petshop
npm install
npm run dev
```

Buka `http://localhost:5173` di browser.

### Akun Demo

Secara bawaan aplikasi berjalan dalam mode data simulasi (`VITE_USE_MOCK=true`) berisi 31 produk petshop dan riwayat transaksi September–Desember 2026. Gunakan akun berikut di halaman `/login`:

| Peran | Email | Password | Akses |
| --- | --- | --- | --- |
| **Pemilik Usaha** | `pemilik@marindal.id` | `pemilik123` | Akses penuh (Dashboard, Laporan, Retur, Pengguna) |
| **Karyawan** | `karyawan@marindal.id` | `karyawan123` | Operasional (Produk, Kasir, Riwayat, Pengaturan) |

Untuk mengembalikan data simulasi ke kondisi awal, jalankan `window.__resetMockDb()` melalui DevTools Console.

## Teknologi

| Kategori | Paket |
| --- | --- |
| UI & Routing | React 19, Vite 8, React Router 7 |
| Tampilan & Interaksi | Tailwind CSS 3.4, Framer Motion, Lenis, Lucide React |
| Grafik | Chart.js 4.6, react-chartjs-2 |
| HTTP & Mock API | Axios (dengan *mock adapter* bawaan yang dapat dialihkan via `.env`) |

## Struktur Singkat

```text
src/
├── components/   # Komponen UI (grafik tren, modal, input rupiah, chatbot, dll.)
├── context/      # Sesi login, notifikasi, preferensi tampilan, dan toast
├── layouts/      # Sidebar, topbar pencarian global, dan struktur halaman
├── mocks/        # Data simulasi dan mock API in-browser (localStorage)
├── pages/        # Halaman Login, Dashboard, Produk, Kasir, Riwayat, Laporan, Pengguna, Pengaturan
├── services/     # Layer komunikasi API (Axios + penanganan error terpusat)
└── utils/        # Format Rupiah/tanggal, kalkulasi keranjang, dan ekspor CSV
```

## Menghubungkan ke Back-End & Build Produksi

Salin [`.env.example`](.env.example) menjadi `.env` lalu atur sesuai kebutuhan:

```env
VITE_API_BASE_URL=http://localhost:5000/api/v1
VITE_USE_MOCK=false
```

- `VITE_USE_MOCK=true` — berjalan mandiri memakai data simulasi lokal.
- `VITE_USE_MOCK=false` — terhubung ke Express Back-End API (daftar endpoint mengikuti [`src/mocks/mockApi.js`](src/mocks/mockApi.js)).

Perintah build produksi:

```bash
npm run build
npm run preview
```

Konfigurasi SPA untuk hosting statis (Netlify / Cloudflare Pages) sudah tersedia di [`public/_redirects`](public/_redirects) dan [`public/_headers`](public/_headers).

---

Dibuat untuk **Marindal Petshop** — Capstone Project `A26-CS061`.
