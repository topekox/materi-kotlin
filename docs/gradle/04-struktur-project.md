# Struktur Project

```text
warung-paijo/
├── settings.gradle.kts        # nama project dan daftar module
├── gradle.properties          # konfigurasi
├── gradlew, gradlew.bat       # Gradle Wrapper
├── gradle/
│   ├── libs.versions.toml     # daftar versi library (version catalog)
│   └── wrapper/
└── app/                       # module aplikasi
    ├── build.gradle.kts       # resep build
    └── src/
        ├── main/kotlin/       # kode program
        └── test/kotlin/       # kode test
```

## settings.gradle.kts

```kotlin
rootProject.name = "warung-paijo"
include("app")
```

## app/build.gradle.kts

Versi yang disederhanakan:

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation(kotlin("test"))
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

kotlin {
    jvmToolchain(21)
}

application {
    mainClass = "desa.warung.AppKt"
}

tasks.test {
    useJUnitPlatform()
}
```

| Bagian | Kegunaan |
|---|---|
| `plugins` | Menambah kemampuan, misalnya kompilasi Kotlin |
| `repositories` | Tempat mengunduh library |
| `dependencies` | Library yang dipakai |
| `jvmToolchain` | Versi JDK untuk build |
| `application` | Menentukan file yang berisi `main()` |

!!! warning "JDK 21"
    `jvmToolchain(21)` membutuhkan JDK 21 terpasang di komputer. Jika yang ada versi lain, misalnya 25, ganti angkanya.

!!! info "Version catalog"
    Project hasil `gradle init` menuliskan versi di `gradle/libs.versions.toml` dan memanggilnya lewat `libs.…`. Di bab ini versinya ditulis langsung supaya mudah dibaca.

## app/src/main/kotlin/desa/warung/App.kt

```kotlin
package desa.warung

class App {
    val greeting: String
        get() = "Sugeng rawuh di Warung Paijo"
}

fun main() {
    println(App().greeting)
}
```

File `App.kt` menghasilkan class bernama `AppKt`, sehingga `mainClass`-nya `desa.warung.AppKt`.
