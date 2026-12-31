# Windowed

`windowed` mengambil "jendela" berukuran tertentu yang digeser sepanjang data.

| Parameter | Arti |
|---|---|
| `size` | Ukuran jendela |
| `step` | Jarak geser, default `1` |
| `partialWindows` | Sertakan jendela yang tidak penuh, default `false` |

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3, 4, 5)

    println(numbers.windowed(3))
    println(numbers.windowed(3, step = 2))
    println(numbers.windowed(3, step = 2, partialWindows = true))
    println(numbers.windowed(3) { it.sum() })
}
```

Output:

```text
[[1, 2, 3], [2, 3, 4], [3, 4, 5]]
[[1, 2, 3], [3, 4, 5]]
[[1, 2, 3], [3, 4, 5], [5]]
[6, 9, 12]
```
