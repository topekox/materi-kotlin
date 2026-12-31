# Set

**Set** hanya menyimpan data **unik**. Data yang sama tidak ditambahkan lagi. Set tidak diakses dengan index.

![Ilustrasi Set: data kembar ditolak](../assets/images/collection/set.svg)

```kotlin
fun main() {
    val villages = setOf("Sukamaju", "Sukamiskin", "Sukamaju")

    println(villages)
    println(villages.size)
    println("Sukamiskin" in villages)
}
```

Output:

```text
[Sukamaju, Sukamiskin]
2
true
```

## Cara Set Menentukan Data yang Sama

Set memakai [`equals()`](../kotlin-oop/20-equals.md) dan [`hashCode()`](../kotlin-oop/21-hashcode.md). `data class` sudah membuatkan keduanya.

```kotlin
data class Villager(val name: String)

fun main() {
    val members = mutableSetOf<Villager>()

    println(members.add(Villager("Paijo")))
    println(members.add(Villager("Paijo")))
    println(members.add(Villager("Painem")))
    println(members.size)

    members.remove(Villager("Paijo"))
    println(members)
}
```

Output:

```text
true
false
true
2
[Villager(name=Painem)]
```

`add()` mengembalikan `false` jika data sudah ada.

## Mengubah Banyak Data Sekaligus

| Function | Kegunaan |
|---|---|
| `addAll` | Menambahkan semua data |
| `removeAll` | Menghapus semua yang disebut |
| `retainAll` | **Mempertahankan** yang disebut, sisanya dihapus |
| `clear` | Mengosongkan |

```kotlin
fun main() {
    val members = mutableSetOf("Paijo")

    members.addAll(listOf("Bejo", "Tumini", "Painem"))
    println(members)

    members.removeAll(setOf("Bejo"))
    println(members)

    members.retainAll(setOf("Paijo", "Painem"))
    println(members)

    members.clear()
    println(members)
}
```

Output:

```text
[Paijo, Bejo, Tumini, Painem]
[Paijo, Tumini, Painem]
[Paijo, Painem]
[]
```

!!! tip "Membuang data kembar dari List"
    Gunakan `distinct()`, misalnya `listOf("Bejo", "Bejo").distinct()` menghasilkan `[Bejo]`.

!!! info "Urutan"
    `setOf` dan `mutableSetOf` menjaga urutan penambahan. Tidak semua jenis Set begitu, misalnya `HashSet`, jadi jangan bergantung pada urutan.
