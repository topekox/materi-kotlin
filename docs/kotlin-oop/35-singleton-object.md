# Singleton Object

**Singleton** adalah object yang hanya ada satu selama program berjalan. Di Kotlin, cukup ganti kata kunci `class` dengan `object`:

```kotlin
object Kitchen {
    var orders: Int = 0

    fun addOrder(customer: String) {
        orders++
        println("Pesanan ke-$orders untuk $customer")
    }
}

fun orderFromTable() = Kitchen.addOrder("Neng Cilok")
fun orderFromApp() = Kitchen.addOrder("Cak Wifi")

fun main() {
    orderFromTable()
    orderFromApp()
    println(Kitchen.orders)
}
```

Output:

```text
Pesanan ke-1 untuk Neng Cilok
Pesanan ke-2 untuk Cak Wifi
2
```

- `Kitchen` langsung dipakai lewat namanya, tanpa `Kitchen()`.
- Datanya sama di mana pun diakses.
- Object baru dibuat ketika pertama kali dipakai.
- Singleton tidak memiliki constructor, tetapi boleh mewarisi class dan memakai interface.

## Object di Dalam Class

Object juga bisa ditulis di dalam class. Object tersebut tidak bisa mengakses properties milik outer class, karena tidak terhubung ke object mana pun:

```kotlin
class Warung(val name: String) {
    object Rules {
        const val MAX_DEBT: Int = 50_000
        fun isAllowed(debt: Int): Boolean = debt <= MAX_DEBT
    }
}

fun main() {
    println(Warung.Rules.MAX_DEBT)
    println(Warung.Rules.isAllowed(75_000))
}
```

Output:

```text
50000
false
```

!!! warning "Hati-hati dengan `var` di singleton"
    Data yang bisa diubah dari mana saja membuat kesalahan sulit dilacak. Utamakan singleton yang hanya berisi function atau konstanta.
