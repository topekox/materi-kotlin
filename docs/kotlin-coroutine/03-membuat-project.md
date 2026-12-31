# Membuat Project

Buat project dengan [Gradle](../gradle/03-membuat-project.md), lalu tambahkan library coroutine di `app/build.gradle.kts`:

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.11.0")
}

kotlin {
    jvmToolchain(21)
}

application {
    mainClass = "desa.warung.AppKt"
}
```

Setiap contoh di bab ini adalah program lengkap dengan `fun main()`. Salin ke `app/src/main/kotlin/desa/warung/App.kt`, lalu jalankan:

```bash
./gradlew run -q
```

!!! info "Tentang blok Hasilnya"
    Output di bab ini berasal dari menjalankan contohnya. Nomor thread, urutan antar thread, dan lama waktu di komputer Anda bisa berbeda.
