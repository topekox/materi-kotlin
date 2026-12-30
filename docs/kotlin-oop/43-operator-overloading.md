# Operator Overloading

Operator seperti `+` dan `[]` sebenarnya memanggil function dengan nama tertentu. Dengan kata kunci `operator`, kita dapat membuat operator tersebut bekerja pada class sendiri.

```kotlin
data class Fruit(val quantity: Int) {
    operator fun plus(other: Fruit): Fruit = Fruit(quantity + other.quantity)
    operator fun minus(other: Fruit): Fruit = Fruit(quantity - other.quantity)
}

fun main() {
    val basket1 = Fruit(10)
    val basket2 = Fruit(5)

    println(basket1 + basket2)
    println(basket1 - basket2)
}
```

Output:

```text
Fruit(quantity=15)
Fruit(quantity=5)
```

`basket1 + basket2` diterjemahkan menjadi `basket1.plus(basket2)`.

## Daftar Operator

| Operator | Function |
|---|---|
| `a + b`, `a - b` | `plus`, `minus` |
| `a * b`, `a / b`, `a % b` | `times`, `div`, `rem` |
| `a..b`, `a..<b` | `rangeTo`, `rangeUntil` |
| `+a`, `-a`, `!a` | `unaryPlus`, `unaryMinus`, `not` |
| `a++`, `a--` | `inc`, `dec` |
| `a in b` | `b.contains(a)` |
| `a[i]`, `a[i] = b` | `get`, `set` |
| `a()` | `invoke` |
| `a += b` | `plusAssign` |
| `a == b` | `equals` |
| `a > b`, `a < b`, `a >= b`, `a <= b` | `compareTo` |

## Contoh Lain

```kotlin
class Menu {
    private val prices = mutableMapOf<String, Int>()

    operator fun get(food: String): Int = prices[food] ?: 0
    operator fun set(food: String, price: Int) {
        prices[food] = price
    }
    operator fun contains(food: String): Boolean = food in prices
}

data class Chili(val level: Int) : Comparable<Chili> {
    override fun compareTo(other: Chili): Int = level.compareTo(other.level)
}

fun main() {
    val menu = Menu()
    menu["Cilok"] = 5_000

    println(menu["Cilok"])
    println("Pizza" in menu)
    println(Chili(10) > Chili(3))
}
```

Output:

```text
5000
false
true
```

!!! tip "Gunakan jika maknanya jelas"
    `basket1 + basket2` mudah dipahami. `user1 + user2` membingungkan. Jika pembaca harus menebak, buat function dengan nama biasa.
