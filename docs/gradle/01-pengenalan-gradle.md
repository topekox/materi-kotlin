# Pengenalan Gradle

## Build Automation

**Build automation** adalah mengotomatisasi tahapan pembuatan software, sehingga tidak perlu dikerjakan manual satu per satu:

- mengompilasi source code menjadi binary code,
- mengemas hasil kompilasi menjadi file distribusi,
- membuat dokumentasi,
- menjalankan automated test,
- mengelola **dependency**, yaitu library yang dibutuhkan project.

```mermaid
flowchart LR
    A["Source code"] --> B["Kompilasi"] --> C["Test"] --> D["Package"] --> E["File distribusi"]
```

Bayangkan Paijo membuat bakso: daripada meracik ulang dari awal dengan ingatan, ia menulis resep sekali lalu menyuruh mesin mengikutinya. Build script adalah resep tersebut.

## Apa itu Gradle?

[Gradle](https://gradle.org/) adalah build tool yang gratis dan open source.

- Build script ditulis dengan **Kotlin** (`build.gradle.kts`) atau Groovy (`build.gradle`). Bab ini memakai Kotlin.
- Berjalan di atas JVM.
- Banyak dipakai untuk project Android.
- Mendukung Java, Kotlin, Groovy, Scala, Android, C++, dan Swift.

Build tool lain yang populer antara lain Apache Maven.
