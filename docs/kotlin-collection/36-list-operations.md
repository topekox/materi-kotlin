# List Specific Operations

Operasi berikut hanya ada di `List` karena memakai index.

```kotlin
fun main() {
    val names = listOf("Bejo", "Paijo", "Tumini", "Paijo")

    println(names.getOrNull(10))
    println(names.getOrElse(10) { "Tidak ada di $it" })
    println(names.subList(1, 3))
    println(names.indexOf("Paijo"))
    println(names.lastIndexOf("Paijo"))
    println(names.indexOfFirst { it.startsWith("T") })
    println(names.indexOfLast { it.length == 4 })
}
```

Output:

```text
null
Tidak ada di 10
[Paijo, Tumini]
1
3
2
0
```

## Binary Search

`binarySearch` mencari dengan cepat, tetapi list harus **sudah terurut**:

```kotlin
fun main() {
    val sorted = listOf("Tumini", "Bejo", "Paijo").sorted()

    println(sorted)
    println(sorted.binarySearch("Paijo"))
    println(sorted.binarySearch("Zaenab"))
}
```

Output:

```text
[Bejo, Paijo, Tumini]
1
-4
```

Angka negatif berarti data tidak ditemukan.
