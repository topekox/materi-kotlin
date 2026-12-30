# Type Check & Casts

Ketika sebuah data bertipe umum seperti `Any` atau class parent, kadang kita perlu tahu tipe aslinya, lalu memakainya sebagai tipe tersebut.

## Mengecek Tipe dengan `is`

`is` menghasilkan `true` jika tipenya sesuai, dan `!is` kebalikannya.

```kotlin
class Laptop(val name: String)

fun main() {
    val item: Any = Laptop("Laptop Kentang")

    println(item is Laptop)
    println(item is String)
    println(item !is String)
}
```

Output:

```text
true
false
true
```

## Smart Cast

Setelah dicek dengan `is`, Kotlin otomatis memperlakukan data tersebut sebagai tipe yang dicek:

```kotlin
class Laptop(val name: String)
class Phone(val number: String)

fun printItem(item: Any) {
    if (item is Laptop) {
        println("Laptop: ${item.name}")
    } else if (item is Phone) {
        println("Nomor: ${item.number}")
    } else {
        println("Lainnya: $item")
    }
}

fun main() {
    printItem(Laptop("Laptop Kentang"))
    printItem(Phone("0812-CILOK"))
    printItem("Sandal jepit")
}
```

Output:

```text
Laptop: Laptop Kentang
Nomor: 0812-CILOK
Lainnya: Sandal jepit
```

## Menggunakan `when`

Untuk beberapa tipe sekaligus, `when` lebih mudah dibaca:

```kotlin
class Laptop(val name: String)
class Phone(val number: String)

fun describe(item: Any): String = when (item) {
    is Laptop -> "Laptop: ${item.name}"
    is Phone -> "Nomor: ${item.number}"
    is String -> "Teks sepanjang ${item.length} karakter"
    else -> "Tidak dikenal"
}

fun main() {
    println(describe(Laptop("Laptop Kentang")))
    println(describe("Sandal jepit"))
    println(describe(17))
}
```

Output:

```text
Laptop: Laptop Kentang
Teks sepanjang 12 karakter
Tidak dikenal
```

## Unsafe Cast `as`

`as` memaksa konversi. Jika tipenya tidak sesuai, terjadi `ClassCastException`.

```kotlin
fun main() {
    val data: Any = "Kerupuk"
    val text = data as String
    println(text.uppercase())

    try {
        val number: Any = 100
        println(number as String)
    } catch (e: ClassCastException) {
        println("Gagal: Int bukan String")
    }
}
```

Output:

```text
KERUPUK
Gagal: Int bukan String
```

## Safe Cast `as?`

`as?` menghasilkan `null` jika konversi gagal, sehingga program tidak berhenti:

```kotlin
fun printText(data: Any) {
    val text: String? = data as? String
    println(text ?: "bukan teks")
}

fun main() {
    printText("Kerupuk")
    printText(100)
}
```

Output:

```text
Kerupuk
bukan teks
```

!!! warning "Cast bukan konversi nilai"
    `"10" as Int` tetap gagal, karena `as` hanya mengubah cara Kotlin memandang tipe object. Untuk mengubah teks menjadi angka, gunakan `"10".toInt()`.
