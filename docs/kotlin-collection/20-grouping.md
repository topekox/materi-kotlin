# Grouping

`groupBy` mengelompokkan data berdasarkan hasil lambda. Hasilnya `Map` dengan value berupa `List`.

```kotlin
data class Villager(val name: String, val hamlet: String)

fun main() {
    val villagers = listOf(
        Villager("Paijo", "Krajan"),
        Villager("Bejo", "Ngemplak"),
        Villager("Tumini", "Krajan"),
    )

    val groups = villagers.groupBy({ it.hamlet }, { it.name })
    println(groups)
}
```

Output:

```text
{Krajan=[Paijo, Tumini], Ngemplak=[Bejo]}
```

Lambda kedua bersifat opsional dan menentukan apa yang disimpan di tiap grup.

`groupingBy` membuat object `Grouping` yang baru dihitung ketika diminta. Lihat [Grouping Interface](35-grouping-interface.md).
