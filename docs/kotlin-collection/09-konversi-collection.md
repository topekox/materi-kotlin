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
