# Persiapan

## Tujuan belajar

- Memasang JDK dan Kotlin.
- Menulis, mengompilasi, dan menjalankan program Kotlin pertama.

## Memasang Kotlin

=== "IntelliJ IDEA"

    Unduh [IntelliJ IDEA](https://www.jetbrains.com/idea/download/). Dukungan
    Kotlin sudah tersedia di dalamnya. Pilih **New Project**, lalu **Kotlin**.

=== "Baris perintah"

    1. Pasang JDK, lalu periksa dengan `java -version`.
    2. Unduh `kotlin-compiler-2.5.0.zip` dari
       [rilis Kotlin di GitHub](https://github.com/JetBrains/kotlin/releases/tag/v2.5.0).
    3. Ekstrak, lalu tambahkan folder `kotlinc/bin` ke `PATH`.
    4. Periksa dengan `kotlinc -version`.

## Program pertama

Simpan kode berikut sebagai `Hello.kt`:

```kotlin title="Hello.kt" linenums="1"
--8<-- "kotlin/Hello.kt"
```

Kompilasi dan jalankan:

```bash
kotlinc Hello.kt -include-runtime -d hello.jar
java -jar hello.jar
```

Hasil yang diharapkan:

```text
Halo, Kotlin!
```

`fun main()` adalah titik masuk program, `val` membuat variabel yang nilainya
tidak dapat diganti, dan `$bahasa` menyisipkan nilai variabel ke dalam teks.

## Alur kompilasi

```mermaid
flowchart LR
    A[Hello.kt] -->|kotlinc| B[hello.jar]
    B -->|java -jar| C[JVM]
    C --> D[Halo, Kotlin!]
```
