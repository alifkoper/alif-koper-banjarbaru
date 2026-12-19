# ALIF KOPER BANJARBARU

Katalog web statis untuk **ALIF KOPER BANJARBARU** terhubung ke GitHub Pages dan Google Sheets. Udate stok harian tidak perlu menyentuh kode `index.html`.

## Informasi Toko & Layanan
- **Alamat:** Jl. Rosella Asri 31, Loktabat Sel., Kec. Banjarbaru Selatan, Kota Banjarbaru, Kalimantan Selatan 70714
- **Jam Operasional:** Setiap Hari • Pukul 06.00 – 23.00 WITA
- **WhatsApp:** `0896-5248-8295`
- **Pengiriman & Pembayaran:** Pengambilan langsung ke lokasi, atau pengiriman langsung / COD untuk wilayah **Banjarbaru, Martapura, dan Banjarmasin** (ongkir sesuai jarak).

## Struktur & Versi
- Penyesuaian format tautan foto Google Drive ke endpoint thumbnail?id=...&sz=w800 untuk Hijau Mint dan Navy pada k-fr-20.
- Pembaruan konverter otomatis Drive→URL di Panel Admin agar langsung menghasilkan URL format thumbnail sz=w800.
- Menjaga struktur data tetap 9 kolom (A–I) tanpa menambah kolom baru.

## Produk & Varian
- **Koper Fiber & Polypropylene:** Ukuran Kabin `18" - 20"`, Sedang `22" - 24"`, dan Besar `28"` (18 warna).
- **Pelindung / Sarung Koper:** Ukuran `18" - 28"` (Transparan).

## Cara Update Stok & Harga Harian
1. Buka Google Sheet **`alif-koper-banjarbaru`** → tab **`Produk`** (`A:I`).
2. Ubah `harga`, `status_stok`, `foto_url` (URL publik bila sudah dipakai), atau isi `warna_habis` (pisahkan dengan `;` jika lebih dari satu).
3. Pastikan Sheet tetap terpublikasi sebagai CSV (`Publish to web`), lalu cek hasilnya di browser (disarankan mode penyamaran saat verifikasi).

## Catatan Admin & PIN
- Perubahan lewat Panel Admin (**Log in**) yang memakai pratinjau lokal atau **Ganti PIN** tersimpan di `localStorage` browser perangkat tersebut, bukan otomatis mengubah file di GitHub.
- Untuk mengubah PIN bawaan di semua perangkat, edit konstanta PIN di `<script>` pada `index.html` lalu *commit* ulang.
