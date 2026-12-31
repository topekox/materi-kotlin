# Type Erasure

Parameter tipe hanya diperiksa **saat kompilasi**. Di JVM, informasinya dihapus dari hasil kompilasi. Ini disebut **type erasure**: saat program berjalan, `Box<String>` dan `Box<Int>` sama-sama hanya `Box`.

```kotlin
class Box<T>(val content: T)

fun main() {
    val text: Any = Box("Tape Ketan")

    println(text is Box<*>)
    // println(text is Box<String>) // error: tipe String sudah dihapus
}
```

Output:

```text
true
```

```mermaid
flowchart LR
    A["Box#lt;String#gt;"] --> K["Kompilasi<br/>tipe diperiksa lalu dihapus"]
    B["Box#lt;Int#gt;"] --> K
    K --> R["Saat berjalan: Box"]
```

Setelah dikompilasi, keduanya tidak bisa dibedakan.

## Bahaya Unchecked Cast

Karena tidak bisa dicek, cast ke parameter tipe lain tetap lolos:

```kotlin
class Box<T>(val content: T)

fun main() {
    val text = Box("Tape Ketan")

    @Suppress("UNCHECKED_CAST")
    val fake = text as Box<Int> // tidak error di sini

    try {
        val number: Int = fake.content // error di sini
        println(number)
    } catch (e: ClassCastException) {
        println("Gagal: isinya bukan Int")
    }
}
```

Output:

```text
Gagal: isinya bukan Int
```

Kesalahan muncul jauh dari tempat cast-nya, sehingga sulit dilacak. Jangan abaikan peringatan *unchecked cast*.

## `reified`

Pada [inline function](../kotlin-dasar/37-inline-function.md), parameter tipe bisa dipertahankan dengan `reified`:

```kotlin
inline fun <reified T> isType(value: Any): Boolean = value is T

fun main() {
    println(isType<String>("Wagiman"))
    println(isType<Int>("Wagiman"))
}
```

Output:

```text
true
false
```

Kode function disalin ke tempat pemanggilan, sehingga compiler tahu tipe aslinya.
