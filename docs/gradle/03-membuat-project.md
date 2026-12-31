# Membuat Project

Buat folder kosong, masuk ke folder tersebut, lalu jalankan `gradle init`:

```bash
mkdir warung-paijo
cd warung-paijo
gradle init --type kotlin-application --dsl kotlin --package desa.warung
```

`--package` menentukan nama package kode. Tanpa opsi ini, bawaannya `org.example`. Gradle lalu menanyakan beberapa hal. Contoh jawaban:

| Pertanyaan | Jawaban |
|---|---|
| Project name | `warung-paijo` |
| Application structure | Single application project |
| Java version | `21` |
| Test framework | kotlin.test |

Susunan pertanyaan bisa sedikit berbeda antarversi Gradle. Jika ragu, tekan ++enter++ untuk memakai pilihan bawaan.

Jalankan aplikasinya:

```bash
./gradlew run
```

Di Windows PowerShell gunakan `.\gradlew run`.
