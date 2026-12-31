# Filtering

**Filtering** memilih data berdasarkan *predicate*, yaitu lambda yang menghasilkan `Boolean`. Data diterima jika hasilnya `true`.

```kotlin
fun main() {
    val names = listOf("Paijo", "Bejo", "Tumini")

    println(names.filter { it.length > 4 })
    println(names.filterNot { it.length > 4 })
    println(names.filterIndexed { index, _ -> index % 2 == 0 })
}
```

Output:

```text
[Paijo, Tumini]
[Bejo]
[Paijo, Tumini]
```

## Berdasarkan Tipe dan null

```kotlin
fun main() {
    val mixed: List<Any?> = listOf("Paijo", 1, null, "Bejo", 2)

    println(mixed.filterIsInstance<String>())
    println(mixed.filterIsInstance<Int>())
    println(mixed.filterNotNull())
}
```

Output:

```text
[Paijo, Bejo]
[1, 2]
[Paijo, 1, Bejo, 2]
```
