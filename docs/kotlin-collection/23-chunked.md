# Chunked

`chunked(n)` memotong collection menjadi beberapa list berisi paling banyak `n` data.

```mermaid
flowchart LR
    A["1 2 3 4 5"] -->|"chunked(2)"| B["[1, 2]"]
    A --> C["[3, 4]"]
    A --> D["[5]"]
```

```kotlin
fun main() {
    val queue = listOf("Paijo", "Bejo", "Tumini", "Painem", "Mukidi")

    println(queue.chunked(2))
    println(queue.chunked(2) { it.joinToString(" & ") })
}
```

Output:

```text
[[Paijo, Bejo], [Tumini, Painem], [Mukidi]]
[Paijo & Bejo, Tumini & Painem, Mukidi]
```

Versi dengan lambda langsung mengubah setiap potongan.
