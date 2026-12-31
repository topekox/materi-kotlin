# Multi Module Project

Jika aplikasi membesar, pecah menjadi beberapa **module**, misalnya `model` untuk data dan `util` untuk function bantuan.

```mermaid
flowchart TD
    A["app"] --> M["model"]
    A --> U["util"]
```

```text
warung-paijo/
├── settings.gradle.kts
├── app/
├── model/
│   ├── build.gradle.kts
│   └── src/main/kotlin/desa/warung/model/Product.kt
└── util/
    ├── build.gradle.kts
    └── src/main/kotlin/desa/warung/util/StringUtil.kt
```

## 1. Daftarkan Module

`settings.gradle.kts`:

```kotlin
rootProject.name = "warung-paijo"
include("app", "model", "util")
```

## 2. Build Script Module

`model/build.gradle.kts` dan `util/build.gradle.kts`:

```kotlin
plugins {
    kotlin("jvm")
}

repositories {
    mavenCentral()
}

kotlin {
    jvmToolchain(21)
}
```

Versi plugin ditulis **sekali saja**. Buat `build.gradle.kts` di folder utama, lalu hapus `version "2.5.0"` dari `app/build.gradle.kts`:

```kotlin
plugins {
    kotlin("jvm") version "2.5.0" apply false
}
```

## 3. Isi Module

`model/src/main/kotlin/desa/warung/model/Product.kt`:

```kotlin
package desa.warung.model

data class Product(val name: String, val price: Int)
```

`util/src/main/kotlin/desa/warung/util/StringUtil.kt`:

```kotlin
package desa.warung.util

object StringUtil {
    fun shout(value: String): String = value.uppercase()
}
```

## 4. Pakai di Module app

Tambahkan di `dependencies` pada `app/build.gradle.kts`:

```kotlin
dependencies {
    implementation(project(":model"))
    implementation(project(":util"))
}
```

`App.kt`:

```kotlin
package desa.warung

import desa.warung.model.Product
import desa.warung.util.StringUtil

class App {
    val greeting: String
        get() = "Sugeng rawuh di Warung Paijo"
}

fun main() {
    val product = Product("Wedang Jahe", 5000)

    println(App().greeting)
    println("${StringUtil.shout(product.name)} - ${product.price}")
}
```

```bash
./gradlew run -q
```

Hasilnya:

```text
Sugeng rawuh di Warung Paijo
WEDANG JAHE - 5000
```

## Task per Module

Tambahkan nama module di depan nama task:

```bash
./gradlew model:build
./gradlew app:run
```
