# Testing

Operasi testing memeriksa isi collection dan menghasilkan `Boolean`.

| Function | `true` jika |
|---|---|
| `any { }` | Minimal satu data cocok |
| `all { }` | Semua data cocok |
| `none { }` | Tidak ada yang cocok |
| `any()` | Ada isinya |
| `none()` | Kosong |

```kotlin
fun main() {
    val ages = listOf(17, 25, 40)

    println(ages.any { it < 18 })
    println(ages.all { it >= 17 })
    println(ages.none { it > 50 })
    println(ages.any())
    println(ages.none())
}
```

Output:

```text
true
true
true
true
false
```
