# Constructor

Mengisi properties satu per satu setelah object dibuat mudah terlewat. Dengan **constructor**, data dikirim ketika object dibuat.

Constructor utama ditulis setelah nama class dan disebut **primary constructor**:

```kotlin
class Car(paramBrand: String, paramYear: Int) {
    var brand: String = paramBrand
    var year: Int = paramYear
}

fun main() {
    val car = Car("Kodok Terbang", 2020)

    println(car.brand)
    println(car.year)
}
```

Output:

```text
Kodok Terbang
2020
```

`paramBrand` dan `paramYear` hanyalah parameter. Keduanya dipakai untuk mengisi properties, dan tidak bisa diakses lewat `car.paramBrand`.

## Parameter Wajib Diisi

```kotlin
class Car(paramBrand: String)

fun main() {
    val car = Car() // error: paramBrand belum diisi
}
```

Pesan error compiler:

```text
error: no value passed for parameter 'paramBrand'.
```

## Default Value dan Named Argument

Sama seperti function, parameter constructor dapat memiliki nilai default dan dipanggil dengan nama:

```kotlin
class Car(paramBrand: String, paramYear: Int = 2025) {
    val brand: String = paramBrand
    val year: Int = paramYear
}

fun main() {
    val car1 = Car("Bajaj Turbo")
    val car2 = Car(paramYear = 1998, paramBrand = "Kodok Terbang")

    println("${car1.brand} ${car1.year}")
    println("${car2.brand} ${car2.year}")
}
```

Output:

```text
Bajaj Turbo 2025
Kodok Terbang 1998
```

Cara menulis properties yang lebih singkat dibahas di [Properties di Constructor](08-properties-di-constructor.md).
