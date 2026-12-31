# Menggunakan Tag

`@Tag` menandai class atau function test, supaya kita bisa memilih test mana yang dijalankan. Tag pada class berlaku untuk semua test di dalamnya.

```kotlin
package desa.warung

import org.junit.jupiter.api.Tag
import org.junit.jupiter.api.Test

@Tag("integration")
class DatabaseIntegrationTest {
    @Test
    fun connectToVillageDatabase() = println("Menyambung ke database desa")
}
```

Hasil `./gradlew integrationTest` (task-nya dibuat di bawah):

```text
DatabaseIntegrationTest > connectToVillageDatabase() STANDARD_OUT
    Menyambung ke database desa

DatabaseIntegrationTest > connectToVillageDatabase() PASSED
```

## Task Gradle per Tag

Tambahkan di `app/build.gradle.kts`:

```kotlin
tasks.test {
    useJUnitPlatform {
        excludeTags("integration")
    }
}

tasks.register<Test>("integrationTest") {
    testClassesDirs = sourceSets.test.get().output.classesDirs
    classpath = sourceSets.test.get().runtimeClasspath

    useJUnitPlatform {
        includeTags("integration")
    }
    testLogging {
        events("passed", "skipped", "failed")
        showStandardStreams = true
    }
}
```

```bash
./gradlew test             # semua kecuali integration
./gradlew integrationTest  # hanya integration
```

!!! warning "Wajib di Gradle 9"
    Task `Test` buatan sendiri harus diberi `testClassesDirs` dan `classpath`. Tanpanya, task tidak menemukan test apa pun. Contoh lama biasanya tidak menuliskannya.

## Lebih dari Satu Tag

`@Tag` boleh ditulis beberapa kali:

```kotlin
package desa.warung

import org.junit.jupiter.api.Tag
import org.junit.jupiter.api.Test

class MultiTagTest {
    @Test
    @Tag("kasir")
    @Tag("cepat")
    fun countChange() {
    }
}
```

Hasilnya:

```text
MultiTagTest > countChange() PASSED
```
