# Iterator

**Iterator** adalah penunjuk yang berjalan dari satu data ke data berikutnya. `for` memakainya di belakang layar.

![Ilustrasi Iterator: penunjuk yang berjalan](../assets/images/collection/iterator.svg)

```kotlin
fun main() {
    val iterator = listOf("Paijo", "Bejo").iterator()

    while (iterator.hasNext()) {
        println(iterator.next())
    }
}
```

Output:

```text
Paijo
Bejo
```

## ListIterator

`List` punya `listIterator()` yang bisa maju dan mundur:

```kotlin
fun main() {
    val iterator = listOf("Paijo", "Bejo").listIterator()

    while (iterator.hasNext()) println("maju: ${iterator.next()}")
    while (iterator.hasPrevious()) println("mundur: ${iterator.previous()}")
}
```

Output:

```text
maju: Paijo
maju: Bejo
mundur: Bejo
mundur: Paijo
```

## Menghapus dan Mengganti saat Iterasi

```kotlin
fun main() {
    val numbers = mutableListOf(1, 2, 3, 4, 5)
    val iterator = numbers.listIterator()

    while (iterator.hasNext()) {
        val value = iterator.next()
        if (value % 2 == 1) iterator.remove() else iterator.set(value * 10)
    }

    println(numbers)
}
```

Output:

```text
[20, 40]
```

`Set` memakai `Iterator` biasa. `Map` tidak punya iterator sendiri, tetapi `entries`-nya punya.

## Index dan Penambahan Data

`ListIterator` juga tahu posisinya lewat `nextIndex()` dan `previousIndex()`. Pada `MutableList`, iterator bisa menyisipkan data dengan `add()`:

```kotlin
fun main() {
    val queue = mutableListOf("Paijo", "Bejo")
    val iterator = queue.listIterator()

    while (iterator.hasNext()) {
        val index = iterator.nextIndex()
        val name = iterator.next()
        println("$index: $name")
        if (name == "Paijo") iterator.add("Tumini")
    }

    println(queue)
    println(iterator.previousIndex())
}
```

Output:

```text
0: Paijo
2: Bejo
[Paijo, Tumini, Bejo]
2
```

Data yang baru disisipkan dilewati, sehingga tidak dibaca ulang oleh `next()`.
