# Collection

`Collection<T>` adalah interface induk dari `List` dan `Set`. Function yang menerima `Collection` bisa dipakai untuk keduanya.

```kotlin
fun <T> show(items: Collection<T>) {
    println("${items.size} data: $items")
}

fun main() {
    show(listOf("Paijo", "Painem"))
    show(setOf(1, 2, 3))
    show(mapOf("Bejo" to 10).entries)
}
```

Output:

```text
2 data: [Paijo, Painem]
3 data: [1, 2, 3]
1 data: [Bejo=10]
```

`Map` tidak bisa dikirim langsung. Gunakan `entries`, `keys`, atau `values`.

## MutableCollection

```kotlin
fun register(items: MutableCollection<String>) {
    items.add("Wagiman")
}

fun main() {
    val list = mutableListOf("Paijo")
    val set = mutableSetOf("Wagiman")

    register(list)
    register(set)

    println(list)
    println(set)
}
```

Output:

```text
[Paijo, Wagiman]
[Wagiman]
```
