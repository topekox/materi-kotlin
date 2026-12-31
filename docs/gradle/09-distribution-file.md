# Membuat Distribution File

**Distribution file** adalah paket aplikasi yang siap dibagikan ke komputer lain. Plugin `application` menyediakan task-nya:

```bash
./gradlew distZip   # berkas .zip
./gradlew distTar   # berkas .tar
```

Hasilnya ada di `app/build/distributions/`.

Isinya:

```text
app/
├── bin/   # skrip untuk menjalankan: app dan app.bat
└── lib/   # jar aplikasi beserta semua library
```

Setelah diekstrak, jalankan `bin/app` (Linux dan macOS) atau `bin\app.bat` (Windows). Komputer tujuan tetap membutuhkan Java.

Untuk mencoba tanpa membuat zip:

```bash
./gradlew installDist
```

Hasilnya ada di `app/build/install/app/`.
