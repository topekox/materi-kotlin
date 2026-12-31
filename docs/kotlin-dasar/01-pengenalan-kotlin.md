# Pengenalan Kotlin

![Logo Kotlin](../assets/images/kotlin/logo-kotlin.svg){ width="160" style="display:block;margin:0 auto" }

## Sejarah Kotlin

Kotlin adalah bahasa pemrograman modern yang dikembangkan oleh JetBrains, muncul pada tahun 2011 sebagai solusi untuk mengatasi keterbatasan Java. Dengan fokus pada interoperabilitas dengan Java, Kotlin memungkinkan pengembang untuk memanfaatkan kode Java yang ada sambil menikmati sintaksis yang lebih ringkas dan fitur-fitur modern. Titik balik penting dalam sejarah Kotlin terjadi pada tahun 2017, ketika Google secara resmi mendukung Kotlin sebagai bahasa pemrograman untuk pengembangan Android. Dukungan ini mendorong adopsi Kotlin secara luas di kalangan pengembang Android dan memperkuat posisinya sebagai bahasa pemrograman yang relevan. Sejak itu, Kotlin terus berkembang pesat, dengan pembaruan berkala dari JetBrains yang menambahkan fitur-fitur baru dan meningkatkan kinerja. Saat ini, Kotlin digunakan dalam berbagai bidang, termasuk pengembangan Android, pengembangan web, dan pengembangan aplikasi lintas platform, serta memiliki dukungan yang kuat untuk pengembangan backend.

## Apa Saja Keterbatasan Java?

Yang dimaksud adalah kondisi Java ketika Kotlin mulai dikembangkan, sekitar tahun 2010–2011:

| Keterbatasan Java saat itu | Solusi di Kotlin |
|---|---|
| Sering terjadi `NullPointerException`, karena semua object bisa `null` | [Null safety](42-null-safety.md): tipe harus ditandai `?` agar boleh `null` |
| Kode panjang dan berulang, misalnya getter, setter, `equals()`, dan `toString()` | [Properties](../kotlin-oop/04-properties.md) dan [data class](../kotlin-oop/30-data-class.md) |
| Tipe variable harus selalu ditulis | Tipe data ditebak compiler |
| Belum ada lambda | [Lambda](33-lambda-expression.md) dan [higher-order function](34-higher-order-functions.md) |
| Tidak bisa menambah function ke class milik orang lain | [Extension function](27-extension-function.md) |
| Compiler tidak memaksa semua kemungkinan ditangani | [Sealed class](../kotlin-oop/31-sealed-class.md) dengan `when` |

Contoh di Java untuk menyimpan data seorang warga:

```java
public class Villager {
    private final String name;

    public Villager(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    @Override
    public String toString() {
        return "Villager(name=" + name + ")";
    }
    // equals() dan hashCode() masih harus ditulis juga
}
```

Di Kotlin cukup satu baris:

```kotlin
data class Villager(val name: String)
```

!!! info "Java terus berkembang"
    Java versi baru sudah menutup sebagian kekurangan tersebut, misalnya lambda (Java 8), `var` untuk variable lokal (Java 10), `record` (Java 16), dan sealed class (Java 17). Perbandingan di atas menjelaskan alasan Kotlin lahir, bukan berarti Java sudah usang.

## Kenapa Kotlin Memakai Teknologi Java?

Kotlin tidak membuang Java, tetapi berjalan di atas **JVM** (Java Virtual Machine), yaitu mesin yang menjalankan program Java.

```mermaid
flowchart LR
    K["File .kt"] -->|compiler Kotlin| B["Bytecode .class"]
    J["File .java"] -->|compiler Java| B
    B --> V["JVM"]
    V --> O["Windows, Linux, macOS"]
```

Alasannya:

- **Library sudah sangat banyak.** Kotlin bisa langsung memakai library Java, tanpa harus membuat ulang dari nol.
- **Bisa pindah sedikit demi sedikit.** File Kotlin dan Java dapat berada dalam satu project dan saling memanggil. JetBrains sendiri memiliki banyak kode Java, misalnya pada IntelliJ IDEA.
- **JVM sudah matang.** Performanya baik, stabil, dan tersedia di banyak sistem operasi.
- **Programmer Java mudah belajar.** Alat yang dipakai, seperti IDE, Maven, dan Gradle, tetap sama.

!!! tip "Tidak hanya JVM"
    Sekarang Kotlin juga bisa dikompilasi ke JavaScript, WebAssembly, dan program native, misalnya untuk iOS.

## Kenapa belajar Kotlin?

* Bahasa Modern dan Ringkas
* Dukungan Resmi Google untuk Pengembangan Android
* Kompatibel dengan ekosistem Java
* Multiplatform
* Komunitas yang Berkembang Pesat
