# Comparable Interface

Operator `==` memakai [`equals()`](../kotlin-oop/20-equals.md). Untuk `>`, `>=`, `<`, dan `<=`, class harus mengimplementasikan generic interface `Comparable<T>`:

```kotlin
class Harvest(val owner: String, val kilogram: Int) : Comparable<Harvest> {
    override fun compareTo(other: Harvest): Int = kilogram.compareTo(other.kilogram)
}

fun main() {
    val first = Harvest("Mukidi", 100)
    val second = Harvest("Poniman", 40)

    println(first > second)
    println(first < second)
}
```

Output:

```text
true
false
```

## Hasil `compareTo()`

| Hasil | Arti |
|---|---|
| Positif | Object ini lebih besar |
| `0` | Sama |
| Negatif | Object ini lebih kecil |

## Bonus: Bisa Diurutkan

Class yang `Comparable` otomatis bisa dipakai oleh `sorted()` dan `maxOrNull()`:

```kotlin
class Harvest(val owner: String, val kilogram: Int) : Comparable<Harvest> {
    override fun compareTo(other: Harvest): Int = kilogram.compareTo(other.kilogram)
}

fun main() {
    val harvests = listOf(Harvest("Mukidi", 100), Harvest("Poniman", 40), Harvest("Jumari", 70))

    println(harvests.sorted().joinToString { it.owner })
    println(harvests.maxOrNull()?.owner)
}
```

Output:

```text
Poniman, Jumari, Mukidi
Mukidi
```
