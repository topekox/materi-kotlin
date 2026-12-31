# Konversi Collection

Function berawalan `to` mengubah satu jenis collection ke jenis lain. Hasilnya adalah **salinan** baru.

```kotlin
fun main() {
    val array = arrayOf(3, 1, 3, 2)

    println(array.toList())
    println(array.toSet())
    println(array.toSortedSet())
    println((1..4).toMutableList())

    val original = listOf("Paijo")
    val copy = original.toMutableList()
    copy.add("Bejo")

    println(original)
    println(copy)
}
```

Output:

```text
[3, 1, 3, 2]
[3, 1, 2]
[1, 2, 3]
[1, 2, 3, 4]
[Paijo]
[Paijo, Bejo]
```

## Menjadi Map

List berisi `Pair` bisa diubah menjadi `Map` dengan `toMap()`. Untuk salinan yang bisa diubah, gunakan `toMutableMap()`.

```kotlin
fun main() {
    val pairs = listOf("Paijo" to 2, "Bejo" to 5)
    val goats = pairs.toMap()

    val copy = goats.toMutableMap()
    copy["Tumini"] = 1

    println(goats)
    println(copy)
    println(goats.toList())
}
```

Output:

```text
{Paijo=2, Bejo=5}
{Paijo=2, Bejo=5, Tumini=1}
[(Paijo, 2), (Bejo, 5)]
```
