# Initializer Block

Primary constructor tidak memiliki tempat untuk menulis kode. Jika ada kode yang perlu dijalankan ketika object dibuat, tulis di dalam blok `init`.

```kotlin
class Car(paramBrand: String) {
    val brand: String = paramBrand

    init {
        println("Mobil $paramBrand selesai dirakit")
    }
}

fun main() {
    Car("Kodok Terbang")
    Car("Bajaj Turbo")
}
```

Output:

```text
Mobil Kodok Terbang selesai dirakit
Mobil Bajaj Turbo selesai dirakit
```

Blok `init` dijalankan setiap kali object baru dibuat.

## Urutan Eksekusi

Blok `init` dan nilai awal properties dijalankan berurutan dari atas ke bawah:

```kotlin
class Car(paramBrand: String) {
    init {
        println("1. init pertama")
    }

    val brand: String = paramBrand.also { println("2. brand diisi") }

    init {
        println("3. init kedua, brand = $brand")
    }
}

fun main() {
    Car("Kodok Terbang")
}
```

Output:

```text
1. init pertama
2. brand diisi
3. init kedua, brand = Kodok Terbang
```

!!! warning "Letakkan properties sebelum dipakai"
    Blok `init` tidak bisa membaca properties yang dideklarasikan di bawahnya.

## Validasi Data

Blok `init` cocok untuk memastikan object tidak dibuat dengan data yang salah:

```kotlin
class Person(paramName: String, paramAge: Int) {
    val name: String = paramName
    val age: Int = paramAge

    init {
        require(paramAge >= 0) { "Umur $paramName tidak boleh negatif" }
    }
}

fun main() {
    println(Person("Joko Sandal", 27).name)

    try {
        Person("Tuti Galon", -5)
    } catch (e: IllegalArgumentException) {
        println(e.message)
    }
}
```

Output:

```text
Joko Sandal
Umur Tuti Galon tidak boleh negatif
```
