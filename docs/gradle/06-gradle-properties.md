# Gradle Properties

File `gradle.properties` di folder utama menyimpan konfigurasi dalam bentuk `key=value`:

```properties
author=Paijo
email=paijo@example.com
```

Baca nilainya di build script dengan `providers.gradleProperty`:

```kotlin
tasks.register("author") {
    val author = providers.gradleProperty("author")
    val email = providers.gradleProperty("email")

    doLast {
        println("Author: ${author.get()} <${email.get()}>")
    }
}
```

```bash
./gradlew author -q
```

Hasilnya:

```text
Author: Paijo <paijo@example.com>
```

Nilai juga bisa diganti dari terminal dengan `-P`:

```bash
./gradlew author -q -Pauthor=Bejo
```

```text
Author: Bejo <paijo@example.com>
```

!!! warning "Jangan simpan rahasia"
    `gradle.properties` di project biasanya ikut masuk Git. Password dan token sebaiknya disimpan di `~/.gradle/gradle.properties` atau environment variable.
