# Late-Initialized Properties

Properties di Kotlin harus diberi nilai awal. Namun, kadang nilainya baru tersedia setelah object dibuat. Untuk itu gunakan `lateinit`:

```kotlin
class Television {
    lateinit var brand: String

    fun setup(brand: String) {
        this.brand = brand
    }
}

fun main() {
    val tv = Television()
    tv.setup("Layar Semut")
    println(tv.brand)
}
```

Output:

```text
Layar Semut
```

## Mengakses Sebelum Diisi

`lateinit` adalah janji bahwa kita akan mengisinya sebelum dipakai. Jika janji itu dilanggar, terjadi `UninitializedPropertyAccessException`. Gunakan `isInitialized` untuk mengeceknya:

```kotlin
class Television {
    lateinit var brand: String

    fun printBrand() {
        if (::brand.isInitialized) {
            println("Merek: $brand")
        } else {
            println("Merek belum diisi")
        }
    }
}

fun main() {
    val tv = Television()
    tv.printBrand()

    tv.brand = "Layar Semut"
    tv.printBrand()
}
```

Output:

```text
Merek belum diisi
Merek: Layar Semut
```

## Batasan `lateinit`

- Hanya untuk `var`, tidak bisa untuk `val`.
- Tidak bisa untuk tipe nullable.
- Tidak bisa untuk tipe data dasar seperti `Int`, `Double`, dan `Boolean`.

!!! tip "Kapan memakainya?"
    `lateinit` umum dipakai pada framework yang mengisi properties setelah object dibuat, misalnya Android atau test. Jika nilainya sudah ada sejak awal, lebih aman memakai constructor.
