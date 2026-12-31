# Latihan

Kerjakan sendiri terlebih dahulu, lalu buka jawabannya untuk membandingkan.

## 1. Task Ronda

Buat task `ronda` yang menampilkan nama petugas dari property `petugas`. Jika tidak diisi, tampilkan `Bejo`.

??? example "Jawaban"

    ```kotlin
    tasks.register("ronda") {
        val petugas = providers.gradleProperty("petugas").orElse("Bejo")

        doLast {
            println("Ronda malam ini: ${petugas.get()}")
        }
    }
    ```

    `./gradlew ronda -q -Ppetugas=Tumini` menampilkan `Ronda malam ini: Tumini`.

## 2. Urutan Task

Buat task `petik`, `jemur`, dan `tumbuk` yang selalu berjalan berurutan ketika `tumbuk` dipanggil.

??? example "Jawaban"

    ```kotlin
    tasks.register("petik") {
        doLast { println("Petik kopi") }
    }

    tasks.register("jemur") {
        dependsOn("petik")
        doLast { println("Jemur kopi") }
    }

    tasks.register("tumbuk") {
        dependsOn("jemur")
        doLast { println("Tumbuk kopi") }
    }
    ```

## 3. Module Kasir

Tambahkan module `kasir` berisi function penjumlah harga, lalu pakai dari module `app`.

??? example "Jawaban"

    1. Tambahkan `"kasir"` pada `include` di `settings.gradle.kts`.
    2. Buat `kasir/build.gradle.kts` seperti module `model`.
    3. Buat `kasir/src/main/kotlin/desa/warung/kasir/Cashier.kt`:

        ```kotlin
        package desa.warung.kasir

        fun total(prices: List<Int>): Int = prices.sum()
        ```

    4. Tambahkan `implementation(project(":kasir"))` pada `app/build.gradle.kts`.
