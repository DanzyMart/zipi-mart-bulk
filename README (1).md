# ZIPI MART BULK

Starter website dashboard responsif untuk mengelola daftar username/User ID dan catatan inventory secara manual.

## Jalankan
- Buka `index.html` di browser, atau aktifkan GitHub Pages dari repository.
- Upload `index.html` dan folder `assets/` ke root repository.

## Impor TXT
Satu username Roblox atau User ID per baris. Contoh:

```text
Builderman
156
Roblox
```

Baris kosong dan duplikat dilewati. Baris berisi format `user:password:ip` atau data mirip kredensial sengaja ditolak. Jangan mengunggah password, cookie, token, atau IP akun.

## Batasan versi awal
- Data disimpan di `localStorage` browser/perangkat yang sedang digunakan.
- Region dan jumlah Limited diisi manual; tidak diklaim didapat otomatis dari Roblox.
- Belum ada backend, autentikasi multi-pengguna, API Roblox, pembayaran QRIS, unggah bukti ke server, atau verifikasi admin.
- Jangan gunakan data demo sebagai catatan transaksi sungguhan. Integrasi pembayaran membutuhkan backend dan verifikasi penyedia pembayaran.
