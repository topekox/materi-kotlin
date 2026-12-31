# Grouping Interface

`groupingBy` menghasilkan `Grouping`, yang bisa dihitung per grup tanpa membuat list untuk tiap grup.

| Function | Kegunaan |
|---|---|
| `eachCount()` | Jumlah data tiap grup |
| `fold`, `reduce` | Seperti biasa, per grup |
| `aggregate` | Versi paling bebas |

```kotlin
fun main() {
    val names = listOf("Paijo", "Bejo", "Painem", "Bagong", "Tumini")
    val grouping = names.groupingBy { it.first() }

    println(grouping.eachCount())
    println(grouping.fold(0) { total, name -> total + name.length })
    println(grouping.reduce { _, joined, name -> "$joined+$name" })

    val result = grouping.aggregate { key, previous: String?, name, first ->
        if (first) "$key: $name" else "$previous, $name"
    }
    println(result)
}
```

Output:

```text
{P=2, B=2, T=1}
{P=11, B=10, T=6}
{P=Paijo+Painem, B=Bejo+Bagong, T=Tumini}
{P=P: Paijo, Painem, B=B: Bejo, Bagong, T=T: Tumini}
```
