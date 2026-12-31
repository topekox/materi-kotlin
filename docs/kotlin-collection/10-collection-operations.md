# Collection Operations

Kotlin menyediakan banyak **operasi** berupa extension function. Operasi tersebut tidak mengubah collection asli, tetapi mengembalikan hasil baru.

```kotlin
fun main() {
    val harvest = listOf(30, 10, 20)

    println(harvest.sorted())
    println(harvest.map { it * 2 })
    println(harvest)
}
```

Output:

```text
[10, 20, 30]
[60, 20, 40]
[30, 10, 20]
```

## Kelompok Operasi

| Kelompok | Contoh |
|---|---|
| Transformasi | `map`, `zip`, `associate`, `flatten` |
| Filtering | `filter`, `partition`, `any` |
| Gabung dan kurang | `+`, `-` |
| Pengelompokan | `groupBy` |
| Mengambil sebagian | `slice`, `take`, `chunked` |
| Mengambil satu data | `first`, `elementAt`, `random` |
| Pengurutan | `sorted`, `reversed`, `shuffled` |
| Agregasi | `sum`, `count`, `fold` |

Operasi bisa dirangkai, dari atas ke bawah:

```kotlin
fun main() {
    val result = listOf(5, 2, 8, 1)
        .filter { it > 1 }
        .sorted()
        .map { "$it kg" }

    println(result)
}
```

Output:

```text
[2 kg, 5 kg, 8 kg]
```
