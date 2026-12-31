# Mapping

**Mapping** mengubah setiap data menjadi data lain, dengan urutan yang sama.

| Function | Kegunaan |
|---|---|
| `map` | Mengubah setiap data |
| `mapIndexed` | Sama, dengan index |
| `mapNotNull` | Membuang hasil `null` |
| `mapIndexedNotNull` | Gabungan keduanya |

```kotlin
fun main() {
    val names = listOf("Paijo", "Bejo", "Tumini")

    println(names.map { it.uppercase() })
    println(names.mapIndexed { index, name -> "${index + 1}. $name" })
    println(names.mapNotNull { if (it.length > 4) it else null })
    println(names.mapIndexedNotNull { index, name -> if (index % 2 == 0) name else null })
}
```

Output:

```text
[PAIJO, BEJO, TUMINI]
[1. Paijo, 2. Bejo, 3. Tumini]
[Paijo, Tumini]
[Paijo, Tumini]
```

## Mapping pada Map

`mapKeys` mengubah key, `mapValues` mengubah value:

```kotlin
fun main() {
    val goats = mapOf("Paijo" to 2, "Bejo" to 5)

    println(goats.mapKeys { "Pak ${it.key}" })
    println(goats.mapValues { "${it.value} ekor" })
}
```

Output:

```text
{Pak Paijo=2, Pak Bejo=5}
{Paijo=2 ekor, Bejo=5 ekor}
```
