# Generic Class

Class atau interface yang memiliki parameter tipe disebut **generic type**. Parameter tipe ditulis di dalam `< >` setelah nama class.

```kotlin
class Basket<T>(val item: T) {
    fun show() {
        println("Isi keranjang: $item")
    }
}

fun main() {
    val vegetable: Basket<String> = Basket<String>("Kangkung")
    val egg = Basket(12) // tipe Int ditebak compiler

    vegetable.show()
    egg.show()
}
```

Output:

```text
Isi keranjang: Kangkung
Isi keranjang: 12
```

Setelah tipenya ditentukan, data dengan tipe lain ditolak:

```kotlin
val basket: Basket<String> = Basket(100) // error
```

## Penamaan Parameter Tipe

Namanya bebas, tetapi umumnya satu huruf kapital:

| Nama | Arti |
|---|---|
| `T` | Type |
| `E` | Element, biasa dipakai di collection |
| `K`, `V` | Key dan Value |
| `N` | Number |
| `R` | Result, tipe hasil |
| `S`, `U` | Tipe kedua, ketiga, dan seterusnya |

## Lebih dari Satu Parameter Tipe

```kotlin
class Parcel<T, U>(val first: T, val second: U) {
    fun show() {
        println("Berisi $first dan $second")
    }
}

fun main() {
    val parcel: Parcel<String, Int> = Parcel("Rengginang", 20)
    parcel.show()

    Parcel(2, "Sarung").show()
}
```

Output:

```text
Berisi Rengginang dan 20
Berisi 2 dan Sarung
```

## Generic Interface

```kotlin
interface Container<T> {
    fun take(): T
}

class Sack(private val rice: String) : Container<String> {
    override fun take(): String = rice
}

fun main() {
    println(Sack("Beras Mbah Karyo").take())
}
```

Output:

```text
Beras Mbah Karyo
```
