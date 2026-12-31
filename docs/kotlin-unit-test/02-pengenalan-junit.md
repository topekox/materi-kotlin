# Pengenalan JUnit

[JUnit](https://junit.org/) adalah test framework yang paling populer di JVM. Kotlin menyediakan [kotlin.test](https://kotlinlang.org/api/core/kotlin-test/), lapisan tipis yang di belakangnya memakai framework seperti JUnit. Bab ini memakai JUnit langsung karena fiturnya lebih lengkap.

!!! info "Versi JUnit"
    Materi lama memakai JUnit 5. Bab ini memakai **JUnit 6**, yang membutuhkan Java 17 atau lebih baru. Anotasi seperti `@Test` dan package `org.junit.jupiter` tetap sama.

## Menyiapkan Project

Buat project seperti pada bab [Gradle](../gradle/03-membuat-project.md), lalu sesuaikan `app/build.gradle.kts`:

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:6.1.3")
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
    testLogging {
        events("passed", "skipped", "failed")
        showStandardStreams = true
    }
}
```

`useJUnitPlatform()` menyuruh Gradle menjalankan test dengan JUnit. `testLogging` menampilkan hasil tiap test dan keluaran `println` di terminal.

Jalankan semua test:

```bash
./gradlew test
```

Menjalankan satu class test saja:

```bash
./gradlew test --tests desa.warung.CalculatorTest
```

`CalculatorTest` dibuat di sub bab berikutnya.

## Membaca Hasil

Blok **Hasilnya** di bab ini diambil dari keluaran `./gradlew test`, hanya bagian class yang dibahas.

| Keterangan | Arti |
|---|---|
| `PASSED` | Test lolos |
| `FAILED` | Test gagal |
| `SKIPPED` | Test dilewati atau dibatalkan |
| `STANDARD_OUT` | Keluaran `println` |

Urutan test di komputer Anda bisa berbeda.

## Alternatif: kotlin.test

Jika ingin memakai `kotlin.test`, tambahkan dependency berikut:

```kotlin
dependencies {
    testImplementation(kotlin("test"))
}
```

```kotlin
package desa.warung

import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFailsWith

class KotlinStyleTest {
    @Test
    fun sumPrices() {
        assertEquals(7000, listOf(2000, 5000).sum())
    }

    @Test
    fun emptyList() {
        assertFailsWith<NoSuchElementException> { emptyList<Int>().first() }
    }
}
```

Hasilnya:

```text
KotlinStyleTest > emptyList() PASSED

KotlinStyleTest > sumPrices() PASSED
```

Dengan `useJUnitPlatform()`, test ini tetap dijalankan oleh JUnit.
