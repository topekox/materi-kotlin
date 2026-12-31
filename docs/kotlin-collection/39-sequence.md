# Sequence

Operasi pada `List` bersifat **eager**: setiap langkah memproses semua data dan membuat list baru. **Sequence** bersifat **lazy**: data diproses satu per satu dan hanya sebanyak yang dibutuhkan.

![Ilustrasi Sequence: data diproses satu per satu](../assets/images/collection/sequence.svg)

```kotlin
fun main() {
    val names = listOf("Bejo", "Paijo", "Tumini", "Bagong")

    println("--- List")
    val fromList = names
        .filter { println("filter $it"); it.length > 4 }
        .map { println("map $it"); it.uppercase() }
        .take(1)
    println(fromList)

    println("--- Sequence")
    val fromSequence = names.asSequence()
        .filter { println("filter $it"); it.length > 4 }
        .map { println("map $it"); it.uppercase() }
        .take(1)
    println(fromSequence.toList())
}
```

Output:

```text
--- List
filter Bejo
filter Paijo
filter Tumini
filter Bagong
map Paijo
map Tumini
map Bagong
[PAIJO]
--- Sequence
filter Bejo
filter Paijo
map Paijo
[PAIJO]
```

```mermaid
flowchart TB
    subgraph eager [List]
        direction LR
        A["filter semua"] --> B["map semua"] --> C["take"]
    end
    subgraph lazy [Sequence]
        direction LR
        D["satu data"] --> E["filter"] --> F["map"] --> G["cukup? berhenti"]
    end
    eager ~~~ lazy
```

Sequence baru bekerja saat ada operasi akhir, misalnya `toList()`, `first()`, atau `sum()`.

## Kapan Dipakai?

- Pakai jika datanya besar dan operasinya banyak.
- Tidak perlu jika datanya kecil dan operasinya sederhana, karena sequence punya biaya tambahan.
