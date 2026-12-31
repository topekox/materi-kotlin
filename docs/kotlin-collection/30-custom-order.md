# Custom Order

Untuk class sendiri, tentukan dasar pengurutannya.

| Function | Kegunaan |
|---|---|
| `sortedBy { }` | Urut naik berdasarkan nilai dari lambda |
| `sortedByDescending { }` | Urut turun |
| `sortedWith(comparator)` | Memakai `Comparator` |

```kotlin
data class Goat(val name: String, val weight: Int)

fun main() {
    val goats = listOf(Goat("Item", 30), Goat("Belang", 25), Goat("Putih", 30))

    println(goats.sortedBy { it.weight }.map { it.name })
    println(goats.sortedByDescending { it.weight }.map { it.name })

    val order = compareByDescending<Goat> { it.weight }.thenBy { it.name }
    println(goats.sortedWith(order).map { it.name })
}
```

Output:

```text
[Belang, Item, Putih]
[Item, Putih, Belang]
[Item, Putih, Belang]
```

`thenBy` dipakai ketika nilai pertama sama.
