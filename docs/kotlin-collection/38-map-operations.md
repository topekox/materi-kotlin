# Map Specific Operations

```kotlin
fun main() {
    val goats = mapOf("Paijo" to 2, "Bejo" to 5, "Tumini" to 1)

    println(goats.getValue("Bejo"))
    println(goats.getOrElse("Mukidi") { 0 })
    println(goats.filter { (name, total) -> name.length > 4 && total > 1 })
    println(goats.filterKeys { it != "Bejo" })
    println(goats.filterValues { it > 1 })
}
```

Output:

```text
5
0
{Paijo=2}
{Paijo=2, Tumini=1}
{Paijo=2, Bejo=5}
```

## `[]` atau `getValue`?

Jika key tidak ada, `map[key]` menghasilkan `null`, sedangkan `getValue(key)` melempar `NoSuchElementException`.
