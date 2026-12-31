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

!!! info "Urutan"
    `setOf` dan `mutableSetOf` menjaga urutan penambahan. Tidak semua jenis Set begitu, misalnya `HashSet`, jadi jangan bergantung pada urutan.
