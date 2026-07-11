# PPAK - Sistem Pencatatan dan Pengelolaan Akuntansi BUMDesa

Aplikasi desktop untuk mencatat dan mengelola akuntansi Badan Usaha Milik Desa (BUMDesa) dengan antarmuka yang user-friendly.

## Fitur Utama

- ✅ Pencatatan Transaksi & Jurnal
- ✅ Manajemen Rekening & Perkiraan
- ✅ Laporan Keuangan (Neraca, L/R, Arus Kas)
- ✅ Dashboard & Analytics
- ✅ Manajemen Aset & Depresiasi
- ✅ User Management & Login
- ✅ Backup & Restore Database
- ✅ Export Laporan (PDF/Excel)

## Tech Stack

- **Framework GUI**: PyQt6
- **Database**: SQLite3
- **Language**: Python 3.10+
- **Package Manager**: pip

## Struktur Project

```
PPAK/
├── src/
│   ├── main.py                 # Entry point aplikasi
│   ├── config.py               # Konfigurasi database & app
│   ├── database/
│   │   ├── __init__.py
│   │   ├── db_manager.py       # Database connection & operations
│   │   └── schema.sql          # Database schema
│   ├── models/
│   │   ├── __init__.py
│   │   ├── transaksi.py        # Model Transaksi
│   │   ├── akun.py             # Model Akun/Perkiraan
│   │   ├── user.py             # Model User
│   │   └── laporan.py          # Model Laporan
│   ├── ui/
│   │   ├── __init__.py
│   │   ├── main_window.py      # Window utama
│   │   ├── widgets/
│   │   │   ├── __init__.py
│   │   │   ├── transaksi_form.py
│   │   │   ├── laporan_view.py
│   │   │   ├── dashboard.py
│   │   │   └── akun_manager.py
│   │   └── dialogs/
│   │       ├── __init__.py
│   │       ├── login_dialog.py
│   │       └── about_dialog.py
│   └── utils/
│       ├── __init__.py
│       ├── validators.py       # Validasi input
│       ├── formatters.py       # Format output
│       └── helpers.py          # Helper functions
├── resources/
│   ├── icons/
│   ├── styles/
│   └── queries/
├── tests/
│   ├── __init__.py
│   ├── test_database.py
│   ├── test_models.py
│   └── test_ui.py
├── requirements.txt
├── setup.py
├── .gitignore
└── LICENSE
```

## Instalasi

### Prerequisites
- Python 3.10 atau lebih tinggi
- pip

### Setup

```bash
# Clone repository
git clone https://github.com/jayamotortangerang127-svg/PPAK.git
cd PPAK

# Buat virtual environment
python -m venv venv

# Aktivasi virtual environment
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Jalankan aplikasi
python src/main.py
```

## Penggunaan

1. Login dengan username dan password
2. Buat akun/perkiraan
3. Catat transaksi
4. Lihat laporan keuangan
5. Export laporan jika diperlukan

## Database Schema

### Tabel Utama
- `users` - Data pengguna
- `akun` - Daftar akun/perkiraan
- `transaksi` - Transaksi debit/kredit
- `jurnal` - Jurnal umum
- `aset` - Data aset tetap
- `depresiasi` - Perhitungan depresiasi

## Kontribusi

Silakan fork repository ini dan buat pull request dengan improvement Anda.

## License

MIT License - Lihat file LICENSE untuk detail

## Author

**jayamotortangerang127-svg**

---

Untuk pertanyaan atau saran, silakan buat issue di GitHub.
