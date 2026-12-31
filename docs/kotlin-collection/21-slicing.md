# Slicing

`slice` mengambil data berdasarkan **index**, memakai [range](../kotlin-dasar/09-tipe-data-range.md) atau daftar index.

```kotlin
fun main() {
    val numbers = (0..10).toList()

    println(numbers.slice(2..5))
    println(numbers.slice(0..10 step 3))
    println(numbers.slice(10 downTo 6 step 2))
    println(numbers.slice(listOf(1, 1, 4)))
}
```

Output:

```text
[2, 3, 4, 5]
[0, 3, 6, 9]
[10, 8, 6]
[1, 1, 4]
```

Index di luar batas menghasilkan `IndexOutOfBoundsException`.
