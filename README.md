# Materi Kotlin

Materi belajar pemrograman Kotlin dalam bahasa Indonesia, dibuat dengan [MkDocs](https://www.mkdocs.org/) dan [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

## Menjalankan secara lokal (Windows PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
mkdocs serve              # http://127.0.0.1:8000
mkdocs build --strict     # hasil di site/; gagal jika ada tautan rusak
```

macOS/Linux: `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`.

## Struktur

```
mkdocs.yml        identitas situs, tema, navigasi, ekstensi
docs/             halaman materi
examples/kotlin/  kode sumber yang disisipkan ke halaman
```

## Menambah materi

1. Buat `docs/<bab>/index.md` dengan satu judul `#`.
2. Tambahkan halaman itu ke `nav:` di `mkdocs.yml`.
3. Simpan kode di `examples/kotlin/`, lalu sisipkan dengan `--8<-- "kotlin/Hello.kt"`.

## Dependency aset

- Mermaid 11.17.2 disimpan di `docs/assets/vendor/mermaid/`. Tetap di seri 11 karena tema diagram Material belum cocok dengan versi 13 (mode gelap sulit dibaca).
- MathJax 4.1.3 dimuat dari `cdn.jsdelivr.net`, jadi rumus memerlukan koneksi internet.

## Deploy ke GitHub Pages

Sesuaikan `site_url` di `mkdocs.yml`, lalu jalankan `mkdocs gh-deploy --strict`.

Tautan GitHub di navbar sengaja disembunyikan. Untuk menampilkannya, isi `repo_url` di `mkdocs.yml`.

## Lisensi

[MIT](LICENSE). Mermaid juga berlisensi MIT dan menyertakan berkas `LICENSE` sendiri.
