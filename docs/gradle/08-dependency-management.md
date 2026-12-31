# Dependency Management

Project jarang berdiri sendiri. Tanpa build tool, library harus diunduh dan dipasang manual. Gradle melakukannya untuk kita.

```mermaid
flowchart LR
    A["build.gradle.kts"] -->|minta library| G["Gradle"]
    G -->|unduh| R["Maven Central"]
    R --> G
    G --> P["Project"]
```

## Repository

Repository adalah tempat library disimpan:

```kotlin
repositories {
    mavenCentral()
}
```

!!! warning "`jcenter()` sudah usang"
    Banyak contoh lama memakai `jcenter()`. JCenter tidak lagi menerima library baru, jadi gunakan `mavenCentral()`.

## Menambah Dependency

Format penulisannya `group:name:version`:

```kotlin
dependencies {
    implementation("com.google.code.gson:gson:2.13.2")

    testImplementation(kotlin("test"))
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
```

| Configuration | Dipakai untuk |
|---|---|
| `implementation` | Kode program |
| `testImplementation` | Kode test saja |
| `testRuntimeOnly` | Hanya saat test berjalan |

Cari library di [Maven Central](https://central.sonatype.com/).

## Memakai Library

Contoh memakai Gson untuk mengubah object menjadi JSON:

```kotlin
import com.google.gson.Gson

data class Product(val name: String, val price: Int)

fun main() {
    println(Gson().toJson(Product("Wedang Jahe", 5000)))
}
```

Hasilnya:

```text
{"name":"Wedang Jahe","price":5000}
```

Melihat daftar dependency beserta turunannya:

```bash
./gradlew app:dependencies
```
