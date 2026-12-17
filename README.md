# Vibely - Wear Your Vibe

Website toko pakaian online (proyek web statis: HTML, CSS, JavaScript murni). Data produk, stok, keranjang, dan pesanan disimpan di `localStorage` browser, jadi tidak butuh server atau database.

## Cara menjalankan
Buka `index.html` di browser, atau jalankan server lokal sederhana:

```
python3 -m http.server 8000
```
lalu buka http://localhost:8000

## Halaman
| File | Isi |
|---|---|
| `index.html` | Home |
| `katalog.html` | Shop: filter kategori, gaya, harga, warna, ukuran, urutan |
| `produk.html?id=...` | Detail produk, pilih warna dan ukuran, info stok |
| `keranjang.html` | Keranjang, kode promo, estimasi ongkir |
| `pemesanan.html` | Checkout: alamat, kurir, pembayaran, konfirmasi pesanan |
| `login.html` | Masuk / daftar (pengunjung dan admin) |
| `about.html` | Tentang kami dan formulir kontak |
| `admin.html` | Dashboard admin: kelola **produk** dan **stok** |

## Akun demo (hanya untuk penilaian)
| Peran | Email | Kata sandi |
|---|---|---|
| Admin | `admin@vibely.com` | `admin12345` |

Pengunjung bisa mendaftar sendiri lewat tab **Daftar**. Kode promo yang tersedia: `VIBELY10` (diskon 10%).

> **Catatan keamanan:** karena situs ini statis (tanpa backend), akun admin demo ditulis langsung di `js/script.js` dan login hanya memeriksa di sisi browser. Ini cukup untuk simulasi tugas kuliah, **tidak aman untuk produksi**. Pada sistem sungguhan, autentikasi harus diproses di server dengan kata sandi ter-hash dan sesi/token yang diverifikasi server.

## Fitur admin
- **Produk:** tambah, ubah, hapus produk (nama, harga, kategori, gaya, warna, foto, deskripsi).
- **Stok:** stok dikelola per ukuran. Stok berkurang otomatis saat pesanan dibuat; ukuran yang habis tidak bisa dipesan; status Tersedia / Menipis / Habis.
- Konfirmasi hapus memakai modal sendiri (bukan `window.confirm`).

## Struktur
```
index.html, katalog.html, produk.html, keranjang.html,
pemesanan.html, login.html, about.html, admin.html
css/style.css
js/script.js
assets/images/   (gambar WebP + logo SVG)
```

## Deploy (GitHub Pages / Netlify / Vercel)
Karena statis, tidak ada langkah build.
- **GitHub Pages:** push isi folder ini ke repo, lalu *Settings > Pages > Deploy from a branch > main / (root)*.
- **Netlify:** drag-and-drop folder ini ke https://app.netlify.com/drop.
- **Vercel:** `vercel` di folder ini, *Framework Preset: Other*, tanpa build command.
