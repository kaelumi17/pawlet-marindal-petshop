<p align="center">
  <img src="public/pawlet-clear-text-logo.png" alt="Pawlet" height="52" />
</p>

<h1 align="center">Pawlet — Asisten Kasir Digital Marindal Petshop</h1>

<p align="center">
  Sebuah aplikasi Front-end Point of Sale (POS) dibangun khusus untuk operasional harian <strong>Marindal Petshop,</strong> <br>bagian dari Capstone Project Asah 2026 <code>A26-CS061</code>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3.4" />
  <img src="https://img.shields.io/badge/Chart.js-4.6-FF6384?logo=chartdotjs&logoColor=white" alt="Chart.js 4.6" />
</p>

<p align="center">
  <img src="https://github.com/kaelumi17/pawlet-marindal-petshop/blob/main/Pawlet%20Thumbnail.webp" alt="Tampilan Dashboard Pawlet" width="100%" />
</p>

## Ringkasan Proyek

**Pawlet** adalah aplikasi khusus untuk usaha Marindal Petshop, sebuah usaha yang menjual kebutuhan hewan peliharaan di Medan Amplas, selama ini, karyawan dan pemilik usaha mencatat transaksi secara manual di buku dan menghitung penjualan, modal, serta keuntungan berulang kali memakai kalkulator. Akibatnya, pekerjaan menyita waktu, rawan salah hitung. Jika pada saat harga beli dari pemasok berubah, pemilik usaha kesulitan mencari rekap penjualan bulan sebelumnya dari tumpukan buku lama.

Untuk membantu karyawan dan pemilik usaha, Tim A26-CS061 membangun Pawlet, sebuah aplikasi web pencatatan penjualan yang praktis digunakan. Fitur utamanya mencakup daftar produk dengan harga modal yang mudah diperbarui, riwayat transaksi digital, laporan performa penjualan bulanan bergrafik, asisten chat penjualan, serta kasir yang otomatis menghitung total penjualan, modal, dan keuntungan. Pawlet diharapkan mempercepat pencatatan harian, menekan salah hitung, dan mempermudah pemantauan usaha, meskipun penghematan waktu serta dampak bisnisnya belum diukur langsung pada operasional toko.

.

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

Didesain dan dibangun dengan sepenuh hati oleh Amanda Mahendra untuk **Marindal Petshop** — Capstone Project `A26-CS061`.
