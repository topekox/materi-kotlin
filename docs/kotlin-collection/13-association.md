# Association

**Association** mengubah collection menjadi `Map`.

| Function | Key | Value |
|---|---|---|
| `associate` | Ditentukan lambda | Ditentukan lambda |
| `associateWith` | Data asli | Hasil lambda |
| `associateBy` | Hasil lambda | Data asli |

```kotlin
fun main() {
    val names = listOf("Paijo", "Bejo", "Tumini")

    println(names.associate { it.uppercase() to it.length })
    println(names.associateWith { it.length })
    println(names.associateBy { it.first() })
}
```

Output:

```text
{PAIJO=5, BEJO=4, TUMINI=6}
{Paijo=5, Bejo=4, Tumini=6}
{P=Paijo, B=Bejo, T=Tumini}
```

!!! warning "Key kembar"
    Jika lambda menghasilkan key yang sama, hanya data terakhir yang disimpan. Untuk mengumpulkan semuanya, pakai [`groupBy`](20-grouping.md).
