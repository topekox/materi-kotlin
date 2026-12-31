# Iterable

`Iterable<T>` adalah induk dari `Collection`. Isinya satu kemampuan penting: datanya bisa **ditelusuri satu per satu**.

```kotlin
fun main() {
    val names: Iterable<String> = listOf("Paijo", "Tukiyem")

    for (name in names) {
        println(name)
    }

    names.forEachIndexed { index, name -> println("$index. $name") }
}
```

Output:

```text
Paijo
Tukiyem
0. Paijo
1. Tukiyem
```

## MutableIterable

`MutableIterable` juga mengizinkan menghapus data saat penelusuran, lewat iterator atau `removeAll`:

```kotlin
fun main() {
    val numbers = mutableListOf(1, 2, 3, 4, 5, 6)
    numbers.removeAll { it % 2 == 0 }
    println(numbers)
}
```

Output:

```text
[1, 3, 5]
```

!!! warning "Jangan ubah list di dalam `for`"
    Memanggil `list.remove()` di tengah `for (x in list)` dapat menghasilkan `ConcurrentModificationException`.
