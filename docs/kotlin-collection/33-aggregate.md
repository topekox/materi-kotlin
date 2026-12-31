# Aggregate

**Aggregate** merangkum banyak data menjadi satu nilai.

```kotlin
fun main() {
    val harvest = listOf(10, 40, 30)

    println(harvest.max())
    println(harvest.min())
    println(harvest.sum())
    println(harvest.average())
    println(harvest.count { it > 20 })
}
```

Output:

```text
40
10
80
26.666666666666668
2
```

## Berdasarkan Selector

```kotlin
data class Farmer(val name: String, val harvest: Int)

fun main() {
    val farmers = listOf(Farmer("Paijo", 10), Farmer("Bejo", 40))

    println(farmers.maxBy { it.harvest }.name)
    println(farmers.minBy { it.harvest }.name)
    println(farmers.maxWith(compareBy { it.name }).name)
    println(farmers.sumOf { it.harvest })
}
```

Output:

```text
Bejo
Paijo
Paijo
50
```

!!! info "Collection kosong"
    `max()` dan `maxBy()` melempar exception jika datanya kosong. Gunakan `maxOrNull()` atau `maxByOrNull()`. Function `sumBy` pada materi lama sudah digantikan `sumOf`.
