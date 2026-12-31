# Enum Class

**Enum class** digunakan untuk data yang pilihannya sudah pasti, seperti nama hari, arah mata angin, atau status pesanan.

```kotlin
enum class SpicyLevel {
    MILD, HOT, INSANE
}

fun main() {
    val level = SpicyLevel.HOT

    println(level)
    println(level.name)
    println(level.ordinal)
}
```

Output:

```text
HOT
HOT
1
```

`ordinal` adalah urutan penulisannya, dimulai dari `0`. Kita tidak bisa membuat object enum baru di luar daftar tersebut.

!!! warning "Jangan menyimpan `ordinal`"
    Nilainya berubah jika urutan enum diubah. Untuk disimpan ke database, gunakan `name`.

## Properties dan Function

Enum dapat memiliki constructor, properties, dan function. Pisahkan daftar enum dari function dengan titik koma `;`:

```kotlin
enum class SpicyLevel(val chili: Int, val description: String) {
    MILD(1, "Aman untuk rapat"),
    HOT(5, "Mulai keringetan"),
    INSANE(25, "Siapkan toilet");

    fun print() {
        println("$name: $chili cabai. $description")
    }
}

fun main() {
    SpicyLevel.MILD.print()
    SpicyLevel.INSANE.print()
}
```

Output:

```text
MILD: 1 cabai. Aman untuk rapat
INSANE: 25 cabai. Siapkan toilet
```

## Abstract Function di Enum

Jika setiap pilihan memiliki perilaku yang berbeda, buat function `abstract` di enum. Setiap entri wajib melakukan override di dalam `{ }`:

```kotlin
enum class SpicyLevel(val chili: Int) {
    MILD(1) {
        override fun react(): String = "Masih bisa senyum"
    },
    INSANE(25) {
        override fun react(): String = "Minum air satu galon"
    };

    abstract fun react(): String
}

fun main() {
    SpicyLevel.entries.forEach {
        println("${it.name} (${it.chili} cabai): ${it.react()}")
    }
}
```

Output:

```text
MILD (1 cabai): Masih bisa senyum
INSANE (25 cabai): Minum air satu galon
```

Jika ada entri yang tidak melakukan override, compiler menolaknya. Jadi, pilihan baru tidak bisa ditambahkan tanpa menentukan perilakunya.

## Mengambil Semua Data dan Konversi dari String

```kotlin
enum class SpicyLevel { MILD, HOT, INSANE }

fun main() {
    println(SpicyLevel.entries)
    println(SpicyLevel.valueOf("HOT"))

    val level = SpicyLevel.entries.find { it.name == "SUPER" }
    println(level ?: "Level tidak ada")
}
```

Output:

```text
[MILD, HOT, INSANE]
HOT
Level tidak ada
```

`valueOf()` menghasilkan `IllegalArgumentException` jika namanya tidak ditemukan.

!!! info "`entries` dan `values()`"
    Kode lama sering memakai `values()`. Sejak Kotlin 1.9, `entries` lebih disarankan karena tidak membuat array baru setiap dipanggil.

## Enum di `when`

```kotlin
enum class SpicyLevel { MILD, HOT, INSANE }

fun price(level: SpicyLevel): Int = when (level) {
    SpicyLevel.MILD -> 10_000
    SpicyLevel.HOT -> 12_000
    SpicyLevel.INSANE -> 15_000
}

fun main() {
    println(price(SpicyLevel.INSANE))
}
```

Output:

```text
15000
```

Sama seperti sealed class, `else` tidak diperlukan jika semua pilihan sudah ditangani.

## Enum atau Sealed Class?

Gunakan enum jika setiap pilihan memiliki bentuk data yang sama dan hanya ada satu object per pilihan. Gunakan sealed class jika setiap pilihan membutuhkan data yang berbeda.
