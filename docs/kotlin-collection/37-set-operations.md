# Set Specific Operations

Operasi himpunan:

| Function | Hasil |
|---|---|
| `union` | Gabungan keduanya |
| `intersect` | Yang ada di keduanya |
| `subtract` | Yang ada di kiri, tetapi tidak di kanan |

```kotlin
fun main() {
    val ronda = setOf("Paijo", "Bejo", "Mukidi")
    val arisan = setOf("Mukidi", "Tumini")

    println(ronda union arisan)
    println(ronda intersect arisan)
    println(ronda subtract arisan)
    println(arisan subtract ronda)
}
```

Output:

```text
[Paijo, Bejo, Mukidi, Tumini]
[Mukidi]
[Paijo, Bejo]
[Tumini]
```
