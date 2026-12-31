# Partitioning

`partition` membagi data menjadi dua list sekaligus: yang lolos predicate dan yang tidak.

```mermaid
flowchart LR
    A["3, 12, 7, 20"] --> P{"lebih dari 10?"}
    P -->|ya| Y["12, 20"]
    P -->|tidak| N["3, 7"]
```

```kotlin
fun main() {
    val weights = listOf(3, 12, 7, 20)
    val (heavy, light) = weights.partition { it > 10 }

    println("Berat: $heavy")
    println("Ringan: $light")
}
```

Output:

```text
Berat: [12, 20]
Ringan: [3, 7]
```

Hasilnya berupa `Pair`, sehingga bisa dipecah dengan destructuring.
