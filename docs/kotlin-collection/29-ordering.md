# Ordering

`sorted()` mengurutkan data dari kecil ke besar, `sortedDescending()` sebaliknya. Data harus [`Comparable`](../kotlin-generic/11-comparable.md), seperti angka, `Char`, dan `String`.

```kotlin
fun main() {
    val numbers = listOf(4, 1, 3, 2)

    println(numbers.sorted())
    println(numbers.sortedDescending())
    println(listOf("Tumini", "Bejo", "Paijo").sorted())
    println(numbers)
}
```

Output:

```text
[1, 2, 3, 4]
[4, 3, 2, 1]
[Bejo, Paijo, Tumini]
[4, 1, 3, 2]
```

Untuk mengurutkan `MutableList` di tempat, gunakan `sort()`.
