# Demo

[English](README.md) · **Bahasa Indonesia**

Aplikasi pesanan fiktif "Kedai Orders" dalam satu file HTML, beserta config GuShot untuk memotretnya. Tidak perlu server: config membuka `app.html` langsung dari disk.

| File | Isi |
|---|---|
| [`app.html`](app.html) | aplikasinya: login, kode 6 digit via email, dasbor berisi data pelanggan, dan modal "New order" |
| [`gushot.json`](gushot.json) | config yang login lalu mengambil empat screenshot |
| [`screenshots/`](screenshots/) | hasilnya, ikut di-commit supaya bisa dilihat tanpa menjalankan apa pun |
| [`gushot-demo.mp4`](gushot-demo.mp4), [`gushot-demo.gif`](gushot-demo.gif) | rekaman 30 detik saat dijalankan, ditampilkan di README utama |
| [`record/`](record/) | skrip pembuat video: `node demo/record/record.cjs` dari folder utama repo (butuh ffmpeg) |

## Menjalankan

Pasang dependensinya sekali, dari folder utama repo:

```bash
npm install --omit=dev --prefix skills/gushot/scripts
```

Lalu dari folder ini:

```bash
# macOS / Linux / Git Bash
DEMO_PASSWORD=demo node ../skills/gushot/scripts/shot.cjs gushot.json
```

```powershell
# Windows PowerShell
$env:DEMO_PASSWORD='demo'; node ../skills/gushot/scripts/shot.cjs gushot.json
```

Kalau perintah `gushot` sudah dipasang (lihat [README utama](../README.id.md#mulai-cepat)), `DEMO_PASSWORD=demo gushot` di folder ini hasilnya sama, karena otomatis memakai `gushot.json`.

Keempat PNG di `screenshots/` akan ditimpa. Password apa saja bisa dipakai karena aplikasi demo tidak memeriksanya. Untuk melihat browser menjalankan langkah-langkahnya, tambahkan `"headless": false` di `gushot.json`.

## Yang dilakukan config

1. **Login** (`sessions.admin`): membuka `app.html`, mengetik email dan password dari `DEMO_PASSWORD`, lalu klik Sign in.
2. **Mengisi kode email**: langkah `run` menulis `Your Kedai code: 482913` ke `mail.log`, meniru aplikasi sungguhan yang mencatat email keluar ke log saat development. Langkah `otp` membaca kode dari file itu lalu mengetikkannya.
3. **Mem-blur data pribadi** di semua shot: `alwaysBlur` mencakup nama pelanggan, nomor HP, dan nama pengguna yang login.
4. **Mengambil empat shot:**

| Shot | Isi | Memakai |
|---|---|---|
| `01_login` | form login, langkah diberi nomor 1 sampai 3 | `highlight` dengan `label`, tanpa sesi |
| `02_dashboard` | tabel pesanan, tombol "+ New order" disorot | `session`, `highlight` |
| `03_new_order` | hanya modal, kolom diberi nomor 1 sampai 4 | `steps` (klik, tunggu), `element`, `highlight` dengan `label` |
| `04_mobile` | dasbor selebar layar HP | `viewport`, `freshSession` |

Untuk mencoba perubahan sendiri, ubah `gushot.json` (misalnya tambahkan `"fullPage": true` atau selector lain di `highlight`), lalu jalankan lagi. Untuk satu shot saja, tambahkan sebagian namanya: `... gushot.json 03`.
