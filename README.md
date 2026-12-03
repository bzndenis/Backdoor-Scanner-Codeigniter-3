# Backdoor Scanner (CodeIgniter 3)

Aplikasi web berbasis CodeIgniter 3 untuk memindai file PHP (dalam arsip ZIP) terhadap indikasi pola backdoor, tanpa memerlukan database.

## Fitur Utama

- Unggah arsip ZIP berisi kode PHP untuk dipindai (`/index.php/scanner`, endpoint unggah `/index.php/scanner/upload`)
- Penghapusan otomatis file sementara pada direktori `uploads/` setelah pemindaian selesai

## Struktur Utama

- `application/controllers/Scanner.php` — Controller utama unggah dan pemindaian file

## Cara Menjalankan

1. Sesuaikan `base_url` pada `application/config/config.php` bila diperlukan.
2. Jalankan PHP built-in server dari root repositori:

```bash
php -S 127.0.0.1:8000 -t .
```

Akses aplikasi melalui `http://127.0.0.1:8000/index.php/scanner`.
