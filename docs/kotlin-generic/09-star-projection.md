# Star Projection

Kadang kita tidak peduli apa isi parameter tipenya. Ganti dengan tanda bintang `*`:

```kotlin
fun printSize(items: List<*>) {
    println("Jumlah data: ${items.size}")
}

fun main() {
    printSize(listOf(1, 2, 3))
    printSize(listOf("Bejo", "Tumini"))
}
```

Output:

```text
Jumlah data: 3
Jumlah data: 2
```

Data yang dibaca dari tipe `*` dianggap `Any?`, karena tipe aslinya tidak diketahui:

```kotlin
fun inspect(items: MutableList<*>) {
    val first: Any? = items.first() // boleh
    items.add("Bejo")               // error
}
```

## `*` dan `Any` Berbeda

- `MutableList<Any>` adalah list yang boleh diisi data apa saja.
- `MutableList<*>` adalah list dengan satu tipe tertentu yang tidak kita ketahui, sehingga tidak bisa diisi.
