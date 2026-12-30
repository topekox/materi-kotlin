# Data Class

Banyak class hanya bertugas menyimpan data. Dengan `data class`, Kotlin otomatis membuatkan:

- `toString()` yang menampilkan isi data
- `equals()` dan `hashCode()` berdasarkan isi data
- `copy()` untuk menyalin object
- `componentN()` untuk [destructuring](42-destructuring.md)

```kotlin
data class Product(val name: String, val price: Int, val category: String)

fun main() {
    val product1 = Product("Kerupuk Kaleng", 2_500, "Camilan")
    val product2 = Product("Kerupuk Kaleng", 2_500, "Camilan")

    println(product1)
    println(product1 == product2)
    println(setOf(product1, product2).size)
}
```

Output:

```text
Product(name=Kerupuk Kaleng, price=2500, category=Camilan)
true
1
```

## Menyalin dengan `copy()`

`copy()` membuat object baru. Properties yang disebutkan diganti, sisanya tetap sama:

```kotlin
data class Product(val name: String, val price: Int, val category: String)

fun main() {
    val product = Product("Kerupuk Kaleng", 2_500, "Camilan")
    val promo = product.copy(name = "Kerupuk Kaleng Promo", price = 2_000)

    println(product)
    println(promo)
}
```

Output:

```text
Product(name=Kerupuk Kaleng, price=2500, category=Camilan)
Product(name=Kerupuk Kaleng Promo, price=2000, category=Camilan)
```

Cara ini membuat kita dapat memakai `val` untuk semua properties, dan tetap mudah membuat versi yang berbeda.

## Properties di Luar Constructor

Hanya properties di primary constructor yang diperhitungkan:

```kotlin
data class Product(val name: String) {
    var stock: Int = 0
}

fun main() {
    val product1 = Product("Kerupuk Kaleng").apply { stock = 10 }
    val product2 = Product("Kerupuk Kaleng").apply { stock = 99 }

    println(product1)
    println(product1 == product2)
}
```

Output:

```text
Product(name=Kerupuk Kaleng)
true
```

## Aturan Data Class

- Primary constructor memiliki minimal satu parameter.
- Semua parameternya harus memakai `val` atau `var`.
- Tidak bisa dibuat `open`, `abstract`, `sealed`, atau `inner`.
