# Flattening

**Flattening** meratakan collection bersarang menjadi satu lapis.

```mermaid
flowchart LR
    A["[ [1, 2], [3], [4, 5] ]"] -->|flatten| B["[1, 2, 3, 4, 5]"]
```

```kotlin
fun main() {
    val sacks = listOf(listOf("Padi", "Jagung"), listOf("Singkong"))
    println(sacks.flatten())
}
```

Output:

```text
[Padi, Jagung, Singkong]
```

## flatMap

`flatMap` melakukan `map` lalu `flatten` sekaligus:

```kotlin
class Villager(val name: String, val hobbies: List<String>)

fun main() {
    val villagers = listOf(
        Villager("Paijo", listOf("Mancing", "Ronda")),
        Villager("Tumini", listOf("Arisan")),
    )

    println(villagers.map { it.hobbies })
    println(villagers.flatMap { it.hobbies })
}
```

Output:

```text
[[Mancing, Ronda], [Arisan]]
[Mancing, Ronda, Arisan]
```
