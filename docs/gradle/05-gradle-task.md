# Gradle Task

Semua pekerjaan di Gradle berupa **task**.

```bash
./gradlew tasks         # daftar task utama
./gradlew tasks --all   # semua task
./gradlew run           # menjalankan task run
```

## Membuat Task Sendiri

Tambahkan di `app/build.gradle.kts`:

```kotlin
tasks.register("halo") {
    group = "warung"
    description = "Menyapa pelanggan"

    doFirst {
        println("Sugeng")
    }
    doLast {
        println("Rawuh")
    }
}
```

```bash
./gradlew halo -q
```

Hasilnya:

```text
Sugeng
Rawuh
```

`-q` (*quiet*) menyembunyikan pesan tambahan dari Gradle.

## Ketergantungan Antar Task

`dependsOn` membuat task lain dijalankan lebih dulu:

```kotlin
tasks.register("masakAir") {
    doLast { println("Air mendidih") }
}

tasks.register("seduhKopi") {
    dependsOn("masakAir")
    doLast { println("Kopi Mbah Karyo siap") }
}
```

```mermaid
flowchart LR
    A["masakAir"] --> B["seduhKopi"]
```

!!! warning "Di dalam atau di luar doLast?"
    Kode di luar `doFirst` dan `doLast` dijalankan saat Gradle **menyiapkan** task, bukan saat task dijalankan. Letakkan pekerjaan utama di dalam `doLast`.
