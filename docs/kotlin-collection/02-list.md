# List

**List** menyimpan data berurutan, bisa diakses dengan index mulai dari `0`, dan boleh berisi data yang sama.

![Ilustrasi List: data berurutan dengan index](../assets/images/collection/list.svg)

```kotlin
fun main() {
    val names = listOf("Paijo", "Tukiyem", "Paijo")

    println(names[0])
    println(names.indexOf("Tukiyem"))
    println(names.indexOf("Bejo"))
    println(names.contains("Paijo"))
    println(names.containsAll(listOf("Paijo", "Tukiyem")))
    println(names.isEmpty())
}
```

Output:

```text
Paijo
1
-1
true
true
false
```

## MutableList

```kotlin
fun main() {
    val queue = mutableListOf<String>()

    queue.add("Mukidi")
    queue.add("Sutinah")
    queue.add(0, "Bejo") // menyisip di depan
    println(queue)

    queue[1] = "Paimin"
    queue.remove("Sutinah")
    println(queue)

    queue.removeAt(0)
    println(queue)
}
```

Output:

```text
[Bejo, Mukidi, Sutinah]
[Bejo, Paimin]
[Paimin]
```

| Function | Kegunaan |
|---|---|
| `add`, `addAll` | Menambah data |
| `list[i] = x` | Mengganti data di index |
| `remove`, `removeAt` | Menghapus data |
| `clear` | Mengosongkan |
