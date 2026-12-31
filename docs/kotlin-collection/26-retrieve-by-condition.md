# Retrieve by Condition

Mengambil **satu** data yang cocok dengan kondisi.

| Function | Jika tidak ada |
|---|---|
| `first { }`, `last { }` | `NoSuchElementException` |
| `firstOrNull { }` atau `find { }` | `null` |
| `lastOrNull { }` atau `findLast { }` | `null` |

```kotlin
fun main() {
    val weights = listOf(5, 12, 7, 20)

    println(weights.first { it > 10 })
    println(weights.last { it < 10 })
    println(weights.find { it > 50 })
    println(weights.findLast { it > 10 })
}
```

Output:

```text
12
7
null
20
```
