# Annotation

**Annotation** menambahkan informasi (metadata) ke kode. Annotation sendiri tidak melakukan apa-apa; compiler, library, atau framework yang membacanya lalu bertindak.

Contoh annotation bawaan Kotlin adalah `@Deprecated`, `@Suppress`, dan `@JvmInline`.

## Membuat Annotation

```kotlin
@Target(AnnotationTarget.CLASS)
@Retention(AnnotationRetention.RUNTIME)
@MustBeDocumented
annotation class Author(val name: String, val version: Int = 1)
```

Informasi yang ditulis di atasnya disebut *meta-annotation*:

| Meta-annotation | Keterangan |
|---|---|
| `@Target` | Di mana annotation boleh dipasang: class, function, properties, dan lain-lain |
| `@Retention` | Sampai kapan annotation disimpan |
| `@Repeatable` | Boleh dipasang lebih dari sekali di tempat yang sama |
| `@MustBeDocumented` | Ikut ditampilkan di dokumentasi API |

Pilihan `@Retention`:

| Nilai | Tersimpan di hasil kompilasi | Terbaca saat program berjalan |
|---|---|---|
| `SOURCE` | Tidak | Tidak |
| `BINARY` | Ya | Tidak |
| `RUNTIME` (default) | Ya | Ya |

## Menggunakan Annotation

```kotlin
@Target(AnnotationTarget.CLASS)
annotation class Author(val name: String, val version: Int = 1)

@Author(name = "Mbah Sinyal", version = 2)
class Application(val name: String) {
    fun info(): String = "Aplikasi $name"
}

fun main() {
    println(Application("Kasir Warung").info())
}
```

Output:

```text
Aplikasi Kasir Warung
```

Hasilnya sama seperti tanpa annotation. Informasinya baru berguna setelah dibaca, misalnya dengan [Reflection](48-reflection.md).

## Aturan

- Properties hanya boleh ditulis di primary constructor dan harus `val`.
- Tipe datanya terbatas: tipe data dasar, `String`, enum, class (`KClass`), annotation lain, atau array dari semua itu.
- Annotation tidak boleh memiliki function maupun properties lain di body.
