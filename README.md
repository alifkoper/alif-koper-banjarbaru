# ALIF KOPER BANJARBARU

Katalog web statis untuk **ALIF KOPER BANJARBARU** terhubung ke GitHub Pages dan Google Sheets. Udate stok harian tidak perlu menyentuh kode `index.html`.

## Informasi Toko & Layanan
- **Alamat:** Jl. Rosella Asri 31, Loktabat Sel., Kec. Banjarbaru Selatan, Kota Banjarbaru, Kalimantan Selatan 70714
- **Jam Operasional:** Setiap Hari • Pukul 06.00 – 23.00 WITA
- **WhatsApp:** `0896-5248-8295`
- **Pengiriman & Pembayaran:** Pengambilan langsung ke lokasi, atau pengiriman langsung / COD untuk wilayah **Banjarbaru, Martapura, dan Banjarmasin** (ongkir sesuai jarak).

## Struktur & Versi
- `index.html` — Rilis aktif **v1.4** (sinkronisasi CSV Google Sheet *live*, stok per warna via `warna_habis`, tombol **Log in** di *header*, pratinjau/ganti foto & salin baris TSV `A:I`, serta fitur **Ganti PIN Admin** di `localStorage` perangkat).
- Cadangan **v1.3** — Disimpan terpisah (misalnya di *branch* atau folder cadangan) sebelum rilis **v1.4**.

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
- 
