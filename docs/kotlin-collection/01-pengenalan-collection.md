# Pengenalan Collection

**Collection** adalah wadah untuk menyimpan sejumlah data, bisa banyak, satu, atau kosong. Kotlin sudah menyediakannya di standard library.

```kotlin
fun main() {
    val villagers = listOf("Paijo", "Tukiyem", "Mukidi")
    println(villagers)
    println(villagers.size)
}
```

Output:

```text
[Paijo, Tukiyem, Mukidi]
3
```

## Immutable dan Mutable

| Jenis | Operasi | Contoh |
|---|---|---|
| Immutable (read-only) | Hanya membaca | `listOf`, `setOf`, `mapOf` |
| Mutable | Membaca, menambah, mengubah, menghapus | `mutableListOf`, `mutableSetOf`, `mutableMapOf` |

Interface mutable adalah turunan dari interface read-only.

```mermaid
classDiagram
    Iterable <|-- Collection
    Iterable <|-- MutableIterable
    Collection <|-- List
    Collection <|-- Set
    Collection <|-- MutableCollection
    MutableIterable <|-- MutableCollection
    List <|-- MutableList
    Set <|-- MutableSet
    MutableCollection <|-- MutableList
    MutableCollection <|-- MutableSet
    Map <|-- MutableMap
```

`Map` berdiri sendiri, bukan turunan `Collection`.

!!! info "Read-only bukan berarti tidak pernah berubah"
    `List` hanya tidak menyediakan cara mengubah. Jika object aslinya `MutableList` dan diubah dari tempat lain, isi yang terlihat ikut berubah.
