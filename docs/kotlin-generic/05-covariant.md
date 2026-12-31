# Covariant

**Covariant** berarti `Box<String>` boleh dipakai sebagai `Box<Any>`. Arah pewarisannya mengikuti parameter tipe. Tandai parameter tipe dengan `out`:

```kotlin
class Box<out T>(private val content: T) {
    fun take(): T = content
}

fun main() {
    val text: Box<String> = Box("Getuk Lindri")
    val anything: Box<Any> = text

    println(anything.take())
}
```

Output:

```text
Getuk Lindri
```

```mermaid
flowchart TB
    subgraph tipe [Tipe isi]
        direction LR
        S["String"] -->|"bisa menjadi"| A["Any"]
    end
    subgraph box [Box dengan out]
        direction LR
        BS["Box#lt;String#gt;"] -->|"bisa menjadi"| BA["Box#lt;Any#gt;"]
    end
    tipe ~~~ box
```

Dengan `out`, arah panah `Box` **searah** dengan tipe isinya.

## Syaratnya: Hanya Keluar

Dengan `out`, `T` hanya boleh **dikeluarkan**, yaitu sebagai return type atau properties `val`. `T` tidak boleh menjadi parameter function:

```kotlin
class Box<out T>(private var content: T) {
    fun take(): T = content

    fun put(value: T) { // error
        content = value
    }
}
```

Karena tidak ada yang bisa dimasukkan, masalah pada [Invariant](04-invariant.md) tidak mungkin terjadi.

`List<T>` di Kotlin dideklarasikan sebagai `List<out E>`, sehingga `List<String>` bisa dipakai sebagai `List<Any>`. `MutableList<E>` tetap invariant karena isinya bisa diubah.
