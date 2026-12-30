# Collection

Collection adalah tipe data untuk menyimpan kumpulan data. Berbeda dengan [Array](08-array.md) yang ukurannya tetap, collection dapat dibuat agar datanya bisa ditambah dan dihapus.

| Collection | Keterangan |
|---|---|
| `List` | Data berurutan, boleh ada data yang sama |
| `Set` | Data unik, tidak ada data yang sama |
| `Map` | Pasangan key dan value |

Setiap collection memiliki dua jenis:

| Hanya bisa dibaca | Bisa diubah |
|---|---|
| `listOf()` | `mutableListOf()` |
| `setOf()` | `mutableSetOf()` |
| `mapOf()` | `mutableMapOf()` |

Panduan memilih collection:

```mermaid
flowchart TD
    A{Data dicari dengan key?} -->|Ya| B[Map]
    A -->|Tidak| C{Data harus unik?}
    C -->|Ya| D[Set]
    C -->|Tidak| E[List]
```

## List

```kotlin
fun main() {
    val names: List<String> = listOf("Ucup", "Ade", "Recky")

    println(names)
    println(names[0])
    println(names.size)
    println(names.contains("Ade"))

    for (name in names) {
        println("Halo $name")
    }
}
```

Output:

```text
[Ucup, Ade, Recky]
Ucup
3
true
Halo Ucup
Halo Ade
Halo Recky
```

### Mutable List

```kotlin
fun main() {
    val names: MutableList<String> = mutableListOf("Ucup", "Ade")

    names.add("Recky")
    names[0] = "Angga"
    names.remove("Ade")

    println(names)
}
```

Output:

```text
[Angga, Recky]
```

!!! info "`val` dengan mutable collection"
    `val` hanya mencegah variable diisi dengan List lain. Isi `MutableList` di dalamnya tetap dapat diubah.

## Set

Data yang sama hanya disimpan satu kali:

```kotlin
fun main() {
    val tags = mutableSetOf("kotlin", "java", "kotlin")
    println(tags)

    println(tags.add("java"))
    println(tags.add("python"))
    println(tags)
}
```

Output:

```text
[kotlin, java]
false
true
[kotlin, java, python]
```

`add()` menghasilkan `false` jika datanya sudah ada.

## Map

Map menyimpan data berdasarkan key. Setiap key harus unik.

```kotlin
fun main() {
    val umur: MutableMap<String, Int> = mutableMapOf(
        "Ucup" to 30,
        "Ade" to 25
    )

    umur["Recky"] = 28
    umur["Ade"] = 26

    println(umur["Ade"])
    println(umur["Budi"])
    println(umur["Budi"] ?: 0)

    for ((nama, nilai) in umur) {
        println("$nama: $nilai tahun")
    }
}
```

Output:

```text
26
null
0
Ucup: 30 tahun
Ade: 26 tahun
Recky: 28 tahun
```

Mengambil key yang tidak ada menghasilkan `null`. Tanda `?:` dibahas di [Null Safety](42-null-safety.md).

## Mengolah Data Collection

Collection memiliki banyak function yang menerima [Lambda](33-lambda-expression.md):

| Function | Keterangan |
|---|---|
| `filter` | Mengambil data yang memenuhi kondisi |
| `map` | Mengubah setiap data |
| `forEach` | Menjalankan kode untuk setiap data |
| `sorted` / `sortedDescending` | Mengurutkan data |
| `sum` / `average` | Menghitung total / rata-rata |
| `any` / `all` | Mengecek apakah ada / semua data memenuhi kondisi |
| `count` | Menghitung data yang memenuhi kondisi |

```kotlin
fun main() {
    val nilai = listOf(80, 55, 90, 70)

    println(nilai.filter { it >= 70 })
    println(nilai.map { it + 5 })
    println(nilai.sorted())
    println(nilai.average())
    println(nilai.any { it < 60 })
    println(nilai.count { it >= 70 })
}
```

Output:

```text
[80, 90, 70]
[85, 60, 95, 75]
[55, 70, 80, 90]
73.75
true
3
```

Function tersebut menghasilkan data baru, sedangkan List aslinya tidak berubah. Pemanggilannya juga dapat digabung:

```kotlin
fun main() {
    val names = listOf("ucup", "ade", "recky")

    val result = names
        .filter { it.length > 3 }
        .map { it.uppercase() }
        .joinToString(", ")

    println(result)
}
```

Output:

```text
UCUP, RECKY
```

## Kesimpulan

- Gunakan `List` untuk data berurutan, `Set` untuk data unik, dan `Map` untuk data dengan key.
- Utamakan `listOf`, `setOf`, dan `mapOf`. Pakai versi mutable hanya jika datanya memang perlu diubah.
