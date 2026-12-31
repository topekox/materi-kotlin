# Zipping

**Zipping** menggabungkan dua collection berdasarkan posisi. Panjang hasilnya mengikuti yang paling pendek.

```mermaid
flowchart LR
    A["Paijo, Bejo"] --> Z["zip"]
    B["Cukur, Lele"] --> Z
    Z --> C["(Paijo, Cukur), (Bejo, Lele)"]
```

```kotlin
fun main() {
    val names = listOf("Paijo", "Bejo", "Tumini")
    val jobs = listOf("Cukur", "Lele")

    println(names.zip(jobs))
    println(names.zip(jobs) { name, job -> "$name si tukang $job" })
}
```

Output:

```text
[(Paijo, Cukur), (Bejo, Lele)]
[Paijo si tukang Cukur, Bejo si tukang Lele]
```

## Unzip

`unzip()` memecah list berisi Pair menjadi dua list:

```kotlin
fun main() {
    val pairs = listOf("Paijo" to 2, "Bejo" to 5)
    val (names, goats) = pairs.unzip()

    println(names)
    println(goats)
}
```

Output:

```text
[Paijo, Bejo]
[2, 5]
```
